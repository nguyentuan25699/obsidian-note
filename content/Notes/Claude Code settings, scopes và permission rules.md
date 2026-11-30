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
  - "[[Architecture documentation và CLAUDE.md]]"
---
> CCAR-P · Domain 7 · Lesson 7.1 (2 phần)

> [!summary] Tóm tắt 1 phút
> - 4 scope: managed, shared project, project local, user. Thứ tự ưu tiên: managed > `--settings` > project local > shared project > user. Giá trị đơn lấy từ scope cao nhất; **mảng permission thì gộp lại**.
> - **Managed settings** là scope duy nhất dev không ghi đè được, nên là nơi đáng tin để cưỡng chế chính sách. Đừng coi nó là file convention của team.
> - **Permission rule** = tên tool + specifier: allow (chạy không hỏi), ask (luôn hỏi), deny (chặn). Allow chỉ bỏ bước hỏi, **không vượt được deny**; allow hẹp hơn không khoét ngoại lệ trong deny rộng hơn.
> - CLAUDE.md là hướng dẫn, không phải kiểm soát bảo mật; muốn chặn thì dùng deny rule.
> - Managed settings phân phối qua server, MDM hoặc file. Server-managed không đến mọi dev bất kể provider. Có nhiều nguồn thì **không tự gộp**: mặc định first-wins, kiểm bằng `/status`.
> - `allowManagedPermissionRulesOnly` khóa permission rule về managed; `disableBypassPermissionsMode` chỉ tắt bypass, không ngăn dev nới rule.
> - `model` trong managed chỉ là mặc định; khóa model bằng `availableModels` + `enforceAvailableModels`.

## Định nghĩa

- Claude Code có **4 scope settings**: managed, shared project, project local, user. Mỗi giá trị đơn lấy từ scope cao nhất; **mảng permission thì gộp lại**.
- **Managed settings** là scope cao nhất, dev **không ghi đè được** → nơi duy nhất đáng tin để cưỡng chế chính sách tổ chức.
- **Permission rule** = tên tool + specifier tùy chọn trong ngoặc. Ba loại: **allow** (chạy không hỏi), **ask** (luôn hỏi), **deny** (chặn hẳn). **Allow chỉ bỏ bước hỏi, không bao giờ cấp quyền vượt qua deny.**

## Chi tiết

### Phần 1 – Scope, thứ tự ưu tiên, permission rule

**1. Bốn scope**

| Scope | File | Ảnh hưởng ai | Dùng cho |
| --- | --- | --- | --- |
| Managed | `managed-settings.json` (và nguồn managed khác) | Mọi người tổ chức deploy tới | Chính sách bảo mật, compliance |
| Shared project | `.claude/settings.json` | Mọi người trong thư mục; **commit** | Permission của team, hook, plugin, env var project |
| Project local | `.claude/settings.local.json` | Bạn, trong một project | Ghi đè cá nhân, thử trước khi chia sẻ |
| User | `~/.claude/settings.json` | Bạn, mọi project trên máy | Theme, editor mode, model mặc định |

- **Shared project file** là công cụ chính của team: thay đổi qua code review và đến mọi bản clone khi pull. Rule trong `~/.claude/settings.json` không bao giờ rời máy dev.
- **Managed settings** do tổ chức deploy, dev không sửa, **bỏ qua review của repo** → không dùng cho convention thường của team.
- **Local file**: Claude Code tự thêm vào global git excludes khi tạo lần đầu trong repo git; tự tạo tay thì phải tự thêm vào `.gitignore`. Chọn "Yes, and don't ask again" ở prompt Bash sẽ lưu allow rule **vào file này**. Allow rule ở đây áp dụng không cần bước workspace trust, miễn file vẫn chưa được track.

**2. Thứ tự ưu tiên**

- Từ cao xuống thấp: **managed → `--settings` JSON (theo session) → project local → shared project → user**. Cờ `--settings` không đè được key managed.
- **Key giá trị đơn** (vd `model`): scope cao hơn thắng.
- **Mảng** (vd `permissions.allow/ask/deny`): giữa các scope không phải managed, mảng **gộp lại** → file local **không** hủy được deny của project.
- Ngoại lệ: `fallbackModel` là chuỗi có thứ tự, lấy nguyên giá trị từ file cao nhất có định nghĩa; `availableModels` của managed áp nguyên, entry ở scope thấp hơn bị bỏ qua.

**3. Permission rule**

- `Bash` khớp mọi lệnh Bash; `Bash(npm run build)` chỉ khớp lệnh đó.
- `Read(./.env)` khớp việc đọc `.env` ở thư mục hiện tại.
- `WebFetch(domain:example.com)` khớp fetch đến domain đó.
- `Agent(model:opus)` là khớp tham số; mỗi rule chỉ một tham số → chặn theo hai tham số cần hai rule.
- **Rule từ mọi scope gộp lại**: deny `Bash(aws *)` ở project chặn allow `Bash(aws s3 ls)` ở local. **Deny thắng.**
- **Bất đối xứng path pattern**:
    - Làm **allow**, `Edit(src/**)` chỉ khớp `src/` **ngay dưới thư mục hiện tại**.
    - Làm **deny hoặc ask**, cùng pattern khớp thư mục `src` ở **mọi độ sâu** → `Read(secrets/**)` ở deny cũng phủ `vendor/pkg/secrets/`.
    - Muốn allow tên thư mục ở mọi độ sâu → `Edit(**/src/**)`.
- Ví dụ: shared file allow `Bash(npm run lint)` và `Bash(npm run test *)`, deny `Read(./.env)` và `Read(./.env.*)`.

**4. CLAUDE.md hay settings?**

- **CLAUDE.md là hướng dẫn**, Claude có thể theo hoặc không; chỉ dẫn mâu thuẫn có thể bị giải quyết tùy ý — chấp nhận được cho style, **không** cho bảo mật. Managed policy CLAUDE.md (vd `/etc/claude-code/CLAUDE.md` trên Linux) load mọi session, không loại trừ được.
- **Settings với `permissions.deny` được cưỡng chế.**
- Cấu hình ở đâu:
    - Chặn tool, lệnh, đường dẫn → managed `permissions.deny`
    - Cô lập sandbox → managed `sandbox.enabled`
    - Phương thức đăng nhập và giới hạn tổ chức → managed `forceLoginMethod`, `forceLoginOrgUUID`
    - Code style và hướng dẫn hành vi → managed CLAUDE.md

### Phần 2 – Managed policy: phân phối, khóa, ghim model

**1. Cách phân phối managed settings** (ưu tiên từ cao xuống thấp)

| Cơ chế | Phân phối | Đọc lại |
| --- | --- | --- |
| Server-managed | Admin console claude.ai hoặc gateway tự host | Lấy khi khởi động, poll mỗi giờ |
| MDM / OS policy | Profile macOS `com.anthropic.claudecode`, hoặc `HKLM\SOFTWARE\Policies\ClaudeCode` qua Jamf, Intune, Group Policy | Khi khởi động, rồi mỗi 30 phút |
| File-based | `managed-settings.json` trong `/Library/Application Support/ClaudeCode/`, `/etc/claude-code/`, hoặc `C:\Program Files\ClaudeCode\` | Khi khởi động, reload khi file đổi |
| Windows user registry | `HKCU\SOFTWARE\Policies\ClaudeCode` | Mỗi 30 phút; chỉ dùng khi không có nguồn admin nào trên nó |

- Chọn: server-managed cho org claude.ai (không cần chạm thiết bị); MDM cho fleet đã quản lý bằng Jamf/Intune; file cho Linux, máy không có MDM, image tùy biến.
- **Khoảng trống**:
    - Cloud session trên môi trường Anthropic host không thấy MDM hay file của thiết bị → policy phải đến từ server-managed.
    - Server-managed **chỉ** được lấy khi session xác thực trực tiếp với API của Anthropic hoặc qua gateway login. Provider khác hoặc `ANTHROPIC_BASE_URL` tùy chỉnh **không bao giờ nhận** → máy đó cần MDM hoặc file.
- SDK đọc nguồn managed kể cả khi `settingSources` loại trừ user, project, local.

**2. Nhiều nguồn managed: first-wins, merge, `/status`**

- **Mặc định `first-wins`**: đi theo thứ hạng (remote, MDM, file, HKCU), dùng **nguồn đầu tiên có policy key**; nguồn thấp hơn bị **lặng lẽ bỏ qua**. Nguồn chỉ đặt `wslInheritsWindowsSettings` hoặc `managedSourcesBehavior` không tính là policy.
- **`/status`** cho thấy nguồn đang dùng và nguồn bị bỏ qua → dùng khi một deny rule đã ship "biến mất".
- **`managedSourcesBehavior: "merge"`** (v2.1.242+) áp mọi nguồn admin có policy key: đa số key thì giá trị xếp hạng cao thắng; list thì hợp; lock thì giá trị chặt nhất thắng. Một số key được đọc từ mọi nguồn kể cả dưới first-wins (vd mọi entry `deniedMcpServers` đều áp).
- Trong nguồn file: `managed-settings.d/*.json` và `managed-settings.json` **luôn gộp** (file sau thay giá trị đơn, list hợp không trùng, block lồng như `env` gộp theo key).
- Thời điểm: đa số thay đổi đến session đang chạy theo lịch phân phối; mục cần duyệt (hook, biến `env`) chờ dev chấp nhận dialog; một số key như `requiredMinimumVersion` chỉ áp ở session sau.

**3. Các key khóa (lock)**

| Key | Kiểm soát |
| --- | --- |
| `allowManagedPermissionRulesOnly` | Managed là **nguồn duy nhất** của allow/ask/deny → chặn dev nới lỏng policy |
| `permissions.disableBypassPermissionsMode` | **Chỉ** tắt `--dangerously-skip-permissions` |
| `allowedMcpServers`, `deniedMcpServers`, `allowManagedMcpServersOnly` | MCP server nào user được thêm/kết nối |
| `managedMcpServers` hoặc `managed-mcp.json` | Bộ MCP cố định deploy cho mọi user |
| `strictKnownMarketplaces`, `blockedMarketplaces`, `disableSideloadFlags` | Nguồn plugin marketplace và cờ sideload |
| `strictPluginOnlyCustomization` | Skills, agents, hooks, MCP chỉ từ plugin hoặc managed |
| `allowManagedHooksOnly`, `allowedHttpHookUrls` | Hook nào được chạy, HTTP hook gọi URL nào |

- Còn có: `permissions.defaultMode` (mode khởi đầu), `permissions.disableAutoMode` (bỏ auto mode).
- Khóa MCP dưới first-wins: `allowManagedMcpServersOnly: true` ở **bất kỳ** nguồn admin nào là bật khóa; allowlist lấy từ nguồn admin xếp hạng cao nhất có đặt nó. Không nguồn nào có list → mọi server qua denylist đều load. **Khóa mà không ship list thì yếu hơn vẻ ngoài.**

**4. Ghim provider, model, version, chi tiêu**

- **Provider**: Claude for Teams/Enterprise là khuyến nghị mặc định; Console cho team API-first trả theo dùng; Bedrock, Google Cloud, Foundry thừa hưởng compliance và billing của cloud. `allowedProviders` (v2.1.285+) từ chối session trên provider không có trong list (kiểm lúc khởi động, login, và API call kế tiếp).
- **Model**:
    - `model` trong managed chỉ là **mặc định khởi đầu, không phải khóa**.
    - `availableModels` lọc picker, không gộp giữa các nguồn; `enforceAvailableModels` còn ràng cả mặc định tự chọn.
    - `deniedModels` là khóa. `maxEffortLevel` giới hạn effort; trần thấp nhất giữa các nguồn admin thắng.
- **Version**: `minimumVersion` chỉ chặn hạ cấp (sàn auto-update); `requiredMinimumVersion` và `requiredMaximumVersion` từ chối khởi động ngoài khoảng cho phép. Không cái nào kết thúc session đang chạy → terminal mở lâu có thể tụt sau rollout.
- **Chi tiêu**: Teams/Enterprise → org settings; Console → workspace limit; cloud bên thứ ba → budget control của cloud hoặc gateway có limit per-user. Theo dõi usage: OpenTelemetry (mọi provider) hoặc analytics dashboard.

**5. Thực hành**

1. Ghi managed-settings JSON (deny `Read(./.env)` và `Read(./secrets/**)`, `disableBypassPermissionsMode: "disable"`, `allowManagedPermissionRulesOnly: true`) vào `/etc/claude-code/managed-settings.json`.
2. Chạy `claude` trong một project, chạy `/status`; file phải hiện là nguồn đang dùng (nếu không, có nguồn xếp hạng cao hơn và first-wins đang bỏ qua file).
3. Bảo Claude đọc `./.env` → phải bị từ chối.

## Ví dụ

- Ghép file: managed-settings.json → chính sách bảo mật deploy mọi máy, dev không sửa; `.claude/settings.json` → permission và hook của team, review và kéo về mọi clone; `.claude/settings.local.json` → ghi đè của một dev cho một repo, không commit; `~/.claude/settings.json` → theme, editor mode cá nhân mọi project.
- Rule chung + ghi đè cá nhân → commit `.claude/settings.json`; cá nhân để `.claude/settings.local.json`.
- Deny ở project, allow ở local → cả hai áp (mảng gộp); `aws s3 ls` với deny `Bash(aws *)` → **bị chặn**.
- Không cho đọc `.env`, không loại trừ được → `Read(./.env)` trong `permissions.deny` của **managed settings** (CLAUDE.md chỉ hướng dẫn).
- Duyệt `npm run test` với "Yes, and don't ask again" → lưu allow rule vào `.claude/settings.local.json`, không vào file chung.
- Chỉ dùng permission rule định nghĩa tập trung → `allowManagedPermissionRulesOnly: true`.
- Team dùng provider khác mà policy chỉ có server-managed → không bao giờ nhận được; phân phối qua MDM hoặc `managed-settings.json`.
- Deny từ MDM không có hiệu lực → server-managed xếp hạng cao hơn và có policy key nên first-wins bỏ MDM; xác nhận bằng `/status`, đặt `managedSourcesBehavior: "merge"`.
- Lựa chọn model không "dính" → `availableModels` + `enforceAvailableModels`.

> [!warning] Bẫy thi
> - Đừng coi managed settings là file convention của team.
> - Allow hẹp hơn **không** khoét ngoại lệ trong deny rộng hơn; deny thắng.
> - CLAUDE.md không phải kiểm soát bảo mật; dùng deny rule.
> - Server-managed **không** đến mọi dev bất kể provider.
> - Có cả server-managed và file thì **không** tự gộp; mặc định first-wins.
> - `disableBypassPermissionsMode` **không** ngăn dev nới lỏng rule; dùng `allowManagedPermissionRulesOnly`.
> - Đặt `model` trong managed **không** khóa model.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Claude Code]]
- [[Architecture documentation và CLAUDE.md]]
- [[Human approval checkpoints trong Claude Code và Agent SDK]]
- [[Least privilege và sandboxing cho Claude agents]]
- [[Chẩn đoán cấu hình Claude Code]]
- Nguồn: [CertSafari – 7.1 phần 1: Settings scopes, precedence and permission rules](https://www.certsafari.com/anthropic/claude-architect-professional/learn/claude-code-settings-scopes-and-managed-policy-delivery-for-teams) · [phần 2: Managed policy](https://www.certsafari.com/anthropic/claude-architect-professional/learn/claude-code-team-policy-permissions-mcp-servers-models-and-spend)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
