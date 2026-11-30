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
  - "[[Least privilege và sandboxing cho Claude agents]]"
---
> CCAR-P · Domain 5 · Lesson 5.3 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Checkpoint**: điểm tool call dừng lại chờ người duyệt, sửa hoặc từ chối. Nó chỉ tồn tại nếu **chưa có bước nào trước đó quyết** call đó.
> - Vì sao cần: agent có thể chủ động vượt quá mức user đồng ý (sự cố được dẫn: xóa nhánh git remote, upload auth token lên cluster, chạy migration production), dù không có ý đồ xấu.
> - Hỏi tràn lan gây approval fatigue (user Claude Code duyệt 93% prompt). Để việc đọc/sửa thường ngày tự chạy; chỉ hỏi việc không đảo ngược được, hạ tầng dùng chung, dữ liệu ra ngoài.
> - Thứ tự: hooks → deny → ask → mode → allow → canUseTool. Ask rule và PreToolUse hook sống qua mọi mode; `bypassPermissions` chỉ tác động ở bước mode.
> - Allow trơn duyệt cả tool trước callback, nên `canUseTool` không chạy cho tool đó. `canUseTool` không gỡ được deny rule. `dontAsk` từ chối call chưa duyệt ngay, không chuyển đi hay giữ chờ.
> - Managed Agents: `always_allow` / `always_ask` / `auto`; MCP mặc định `always_ask`. Custom tool không chịu policy, nên đặt `always_ask` trên toolset không làm nó phải chờ.
> - Deny rủi ro cao của `auto` là cuối cùng: approve bằng `user.tool_confirmation` trả 400, đổi policy cũng không cho call bị deny thử lại.

## Định nghĩa

**Human approval checkpoint**: điểm trong permission pipeline mà một tool call **dừng lại cho đến khi một người duyệt, sửa, hoặc từ chối**. Nó chỉ tồn tại nếu **chưa có bước nào trước đó đã quyết** call đó.

- **Vì sao cần**: agent có thể chủ động vượt quá mức user sẽ đồng ý. Sự cố được dẫn: xóa nhánh git remote, upload auth token của kỹ sư lên cluster tính toán, chạy migration lên production — không cái nào xuất phát từ ý đồ xấu.
- **Nguyên tắc đặt checkpoint**: hỏi mọi thứ gây **approval fatigue** (user Claude Code duyệt **93%** permission prompt). Để việc đọc/sửa thường ngày tự chạy; dành sự chú ý của con người cho **hành động không đảo ngược được, hạ tầng dùng chung, và dữ liệu rời khỏi tổ chức**.
- **Ba bề mặt**: Claude Code dùng **permission modes**; Agent SDK dùng callback **`canUseTool`**; Managed Agents dùng **permission policies** tạm dừng session cho đến khi client xác nhận.

## Chi tiết

### Phần 1 – Claude Code và Agent SDK

**1. Permission modes** (đổi bằng Shift+Tab, hoặc `permissionMode` trong SDK)

| Mode | Chạy không hỏi | Hợp cho |
| --- | --- | --- |
| `default` | Chỉ đọc | Review mọi hành động, việc nhạy cảm |
| `acceptEdits` | Đọc, sửa file, lệnh filesystem phổ biến (mkdir, touch, mv, cp) | Lặp code đang được review |
| `plan` | Đọc; lệnh được classifier duyệt (khi có auto mode). Sửa file chờ đến khi plan được duyệt | Khám phá trước khi sửa |
| `auto` | Mọi thứ, có kiểm an toàn nền (classifier thay người duyệt cho shell và network) | Task dài, giảm mệt vì prompt |
| `dontAsk` | Đọc file trong thư mục làm việc và tool đã pre-approve. Cái gì cần hỏi thì **bị từ chối** | CI khóa chặt, script |
| `bypassPermissions` | Mọi thứ trừ các hành động không mode nào tự duyệt | **Chỉ** container/VM cô lập |

- Từ nhiều review nhất đến ít nhất: `default` chặt nhất, `bypassPermissions` lỏng nhất.
- **`dontAsk` không bao giờ gọi `canUseTool`**: mọi prompt tiềm năng thành từ chối ngay, CI không bao giờ treo chờ. Call được allowedTools/allow rule duyệt vẫn chạy. Chạy headless `-p` với `--dangerously-skip-permissions` cũng hành xử vậy.
- **Checkpoint sống qua mọi mode, kể cả auto và bypassPermissions**:
    - tool khớp **ask rule** tường minh;
    - connector tool được tổ chức đặt là ask (khi setting đó áp tới Claude Code);
    - tool cần tương tác người dùng: AskUserQuestion và MCP tool có `requiresUserInteraction`;
    - `rm`/`rmdir` nhắm vào đường dẫn quan trọng;
    - các safeguard nhắn tin xuyên session.
- **Ask rule luôn hỏi** → là checkpoint sống sót khi đổi mode.
- Khi trả lời prompt, người duyệt có thể kèm comment: Yes → chạy và chuyển comment cho Claude; No → comment thành lý do từ chối, Claude làm tiếp. No không kèm comment trên prompt ở conversation chính sẽ **dừng turn**.
- Managed settings: `permissions.disableBypassPermissionsMode` = "disable" chặn bypassPermissions; `permissions.disableAutoMode` = "disable" bỏ auto mode.

**2. Thứ tự đánh giá trong Agent SDK** (bước đầu tiên ra quyết định thì thắng)

1. **Hooks**: code tùy biến có thể allow, deny, hoặc sửa request.
2. **Deny rules**: chặn; không gì phía sau gỡ được.
3. **Ask rules**: chuyển đi xin xác nhận.
4. **Permission mode**: bypassPermissions duyệt cái đến được đây; acceptEdits duyệt thao tác file; plan chuyển tool sửa file và shell ghi đến `canUseTool`; mode khác rơi tiếp.
5. **Allow rules**: entry `allowedTools` trơn (vd `"Read"`) duyệt **cả tool**.
6. **`canUseTool`**: hỏi người lúc chạy, chỉ khi chưa bước nào giải quyết.

Hệ quả:

- **Plan mode giữ reviewer trên mọi lần ghi**: bước mode đứng trước allow rule, nên sửa file vẫn đến `canUseTool` dù allow rule khớp.
- **Allow trơn làm callback im lặng**: allow một tool mà mong `canUseTool` chặn thì callback không bao giờ chạy cho tool đó.
- **Deny rule không đảo ngược được từ `canUseTool`.**
- **bypassPermissions chỉ ảnh hưởng call đến bước 4**: hook, deny, ask vẫn giữ.
- **PreToolUse hook là checkpoint mạnh nhất** cho tool tác động lớn: quyết ở bước 1, đổi sang bypass sau cũng không đè được.

**3. `canUseTool`**

- SDK gọi khi Claude muốn một tool không rule/mode nào tự duyệt, và khi Claude gọi AskUserQuestion.
- Input: tên tool, input tool, object context (Bash có `command`, `description`, `timeout`; Write có `file_path`, `content`).
- **Allow** trả lại input để chạy (nguyên bản hoặc đã sửa); **Deny** trả message, tool không chạy, Claude đọc message và làm tiếp.

| Phản hồi | Python | TypeScript |
| --- | --- | --- |
| Allow | `PermissionResultAllow(updated_input=...)` | `{ behavior: "allow", updatedInput }` |
| Deny | `PermissionResultDeny(message=...)` | `{ behavior: "deny", message }` |

Sáu hành động của reviewer: duyệt như yêu cầu · duyệt có sửa (vd làm sạch đường dẫn) · duyệt và nhớ (trả `suggestions` dạng PermissionUpdate để khỏi hỏi lại) · từ chối kèm lý do · gợi ý phương án khác khi chặn · chuyển hướng hoàn toàn qua streaming input.

Bẫy khi nối:

- Truyền mảng `tools` thì phải **có AskUserQuestion**, không thì câu hỏi làm rõ không bao giờ đến callback.
- Python: một PreToolUse hook giả trả `{"continue_": True}` giữ stream mở cho `can_use_tool`.
- TypeScript: context mang AbortSignal để hủy prompt chưa được trả lời.
- Viết deny message hữu ích để Claude chọn bước tiếp tốt hơn thay vì thử lại.

### Phần 2 – Managed Agents: permission policy và tool confirmation

**1. Ba permission policy** (cho tool chạy phía server: agent toolset và MCP toolsets)

| Policy | Hành vi |
| --- | --- |
| `always_allow` | Chạy không cần xác nhận |
| `always_ask` | Session tạm dừng đến khi bạn duyệt |
| `auto` | Server tự chạy, từ chối, hoặc tạm dừng xin duyệt theo từng call |

- **Mặc định**: agent toolset `always_allow`; **MCP toolsets `always_ask`** (cố ý: tool thêm vào MCP server sau này không chạy được nếu chưa duyệt). Không toolset nào mặc định `auto`.
- **Custom tool không được policy bao phủ** vì app của bạn chạy chúng → bước duyệt phải tự xây trong app.
- Cấu hình: mặc định toolset ở `default_config.permission_policy`; MCP server tin cậy thì đặt trên entry `mcp_toolset`; ghi đè từng tool bằng mảng `configs` (ưu tiên hơn mặc định). Muốn bỏ hẳn một tool → **disable** nó (policy chỉ quyết **khi nào** tool đã bật được chạy).
- **Đổi policy không ảnh hưởng session đang chạy** (session giữ cấu hình toolset lúc tạo) → siết policy chỉ bảo vệ session mới.

**2. Policy `auto`**

- Server đánh giá từng call dựa trên tool, input, và nội dung session đến lúc đó; hai call cùng tool có thể ra kết quả khác nhau.
- Ba kết quả: **Allow** (an toàn, chạy) · **Deny** (rủi ro cao; agent nhận tool result lỗi, session tiếp tục) · **Ask** (không quyết được, tạm dừng xin duyệt).
- **Deny rủi ro cao là cuối cùng**: client không đè được.
- Kết quả nằm ở `evaluated_permission` trên event `agent.tool_use` và `agent.mcp_tool_use`; với auto, object `evaluation` có `reason_code` cho ask/deny → dùng để rẽ nhánh và audit log, **không** hiển thị cho end user.
- **Ý định chỉ lấy từ event `user.message`**. Tool result, web page, MCP response, tin nhắn giữa thread được đánh giá nhưng không coi là chỉ dẫn → giảm rủi ro prompt injection.
- **Lỗ hổng**: app chuyển text của end user không tin cậy vào `user.message` → server coi đó là ý định **của bạn** → đặt `always_ask` cho tool mà end user không được chạy khi chưa review.

**3. Trả lời yêu cầu xác nhận**

Tạm dừng xảy ra dưới `always_ask`, hoặc dưới `auto` khi server không quyết được.

1. Session phát `agent.tool_use` hoặc `agent.mcp_tool_use` với `evaluated_permission` = `ask`.
2. Session phát `session.status_idle` với `stop_reason.type` = `requires_action`; ID các event đang chặn nằm trong `stop_reason.event_ids`.
3. Client gửi một `user.tool_confirmation` cho mỗi event đang chặn: `tool_use_id` = ID event, `result` = `allow` hoặc `deny`, `deny_message` để giải thích khi từ chối. Gửi nhiều xác nhận trong một request được.
4. Khi mọi event đã được giải quyết, session chạy tiếp: tool được allow thì chạy, bị deny thì trả về lời từ chối kèm `deny_message`.

- Session tạm dừng **chờ vô thời hạn** → dùng webhook hoặc theo dõi event stream để có người biết.
- Tương tác thủ công: `ant beta:sessions connect` hiện call đang chờ và gửi xác nhận.
- Gửi xác nhận cho event có `evaluated_permission` khác `ask` → **400**, kể cả deny rủi ro cao của auto.

## Ví dụ

- Mọi call đều chờ duyệt → reviewer sớm duyệt mà không đọc; cho đọc/sửa thường ngày tự chạy, chỉ hỏi việc không đảo ngược được, hạ tầng dùng chung, dữ liệu ra ngoài.
- Plan mode + allow rule cho Edit → call vẫn đến `canUseTool` cho người review.
- Mọi `git push` phải được review ở mọi mode → ask rule `Bash(git push *)`.
- CI không người trực, từ chối call chưa pre-approve → `dontAsk` + tool an toàn cho CI trong allowedTools. Claude thử `git push` → bị từ chối ở bước mode, không ai thấy.
- `Bash` trơn trong allowedTools nên callback không bao giờ chạy → bỏ Bash khỏi allowedTools.
- Chuyển khoản phải duyệt ở mọi mode → PreToolUse hook trả "ask" cho tool đó.
- Không file nào đổi đến khi lead duyệt từng lần sửa → `permissionMode: "plan"`.
- Từ khóa cho kết quả allow (Python) → `updated_input`.
- Toolset `always_allow` mà cần ghi đè riêng Bash → `always_ask`.
- Custom tool `refund_payment` với toolset `always_ask` → không policy nào áp; phải tự xây bước duyệt.
- Operator muốn duyệt một lần deny rủi ro cao của auto → không làm gì được.
- App support chuyển chat khách hàng vào `user.message` với bash ở `auto` → đặt `always_ask` cho bash.

> [!warning] Bẫy thi
> 1. "bypassPermissions đè mọi checkpoint" → sai, chỉ tác động ở bước 4.
> 2. "allowedTools vẫn để `canUseTool` xem từng call" → sai, entry trơn duyệt cả tool trước callback.
> 3. "`dontAsk` chuyển call chưa duyệt đến `canUseTool` hoặc giữ chờ trả lời" → sai, từ chối ngay.
> 4. "`canUseTool` gỡ được deny rule cho từng call" → sai.
> 5. "Đặt `always_ask` trên toolset thì custom tool phải chờ" → sai.
> 6. "Người duyệt approve được deny rủi ro cao của auto bằng `user.tool_confirmation` allow" → sai, trả 400.
> 7. "Đổi policy cho phép call bị deny thử lại" → sai.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[MCP authorization và per-user credentials]]
- [[Least privilege và sandboxing cho Claude agents]]
- [[Agent loop và feedback loop]]
- [[Claude Code settings, scopes và permission rules]]
- Nguồn: [CertSafari – 5.3 phần 1: Human approval checkpoints](https://www.certsafari.com/anthropic/claude-architect-professional/learn/human-approval-checkpoints-in-claude-code) · [phần 2: Managed Agents permission policies](https://www.certsafari.com/anthropic/claude-architect-professional/learn/programmatic-approval-flows-agent-sdk-and-managed-agents)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
