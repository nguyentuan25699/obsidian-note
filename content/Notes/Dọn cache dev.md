---
date: 2026-11-30
tags:
  - mac
  - tools
  - npm
  - by-claude
draft: false
related:
  - "[[Mac MOC]]"
  - "[[npm]]"
  - "[[Sự cố khi dọn ổ đĩa]]"
type: note
---
## Dọn cache dev

Cache tự tải lại được khi cần, nên xóa an toàn. Cái giá là lần cài đặt hoặc build tiếp theo chậm hơn và cần mạng.

### Package manager JavaScript

```sh
# Yarn v1: xóa toàn bộ cache gói đã tải (lần dọn này lấy lại 15GB)
yarn cache clean
# Nếu lệnh trên lỗi, xóa thẳng thư mục cache (cũng an toàn)
rm -rf ~/Library/Caches/Yarn

# npm: xóa cache tải gói
npm cache clean --force
# npm: xóa gói đã chạy qua npx (cache clean không xóa phần này)
rm -rf ~/.npm/_npx

# pnpm: chỉ xóa gói không còn project nào dùng (không xóa tay thư mục store)
pnpm store prune
```

Dùng cùng lúc Yarn, npm và pnpm nghĩa là giữ ba bản cache của cùng thư viện. Project mới nên thống nhất dùng pnpm.

### Homebrew và bản cập nhật app

```sh
# Xóa file cài đặt cũ và phiên bản cũ của gói Homebrew
brew cleanup --prune=all

# Xóa bản cập nhật app (VS Code, Zalo, Slack...) đã tải rồi bỏ lại
rm -rf ~/Library/Caches/*.ShipIt
```

### Cache tool khác

```sh
# Cache build module native của Node và cache pnpm trong Caches
rm -rf ~/Library/Caches/node-gyp ~/Library/Caches/pnpm

# Cache pip (Python)
pip cache purge
```

### Phiên bản runtime cũ

```sh
# Liệt kê các bản Node cài qua nvm, rồi gỡ bản không dùng
nvm ls
nvm uninstall <version>

# Xóa .NET và cache gói NuGet (chỉ khi không code C#)
rm -rf ~/.nuget ~/.net
```

### Cache trình duyệt

Xóa từ bên trong trình duyệt: Settings → Clear browsing data → chỉ chọn "Cached images and files". Không xóa thẳng thư mục khi trình duyệt đang mở.

### Không chạy `rm -rf ~/.cache/*`

Thư mục này chứa `~/.cache/node/corepack` (bản pnpm/yarn do Corepack quản lý). Muốn dọn thì xem bên trong trước bằng `du -sh ~/.cache/*` và chỉ xóa từng thư mục con. Xem [[Sự cố khi dọn ổ đĩa]].

---
*Ghi bởi Claude · 2026-11-30* #by-claude
