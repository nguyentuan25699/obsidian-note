---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[OpenTelemetry cho Claude Code và Agent SDK]]"
  - "[[Claude Code settings, scopes và permission rules]]"
---
> CCAR-P · Domain 3 · Lesson 3.4 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Run-level telemetry** ghi một turn thành **cây span**: interaction → llm_request và tool (blocked_on_user, execution); span của subagent nằm dưới Agent tool call. Log phẳng mỗi call một dòng không cho biết call thuộc turn nào, agent nào, hay tool có chờ duyệt không.
> - Nguyên tắc: **bắt đầu từ câu hỏi monitoring, chọn công cụ rẻ nhất trả lời được nó.**
> - Phân phối cấu hình qua managed settings; phải ghim cả **exporter selector**, không chỉ OTLP endpoint.
> - `session.id` và account attributes **bật mặc định** → tắt nếu không dùng để giảm cardinality.
> - Nội dung redact mặc định; bật raw API bodies là lộ tất cả, bao hàm mọi gate khác.
> - Chọn công cụ: usage của session; Usage & Cost API (theo workspace, không theo user; `cost_report` chỉ bucket ngày); OTel (theo user, mọi provider, chỉ báo cáo); gateway (cưỡng chế cap). Dashboard hay limit của Console không bao traffic tính tiền qua Bedrock.
> - Định cỡ rate limit theo tier của **quy mô đích**, không nhân TPM per-user của pilot nhỏ với headcount.

## Định nghĩa

**Run-level telemetry** ghi một turn của agent thành **cây span**: span cha là turn, span con là các model request, tool call, subagent. Nhờ vậy thấy được run diễn ra thế nào và hỏng ở đâu — điều mà log request phẳng (mỗi API call một dòng) không làm được: log phẳng không biết call thuộc turn nào, agent nào gửi, hay tool đã chờ duyệt.

Nguyên tắc chọn công cụ: **bắt đầu từ câu hỏi monitoring, chọn công cụ rẻ nhất trả lời được nó.**

## Chi tiết

### Phần 1 – Span tree và tagging

**1. Cây span của một turn (Claude Code / Agent SDK)**

```
claude_code.interaction            (một turn)
├── claude_code.llm_request
├── claude_code.hook               (cần detailed beta tracing)
└── claude_code.tool
    ├── claude_code.tool.blocked_on_user   (chờ duyệt quyền)
    └── claude_code.tool.execution         (chạy thật)
```

- Span của subagent nằm dưới Agent tool call đã khởi chạy nó.
- Thuộc tính hữu ích trên `llm_request`: `agent_id`, `parent_agent_id` (agent nào gửi, agent nào sinh ra nó), `query_source_safe` (tên subsystem, vd `repl_main_thread`), `attempt`, `stop_reason`, `error_class` khi lỗi (vd `api_timeout`, `server_overload`).
- **Managed Agents**: Console session viewer có timeline, mỗi thread một lane; tab Tools có số call, lỗi, median duration. Muốn gửi span về backend của bạn → thêm OpenTelemetry destination trong Console.
- Lồng span API dưới span của app: gọi SDK bên trong span của bạn để header W3C `traceparent` được truyền.
- Delivery **at least once** → dedupe bằng trace ID + span ID. Cũng **best effort** → span mất thì không gửi lại.

**2. Phân phối cấu hình collector bằng managed settings**

- Claude Code xuất 3 tín hiệu: **metrics**, **log events**, **traces**, mỗi cái trả lời một câu hỏi khác.
- Đặt biến telemetry trong block `env` của **`settings.json` do admin quản lý** → khỏi setup shell từng dev và tránh lỗ hổng âm thầm.
- Quy tắc ưu tiên:
    - **Transport** (`OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`) ở managed settings đè setting của dev. Đặt endpoint chung thì **xóa** mọi endpoint per-signal dev tự đặt.
    - **Credentials** (`OTEL_EXPORTER_OTLP_HEADERS`, client key/cert) cũng vậy → token không thể đến collector bạn không chọn.
    - **Exporter selectors** (`OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER`, `OTEL_TRACES_EXPORTER`) theo ưu tiên từng key bình thường. Ghim endpoint thôi **không** ngăn dev đặt selector thành `console` hay `none` → đặt cả selector trong managed settings.
    - Export interval cũng quản được; metrics mặc định 60 giây.
- **Agent SDK** production: đặt biến trong môi trường process (shell, container, orchestrator); mọi `query()` tự nhận.

**3. Tagging theo tenant, team, deployment**

- `OTEL_SERVICE_NAME` đặt tên agent.
- `OTEL_RESOURCE_ATTRIBUTES`: cặp `key=value` cách nhau dấu phẩy, không khoảng trắng (vd `service.version`, `deployment.environment`, `team.id=platform`). Key tùy bạn: department, cost center…
- Tagging per-request (multi-tenant): truyền biến qua option từng call trong Agent SDK, URL-encode giá trị.
    - **TypeScript**: `options.env` **thay thế** environment kế thừa → phải spread `process.env` trước, không thì mất `PATH` và API key.
    - **Python**: `env` được **merge** lên trên → dict chỉ cần chứa tag.
- **Traces** cần `OTEL_TRACES_EXPORTER` + `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1`.

| Biến | Thêm gì vào metrics | Mặc định |
| --- | --- | --- |
| `OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES` | Các key của `OTEL_RESOURCE_ATTRIBUTES` | true |
| `OTEL_METRICS_INCLUDE_SESSION_ID` | `session.id` (và `ccr.session.id` trên cloud) | true |
| `OTEL_METRICS_INCLUDE_ACCOUNT_UUID` | `user.account_uuid`, `user.account_id` | true |
| `OTEL_METRICS_INCLUDE_VERSION` | `app.version` | false |
| `OTEL_METRICS_INCLUDE_ENTRYPOINT` | `app.entrypoint` | false |
| `OTEL_METRICS_INCLUDE_REPOSITORY` | `vcs.*` | false |

- **Cardinality**: tắt cờ danh tính mà dashboard không dùng, không thì số time-series và dung lượng tăng theo số người và số session.
- Console workspace destinations: All workspaces / Selected / All except listed; span đi đến mọi destination đang bật bao phủ workspace đó (vd chỉ gửi production về backend đắt tiền).

**4. Thu thập nội dung gì ở quy mô lớn**

- Nội dung **bị redact mặc định**. Vấn đề ở quy mô lớn là **exposure**: bật một gate trong managed settings là phơi dữ liệu của mọi kỹ sư cho mọi người query được backend.
- `user.email` có khi dùng OAuth; chỉ đi đến collector của bạn (không đến Anthropic), nhưng backend lưu nó → lọc nếu policy yêu cầu.
- `OTEL_LOG_RAW_API_BODIES`: xuất toàn bộ request/response body, gồm cả lịch sử hội thoại. Bật nó = đồng ý với mọi thứ các gate prompt, tool-detail, tool-content sẽ lộ ra. Hiếm khi đúng cho cả fleet.
- `OTEL_LOG_TOOL_DETAILS` (log event đến SIEM): hợp audit bảo mật các lệnh đã chạy; vẫn lộ field chưa cắt như `full_command` có thể chứa secret.
- `OTEL_LOG_ASSISTANT_RESPONSES` không đặt thì **kế thừa** `OTEL_LOG_USER_PROMPTS` → đặt `0` để giữ đóng.
- Khi lọc prompt trong collector: bỏ **cả** `prompt` và `prompt_text`.

### Phần 2 – Chọn chiến lược monitoring

Pipeline OTel đầy đủ (collector, backend, quyết định nội dung) chỉ đáng khi cần **số token/cost/tool theo từng user** hoặc **trace từng run**.

**Lựa chọn nhẹ có sẵn (không cần collector)**

- Message stream của Agent SDK: token và cost đọc trực tiếp trong app.
- Field `usage` của session Managed Agents: token, active seconds, list cost. Event `session.usage`: snapshot cộng dồn trên stream, khỏi poll.
- **Usage & Cost API**: usage và cost cấp tổ chức theo workspace, model, API key.
- **Analytics dashboard** (Team/Enterprise): mức dùng Claude Code (DAU, sessions).

| Câu hỏi | Công cụ | Cần backend? |
| --- | --- | --- |
| Một session agent tốn bao nhiêu | `usage` của session hoặc event `session.usage` | Không |
| Chi tiêu từng workspace theo model | Usage & Cost API | Không |
| Bao nhiêu người dùng Claude Code | Analytics dashboard | Không |
| User/tool nào được dùng, vì sao run hỏng | OTel metrics, events, traces | Có |

**Usage & Cost API**

- Cần **Admin API key**.
- `usage_report/messages`: token theo bucket 1m, 1h, 1d. `cost_report`: USD, **chỉ bucket theo ngày** → không phát hiện spike theo giờ được.
- Group theo `workspace_id` và `description` để chargeback; Default Workspace có `workspace_id` null.
- Dữ liệu có sau khoảng **5 phút**; poll được khoảng 1 lần/phút → hợp dashboard và budget alert, không hợp debug trực tiếp.
- **Không có breakdown theo user**; mỗi dev một API key thì đụng giới hạn hiệu năng. Cost Claude Code theo user → **Claude Code Analytics API**.

**Gán chi phí theo user, tùy kênh billing**

- Team/Enterprise: spend report trong org analytics; spend limit trong admin settings; per-user qua CSV hoặc (Enterprise) Analytics API.
- Console (API): trang usage, spend limit theo workspace, Claude Code Analytics API.
- Bedrock, Google Cloud Agent Platform, Microsoft Foundry: xem ở billing console của cloud, giới hạn bằng budget control của cloud; per-user qua OTel hoặc LLM gateway.
- **OTel cho per-user token/cost/tool ở mọi provider nhưng chỉ báo cáo, không cưỡng chế được cap.**
- **Self-hosted Claude apps gateway**: gán theo user, OTLP token metrics, và **cưỡng chế** cap per-user (bị chặn thì có lại quyền khi chu kỳ reset).
- Gateway LLM chung (vd LiteLLM) theo dõi chi tiêu theo key; không liên kết với Anthropic, không có security audit.

**Định cỡ rate limit (TPM/RPM)**

- Rate limit đặt ở **cấp tổ chức** → lập một phân bổ tổng.
- Nhân số người với con số per-user của **tier đúng quy mô team**; con số per-user giảm khi team lớn lên.

| Số user | TPM / user | RPM / user |
| --- | --- | --- |
| 1–5 | 200k–300k | 5–7 |
| 5–20 | 100k–150k | 2.5–3.5 |
| 20–50 | 50k–75k | 1.25–1.75 |
| 50–100 | 25k–35k | 0.62–0.87 |
| 100–500 | 15k–20k | 0.37–0.47 |
| 500+ | 10k–15k | 0.25–0.35 |

- Ví dụ 300 dev → dùng hàng 100–500 → tổng khoảng 4.5M–6M TPM và 111–141 RPM.
- Cho Claude Code **workspace riêng** để cô lập key, usage, rate limit. Limit workspace chỉ đặt thấp hơn limit tổ chức, không cao hơn.

## Ví dụ

- Tool đứng yên chờ duyệt → span `claude_code.tool.blocked_on_user`.
- Phân biệt retry endpoint với hết output token → xem `attempt` và `error_class` trên `claude_code.llm_request` (vd attempt > 1 với `server_overload`).
- Dev tự đặt endpoint logs riêng khi managed settings cấp headers → Claude Code **xóa** endpoint đó.
- Giữ phân tách theo team mà giảm time-series → đặt `OTEL_METRICS_INCLUDE_SESSION_ID` và `OTEL_METRICS_INCLUDE_ACCOUNT_UUID` = `false`.
- Audit lệnh đã chạy mà không thu prompt → `OTEL_LOG_TOOL_DETAILS`.
- Token/cost theo dev trên Bedrock → OTel metrics tag bằng `OTEL_RESOURCE_ATTRIBUTES`; cần cap cưỡng chế → self-hosted Claude apps gateway.

> [!warning] Bẫy thi
> 1. Ghim OTLP endpoint là đảm bảo mọi metrics về collector trung tâm → sai, selector cũng phải đặt trong managed settings.
> 2. Định danh per-session là opt-in → sai, `session.id` và account attributes **bật mặc định**.
> 3. Log raw API body là công tắc riêng, các gate khác vẫn giữ → sai, nó bao gồm mọi thứ.
> 4. Analytics dashboard hay limit workspace của Console bao được traffic Claude Code tính tiền qua Bedrock → sai, dùng OTel hoặc gateway.
> 5. Nhân TPM per-user của pilot nhỏ với toàn bộ headcount → sai, dùng tier của quy mô đích.
> 6. `cost_report` có bucket theo giờ → sai, chỉ theo ngày.
> 7. Usage & Cost API gán chi phí theo user → sai.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[OpenTelemetry cho Claude Code và Agent SDK]]
- [[Claude Code settings, scopes và permission rules]]
- Nguồn: [CertSafari – 3.4 phần 1: Run-level telemetry and tagging](https://www.certsafari.com/anthropic/claude-architect-professional/learn/monitoring-strategy-for-claude-agents-privacy-collectors-and-reporting-apis) · [phần 2: Choosing a monitoring strategy](https://www.certsafari.com/anthropic/claude-architect-professional/learn/choosing-a-claude-monitoring-strategy-opentelemetry-usage-reports-or-a-gateway)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
