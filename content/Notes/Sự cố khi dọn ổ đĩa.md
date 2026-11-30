---
date: 2026-11-30
tags:
  - mac
  - tools
  - troubleshooting
  - by-claude
draft: false
related:
  - "[[Mac MOC]]"
  - "[[Dọn cache dev]]"
  - "[[Docker và Colima]]"
type: note
---
## Sự cố khi dọn ổ đĩa

### `zsh: event not found`

Xảy ra khi chạy lệnh có `[!.]`. Zsh hiểu `!` là gọi lại lệnh trong lịch sử. Dùng mẫu `~/.??*` thay thế.

### `pnpm` báo `Cannot find module .../corepack/.../pnpm.cjs`

Xảy ra sau khi xóa `~/.cache`. Nguyên nhân là mất bản pnpm do Corepack tải về.

```sh
# Xóa bản tải dở rồi tải lại pnpm qua Corepack (gõ Y khi được hỏi)
rm -rf ~/.cache/node/corepack
corepack install -g pnpm@latest
pnpm -v

# Nếu vẫn lỗi: cài pnpm trực tiếp, bỏ qua Corepack
npm i -g pnpm

# Yarn lỗi tương tự thì sửa cùng cách
corepack install -g yarn@1   # hoặc: npm i -g yarn
```

Từ Node 25, Corepack không còn cài sẵn cùng Node. Cài trực tiếp ổn định hơn, nhược điểm là không tự đổi phiên bản theo trường `packageManager` của từng project.

### `mv: ... Operation not permitted`

Xảy ra khi di chuyển thư mục trong `~/Library/Containers`. macOS không cho terminal sửa thư mục này.

1. Cách ưu tiên: mở Finder, nhấn Cmd + Shift + G, dán `~/Library/Containers`, tìm thư mục (Finder có thể hiển thị tên app, ví dụ "Docker") và kéo vào Thùng rác.
2. Nếu Finder cũng chặn: System Settings → Privacy & Security → Full Disk Access, bật cho iTerm, thoát hẳn rồi mở lại iTerm, chạy lại lệnh `mv`. **Tắt lại quyền này sau khi xong**, vì nó cho mọi lệnh trong terminal đọc được toàn bộ ổ đĩa.

### Lệnh `mv` thất bại mà không báo gì

Do lệnh có `2>/dev/null`, lỗi bị giấu đi. Dấu hiệu duy nhất là mã lỗi (ví dụ `1 ✗` trên prompt). Chạy lại không có `2>/dev/null` để xem lỗi.

---
*Ghi bởi Claude · 2026-11-30* #by-claude
