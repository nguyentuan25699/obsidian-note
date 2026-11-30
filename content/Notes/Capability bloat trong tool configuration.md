---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Tool search và progressive discovery]]"
  - "[[Multi-agent design và subagent]]"
---
> CCAR-P · Domain 3 · Lesson 3.1

> [!summary] Tóm tắt 1 phút
> - **Capability bloat**: agent có **nhiều tool hơn việc cần** (trùng nhau, không dùng, mô tả mơ hồ, MCP server không bao giờ gọi). Bloat làm agent chọn tool **kém chính xác hơn**, không giỏi hơn; độ chính xác giảm khi load quá khoảng 30–50 tool.
> - Cách sửa: gộp tool trùng, namespace theo service, scope tool riêng cho từng agent.
> - Chọn nhầm giữa hai tool giống nhau phải **gộp hoặc namespace**; tool search không chữa được lỗi này.
> - `allowedTools` chỉ **pre-approve**, không giới hạn agent. Muốn khép kín (vd CI headless) thì allowlist + `dontAsk`, hoặc dùng `disallowedTools`.
> - Subagent không khai báo `tools` thì thừa hưởng tất cả, không tự nhận tập con. Ghi chú trong CLAUDE.md không giữ tool ra ngoài được.
> - `bypassPermissions` + denylist không an toàn vì fail open.
> - Catalog lớn thì dùng tool search. Prompt caching chỉ giảm giá, không giảm bloat.

## Định nghĩa

**Capability bloat**: agent có **nhiều tool hơn công việc cần**. Tool có thể trùng nhau, không bao giờ dùng, mô tả mơ hồ, hoặc đến từ MCP server mà agent chẳng gọi. Bloat làm agent **chọn tool kém chính xác hơn**, không làm nó giỏi hơn.

## Chi tiết

### 1. Cái giá của quá nhiều tool

- Tên, mô tả, input schema của **mọi** tool nằm trong context **mỗi turn**, trước cả khi task bắt đầu.
- Con số ước lượng: **50 tool ≈ 10–20K token**. Bộ 5 server điển hình (GitHub, Slack, Sentry, Grafana, Splunk) ≈ **55K token**.
- Context là ngân sách chú ý: nhiều token hơn → recall và suy luận yếu hơn. Run dài thì definition cạnh tranh với `tool_result` tích lũy, agent có thể hết context giữa chừng.
- **Độ chính xác chọn tool giảm khi load cùng lúc quá ~30–50 tool.**
- Tool trùng nhau gây hại ở mọi quy mô: chọn sai tool, đúng tool sai tham số, hoặc đi đường vòng. Mỗi call sai tốn một round trip, thêm kết quả gây nhiễu, có thể kích hoạt hành động không mong muốn → bloat cũng là **vấn đề an toàn**.

### 2. Chẩn đoán

Hỏi với từng entry: **bỏ nó đi thì cái gì hỏng?** Bốn loại phát hiện:

1. **Tool trùng** (vd `list_users` vs `search_users`; get-by-id và list luôn bị gọi cùng nhau)
2. **Tool không dùng** (kể cả cả MCP server kết nối "cho chắc")
3. **Mô tả mơ hồ** (Claude nhầm với tool bên cạnh, hoặc hay sai tham số)
4. **MCP server bị kết nối thừa** (lọt vào từ file project, user settings, plugin, connector của tổ chức)

Dựa vào bằng chứng, không chỉ config: số tool call, token, lỗi tool mỗi task, và **log tool call thô** thay vì lời agent tự kể.

| Quan sát | Phát hiện | Cách xử lý đầu tiên |
| --- | --- | --- |
| Cùng các tool bị gọi nối nhau ở hầu hết task | Tool theo hình endpoint | Gộp thành một tool |
| Hay lỗi invalid parameter | Mô tả/schema không rõ | Viết lại mô tả, thêm ví dụ |
| Luân phiên giữa hai tool giống nhau | Trùng hoặc mục đích mơ hồ | Gộp, hoặc namespace |
| Tool của server không bao giờ xuất hiện trong transcript | Capability không dùng | Ngắt kết nối hoặc deny tool |

**Kiểm SDK**: `strict_mcp_config: true` chỉ dùng server liệt kê trong `mcp_servers`, bỏ qua `.mcp.json` của project, user settings, plugin server và connector claude.ai. Server bạn không cấu hình mà vẫn có → đã lọt vào qua một trong các đường đó.

### 3. Gộp và namespace

- **Gộp** bằng tool theo **hình công việc**, không bọc 1-1 từng endpoint. Ví dụ `list_users`, `list_events`, `create_event` → `schedule_event` tự tìm lịch trống bên trong. Lợi: ít definition, agent bớt phải suy luận nhiều bước.
- Mỗi tool còn lại có **một mục đích rõ, khác tool bên cạnh**. Chia ranh giới như một người có cùng tài nguyên sẽ chia.
- **Namespace** theo service rồi resource (vd `asana_search`, `asana_projects_search`) để agent phân biệt trước cả khi đọc mô tả.
- Prefix hay suffix có tác động đo được, tùy model → **chọn bằng eval của chính bạn**.

### 4. Scope tool cho từng agent

- **Subagent**: field `tools` trong `AgentDefinition` giới hạn nó. **Không khai báo `tools` = thừa hưởng mọi tool dành cho subagent.** Ghi chú trong CLAUDE.md và permission mode của parent **không** thu hẹp được.
- **`disallowedTools`**: `mcp__server` hoặc `mcp__server__*` bỏ tool của một server; `mcp__*` bỏ mọi MCP tool.
- **`mcpServers`** trên agent definition: chỉ những server agent đó được nhận.
- **`allowedTools` chỉ pre-approve, không giới hạn.** Tool không liệt kê rơi xuống permission mode và callback `canUseTool`.
- Permission modes:
    - `default`: call chưa duyệt đi đến `canUseTool` (vô dụng trong CI headless).
    - `dontAsk`: call nào cần hỏi thì bị từ chối, `canUseTool` không bao giờ được gọi.
    - **Cấu hình headless khép kín = allowlist + `dontAsk`.**
    - `bypassPermissions` + denylist **fail open**: thứ gì quên liệt kê là chạy.
    - `acceptEdits` tự duyệt sửa file → agent read-only không được dùng.
    - `allowedTools: ["*"]` duyệt tất cả.
- **Skills**: mỗi Skill ở `skills/<name>/SKILL.md` có `name:` và `description:`. Đầu session chỉ load danh sách ngắn; nội dung đầy đủ load khi được gọi (bởi Claude hoặc user gõ `/name`). Description + `when_to_use` bị cắt ở **1,536 ký tự** trong danh sách. Skill có side effect → đặt **`disable-model-invocation: true`** để chỉ chạy thủ công bằng `/name`.
- **Chỉ cấu hình mới thu nhỏ được bề mặt tool.** Dặn trong CLAUDE.md "đừng dùng tool X" thì definition vẫn load và vẫn gọi được.

### 5. Khớp giải pháp với nguồn áp lực

| Nguồn áp lực | Giải pháp | Hiệu quả |
| --- | --- | --- |
| Tool trùng hoặc mơ hồ | Gộp và namespace | Ít tool hơn, rõ hơn |
| Role này giữ tool mà role khác cần | Scope (`tools`, `disallowedTools`, `mcpServers`) | Mỗi agent chỉ thấy tool của nó |
| Catalog lớn (20+), mỗi turn cần ít | Tool search (`defer_loading`, `tool_reference`, `ENABLE_TOOL_SEARCH`) | Definition chỉ load khi được tìm; thêm chút latency, một turn |
| Toolset lớn ổn định qua nhiều request | Prompt caching | Lặp lại rẻ hơn; số token **không đổi** |
| `tool_result` cũ chồng chất | Context editing | Cắt bớt kết quả cũ |
| Chuỗi call nhỏ lặp đi lặp lại | Programmatic tool calling | Một script sandbox; kết quả trung gian không vào history |

- Tool search **không** chữa tool trùng: search có thể trả cả hai tool gây nhầm.
- Prompt caching giảm **giá**, không giảm context hay tăng độ chính xác chọn tool.
- Thứ tự cho agent volume cao: **gộp và scope trước** (tool đã bỏ thì khỏi phải defer/cache/trim), rồi cache definition, thêm tool search khi qua ~20 tool hoặc baseline đáng kể, thêm context editing cho hội thoại dài.

> [!warning] Bẫy thi
> 1. "`allowedTools` giới hạn agent vào các tool đó" → sai, chỉ pre-approve. Kết hợp `dontAsk` hoặc dùng `disallowedTools`.
> 2. "Subagent tự nhận tập con tool của parent" → sai, không khai báo `tools` là thừa hưởng tất cả.
> 3. "Tool search chữa việc chọn nhầm giữa hai tool giống nhau" → sai, phải gộp hoặc namespace.
> 4. "Prompt caching giải quyết context bloat" → sai, chỉ giảm giá.
> 5. "Ghi chú CLAUDE.md giữ tool ra ngoài" → sai.
> 6. "`bypassPermissions` + denylist là an toàn" → sai, fail open.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Tool search và progressive discovery]]
- [[MCP authorization và per-user credentials]]
- [[Claude Code settings, scopes và permission rules]]
- Nguồn: [CertSafari – 3.1 Capability bloat](https://www.certsafari.com/anthropic/claude-architect-professional/learn/capability-bloat-why-too-many-tools-degrade-an-agent)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
