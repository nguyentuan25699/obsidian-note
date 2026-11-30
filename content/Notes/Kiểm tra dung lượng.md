---
date: 2026-11-30
tags:
  - mac
  - tools
  - terminal
  - by-claude
draft: false
related:
  - "[[Mac MOC]]"
  - "[[Dọn định kỳ]]"
type: note
---
## Kiểm tra dung lượng

Các lệnh này chỉ đọc, không xóa gì, chạy bao nhiêu lần cũng được.

### Dung lượng trống thật của ổ đĩa

Chỉ đọc cột `Avail`. Cột `Used` và `%` chỉ đo riêng volume hệ thống nên dễ gây hiểu nhầm.

```sh
df -h / | tail -1
```

### Thư mục lớn nhất trong home

Không tính thư mục ẩn. Có thể mất vài phút.

```sh
du -sh ~/* 2>/dev/null | sort -hr | head -15
```

### Thư mục ẩn trong home

`.colima`, `.android`, `.nvm`, `.vscode`... Dùng mẫu `.??*` vì zsh hiểu ký tự `!` là lệnh gọi lại lịch sử.

```sh
du -sh ~/.??* 2>/dev/null | sort -hr | head -15
```

### Phân tích từng lớp trong ~/Library

Trên máy dev, `~/Library` thường chiếm nhiều nhất (lần dọn này: 85GB).

```sh
du -sh ~/Library/* 2>/dev/null | sort -hr | head -15
du -sh ~/Library/Caches/* 2>/dev/null | sort -hr | head -15
du -sh ~/Library/Application\ Support/* 2>/dev/null | sort -hr | head -15
```

### Một lệnh kiểm tra tổng quan

In dung lượng trống và kích thước các thư mục hay phình to. Thư mục đã xóa sẽ không hiện.

```sh
df -h / | tail -1; echo "---"; du -sh ~/Library/Caches/Yarn ~/Library/Caches/Homebrew ~/Library/Caches/Google ~/.colima ~/Library/Containers/com.docker.docker ~/.android ~/Library/Android ~/Library/pnpm ~/.nvm ~/.nuget ~/.net ~/.vscode ~/.npm ~/.cache ~/Library/Application\ Support 2>/dev/null | sort -hr
```

### Kiểm tra nhanh khác

```sh
# App nào còn được cài (thay từ khóa theo app cần tìm)
ls /Applications | grep -i -E "telegram|pikpak|chatgpt"

# Docker đang dùng runtime nào (dòng có * là runtime chính)
docker context ls

# Kích thước từng máy ảo Android emulator
du -sh ~/.android/avd/* 2>/dev/null

# Bên trong dữ liệu Claude Desktop
du -sh ~/Library/Application\ Support/Claude/* 2>/dev/null | sort -hr | head

# Game Riot có thể cài ngoài home
du -sh /Users/Shared/* 2>/dev/null
```

---
*Ghi bởi Claude · 2026-11-30* #by-claude
