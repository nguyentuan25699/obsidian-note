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
  - "[[Agentic Coding]]"
---
> CCAR-P · Domain 7 · Lesson 7.2 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Explore → plan → implement → commit**, mỗi phase một prompt riêng: explore chỉ đọc và giải thích; plan nêu file sẽ đổi và luồng (sửa lúc này rất rẻ); implement build, viết và chạy test; commit với mô tả rõ, mở PR.
> - Chọn mode: Manual (hỏi trước mỗi lần sửa) cho code không tin cậy, Accept edits khi implement (không hỏi sửa file), Plan để khám phá, Auto cho session dài.
> - Cho Claude cách **tự kiểm tra**: test trong prompt, `/goal`, Stop hook, verification subagent.
> - **Hook** là lệnh shell chạy mỗi khi event xảy ra, **bất kể model chọn gì** → dùng cho quy tắc phải luôn đúng. CLAUDE.md chỉ là hướng dẫn, không bảo đảm tuân thủ.
> - `PreToolUse` chặn được lệnh; `PostToolUse` chạy sau nên không chặn được (hợp cho format code sau khi sửa).
> - Hook không thêm tool: cho Claude truy cập database thì dùng MCP server. `@` một thư mục chỉ đưa danh sách file, không load nội dung mọi file.
> - Chia sẻ cho team bằng CLAUDE.md, hooks, Skills, MCP. CI dùng `claude -p` hoặc GitHub Action; workflow có input `prompt` chạy theo trigger, không chờ `@claude`.

## Định nghĩa

**Explore, plan, implement, commit** tách việc đọc và lập kế hoạch khỏi việc sửa code. Claude tìm hiểu code liên quan, đề xuất kế hoạch để bạn review, rồi mới viết, test, commit. **Mỗi phase là một prompt riêng.**

1. **Explore**: chỉ đọc và giải thích.
2. **Plan**: nêu file sẽ đổi và mô tả luồng; sửa ở giai đoạn này rất rẻ.
3. **Implement**: build theo plan, viết test, chạy test suite, sửa lỗi.
4. **Commit**: commit có mô tả rõ, mở PR.

**Hook** là lệnh shell Claude Code chạy **mỗi khi event xảy ra, bất kể model chọn gì** → dùng cho quy tắc phải luôn đúng. Prompt và CLAUDE.md chỉ là hướng dẫn.

## Chi tiết

### Phần 1 – Prompting Claude Code

**1. Permission modes**

| Mode | Chạy không hỏi | Chờ bạn | Hợp cho |
| --- | --- | --- | --- |
| Manual (default) | Đọc và tìm kiếm | Mọi lần sửa file và lệnh shell | Code không tin cậy, vd PR từ bên ngoài |
| Accept edits | Sửa file, lệnh filesystem phổ biến (mkdir, mv) | Lệnh shell khác | Implement việc tin cậy |
| Plan | Chỉ khám phá | Rời plan mode để implement | Phase explore và plan |
| Auto | Đa số hành động; classifier nền chặn việc rủi ro | Không có gì thường ngày | Session dài |

- **Permission allowlist** pre-approve lệnh an toàn cụ thể (vd `npm run lint`, `git commit`) → an toàn hơn nới cả session sang mode lỏng.
- `bypassPermissions` bỏ mọi prompt; **không** nằm trong vòng Shift+Tab bình thường trừ khi khởi động bằng `--allow-dangerously-skip-permissions`.
- Auto là mode khởi đầu có sẵn cho session tương tác ở bản gần đây → chủ động chuyển sang Manual khi cần.
- Ở Accept edits, `npm install` không phải sửa file hay lệnh filesystem phổ biến → Claude **hỏi trước**.

**2. Chỉ đúng context cho Claude**

- Prompt cụ thể: nêu vị trí, tình huống, điều kiện sửa xong. "Fix the login bug" bắt Claude đoán.
- Tham chiếu file bằng `@` để Claude đọc trước khi trả lời. **`@` thư mục** (`@src/components`) chỉ cho **danh sách file**, không cho nội dung → dùng để định hướng, rồi tham chiếu file cụ thể.
- Nguồn context khác: dán/kéo ảnh chụp màn hình, pipe input (`cat error.log | claude -p "..."`), URL tài liệu, để Claude tự lấy qua Bash, MCP, đọc file.

**3. Chuyển hướng, xóa, giao việc**

- **Esc**: dừng giữa chừng, giữ context để chuyển hướng.
- Gõ sửa + Enter (không dừng): xếp hàng, đọc sau khi tool call hiện tại xong, trong cùng turn.
- **Esc hai lần hoặc `/rewind`**: khôi phục trạng thái cũ của hội thoại và code.
- **`/clear`**: reset context giữa các task không liên quan (context không liên quan làm giảm hiệu năng).
- **`/btw`**: trả lời câu hỏi bên lề mà không đưa vào history.
- **`/compact <instructions>`**: tóm tắt session theo trọng tâm bạn chọn.
- **Subagent**: giao việc research để chỉ kết quả quay về context chính. Định nghĩa bằng file markdown có frontmatter `name`, `description`, `tools`, `model` + instruction; `tools` đặt bộ tool cố định.

**4. Cho Claude cách tự kiểm tra**

Cho một **vạch đích cụ thể**: example case, test, build, so sánh ảnh chụp. Bốn cách gắn check:

1. **Trong một prompt**: bảo Claude chạy check và lặp trong cùng message.
2. **Điều kiện `/goal`**: một evaluator riêng kiểm lại sau mỗi turn đến khi đạt → điều kiện cho cả session.
3. **Stop hook**: script chặn turn kết thúc đến khi check đạt → khi check không được phụ thuộc phán đoán của model.
4. **Verification subagent**: một model mới cố bác bỏ kết quả → agent làm ra không tự chấm mình.

Build lỗi → sửa nguyên nhân gốc, **không** dập lỗi.

### Phần 2 – Hooks, shared skills, CI

**1. Hooks**

Cấu trúc: **event** (khi nào chạy) + **matcher** (thu hẹp theo tool, vd `Bash`, `Edit|Write`) + **handler** (lệnh chạy).

| Event | Chạy khi | Dùng điển hình |
| --- | --- | --- |
| `PreToolUse` | Trước khi tool call chạy; **chặn được** | Chặn Bash nguy hiểm, chặn sửa file được bảo vệ |
| `PostToolUse` | Sau khi tool call thành công | Chạy formatter trên file vừa sửa |
| `Stop` | Claude trả lời xong | Chặn turn kết thúc đến khi check đạt |
| `SessionStart` | Session bắt đầu hoặc resume | Chèn lại nhắc nhở, vd sau compaction (matcher `compact`) |
| `Notification` | Claude Code gửi thông báo | Báo desktop khi Claude cần chú ý |
| `Setup` | `--init-only`, hoặc `--init`/`--maintenance` ở `-p` | Chuẩn bị một lần cho CI/script |

- Chặn: `PreToolUse` nhận call dạng JSON (`tool_name`, `tool_input`); để deny, hook xuất `hookSpecificOutput` với `hookEventName: "PreToolUse"`, `permissionDecision: "deny"`, và `permissionDecisionReason`.
- Chia sẻ cho cả team: đặt hook trong `.claude/settings.json` (project scope, commit được).

**2. Skills và MCP server làm tooling chung**

- Ba lớp check-in vào repo: **CLAUDE.md** (convention), **hooks** (quy tắc cưỡng chế), **Skills** (quy trình lặp lại).
- **Agent Skills (SKILL.md)**: gói prompt tái sử dụng trong repo, như thư viện prompt của team. Frontmatter có `name`, `description`, `disable-model-invocation`. `$ARGUMENTS` mang input (vd `/fix-issue 1234`).
- **MCP server**: cách chuẩn cho Claude truy cập hệ thống ngoài (vd PostgreSQL); server expose tool Claude tự khám phá → không cần code chạy tool riêng. Kiểm soát: `allowedTools` giới hạn vào tool có tên (vd `mcp__postgres__execute_sql`); config server đặt read-only (`readonly = true`) để ghi bị từ chối kể cả khi Claude thử.
- Phương án bị loại: hook **không thêm tool** (chỉ phản ứng sự kiện vòng đời); Bash không giới hạn đi ngược allowlist; subagent có schema trong prompt vẫn không query được database.

**3. Headless và CI**

- **`claude -p`**: chế độ không tương tác; truyền prompt, nhận output ở stdout, pipe input vào (vd `git log --oneline -20 | claude -p "..."`). Dùng được từ script, cron, CI.
- **GitHub Claude Code Action** (`anthropics/claude-code-action@v1`):
    - Cài bằng `/install-github-app` từ Claude Code.
    - **Mention mode** (không có input `prompt`): chờ `@claude` trong issue/PR, đăng tiến độ dạng comment.
    - **Automation mode** (có input `prompt`): chạy theo trigger, không cần mention; kết quả vào log workflow trừ khi prompt bảo đăng.
    - Đặt `actions/checkout` trước bước Claude để `.claude/skills/` có trên runner, rồi truyền `/skill-name` làm prompt.
    - Giới hạn tool bằng `claude_args` (vd `--allowedTools`).
    - Guardrail: user kích hoạt cần quyền write (với event issue/PR); bot bị từ chối trừ khi có trong `allowed_bots` (tránh vòng lặp do bot).
- Agent SDK dùng cho automation ngoài GitHub Actions (Action xây trên nó). Code Review cho review PR tự động không cần workflow riêng.

| Lựa chọn | Chạy ở đâu | Hợp nhất |
| --- | --- | --- |
| Routines | Cloud, Anthropic quản lý mặc định | Việc phải chạy khi máy bạn tắt |
| Desktop scheduled tasks | Máy bạn | Cần file local, tool, thay đổi chưa commit |
| GitHub Actions | CI pipeline | Event của repo hoặc cron đi cùng config workflow |
| `/loop` | Session CLI hiện tại | Poll nhanh khi session đang mở |

## Ví dụ

- Prompt implement: "implement the OAuth flow from your **plan**".
- Đề xuất thay đổi mà không ghi file nguồn → `claude --permission-mode plan`.
- Ghép mode: review PR bên ngoài, duyệt mọi sửa và lệnh → Manual; sửa tin cậy nhưng muốn duyệt `npm install` → Accept edits; khám phá và đề xuất, chưa ghi gì → Plan; session dài, classifier chặn việc rủi ro → Auto.
- `@src/api` → chỉ danh sách file; tham chiếu `@src/api/handlers.js`.
- Ghép check: một request có example test → trong prompt; điều kiện cả session → `/goal`; kết quả không để người làm tự chấm → verification subagent; check không phụ thuộc phán đoán → Stop hook.
- Prettier sau mỗi lần sửa → `PostToolUse` matcher `Edit|Write`.
- Không bao giờ `rm -rf` ngoài thư mục làm việc → `PreToolUse` matcher `Bash` trả deny (không phải CLAUDE.md, plan mode, hay subagent bị giới hạn).
- Trả lời trực tiếp từ PostgreSQL → MCP server expose query tool.
- Review mọi PR khi mở/cập nhật không cần `@claude` → input `prompt` (automation mode).
- Hook `PostToolUse` cho `rm -rf` → **không** ngăn được việc xóa (chạy sau khi đã thành công).

> [!warning] Bẫy thi
> - "Accept edits vẫn hỏi trước mỗi lần sửa file" → sai; Manual mới hỏi.
> - "`@` thư mục load nội dung mọi file" → sai; chỉ danh sách.
> - "Quy tắc trong CLAUDE.md đảm bảo tuân thủ" → sai; dùng `PreToolUse` để chặn chắc chắn.
> - "`PostToolUse` ngăn được lệnh" → sai; dùng `PreToolUse`.
> - "Hook cho Claude truy cập database" → sai; hook không thêm tool, dùng MCP server.
> - "Workflow có input `prompt` chờ `@claude`" → sai; automation mode chạy theo trigger.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Claude Code]]
- [[Architecture documentation và CLAUDE.md]]
- [[Claude Code settings, scopes và permission rules]]
- [[Agent loop và feedback loop]]
- Nguồn: [CertSafari – 7.2 phần 1: Explore, plan, implement, commit](https://www.certsafari.com/anthropic/claude-architect-professional/learn/prompting-claude-code-verification-context-and-the-explore-plan-implement-loop) · [phần 2: Hooks, shared skills and CI](https://www.certsafari.com/anthropic/claude-architect-professional/learn/sharing-claude-code-workflows-claude-md-skills-hooks-and-ci)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
