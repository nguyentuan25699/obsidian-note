---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[CCAR-P bẫy thi tổng hợp]]"
---
> CCAR-P · Cheat sheet · Domain 7 – Developer Productivity (7%)

## Định nghĩa

Một trang ôn nhanh cho Domain 7 – Developer Productivity (7%): gặp tình huống nào trong đề thì chọn gì, những con số cần nhớ, và các câu "nghe đúng mà sai". Cần chi tiết thì bấm vào note ở cột cuối.

## Chi tiết

### Gặp tình huống → chọn

| Tình huống trong đề | Chọn | Note |
| --- | --- | --- |
| Rule chung cho team, review qua PR | `.claude/settings.json` | [[Claude Code settings, scopes và permission rules]] |
| Ghi đè cá nhân cho một repo | `.claude/settings.local.json` | [[Claude Code settings, scopes và permission rules]] |
| Chính sách bảo mật dev không sửa được | Managed settings | [[Claude Code settings, scopes và permission rules]] |
| Chỉ dùng rule tập trung | `allowManagedPermissionRulesOnly: true` | [[Claude Code settings, scopes và permission rules]] |
| Deny từ MDM không có hiệu lực | Kiểm `/status` (first-wins), cân nhắc `merge` | [[Claude Code settings, scopes và permission rules]] |
| Khóa model | `availableModels` + `enforceAvailableModels` | [[Claude Code settings, scopes và permission rules]] |
| Khám phá, chưa ghi file | Plan mode | [[Claude Code workflow - explore, plan, implement, commit]] |
| Review PR từ bên ngoài | Manual mode | [[Claude Code workflow - explore, plan, implement, commit]] |
| Format code sau mỗi lần sửa | PostToolUse hook, matcher `Edit|Write` | [[Claude Code workflow - explore, plan, implement, commit]] |
| Chặn lệnh nguy hiểm | PreToolUse hook trả deny | [[Claude Code workflow - explore, plan, implement, commit]] |
| Cho Claude truy cập database | MCP server (hook không thêm tool) | [[Claude Code workflow - explore, plan, implement, commit]] |
| Review mọi PR không cần `@claude` | GitHub Action có input `prompt` | [[Claude Code workflow - explore, plan, implement, commit]] |
| Hook không chạy | `/hooks`, kiểm matcher (hoa thường, không dùng mảng) | [[Chẩn đoán cấu hình Claude Code]] |
| MCP connected nhưng 0 tool | Reconnect, rồi `claude --debug=mcp` | [[Chẩn đoán cấu hình Claude Code]] |
| Không rõ customization nào gây lỗi | Safe mode hoặc thư mục config sạch | [[Chẩn đoán cấu hình Claude Code]] |
| Autocompact thrashing | Đọc theo đoạn, `/compact` có trọng tâm, subagent | [[Chẩn đoán cấu hình Claude Code]] |

### Số cần nhớ

- Thứ tự ưu tiên settings: managed > `--settings` > project local > shared project > user.
- Server-managed poll mỗi giờ; MDM 30 phút; file reload khi đổi.
- `managedSourcesBehavior: "merge"` từ v2.1.242; `allowedProviders` từ v2.1.285; `"Edit,Write"` hỏng trước v2.1.191.
- Autocompact thrashing sau 3 lần đầy lại liên tiếp; chuỗi subagent tối đa 5 cấp.
- Retry: stream treo 1 lần, lỗi server sau thinking tối đa 2 lần, content filter 1 lần.

### Nghe đúng mà sai

- "Allow hẹp hơn khoét được ngoại lệ trong deny" → sai, deny thắng.
- "CLAUDE.md là kiểm soát bảo mật" → sai.
- "Có nhiều nguồn managed thì tự gộp" → sai, mặc định first-wins.
- "Đặt `model` trong managed là khóa model" → sai.
- "PostToolUse chặn được lệnh" → sai.
- "Mọi 429 chờ là hết" → sai, 429 spend cap thì không.
- "Được đọc là có hiệu lực" → sai, có thể bị scope khác đè.

## Liên quan

- MOC: [[CCAR-P MOC]]
- Toàn bộ bẫy thi: [[CCAR-P bẫy thi tổng hợp]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
