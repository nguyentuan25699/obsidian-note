---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Claude Code]]"
  - "[[Claude Code settings, scopes và permission rules]]"
---
> CCAR-P · Domain 6 · Lesson 6.4 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Architecture description** cho kỹ sư biết 5 yếu tố: components, data flows, models, tools, boundaries, kèm **vì sao** mỗi phần tồn tại, để build và vận hành mà không phải mổ xẻ prototype. Không thêm tầng mà không ghi các phương án rẻ hơn đã thử.
> - Nêu rõ agent loop chạy ở đâu: Agent SDK (process bạn vận hành) hay Managed Agents (không phải hạ tầng của bạn).
> - Tăng effort không giảm cost hay latency; muốn giảm thì chọn class model nhỏ hơn. Xử lý `refusal`; đừng retry lỗi cấu hình 400.
> - MCP: dùng lại connector có sẵn, không viết lại thành custom tool; chia sẻ cho team bằng scope **project** (`.mcp.json`).
> - **CLAUDE.md**: file Claude Code tự đọc đầu mỗi session, như briefing cho đồng đội mới. Chỉ ghi điều Claude không tự suy ra từ code; giữ dưới khoảng 200 dòng; mỗi chỉ dẫn đặt ở scope hẹp nhất.
> - Tách bằng `@` import **không** giảm context; chỉ path-scoped rule mới hoãn việc load. CLAUDE.md ở thư mục con load khi cần, không phải lúc khởi động.
> - Sửa giữa session không đổi hành vi turn kế tiếp; chỉ có hiệu lực sau `/compact`, `/memory` hoặc session mới.

## Định nghĩa

- **Architecture description**: tài liệu nói cho kỹ sư biết các phần chính của giải pháp Claude là gì, chúng giao tiếp ra sao, mỗi phần dùng model và tool nào, ranh giới nằm đâu, và **vì sao** mỗi phần tồn tại — để team build và vận hành mà không phải mổ xẻ ngược prototype.
- **CLAUDE.md**: file markdown thường mà Claude Code **tự đọc ở đầu mỗi session** trong thư mục của nó; user không cần đính kèm hay nhắc tới. Hãy coi nó như bản briefing cho một đồng đội mới có năng lực: team làm việc thế nào, cần tránh gì, thứ quan trọng nằm đâu.

## Chi tiết

### Phần 1 – Viết architecture description

**1. Năm yếu tố cần chốt**

| Yếu tố | Tài liệu nêu gì | Ví dụ (support agent) |
| --- | --- | --- |
| Components | Mỗi service và nó sở hữu gì | Intent classifier, các conversation chuyên biệt, API wrapper, web UI |
| Data flows | Request đi end-to-end thế nào | Query → classifier → conversation → reply stream qua Server-Sent Events |
| Models | Call nào đến Claude, bao nhiêu call mỗi request | Classifier thêm một Claude call trước khi conversation bắt đầu |
| Tools | Component nào được gọi tool nào | Mỗi conversation chuyên biệt có tool và system prompt riêng |
| Boundaries | Cái team bạn vận hành vs cái API ngoài cung cấp | HTTP service của bạn vs Claude API nó gọi |

**2. Agent loop chạy ở đâu** (tài liệu **phải** nêu rõ một)

- **Agent SDK**: chạy trong process **bạn** vận hành. Custom tool là hàm `@tool` được SDK tự dispatch; built-in tool tác động lên filesystem local; cấu hình theo từng run bằng `ClaudeAgentOptions(...)`.
- **Managed Agents**: chạy trên **hạ tầng Anthropic**. Agent tạo một lần bằng `client.beta.agents.create(...)`, lưu và version ở server; custom tool khai báo trên Agent và client của bạn trả lời event `agent.custom_tool_use`; built-in tool chạy trong sandbox Anthropic vận hành.
- Lựa chọn này quyết định ai giữ filesystem, ai chạy tool, cái gì đi qua mạng.
- Quy tắc ngón tay cái: agent phải chạy hoàn toàn trên hạ tầng của bạn, làm việc trên file local hoặc git checkout, gọi hàm in-process → **nhúng Agent SDK như thư viện**.

**3. Ghi lại kết nối tool (MCP)**

- **Transport quyết định ai chạy server**: server hosted là URL thêm bằng `--transport http`; server local là chương trình agent tự khởi chạy, **không cần cờ transport vì stdio là mặc định**.
- Ví dụ: `claude mcp add playwright -- npx -y @playwright/mcp@latest` (mọi thứ sau `--` là lệnh Claude Code chạy).
- Scope: `local` (một người, một project) · `user` (một người, mọi project) · `project` (ghi vào `.mcp.json` ở gốc repo, ai clone cũng có server — hướng dẫn cho cả team thường cần scope này).
- **Dùng lại connector mã nguồn mở có sẵn** làm MCP server thay vì viết lại API call thành custom tool.

**4. Ghi lại lựa chọn model**

- Mỗi model call nêu **model và lý do**, để kiểm lại về sau.
- Ví dụ: classifier volume cao, nhạy latency và cost nhưng vẫn cần suy luận thật → **Haiku** (lớp rẻ nhất, nhanh nhất, hợp real-time volume cao cần suy luận tốt); Opus dành cho tác vụ doanh nghiệp nặng suy luận, quá mức cho phân loại từng ticket.
- **Effort** đổi độ kỹ lấy hiệu quả: effort **cao hơn** mua **nhiều** độ kỹ hơn. Muốn giảm latency và cost → chọn **class model nhỏ hơn**, không phải effort cao hơn.

**5. Ghi lại vì sao mỗi tầng tồn tại**

- Ghi mục đích của từng tầng và **các phương án rẻ hơn đã thử trước**. Không có điều này, team hoặc xóa tầng hữu ích vì tưởng thừa, hoặc thêm tầng trùng lặp.
- Thứ tự nên thử trước khi thêm tầng:
    1. Khai thác tối đa prompt (prompt engineering).
    2. Thêm tool vào prompt, có thể gồm prompt chain.
    3. Thêm intent classifier riêng route sang conversation chuyên biệt.
- Classifier xứng đáng khi bot xử lý task **rất đa dạng**; cái giá là một Claude call thêm (thêm latency). Entry ghi lại cho classifier nên có: mục đích, phương án rẻ hơn đã thử, cái giá, điều kiện biện minh.

**6. Từ prototype đến service triển khai được**

- **Serving**: bọc hàm lõi trong HTTP service (Flask, FastAPI); stream response bằng Server-Sent Events; cache response để tránh call thừa; giữ context hội thoại qua các phiên.
- **Cấu hình**: ghi lại mọi bước setup cho một checkout mới (vd copy `.env.example` thành `.env`, không thì test và dev server hỏng).
    - `HTTPS_PROXY`: định tuyến traffic qua proxy công ty.
    - Họ biến `ANTHROPIC_BASE_URL`: trỏ đến **LLM gateway** để theo dõi usage tập trung, rate limit/budget riêng, xác thực tập trung.
- **Xử lý lỗi**: kiểm `stop_reason` (`end_turn` là bình thường; `refusal` phải xử lý riêng). Tách **lỗi cấu hình** khỏi lỗi tạm thời: trên Haiku 4.5, đặt cả `temperature` và `top_p` trả **400** — retry không bao giờ sửa được.
- **Deploy**: test ở môi trường dev trước production.

### Phần 2 – CLAUDE.md làm hướng dẫn triển khai

**1. Nên có và không nên có**

- **Nên có**: lệnh bash Claude không đoán được, quy tắc code style khác mặc định, hướng dẫn test và test runner ưa dùng, quyết định kiến trúc riêng của project, đặc thù môi trường (vd biến môi trường bắt buộc), "gotcha" không hiển nhiên.
- **Không nên có**: những gì Claude suy ra được từ code, convention chuẩn của ngôn ngữ, tài liệu API chi tiết (để link), thông tin hay thay đổi, mô tả từng file, lời khuyên hiển nhiên kiểu "viết code sạch".
- **Phép thử cho mỗi dòng**: Claude có tự suy ra từ code được không? Có → bỏ.
- Cụ thể và kiểm được: "Dùng thụt lề 2 dấu cách" được; "Format code cho đúng" không.
- **Ràng buộc cứng** thuộc về file (vd không bao giờ ghi vào database production từ test). **Quy tắc "ước mơ"** mà team không thực sự theo thì không đưa vào — Claude sẽ làm theo thật.

**2. Scope (gộp từ rộng đến hẹp)**

| Scope | Vị trí | Dùng cho | Chia sẻ với |
| --- | --- | --- | --- |
| Managed policy | `/etc/claude-code/CLAUDE.md` (Linux/WSL) | Tiêu chuẩn công ty, bảo mật, compliance | Mọi user trong tổ chức |
| User | `~/.claude/CLAUDE.md` | Style cá nhân, phím tắt tool | Bạn, mọi project |
| Project | `./CLAUDE.md` hoặc `./.claude/CLAUDE.md` | Kiến trúc, chuẩn, workflow | Team qua source control |
| Local | `./CLAUDE.local.md` | URL sandbox, test data cá nhân | Bạn, project hiện tại |

- Đặt mỗi chỉ dẫn ở **scope hẹp nhất** vẫn tới được mọi người cần nó.
- **Thời điểm load**: file ở và **phía trên** thư mục làm việc load lúc bắt đầu session; CLAUDE.md ở **thư mục con** load **khi cần** (lúc Claude đọc file ở đó).
- Monorepo: file gốc giữ quy tắc toàn repo (vd commit convention); file của package giữ quy tắc theo stack.
- Hai cách cho một khu vực: **CLAUDE.md theo thư mục** (nằm cạnh code, owner bảo trì, version cùng code) hoặc **path-scoped rule** trong `.claude/rules/` với glob `paths:` (chỉ load khi làm với file khớp; tốt để gom mọi convention một chỗ hoặc phủ các đường dẫn rải rác).
- `claudeMdExcludes` (settings JSON) loại file của team khác khỏi session bằng glob.
- **`@` import** (vd `@docs/git-instructions.md`) load thêm file lúc khởi động: giúp tổ chức file dài nhưng **không giảm chi phí context**.

**3. Giữ cho chính xác**

- **`/init`** sinh bản nháp đầu (lệnh build/test, cấu trúc, convention phát hiện được); người phải review, cắt gọt, commit.
- **Giữ dưới khoảng 200 dòng**: file dài tốn context và giảm mức tuân thủ.
- Khi nào sửa: Claude sai cùng một việc **hai lần** (thiếu rule, thêm một dòng); convention đổi (framework, test runner, lint mới); có bản model lớn ra mắt (workaround cho giới hạn model cũ có thể thành thừa); lướt lại hằng quý (xóa dòng cũ — chỉ dẫn lỗi thời còn tệ hơn không có).
- **Mâu thuẫn là lỗi âm thầm**: Claude có thể chọn bất kỳ chỉ dẫn nào trong hai cái mâu thuẫn → review file gốc, file lồng nhau và `.claude/rules/` cùng nhau.
- Review sửa đổi CLAUDE.md trong **pull request** như tài liệu khác.
- **Stop hook** nhận đường dẫn transcript khi Claude trả lời xong → script đề xuất cập nhật khi context còn mới.
- **Sửa giữa session không áp dụng ngay**: Claude không đọc lại file mỗi turn. Có hiệu lực sau `/compact`, sau khi mở file qua `/memory`, hoặc ở session mới.

**4. Quy trình thực hành**

1. Chạy `/init` trong repo.
2. Review bản nháp: xóa nội dung suy ra được, mô tả từng file, chỗ sai. Nhắm dưới 200 dòng, nhóm theo header.
3. Chuyển rule riêng khu vực (vd API handler) vào `.claude/rules/` với glob `paths:`.
4. Commit CLAUDE.md và `.claude/rules/` để thay đổi đi qua PR review.

## Ví dụ

- Ghép yếu tố: Components → classifier, conversation, API wrapper, web UI; Data flows → query → classifier → conversation → reply stream; Models → call thêm của classifier; Tools → tool và system prompt riêng mỗi conversation; Boundaries → HTTP service của bạn vs Claude API.
- Agent phải chạy trên hạ tầng của bạn, với file local và tool in-process → Agent SDK nhúng như thư viện.
- Đã có connector Jira → đăng ký làm MCP server, ghi lại lệnh đăng ký chính xác.
- Connector Confluence/Jira local do agent tự khởi chạy → MCP server chạy local qua stdio.
- Classifier cần latency và cost thấp nhưng suy luận thật → ghi Haiku.
- Theo dõi usage tập trung, rate limit, budget → `ANTHROPIC_BASE_URL` trỏ đến LLM gateway.
- Dòng nên có trong CLAUDE.md project → dòng setup `.env` (đặc thù môi trường, có hậu quả cụ thể).
- File 400 dòng tách thành `@` import → chi phí context **không đổi**.
- Ghép scope: URL sandbox, test data riêng project → `./CLAUDE.local.md`; phím tắt cá nhân mọi project → `~/.claude/CLAUDE.md`; kiến trúc và workflow chung → `./CLAUDE.md` (commit); chính sách bảo mật toàn tổ chức → managed policy.
- Vừa sửa rule giữa session mà Claude bỏ qua → `/compact`, mở file qua `/memory`, hoặc session mới.

> [!warning] Bẫy thi
> - Managed Agents **không phải** "hạ tầng của bạn"; chỉ Agent SDK chạy loop và tool trong process bạn vận hành.
> - Tăng effort **không** giảm cost hay latency; chọn class model nhỏ hơn.
> - Đừng viết lại MCP connector có sẵn thành custom tool.
> - Đừng giả định mọi response dùng được; xử lý `refusal`. Đừng retry lỗi cấu hình 400.
> - Đừng thêm tầng mà không ghi các phương án rẻ hơn đã thử.
> - Chia sẻ MCP server cho team → scope **project** (`.mcp.json`).
> - Tách CLAUDE.md thành `@` import **không** giảm context; chỉ path-scoped rule mới hoãn việc load.
> - **Không phải** mọi CLAUDE.md trong repo load lúc khởi động; thư mục con load khi cần.
> - Lưu sửa đổi **không** đổi hành vi ở turn kế tiếp.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Claude Code]]
- [[MCP, direct tools hay agent-to-agent]]
- [[Claude Code settings, scopes và permission rules]]
- [[Claude Code workflow - explore, plan, implement, commit]]
- Nguồn: [CertSafari – 6.4 phần 1: Architecture documentation](https://www.certsafari.com/anthropic/claude-architect-professional/learn/documenting-an-ai-solution-architecture-for-engineering-teams) · [phần 2: CLAUDE.md as implementation guidance](https://www.certsafari.com/anthropic/claude-architect-professional/learn/writing-implementation-guidance-with-claude-md)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
