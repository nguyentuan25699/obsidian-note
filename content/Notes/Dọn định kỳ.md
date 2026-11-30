---
date: 2026-11-30
tags:
  - mac
  - tools
  - by-claude
draft: false
related:
  - "[[Mac MOC]]"
  - "[[Kiểm tra dung lượng]]"
type: note
---
## Dọn định kỳ

Chạy mỗi 2–3 tháng một lần. Lệnh này chỉ xóa cache và dữ liệu Docker không dùng, không đụng vào volume.

```sh
yarn cache clean; pnpm store prune; npm cache clean --force; brew cleanup --prune=all; docker system prune -f
```

Sau đó chạy `df -h / | tail -1` để xem kết quả. Xem thêm [[Kiểm tra dung lượng]].

Ba thói quen giúp ổ không đầy lại:

- Thống nhất dùng pnpm cho project mới. Dùng cùng lúc Yarn, npm và pnpm là giữ ba bản cache của cùng thư viện.
- Gỡ app bằng Pearcleaner hoặc AppCleaner để không sót dữ liệu. Xem [[Dọn dữ liệu app đã gỡ]].
- Giữ ổ trống tối thiểu 10–15% (khoảng 25–35GB) để swap và hiệu năng ổn định.

---
*Ghi bởi Claude · 2026-11-30* #by-claude
