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
## Nguyên tắc dọn ổ đĩa

- **Đo trước, xóa sau.** Dùng `du` để biết chính xác cái gì đang chiếm chỗ. Xem [[Kiểm tra dung lượng]].
- **Ưu tiên `mv ... ~/.Trash/` thay vì `rm -rf`** với dữ liệu app, để còn đường quay lại. Kiểm tra mọi thứ chạy ổn rồi mới dọn sạch Thùng rác.
- **Dung lượng chỉ được giải phóng khi dọn sạch Thùng rác.** File đã `mv` vào `~/.Trash` vẫn chiếm chỗ.
- **Không thêm `2>/dev/null` vào lệnh xóa hoặc di chuyển.** Nó giấu thông báo lỗi, khiến không biết lệnh đã thất bại. Chỉ dùng cho lệnh `du` để ẩn lỗi quyền truy cập.
- **Không bao giờ xóa thư mục `com.apple.*`.**
- **Kiểm tra bên trong trước khi xóa cả một thư mục "cache".** Ví dụ `~/.cache` chứa cả bản pnpm do Corepack quản lý, xóa đi là hỏng lệnh `pnpm`. Xem [[Sự cố khi dọn ổ đĩa]].
- **App còn dùng thì dọn từ trong app**, không xóa tay thư mục dữ liệu của nó.
- **Không tin mục "System Data" trong Settings.** Mục này gom chung cache, snapshot, VM, không cho biết cái gì xóa được.
- **Không dùng app dọn dẹp kiểu "Clean all".** Dễ xóa cache hợp lệ, làm build chậm mà không lấy lại được bao nhiêu.
- Giữ ổ trống tối thiểu 10–15% để swap và hiệu năng ổn định.

---
*Ghi bởi Claude · 2026-11-30* #by-claude
