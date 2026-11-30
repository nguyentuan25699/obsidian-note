---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Input và output guardrails cho ứng dụng Claude]]"
  - "[[Claude Code settings, scopes và permission rules]]"
---
> CCAR-P · Domain 5 · Lesson 5.1 (phần 2)

> [!summary] Tóm tắt 1 phút
> - Guardrail ở prompt **sớm muộn gì cũng bị vượt**. **Least privilege** giới hạn thiệt hại: agent chỉ giữ đúng tool, đường dẫn, credential mà task cần. Nguyên tắc này cũng chống lỗi của chính agent.
> - Permission rule cho Bash khớp chữ nguyên văn: deny `Bash(rm *)` không chặn mọi cách xóa, vì đường dẫn đầy đủ hay `bash -c` vượt qua được. Kiểm wildcard và khoảng trắng; mặc định deny, mở hẹp.
> - **Sandbox** (Seatbelt trên macOS, bubblewrap trên Linux) cưỡng chế filesystem và network cho lệnh Bash, **bất kể lệnh viết thế nào**. Mặc định vẫn đọc được gần cả máy.
> - Sandbox **chỉ phủ Bash**: không phủ tool Read/Edit/Write/WebFetch, hooks, local MCP, helper. `denyRead` không giới hạn tool Read; `allowedDomains` không giới hạn WebFetch.
> - Coi chừng `excludedCommands` và việc xin chạy lại ngoài sandbox.
> - Deny credential đặt ở user hoặc managed settings; project settings không làm yếu được ranh giới.

## Định nghĩa

- Guardrail ở phía prompt **trước sau gì cũng có thể bị một input khéo léo vượt qua**. **Least privilege** giới hạn thiệt hại: agent chỉ giữ đúng tool, đường dẫn và credential mà task cần, nên một chỉ dẫn bị chèn vào chẳng có gì nhiều để làm. Nguyên tắc này cũng chống lỗi của chính agent.
- **Sandbox**: lớp cưỡng chế giới hạn filesystem và network cho các lệnh shell, **bất kể lệnh được viết thế nào**.

## Chi tiết

### 1. Permission rules

- **allow**: chạy không hỏi. **ask**: luôn hỏi. **deny**: chặn hẳn.
- **Bắt đầu từ deny**, chỉ mở đúng cái job cần. Team không dùng MCP chặn mọi MCP server bằng một entry deny `mcp__*`.
- Ví dụ: allow `Bash(npm run *)` và `Bash(git commit *)`, deny `Bash(git push *)`.

**Bẫy wildcard**

- `*` khớp mọi text ở vị trí đó. `Bash(git * main)` khớp **mọi** git subcommand và option đứng trước, kể cả `git -c core.fsmonitor=SCRIPT diff main` (cờ `-c` khiến git chạy một chương trình được chỉ định).
- Khoảng trắng đổi cách khớp: `Bash(ls *)` không khớp `lsof`, nhưng `Bash(ls*)` thì khớp.
- Khi viết allow rule, kiểm xem wildcard **còn cho qua** những gì.

### 2. Rule theo pattern lệnh dừng bảo vệ ở đâu

Rule Bash khớp **text nguyên văn** của lệnh, trước mọi chuẩn hóa → đường dẫn đầy đủ và shell wrapper vượt qua được.

| Rule | Chặn được | Bỏ sót |
| --- | --- | --- |
| `Bash(curl *)` | `curl https://example.com` | `/usr/bin/curl ...`, `sh -c 'curl ...'` |
| `Bash(rm *)` | `rm -rf build/` | `/bin/rm -rf build/`, `bash -c 'rm -rf build/'` |
| `Bash(git push *)` | `git push origin main` | `git -C . push origin main`, `git 'push' origin main` |

Xếp lớp:

1. **Pattern rule**: lớp đầu, thể hiện ý định.
2. **Sandbox**: cưỡng chế giới hạn filesystem/network cho lệnh trong sandbox bất kể cách viết; deny rule tường minh vẫn được tôn trọng bên trong.
3. **Audit logging**: kiểm soát phát hiện (detective), ghi hành vi thật để tìm cách bị vượt và siết rule.

### 3. Sandbox filesystem và network

- Sandbox có sẵn cho lệnh shell của Claude Code: **Seatbelt** trên macOS, **bubblewrap** trên Linux và WSL2.
- Mặc định **chặt với ghi và network, lỏng với đọc và biến môi trường**.

| Truy cập | Mặc định | Cấu hình bằng |
| --- | --- | --- |
| Ghi | Thư mục làm việc, temp dir của user, thư mục được thêm | `filesystem.allowWrite`, `filesystem.denyWrite` |
| Đọc | Gần như cả máy, **kể cả `~/.ssh` và `~/.aws/credentials`** | `filesystem.denyRead`, `credentials` |
| Network | Chỉ qua proxy kiểm domain; danh sách **bắt đầu rỗng** | `network.allowedDomains`, `network.deniedDomains` |
| Biến môi trường | Kế thừa từ Claude Code, **kể cả secret** | `credentials`, `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` |

- Kết hợp deny/allow: allow **hẹp hơn** mở lại một phần vùng bị deny; deny **nằm trong** allow rộng hơn thì vẫn giữ. Ví dụ `allowRead: ["~/"]` + `denyRead: ["~/**/.env"]` → mọi `.env` vẫn bị chặn. Least privilege khi đọc: `denyRead: ["~/"]` + `allowRead: ["."]` → chỉ thấy code project.

**Sandbox không bao phủ:**

- Tool có sẵn **Read, Edit, Write, WebFetch, WebSearch** theo **permission rules**, không theo setting sandbox.
- Command hook, local MCP server, helper command (status line, `apiKeyHelper`) chạy với **toàn quyền**.
- Lệnh khớp `excludedCommands` chạy ngoài sandbox. Claude có thể xin chạy lại lệnh thất bại **ngoài sandbox**; một allow rule khớp như `Bash(curl *)` sẽ **lặng lẽ duyệt** lần chạy lại đó. Giảm thiểu: thêm ask rule cho `Bash(dangerouslyDisableSandbox:true)`, hoặc đặt `allowUnsandboxedCommands` = `false`.
- Project settings **không tắt được** filesystem isolation.

### 4. Giữ secret ngoài tầm với

- `credentials.files`: entry có `path` và `mode: "deny"` chặn đường dẫn credential (vd `~/.aws/credentials`, `~/.ssh`).
- `credentials.envVars`: entry có `name` và `mode: "deny"` giữ token được nêu tên (vd `GITHUB_TOKEN`, `NPM_TOKEN`) khỏi môi trường của lệnh.
- **Vị trí quan trọng**: Claude Code **bỏ qua** entry `credentials` trong project hoặc local settings (để repo clone về không viết lại được) → đặt trong **user hoặc managed settings**. Nếu managed settings cấu hình `sandbox.filesystem` hoặc deny file credential thì chỉ managed settings đổi được key đó.
- **Các lớp độc lập**: tắt filesystem isolation thì deny file không còn được cưỡng chế, nhưng deny/mask biến môi trường **vẫn hoạt động** (scrub không phụ thuộc lớp filesystem). `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` giữ filesystem isolation bật bất kể mọi setting `filesystem.disabled`, kể cả managed.

### 5. Thực hành

1. Chạy `claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'` (Linux/WSL2 cài bubblewrap và socat trước). Xem `/sandbox` để thấy setting đã resolve.
2. `touch ~/sandbox-probe` phải thất bại (Operation not permitted trên macOS; Read-only file system trên Linux/WSL2).
3. `curl --noproxy '*' https://example.com` phải thất bại (Could not resolve host).
4. Đặt block credentials trong **user** settings, không trong `.claude/settings.json`.
5. Lệnh cần thiết bị hỏng → thêm đường dẫn `allowWrite` hoặc entry `allowedDomains` **hẹp nhất**, đừng loại lệnh khỏi sandbox.

## Ví dụ

- Cho build và commit, chặn push → chặn push nằm dưới **deny**.
- `Bash(git * main)` nguy hiểm vì cho qua mọi subcommand, kể cả `git -c core.fsmonitor=SCRIPT diff main`.
- Rule `Bash(git push *)` không bao giờ khớp `git -C . push origin main`.
- Chặn sandbox đọc một đường dẫn → `denyRead`; nhưng tool Read vẫn mở được file, cần thêm deny rule cho Read.
- Giữ `GITHUB_TOKEN` khỏi lệnh → `credentials.envVars`.

> [!warning] Bẫy thi
> - Deny `Bash(rm *)` không chặn mọi cách xóa file: đường dẫn đầy đủ và `bash -c` vượt qua; sandbox mới là lớp nền.
> - `denyRead` của sandbox **không** giới hạn tool Read; `allowedDomains` **không** giới hạn WebFetch.
> - Setting sandbox chỉ phủ Bash; built-in tools, hooks, local MCP, helper cần kiểm soát riêng.
> - Credentials đặt ở user/managed settings; project settings không làm yếu được ranh giới.
> - Coi chừng `excludedCommands` và việc xin chạy lại ngoài sandbox.
> - Mặc định deny, mở hẹp; kiểm wildcard và khoảng trắng.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Input và output guardrails cho ứng dụng Claude]]
- [[MCP authorization và per-user credentials]]
- [[Human approval checkpoints trong Claude Code và Agent SDK]]
- [[Claude Code settings, scopes và permission rules]]
- Nguồn: [CertSafari – 5.1 phần 2: Least privilege and sandboxing](https://www.certsafari.com/anthropic/claude-architect-professional/learn/access-controls-for-claude-agents-permissions-sandboxing-and-audit)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
