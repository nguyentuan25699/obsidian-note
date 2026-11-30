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
> CCAR-P · Cheat sheet · Domain 5 – Governance, Safety & Risk Management (14%)

## Định nghĩa

Một trang ôn nhanh cho Domain 5 – Governance, Safety & Risk Management (14%): gặp tình huống nào trong đề thì chọn gì, những con số cần nhớ, và các câu "nghe đúng mà sai". Cần chi tiết thì bấm vào note ở cột cuối.

## Chi tiết

### Gặp tình huống → chọn

| Tình huống trong đề | Chọn | Note |
| --- | --- | --- |
| User cố jailbreak | Screen input bằng Haiku + structured output | [[Input và output guardrails cho ứng dụng Claude]] |
| Screen trả refusal, không có verdict | Coi là harmful | [[Input và output guardrails cho ứng dụng Claude]] |
| Agent đọc email/web không tin cậy | Nội dung chỉ trong tool_result, JSON-encode, policy | [[Input và output guardrails cho ứng dụng Claude]] |
| Người vi phạm lặp lại | Xử lý tài khoản: cảnh báo, throttle, ban | [[Input và output guardrails cho ứng dụng Claude]] |
| Rẽ nhánh theo loại refusal | `stop_details.category` | [[Input và output guardrails cho ứng dụng Claude]] |
| Giới hạn thiệt hại khi bị injection | Least privilege + sandbox | [[Least privilege và sandboxing cho Claude agents]] |
| Giữ token khỏi lệnh shell | `credentials.envVars` ở user/managed settings | [[Least privilege và sandboxing cho Claude agents]] |
| Số liệu bị bịa | Quote trước, cho phép "not found" | [[LLM failure modes]] |
| Tính toán sai | Code execution | [[LLM failure modes]] |
| Chặn hành động nguy hiểm ở mọi mode | PreToolUse hook hoặc ask/deny rule | [[Human approval checkpoints trong Claude Code và Agent SDK]] |
| CI không người trực | `dontAsk` + allowlist | [[Human approval checkpoints trong Claude Code và Agent SDK]] |
| Text user không tin cậy chuyển vào `user.message` | `always_ask` cho tool nhạy cảm | [[Human approval checkpoints trong Claude Code và Agent SDK]] |
| Xử lý PHI | Org HIPAA-ready riêng, chỉ feature eligible | [[HIPAA, GDPR và data residency cho Claude]] |
| Pilot Covered Model trong org ZDR | Bật retention 30 ngày cho một workspace | [[HIPAA, GDPR và data residency cho Claude]] |
| Cần FedRAMP High | C4G, Bedrock GovCloud, hoặc Vertex Assured Workloads | [[HIPAA, GDPR và data residency cho Claude]] |
| Output khác nhau theo cách viết của user | Chuẩn hóa yếu tố quyết định, test lại | [[Bias, fairness và AI transparency]] |
| Muốn bỏ dòng "có AI hỗ trợ" vì đã có watermark | Giữ dòng disclosure | [[Bias, fairness và AI transparency]] |

### Số cần nhớ

- User Claude Code duyệt 93% permission prompt.
- Thứ tự permission: hooks → deny → ask → mode → allow → canUseTool.
- Covered Models (Fable/Mythos 5 và 5.1) cần retention 30 ngày.
- Inference chỉ ở US: giá 1.1x, chỉ Claude 4.6+.
- Activity Feed giữ 6 năm.
- Model ra mắt ở EU từ 2/8/2026 hỗ trợ đánh dấu ngay khi ra mắt.

### Nghe đúng mà sai

- "ZDR chặn feature không eligible" → sai, HIPAA readiness mới trả 400.
- "BAA phủ Console/Workbench" → sai.
- "Bật HIPAA thử rồi tắt" → sai, vĩnh viễn.
- "Deny `Bash(rm *)` chặn mọi cách xóa" → sai.
- "`denyRead` của sandbox chặn tool Read" → sai.
- "bypassPermissions đè mọi checkpoint" → sai.
- "Watermark chứng minh tác giả" → sai.
- "FedRAMP là chứng nhận của model" → sai, của môi trường.

## Liên quan

- MOC: [[CCAR-P MOC]]
- Toàn bộ bẫy thi: [[CCAR-P bẫy thi tổng hợp]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
