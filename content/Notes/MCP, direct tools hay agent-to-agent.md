---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[MCP authorization và per-user credentials]]"
  - "[[Multi-agent design và subagent]]"
---
> CCAR-P · Domain 3 · Lesson 3.7

> [!summary] Tóm tắt 1 phút
> - 3 cách nối Claude với hệ thống ngoài, khác ở ai bảo trì, bao nhiêu client dùng lại, và bên kia có bao nhiêu "phán đoán":
> - **Direct tool**: app tự định nghĩa tool với `input_schema` và tự chạy. Hợp khi một app sở hữu hệ thống và kiểm soát schema.
> - **MCP server**: tích hợp sau một protocol chuẩn, là **điểm tích hợp dùng chung** cho nhiều client. Hợp khi nhiều client cần, hoặc vendor đã có server.
> - **Another agent**: giao việc cho agent có phán đoán và toolset riêng, đọc báo cáo thay vì điều khiển từng bước.
> - Trong MCP chỉ **Tools** do model gọi; Resources do app điều khiển, Prompts do user chọn.
> - Entry chỉ có `url` mà thiếu `type` bị Claude Code đọc là stdio, nên hỏng.
> - Client SDK **không** có agent loop; Agent SDK có.
> - MCP connector của Messages API: chỉ server remote qua HTTPS (không khởi chạy process local), và chỉ expose tools.
> - Subagent chỉ delegation 1 cấp; subagent cùng session dùng chung credential và filesystem, nên delegation không cô lập quyền.

## Định nghĩa

Có 3 cách nối Claude với một hệ thống bên ngoài (database, issue tracker, build server):

1. **Direct tool use**: app của bạn định nghĩa tool với `input_schema`; Claude trả `tool_use`, code của bạn chạy, trả `tool_result`.
2. **MCP server**: đưa phần tích hợp ra sau một protocol chuẩn; một server phục vụ mọi MCP client, một client ghép được nhiều server. MCP server là **điểm tích hợp dùng chung**.
3. **Another agent (agent-to-agent)**: giao việc cho một agent có phán đoán riêng, đọc lại báo cáo thay vì điều khiển từng bước.

Ba cách khác nhau ở: ai bảo trì, bao nhiêu client dùng lại được, và bên kia có bao nhiêu "phán đoán".

## Chi tiết

### 1. So sánh

| Cách | Ai bảo trì | Thắng khi |
| --- | --- | --- |
| Direct tool | App của bạn | Một app sở hữu một hệ thống và bạn kiểm soát schema |
| MCP server | Server riêng mà mọi MCP client gắn được | Nhiều client cần nó, hoặc vendor đã có sẵn server |
| Another agent | Agent có model, prompt, tools, MCP, skills riêng | Hệ thống cần suy luận và toolset riêng |

- Direct tool: CLI qua bash tool cũng thuộc loại này (Anthropic công bố schema bash, nhưng app của bạn chạy lệnh). Nhược: tích hợp nằm trong app, client khác (vd Claude Code của dev) không dùng lại được.
- MCP: mỗi server chỉ thấy cái nó cần; cả conversation nằm ở host.
- Agent-to-agent: hợp security review, viết test, specialist có system prompt và toolset riêng. Trong Managed Agents, subagent là **predefined** (liệt kê trong block `multiagent` của lead) hoặc **inline** (lead định nghĩa lúc giao việc). Mỗi subagent chạy trong session thread riêng. Delegation **chỉ 1 cấp**; fan-out rộng từ một lead là dạng được hỗ trợ. Tối đa **25 child thread** cùng lúc/session (tính cả thread idle).

### 2. MCP chuẩn hóa những gì

| Primitive | Ai điều khiển | Ví dụ |
| --- | --- | --- |
| Tools | Model | API POST, ghi file |
| Resources | Application | Nội dung file, git history |
| Prompts | User | Slash command, menu option |

- **Chỉ tools do model gọi.** Một tool definition chỉ bao hàng Tools.
- Server và client thương lượng capability; server phải khai báo hỗ trợ tools trước khi tool được gọi.
- Trong Claude Code, MCP server có thể làm **channel** đẩy tin (chat, webhook event) vào session; tool thường chỉ trả lời khi Claude gọi.

**Transport**

- **stdio**: client khởi chạy server như subprocess; JSON-RPC theo dòng qua stdin/stdout. Server có thể log ra stderr nhưng stdout **chỉ** được chứa MCP message hợp lệ. Dùng cho server local trên máy dev.
- **Streamable HTTP**: endpoint remote; client POST từng JSON-RPC message; server trả một JSON hoặc SSE stream; client có thể mở GET stream để server tự gửi tin.
- Server **phải** kiểm header **`Origin`** ở mọi kết nối (chống DNS rebinding). **Khuyến nghị (should)**: khi chạy local thì bind **127.0.0.1** chứ không phải 0.0.0.0, và **xác thực mọi kết nối**.
- Biến stdio server thành dịch vụ HTTP production là **việc deploy**, không phải bật một config.

### 3. Gắn MCP server trong Claude Code

- Remote: `claude mcp add --transport http <name> <url>` (thêm `--header "Authorization: Bearer ..."` cho token).
- Local stdio: `claude mcp add [options] <name> -- <command> [args...]` (mọi thứ sau `--` là lệnh khởi chạy).
- URL = remote; lệnh khởi chạy (vd `npx`) = local.
- Config copy từ client khác (block `mcpServers` JSON) → `claude mcp add-json`.
- **Bẫy**: entry không có `type` được đọc là **stdio**. Entry có `url` cần `"type": "http"`, `"sse"` hoặc `"ws"`.
- Khi thoát, Claude Code dừng các stdio server nó khởi chạy: SIGINT → SIGTERM → SIGKILL (macOS/Linux).
- Kiểm trạng thái: `claude mcp list`, `claude mcp get <name>`, `/mcp` trong session.
- Server project-scope từ `.mcp.json` **chờ duyệt** cho đến khi có người chạy `claude` tương tác và approve.
- Headless (`claude -p`): chỉ server truyền qua command line (vd `--mcp-config`) mới kết nối.

### 4. Chọn surface

| Surface | Là gì | Hợp khi |
| --- | --- | --- |
| Claude Code CLI | Terminal tương tác | Có người theo dõi từng bước, duyệt lệnh rủi ro |
| Agent SDK | Thư viện chạy binary Claude Code, có built-in tools (Read, Edit, Bash), permissions, sessions, hooks | Một chương trình (vd CI job) cần agent loop mà không tự viết tool handling |
| Client SDK | Truy cập trực tiếp Messages API | Muốn kiểm soát từng request và `tool_result` (tự viết loop hoặc dùng beta tool runner) |
| Managed Agents | Harness được host trong sandbox, cấu hình qua Claude API | Muốn Anthropic host agent |

- Client SDK: code của bạn check `stop_reason`, chạy từng `tool_use`, gửi kết quả. Agent SDK có sẵn loop này.
- Headless CI: `claude -p "..." --allowedTools "Read,Edit,Bash"` pre-approve tool để không ai phải trả lời prompt.
- Agent SDK: MCP server đặt trong option `mcpServers` của `query()`; tool tên `mcp__<server>__<tool>`; `allowedTools` khớp các tên này (wildcard `mcp__server__*` được).

### 5. MCP connector của Messages API

- Cho một request Messages API dùng trực tiếp remote MCP server; **Anthropic tạo kết nối**, không cần MCP client riêng.
- **Chỉ remote**: không nối được stdio local. Server phải public qua **Streamable HTTP hoặc SSE**, URL `https://`.
- **Chỉ tool call**: không hỗ trợ resources và prompts.
- Cấu trúc request:
    - Mảng `mcp_servers`: thông tin kết nối (`type` hiện chỉ `"url"`, `url`, `name`, `authorization_token` OAuth tùy chọn).
    - Mảng `tools`: một `mcp_toolset` tham chiếu server qua `mcp_server_name`. **Mỗi server phải được đúng một toolset tham chiếu.** Toolset bật tool, hoặc allowlist/denylist.
- Một request gắn được nhiều server. Sau beta flag `betas=["mcp-client-2025-11-20"]`.
- Phương án khác: viết lại các hàm của server thành client tool → hệ thống giữ riêng trong backend, nhưng backend phải chạy mọi call và logic không còn chia sẻ được.

| Surface | Cách gắn | Transport |
| --- | --- | --- |
| Claude Code | `claude mcp add`, `add-json`, hoặc `--mcp-config` với `-p` | stdio, http, sse, ws |
| Agent SDK | `mcpServers` trong `query()` | Local và remote (vd `type: "http"`) |
| Messages API | `mcp_servers` + `mcp_toolset` trong `tools` | Chỉ Streamable HTTP/SSE qua https; chỉ tools |

### 6. Cô lập giữa các agent

- Agent trong một session Managed Agents dùng chung sandbox, filesystem, vault credentials → bàn giao cô lập **context** (thread và history riêng) nhưng **không cô lập quyền**.
- Thread của subagent tồn tại đến khi archive → lead hỏi tiếp được.
- Chọn agent thay MCP server khi trao đổi với hệ thống có thể mất **nhiều turn**.
- Specialist chỉ cần một MCP server → gắn server vào **agent đó**, không vào coordinator.

## Ví dụ

- Security review chuyên biệt có prompt và toolset riêng → **another agent**.
- Một app, một inventory database, team kiểm soát schema → **direct tool**.
- Issue tracker dùng cả ở production lẫn Claude Code của dev, vendor có sẵn server → **MCP server**.
- Stdio server muốn dùng ở production từ Messages API phía server → deploy thành **remote Streamable HTTP/SSE**, tham chiếu trong `mcp_servers`.
- Stdio server chuyển thành dịch vụ hosted → deploy Streamable HTTP, kiểm Origin, xác thực kết nối.

> [!warning] Bẫy thi
> 1. Subagent không chuyển việc tiếp được: delegation 1 cấp.
> 2. Entry chỉ có `url` không có `type` hỏng trong Claude Code (bị đọc là stdio).
> 3. Client SDK **không** có agent loop; Agent SDK có.
> 4. MCP connector không khởi chạy được process local.
> 5. Connector chỉ expose tools, không resources/prompts.
> 6. Subagent cùng session chung credential và filesystem → delegation không cô lập quyền.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[MCP authorization và per-user credentials]]
- [[Multi-agent design và subagent]]
- [[Tool search và progressive discovery]]
- Nguồn: [CertSafari – 3.7 Choosing between MCP, direct tools and agent-to-agent](https://www.certsafari.com/anthropic/claude-architect-professional/learn/choosing-between-mcp-direct-tool-use-and-subagents)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
