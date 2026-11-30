---
date: 2026-11-30
tags:
  - mac
  - tools
  - docker
  - by-claude
draft: false
related:
  - "[[Mac MOC]]"
  - "[[Sự cố khi dọn ổ đĩa]]"
type: note
---
## Docker và Colima

Lệnh `docker` chỉ là CLI, cần một runtime chạy nền. Máy này dùng **Colima** (dữ liệu trong `~/.colima`). Docker Desktop không còn cài, chỉ còn dữ liệu sót lại.

```sh
# Xem runtime đang dùng (dòng có * là runtime chính)
docker context ls

# Xóa image, container đã dừng, network và build cache không dùng
docker system prune -a
# Thêm --volumes sẽ xóa luôn database local trong volume, chỉ dùng khi chắc chắn

# Xóa context của Docker Desktop cũ
docker context rm desktop-linux

# Kiểm tra cấu hình credential cũ của Docker Desktop
# Có dòng "credsStore": "desktop" thì xóa nó, nếu không docker pull sẽ lỗi
grep credsStore ~/.docker/config.json

# Kiểm tra Colima vẫn hoạt động
docker ps
```

### Lưu ý về Colima

- `docker system prune` giải phóng dung lượng **bên trong** disk của VM. File disk trong `~/.colima` trên macOS thường không tự co lại.
- Muốn lấy lại hẳn dung lượng thì chạy `colima delete` rồi `colima start`. Toàn bộ image và volume sẽ mất.

### Dữ liệu Docker Desktop sót lại

`~/Library/Containers/com.docker.docker` (khoảng 4GB) **không xóa được bằng terminal** vì macOS bảo vệ thư mục Containers. Xóa qua Finder, xem [[Sự cố khi dọn ổ đĩa]].

---
*Ghi bởi Claude · 2026-11-30* #by-claude
