---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Claude Code settings, scopes và permission rules]]"
  - "[[Claude Code]]"
---
> CCAR-P · Domain 7 · Lesson 7.3 (2 phần)

> [!summary] Tóm tắt 1 phút
> - Nguyên tắc: **chẩn đoán từ cái đã load, không từ cái bạn đã viết**. File trên đĩa chỉ cho thấy ý định; hỏi session đang chạy bằng `/status`, `/hooks`, `/mcp`, `/permissions`, `/doctor`.
> - "Được đọc" không có nghĩa "có hiệu lực": setting project có thể bị file local đè.
> - Nhiều lỗi **không báo gì**: pattern Bash không khớp, matcher sai hoa thường hoặc chính tả, đường dẫn tương đối. Matcher dạng mảng dưới `PreToolUse` làm **cả file hook** không load.
> - MCP: failed (thường do đường dẫn tương đối), disabled (chưa duyệt), connected nhưng zero tools (không phải lỗi đường dẫn hay duyệt: Reconnect rồi đọc stderr).
> - Khoanh vùng bằng safe mode hoặc thư mục config sạch. Safe mode vẫn giữ permission và lựa chọn model; lỗi còn trong safe mode thì xem permission, `/status`, môi trường.
> - **Phân loại lỗi trước khi retry**: 529 là tạm thời; 429 spend cap không tự hết và không được retry; autocompact thrashing phải đổi input (đọc theo đoạn, `/compact` có trọng tâm, subagent), không phải compact thêm.

## Định nghĩa

- Nguyên tắc: **"Chẩn đoán từ cái đã load, không từ cái bạn đã viết."** File config trên đĩa chỉ cho thấy ý định, không cho thấy hiệu lực. Hỏi session đang chạy xem nó đã load gì, nguồn nào thắng, rồi khoanh vùng nguyên nhân bằng cách tắt bớt customization.
- Với lỗi: **phân loại lỗi trước khi hành động**. Retry một lỗi không thể thành công, hoặc viết lại prompt để chữa một sự cố hạ tầng, đều phí công.

## Chi tiết

### Phần 1 – Cấu hình

**1. Lệnh báo cáo**

| Lệnh | Cho thấy |
| --- | --- |
| `/memory` | Vị trí file memory (user, project), thư mục auto memory và công tắc |
| `/skills` | Skills có sẵn từ project, user, plugin |
| `/hooks` | Cấu hình hook đang hoạt động |
| `/mcp` | MCP server đã kết nối và trạng thái |
| `/permissions` | Allow và deny rule đã resolve đang có hiệu lực |
| `/status` | Các nguồn settings đang hoạt động, kể cả managed |
| `/doctor` | Kiểm tra setup: setting sai, extension không dùng, tên subagent trùng, đề xuất sửa |
| `/debug [issue]` | Bật debug log, để Claude chẩn đoán từ log và đường dẫn settings |

Khớp lệnh với triệu chứng: hook không chạy → `/hooks`; deny rule không chặn → `/permissions`; không rõ tầng nào áp → `/status`. Kết quả trống hoặc lạ cho biết vấn đề nằm ở **loading, precedence, hay matching**.

**2. Settings, memory, permission lặng lẽ trượt**

- **Precedence**: `settings.local.json` đè `settings.json` của project, cái này đè `~/.claude/settings.json`. **Được đọc không có nghĩa là thắng**: `/status` có thể liệt kê file project là active trong khi file local đang quyết định giá trị.
- **Sai file**: `~/.claude.json` chứa app state và UI toggle; permission, hook, env thuộc `~/.claude/settings.json`.
- **Memory**:
    - CLAUDE.md ở thư mục con load **khi cần** (khi Claude đọc file trong đó), không lúc khởi động.
    - Agent có sẵn **Explore và Plan bỏ qua CLAUDE.md** khi khởi động → nhắc lại chỉ dẫn quan trọng trong prompt giao việc.
    - Custom subagent đặt `omitClaudeMd` cũng bỏ qua.
- **Permission rule hỏng bằng cách không khớp, không báo lỗi**: rule Bash khớp chuỗi lệnh nguyên văn; `Bash(rm *)` không chặn `/bin/rm` hay `find -delete`, không có cảnh báo. Cần bảo đảm cứng → `PreToolUse` hook hoặc sandbox.

**3. Hook không bao giờ chạy** (thường không báo lỗi)

- Không có trong `/hooks` → chưa được load. Có trong list mà không chạy → matcher không khớp gì.
- **File riêng**: hook của project và user nằm dưới key `"hooks"` trong `settings.json`; chỉ **plugin** mới load `hooks/hooks.json` riêng.
- **Matcher dạng mảng**: setting sai, bị báo lúc khởi động và bởi doctor; dưới `PreToolUse` hoặc `PermissionRequest`, nó còn làm **mọi hook khác trong file không load**.
- **Viết thường**: khớp phân biệt hoa thường → dùng `Bash`, `Edit`, `Write`, `Read`.
- **Dấu phẩy**: trước v2.1.191, `"Edit,Write"` là chuỗi literal, không bao giờ khớp; `"Edit|Write"` chạy mọi version.
- **Sai chính tả tên tool**: không khớp gì, lặng lẽ.

**4. Ba trạng thái lỗi MCP**

| `/mcp` cho thấy | Nghĩa | Cách sửa |
| --- | --- | --- |
| failed | Process không khởi động; đường dẫn tương đối resolve theo thư mục chạy | Dùng **đường dẫn tuyệt đối** cho script local; executable trong PATH (npx, uvx) dùng được nguyên |
| Không có / disabled (server project) | Prompt duyệt một lần cho server trong `.mcp.json` bị bỏ qua | Duyệt từ `/mcp` |
| connected, **zero tools** | Server đã chạy nhưng không trả danh sách tool | Chọn **Reconnect**; vẫn 0 thì chạy `claude --debug=mcp` và đọc stderr trong `~/.claude/debug/<session-id>.txt` |

- Trạng thái zero tools hay bị chẩn đoán sai nhất: sửa đường dẫn hay duyệt lại **không** áp dụng vì server đã chạy rồi.
- Safe mode tắt MCP server.
- Server không bao giờ xuất hiện → thường là config không được đọc. Server project thuộc `.mcp.json` ở **gốc repo** dưới key `mcpServers` (không trong `.claude/`, không dưới key `servers` kiểu VS Code). `settings.json` **không** đọc `mcpServers`. Env var riêng của server đặt trong entry `.mcp.json` của nó.

**5. Kỹ thuật cô lập**

- **Safe mode**: `claude --safe-mode` hoặc `CLAUDE_CODE_SAFE_MODE`. Tắt CLAUDE.md, skills, plugins, hooks, MCP server, custom command và agent. Xác thực, chọn model, built-in tool, **permission vẫn hoạt động**. Vấn đề biến mất → một customization bị tắt là thủ phạm (cũng áp cho CPU/RAM tăng vọt).
- **Thư mục config sạch**:
    1. `mkdir -p ~/claude-clean/empty && cd ~/claude-clean/empty`
    2. `CLAUDE_CONFIG_DIR=~/claude-clean/config claude --setting-sources user`
    3. Hết lỗi → đưa từng file của `~/.claude.json` và `~/.claude` vào thư mục sạch để chia đôi tìm.
    4. Vẫn lỗi → thử lại từ thư mục project, bỏ `--setting-sources user`.
    5. Vẫn còn trong setup sạch → nguyên nhân nằm ngoài config user/project: xem `/status` cho managed settings, rồi biến môi trường shell.

### Phần 2 – Lỗi, retry, khôi phục session

**1. Phân loại lỗi**

| Loại | Ví dụ | Nghĩa và hành động |
| --- | --- | --- |
| Server errors | 529 Overloaded lặp lại | Phía Anthropic, thường tạm thời; chờ và thử lại là hợp lý |
| Usage limits | You've hit your session limit | Hết quota hoặc spend cap; retry vô ích đến khi reset |
| Authentication | Not logged in · Please run /login | Credential thiếu/hết hạn; message nói cách sửa |
| Network | Unable to connect to API | Kết nối, proxy, chứng chỉ trên đường đến API |
| Request errors | Context limit reached · /compact or /clear to continue | Request phải thay đổi mới thành công |
| Command-line errors | --bg and --print conflict | Gọi sai; sửa cờ |

- HTTP: **529** `overloaded_error` (API quá tải tạm thời); **429** `rate_limit_error` (rate limit hoặc chạm spend cap); **400** `invalid_request_error` (format/nội dung sai).
- Kèm **request ID** trong lỗi khi liên hệ support (mọi response API đều có).

**2. Cái gì được retry, cái gì không**

- **Tự retry (có backoff)** trước khi có output hữu ích: lỗi server, overloaded, timeout; mất kết nối (kể cả do máy ngủ); 429 throttle tạm thời. Thấy "Waiting for API response · will retry in" → đang retry, chờ thay vì can thiệp.
- **Retry có giới hạn**: stream bị treo → hủy và stream lại tối đa 1 lần; lỗi server sau thinking, trước khi có text/tool call → retry tối đa 2 lần; content filter → gửi lại 1 lần, bị chặn lần hai thì hiện "Output blocked by content filtering policy."
- **Không retry** (cần bạn hành động): 429 do **spend cap** không có `retry-after`, lỗi đến khi có quyền lại (không phải throttle); lỗi xác thực và request tự nói cách sửa (`/login`, `/compact`, `/clear`), chờ không hết.

**3. Áp lực context và autocompact thrashing**

- Nếu context đầy lại ngay sau compaction **3 lần liên tiếp**, Claude Code dừng với lỗi **"Autocompact is thrashing"**. Compact hay retry tiếp **không** giúp, vì input liên tục làm đầy window vẫn còn trong hội thoại.
- Khôi phục theo thứ tự:
    1. Bảo Claude đọc file quá lớn **theo từng đoạn** (khoảng dòng hoặc một hàm).
    2. `/compact` có trọng tâm để bỏ output lớn (vd `/compact keep only the plan and the diff`).
    3. Chuyển việc với file lớn sang **subagent** (context riêng).
    4. `/clear` chỉ khi hội thoại trước không còn cần.
- `/compact` có trọng tâm chỉ giữ cái bạn nêu (còn lại thành tóm tắt); `/clear` bỏ cả hội thoại, đổi chác tệ khi đang điều tra dở.
- Sau khi khôi phục, xem **`/context`**: Messages là hàng lớn nhất → output đang làm đầy window; hàng khác lớn hơn → thứ load lúc khởi động chiếm quá nhiều chỗ, cần cắt.
- `/compact` có thể trả "Not enough messages to compact." dù context đầy, nếu một lần paste lớn làm đầy nó.

**4. Khôi phục sau refusal**

- Refusal chặn hội thoại từ turn gây ra nó.
- **Tương tác**: **Esc hai lần** hoặc **`/rewind`** về checkpoint trước turn gây ra, rồi diễn đạt lại hoặc đổi cách. Không xác định được turn → `/clear` để bắt đầu hội thoại mới trong cùng project (hội thoại cũ vẫn trên đĩa, mở lại qua `/resume`).
- **Headless (`-p`)**: không có rewind → thử lại với prompt diễn đạt lại ở **session mới** (không `--continue`); `--model` đôi khi giúp vì policy check khác nhau theo model.
- **Customization là thủ phạm**: message có `Details: [reasoning_extraction]` → tìm chỉ dẫn yêu cầu Claude viết nguyên văn suy luận (trong CLAUDE.md, skill, mô tả MCP tool). Xác nhận bằng cách gửi cùng prompt trong session `claude --safe-mode`. Sửa customization xong thì bắt đầu session mới.

**5. Tìm subagent bị kẹt hoặc lặp vòng**

- Mỗi span OTel `claude_code.tool` có `agent_id` và `parent_agent_id`; span của subagent nền nằm dưới span Agent tool đã giao việc. Đi theo ID xuống cây: agent có span **mở mãi** hoặc lặp cùng tool call là bị kẹt/lặp.
- **`/agents`** hiện cây subagent lồng nhau không cần tracing backend, có số con cháu mỗi hàng và đường về main.
- Chuỗi subagent giới hạn **5 cấp**.
- Khôi phục: **Ctrl+C** để thử hủy thao tác hiện tại; vẫn treo → đóng terminal và khởi động lại.

## Ví dụ

- Ghép lệnh: `/hooks` = cấu hình hook; `/permissions` = allow/deny đã resolve; `/doctor` = kiểm setup có đề xuất sửa; `/status` = mọi nguồn settings kể cả managed; `/mcp` = server và trạng thái.
- `Bash(rm *)` không chặn `find -delete` → `PreToolUse` hook hoặc sandbox.
- Explore agent bỏ qua rule trong CLAUDE.md → nhắc lại rule trong prompt giao việc.
- Model của một kỹ sư khác mặc định project → key `model` trong `.claude/settings.local.json` đang đè.
- Matcher: `"bash"` → load nhưng không khớp gì; `["Edit", "Write"]` dưới `PreToolUse` → sai, các hook khác trong file cũng không load; `"Edit,Write"` trước v2.1.191 → không bao giờ khớp; `"Edit|Write"` → khớp mọi version; hook trong file hooks riêng → không load.
- MCP: failed + đường dẫn tương đối → đường dẫn tuyệt đối; disabled do bỏ qua duyệt → duyệt từ `/mcp`; connected zero tools → Reconnect rồi đọc stderr; `mcpServers` trong `settings.json` → chuyển sang `.mcp.json` ở gốc repo.
- Tự hết nếu chờ → chỉ có mất kết nối sau khi laptop ngủ.
- Autocompact thrashing khi phân tích log → đọc log theo đoạn nhỏ hoặc giao cho subagent (không tăng `CLAUDE_CODE_MAX_RETRIES`, không `DISABLE_AUTO_COMPACT`, không `/clear` rồi dán một dòng).
- Session đơ sau Ctrl+C → đóng terminal, khởi động lại.

> [!warning] Bẫy thi
> - "Được đọc" ≠ "có hiệu lực": setting project có thể bị file local đè.
> - Không khớp lặng lẽ (pattern Bash, matcher sai hoa thường/chính tả, đường dẫn tương đối) không báo lỗi.
> - Connected zero tools **không** phải lỗi đường dẫn hay duyệt.
> - Matcher mảng dưới `PreToolUse` vô hiệu **cả file** hook.
> - Safe mode vẫn giữ permission và chọn model; lỗi còn trong safe mode → xem permission, `/status`, môi trường.
> - "Claude Code retry mọi 429, chờ là hết" → sai; spend-cap 429 không retry.
> - "Autocompact thrashing cần thử compact thêm" → sai; input phải thay đổi.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Claude Code settings, scopes và permission rules]]
- [[Claude Code workflow - explore, plan, implement, commit]]
- [[OpenTelemetry cho Claude Code và Agent SDK]]
- [[Context window budgeting và compaction]]
- Nguồn: [CertSafari – 7.3 phần 1: Diagnose Claude Code configuration](https://www.certsafari.com/anthropic/claude-architect-professional/learn/diagnosing-claude-code-configuration-mcp-and-hook-failures) · [phần 2: Errors, retries and session recovery](https://www.certsafari.com/anthropic/claude-architect-professional/learn/reading-claude-code-errors-retries-and-multiagent-session-traces)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
