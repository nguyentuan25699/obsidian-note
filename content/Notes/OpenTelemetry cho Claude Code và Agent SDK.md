---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Telemetry và monitoring strategy cho Claude agents]]"
  - "[[Claude Code]]"
---
> CCAR-P · Domain 4 · Lesson 4.6 (2 phần)

> [!summary] Tóm tắt 1 phút
> - 3 tín hiệu OTel riêng biệt, đều **opt-in**: metrics (bao nhiêu, tốn bao nhiêu), log events (chính xác chuyện gì xảy ra), traces (cây span). Mỗi tín hiệu có biến exporter riêng.
> - Bật telemetry chưa đủ: tín hiệu **không có exporter thì không bao giờ rời process**; OTLP còn cần protocol + endpoint. Traces cần thêm beta flag.
> - Giảm cardinality bằng cách **bỏ attribute** (vd `session.id`); tăng export interval không giảm số series.
> - `blocked_on_user` dài = người duyệt chậm. `input_tokens` không gồm token đọc từ cache.
> - Nội dung redact mặc định; raw API bodies bao hàm mọi gate khác. Không phải request nào cũng có span (unsampled, best effort).
> - Cấp tổ chức: cap USD bằng **session budget**, không poll rồi stop; dùng số session-level, không cộng số từng thread. Báo cáo bằng Usage & Cost Admin API; poll nhanh hơn 1 lần/phút không cho dữ liệu mới hơn.

## Định nghĩa

Claude Code và Agent SDK phát ra **3 tín hiệu OpenTelemetry (OTel) riêng biệt, opt-in**, mỗi tín hiệu có biến exporter riêng. **Tín hiệu không có exporter thì không bao giờ rời khỏi process**, bất kể bật gì khác.

| Tín hiệu | Trả lời câu hỏi | Biến exporter | Backend phù hợp |
| --- | --- | --- | --- |
| Metrics (counter) | Bao nhiêu, tốn bao nhiêu? (token, cost, session, dòng code, quyết định tool) | `OTEL_METRICS_EXPORTER` (otlp, prometheus, console, none) | Time series DB; columnar store cho phân tích unique user |
| Log events | Chính xác chuyện gì đã xảy ra? (prompt, API request, API error, tool result) | `OTEL_LOGS_EXPORTER` (otlp, console, none) | Log aggregation tìm full-text; columnar store |
| Traces (beta) | Run tốn thời gian ở đâu? (interaction, model request, tool call, hook) | `OTEL_TRACES_EXPORTER` + `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` | Distributed tracing (waterfall, phân tích latency) |

Ở cấp tổ chức (phần 2) có thêm 4 luồng: **API spans** do chính Claude API phát, **usage và cost của session Managed Agents**, **Usage & Cost Admin API**, và **adoption analytics / audit / SIEM**.

## Chi tiết

### Phần 1 – OTel phía client

**Setup và bẫy**

- `CLAUDE_CODE_ENABLE_TELEMETRY=1` chỉ **bật thu thập**, không chọn exporter.
- Exporter metrics và logs đều tùy chọn; không đặt cái nào thì **không có gì** đến collector.
- Exporter `otlp` cần protocol (Claude Code **không có mặc định**) và endpoint.
- `OTEL_EXPORTER_OTLP_HEADERS` mang credential mà **collector của bạn** cần, không phải Anthropic key.
- Beta flag chỉ ảnh hưởng traces. Console exporter là công cụ debug, không bắt buộc.
- Interval mặc định: metrics 60 giây, logs 5 giây (rút ngắn khi debug, trả lại khi production).
- Agent SDK đọc cùng các biến; đặt trong môi trường process là không cần sửa code. `ClaudeAgentOptions.env` per-call dùng khi các agent trong một process cần telemetry khác nhau: Python **merge**, TypeScript **thay thế** (phải spread `process.env`, không thì mất `PATH` và API key).

**Kiểm soát cardinality**

- Mỗi tổ hợp attribute riêng = một time series. Session CLI ngắn nhân số series lên vì `session.id` **bật mặc định**.
- Sửa: `OTEL_METRICS_INCLUDE_SESSION_ID=false` bỏ `session.id` (và `ccr.session.id`), giữ attribute khác.
- Tăng `OTEL_METRIC_EXPORT_INTERVAL` chỉ flush cùng số series thưa hơn, **không** giảm số series.
- `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES` (vd `deployment.environment`, `tenant.id`) tách usage theo deployment/khách; mỗi resource attribute thêm cardinality (kể cả ID per-user).
- Metrics mặc định **delta temporality**; backend cần cumulative thì đặt `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=cumulative`.
- Các cờ include (session ID, account UUID, resource attributes bật mặc định; version, entrypoint tắt) — xem bảng ở [[Telemetry và monitoring strategy cho Claude agents]].

**Đọc trace**

- Cây span: `claude_code.interaction` (gốc, từ prompt đến response) → `claude_code.llm_request` (mỗi API call) và `claude_code.tool` (mỗi tool call).
- Span tool có 2 con: `claude_code.tool.blocked_on_user` (chờ duyệt quyền) và `claude_code.tool.execution` (làm việc). **Chờ lâu = người duyệt chậm, không phải tool chậm.**
- Subagent: span Agent tool call là span khởi chạy nó; `llm_request` và `tool` của subagent nằm dưới.
- Attribute chính trên `llm_request`:
    - `duration_ms` (gồm cả retry), `ttft_ms`.
    - `attempt`, `error_class` (vd api_timeout, server_overload).
    - `input_tokens` (**không gồm** cache read/write), `output_tokens`, `cache_read_tokens`, `cache_creation_tokens`.
    - `agent_id`, `parent_agent_id` (cả hai vắng ở session chính), `query_source_safe`, `stop_reason`.
- Mẹo chẩn đoán: group `llm_request` theo `agent_id` và cộng token để tìm agent đắt; cộng `cache_read_tokens` vào `input_tokens` để có kích thước input đầy đủ; `attempt` cao + `duration_ms` dài = retry, không phải model chậm; `stop_reason = max_tokens` = output bị cắt.
- Span hook (`claude_code.hook`) chỉ có ở detailed beta tracing (`ENABLE_BETA_TRACING_DETAILED=1` + `BETA_TRACING_ENDPOINT`); chế độ này gửi logs và traces đến `BETA_TRACING_ENDPOINT` thay vì exporter đã cấu hình → có thể ngừng đến collector của bạn.

**Content gates (redact mặc định)**

- Mặc định prompt và response chỉ còn độ dài; attribute `user_prompt` ghi `<REDACTED>`; tham số tool, output tool, nội dung file bị bỏ.
- Gate chỉ gửi dữ liệu đến endpoint của bạn, không đến Anthropic. Collector mở gate sẽ chứa source code và secret.
- Dưới OAuth, `user.email` xuất hiện **không cần gate** → lọc ở backend nếu cần.

| Biến | Lộ ra gì |
| --- | --- |
| `OTEL_LOG_USER_PROMPTS=1` | Text prompt trên event user_prompt (`prompt` và `prompt_text`) và span interaction |
| `OTEL_LOG_ASSISTANT_RESPONSES=1` | Text response trên event assistant_response; kế thừa `OTEL_LOG_USER_PROMPTS` khi không đặt |
| `OTEL_LOG_TOOL_DETAILS=1` | Tham số tool: lệnh Bash, đường dẫn file, URL, tên MCP/tool/skill |
| `OTEL_LOG_TOOL_CONTENT=1` | Span event `tool.output` với nội dung file và output Bash; cần tracing |
| `OTEL_LOG_RAW_API_BODIES` | Toàn bộ JSON request/response Messages API gồm cả history; `1` = inline, `file:<dir>` = ghi đĩa không cắt |

- Che prompt ở collector phải bao **cả** `prompt` và `prompt_text`.
- Dưới detailed beta tracing, `llm_request` mang `response.model_output`, theo gate `OTEL_LOG_USER_PROMPTS` chứ không theo gate responses.
- Raw API bodies là gate **rộng nhất**: bật nó = đồng ý mọi thứ các gate prompt, tool-detail, tool-content lộ ra.
- Nội dung inline bị cắt ở `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH`, mặc định 61440 UTF-16 code unit (60 KB).
- Managed settings đặt `OTEL_EXPORTER_OTLP_ENDPOINT` → mọi endpoint per-signal của dev bị xóa. **Exporter selector thì không** → dev vẫn chuyển được sang none/console trừ khi selector cũng đặt trong managed settings.

### Phần 2 – Monitoring cấp tổ chức

**1. API traces (Messages API và Managed Agents)**

- Claude API phát được một span cho mỗi model request và tool use, không cần sửa code.
- **Destination** = endpoint OTLP/HTTP nhận protobuf qua **HTTPS cổng 443** + header xác thực. Chỉ **org admin** thêm/sửa được. Scope: All workspaces / Selected / All except. Content mode: **Metadata only** hoặc **Full content** (opt-in).
- **Bỏ `/v1/traces`** khỏi URL endpoint (API tự nối). Sau khi lưu, bấm Test → span `anthropic.test` phải đến. Span thật đến dưới `service.name = claude-platform`.
- OTel Collector tự host có OTLP/HTTP receiver mặc định cổng 4318 → cấu hình lại HTTPS 443 hoặc đặt reverse proxy phía trước.
- API span mặc định bắt đầu trace riêng; muốn lồng dưới span của app → gọi SDK bên trong span của bạn (SDK gửi W3C `traceparent`). Sampler quyết định cờ sampled: **cờ sampled tắt thì API không phát span request nào và không span con nào**. traceparent còn truyền đến MCP server nối qua MCP connector (nhận trong `params._meta`).
- Delivery: at least once, best effort → dedupe trace ID + span ID; span mất không gửi lại. Trạng thái: Healthy, Failing, No data, Disabled. API **tắt** destination trả 3xx, resolve ra IP không public, hoặc thất bại mọi lần trong 24 giờ.

**2. Usage và cost của session Managed Agents**

- Field `usage` của session: token cộng dồn, cache read/write, server tool request, `active_seconds`, `list_cost`.
- `active_seconds` tính thời gian có ít nhất một thread chạy; thread chồng nhau chỉ tính một lần; running-time cost tính theo thời lượng này.
- `list_cost` từng thread làm tròn độc lập và **không gồm** running-time cost → **số ở cấp session mới là chuẩn**.
- Event `session.usage`: cùng snapshot cộng dồn, phát khi **chuyển sang idle** (không theo timer): ngay trước khi session idle, và khi một thread tạm dừng vì chạm session budget.
- **Session budget**: trần USD trên list cost; nền tảng tính giá liên tục và **tạm dừng (pause) mỗi thread trước model request kế tiếp** khi chạm trần. Không phụ thuộc code của bạn kịp phát hiện. Tự làm cap bằng cách theo dõi usage rồi stop session sẽ **thất bại** vì lệnh stop đến sau khi tiền đã tiêu.

**3. Usage & Cost Admin API**

- Trả lời câu hỏi toàn tổ chức: token theo model, workspace, API key, service tier theo thời gian; chi tiêu theo ngày. Cần **Admin API key**.
- Response là chuỗi time bucket; `bucket_width` đặt độ mịn, `limit` đặt số bucket mỗi request.

| `bucket_width` | Limit mặc định | Limit tối đa | Hợp nhất |
| --- | --- | --- | --- |
| 1m | 60 | 1440 | Theo dõi sự cố, spike theo phút |
| 1h | 24 | 168 | Một tuần theo giờ |
| 1d | 7 | 31 | Xu hướng tháng, chargeback |

- Endpoint cost **chỉ bucket ngày**. `bucket_width` điều khiển độ mịn, **không phải tần suất làm mới**.
- Dữ liệu có sau khoảng **5 phút**; poll đều khoảng **1 lần/phút** (burst ngắn để phân trang thì được). Dashboard nhiều người xem → cache response.

**4. Adoption analytics, audit, SIEM**

- Claude Code analytics dashboard: dòng code được chấp nhận, accept rate, DAU, sessions. Team/Enterprise thêm metric đóng góp từ GitHub integration (vd PR merge có dòng của Claude Code), leaderboard, CSV export. Với API org, dashboard nằm trong Console và có thêm spend tracking.
- **Compliance activities endpoint** (audit trail): ghi hành động quản trị (tạo/archive workspace, thêm/bớt member, tạo/gán RBAC custom role, đổi spend limit, bật/tắt ZDR override). Ghi cả **lượt đọc**: xem usage report cũng bị log.
- Đưa log Claude Code vào **SIEM**: cấu hình trong **managed settings**; khi managed settings đặt endpoint/credential, Claude Code xóa endpoint per-signal của dev → dev không chuyển hướng log được. Biến quan trọng: `CLAUDE_CODE_ENABLE_TELEMETRY=1` (bắt buộc), `OTEL_LOGS_EXPORTER=otlp`, endpoint và header cho logs (`OTEL_EXPORTER_OTLP_LOGS_*`), và `OTEL_LOG_TOOL_DETAILS=1` (tùy chọn, tắt mặc định; chỉ cần khi muốn có lệnh Bash và tên MCP/tool). Đây là luồng riêng, tách khỏi compliance activities endpoint.

## Ví dụ

- Bật telemetry mà không thấy dữ liệu → chưa chọn exporter.
- Giảm series mà giữ breakdown theo deployment/model → `OTEL_METRICS_INCLUDE_SESSION_ID=false`.
- Turn 40 giây, 37 giây ở `blocked_on_user` → người duyệt permission chậm.
- URL destination đúng: `https://gateway.example.com/otlp` (không HTTP 4318, không kèm `/v1/traces`).
- Request ngoài 10% sample → không có span nào.
- Cap USD cố định cho session dài → session budget.
- Token tháng trước theo model và workspace, kèm chi tiêu ngày → Usage & Cost Admin API, Admin key, bucket ngày.
- Theo dõi spike gần real-time → `bucket_width=1m`, nâng limit (tới 1440), poll ~1 lần/phút.

> [!warning] Bẫy thi
> - Bật telemetry ≠ export; mỗi tín hiệu cần exporter, OTLP cần protocol + endpoint.
> - Tăng export interval không giảm series; phải bỏ attribute.
> - Traces cần beta flag + traces exporter; metrics và logs thì không.
> - `blocked_on_user` dài = chờ người.
> - Đừng giả định `input_tokens` gồm cache read.
> - Raw API bodies bao hàm mọi gate khác.
> - Không phải request nào cũng có span (unsampled, best effort).
> - Cap USD bằng session budget, không bằng poll rồi stop.
> - Dùng số session-level, không cộng số từng thread.
> - Poll nhanh hơn 1 lần/phút không cho dữ liệu mới hơn.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Telemetry và monitoring strategy cho Claude agents]]
- [[Claude Code settings, scopes và permission rules]]
- Nguồn: [CertSafari – 4.6 phần 1: OpenTelemetry signals, traces and content gates](https://www.certsafari.com/anthropic/claude-architect-professional/learn/opentelemetry-metrics-logs-and-traces-for-claude-agents) · [phần 2: Organisation-wide monitoring](https://www.certsafari.com/anthropic/claude-architect-professional/learn/telemetry-content-gates-audit-events-and-the-usage-cost-api)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
