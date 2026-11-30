---
date: 2026-11-30
tags:
  - mac
  - tools
  - by-claude
draft: false
related:
type: moc
---
Tổng hợp lệnh kiểm tra và dọn ổ đĩa trên MacBook Air M2. Lần dọn ngày 30/11/2026: ổ trống tăng từ 35GB lên khoảng 85–89GB (tổng 228GB).

1. [[Nguyên tắc dọn ổ đĩa]]
2. [[Kiểm tra dung lượng]]
3. [[Dọn cache dev]]
4. [[Docker và Colima]]
5. [[Gỡ Android]]
6. [[Dọn dữ liệu app đã gỡ]]
7. [[Sự cố khi dọn ổ đĩa]]
8. [[Dọn định kỳ]]

Nguồn dung lượng lấy lại lớn nhất:

| Nguồn | Dung lượng |
| --- | --- |
| Yarn cache | 15GB |
| Dữ liệu Cốc Cốc (app đã gỡ) | 13GB |
| VM của Claude Desktop (vm_bundles) | 11GB |
| Android (emulator + SDK) | 10GB |
| Dữ liệu Docker Desktop cũ | 4GB |

---
*Ghi bởi Claude · 2026-11-30* #by-claude
