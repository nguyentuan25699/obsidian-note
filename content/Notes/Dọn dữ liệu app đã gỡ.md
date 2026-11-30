---
date: 2026-11-30
tags:
  - mac
  - tools
  - by-claude
draft: false
related:
  - "[[Mac MOC]]"
  - "[[Nguyên tắc dọn ổ đĩa]]"
type: note
---
## Dọn dữ liệu app đã gỡ

Khi kéo app vào Thùng rác, dữ liệu của nó vẫn nằm lại trong `~/Library`. Lần dọn này Cốc Cốc đã gỡ nhưng còn 13GB dữ liệu.

### Lọc danh sách thư mục nghi là dữ liệu sót

Script so sánh từng thư mục trong `Application Support` với app đang cài, in ra thư mục không khớp kèm dung lượng. Đây chỉ là danh sách nghi ngờ, có báo nhầm (ví dụ `ZaloData`, `GitKrakenCLI`), phải đọc từng dòng trước khi xóa.

```sh
setopt nullglob
installed=$(for a in /Applications/*.app /Applications/*/*.app ~/Applications/*.app; do
  basename "$a" .app; defaults read "$a/Contents/Info" CFBundleIdentifier 2>/dev/null
done)
cd ~/Library/Application\ Support
for d in */; do
  n="${d%/}"
  [[ "$n" == com.apple.* || "$n" == Apple* ]] && continue
  echo "$installed" | grep -qiF "$n" || du -sh "$n" 2>/dev/null
done | sort -hr
```

### Chuyển dữ liệu app đã gỡ vào Thùng rác

Thoát app trước, thay tên thư mục theo app cần dọn.

```sh
cd ~/Library/Application\ Support
mv CocCoc Slack Steam Signal Cursor riot-client-ux "Riot Client" Codex ~/.Trash/

# Cache và dữ liệu đi kèm ở chỗ khác
mv ~/Library/Caches/CocCoc ~/Library/CocCoc ~/.cursor ~/.codex ~/.Trash/
```

Trước khi xóa dữ liệu trình duyệt, xuất bookmark và mật khẩu nếu còn cần. Với Signal, lịch sử chat trên Mac chỉ nằm ở máy, xóa là mất. Game Riot có thể nằm ở `/Users/Shared/Riot Games`.

### Claude Desktop

```sh
# Image máy ảo cho tính năng agent (Cowork), khoảng 11GB
# Chỉ xóa nếu không dùng Cowork; dùng lại thì app tự tải lại. Thoát hẳn app (Cmd+Q) trước
mv ~/Library/Application\ Support/Claude/vm_bundles ~/.Trash/

# Cache giao diện của app, tự tạo lại
mv ~/Library/Application\ Support/Claude/Cache ~/Library/Application\ Support/Claude/Code\ Cache ~/.Trash/
```

Không xóa `claude-code`, `claude-code-vm`, `local-agent-mode-sessions` vì có thể chứa phiên làm việc và cấu hình.

### App còn dùng thì dọn từ trong app

- Zalo: Cài đặt → Dữ liệu → Quản lý dữ liệu. Xóa tay `ZaloData` có thể hỏng dữ liệu chat.
- Telegram: Settings → Advanced → Manage local storage.
- VS Code: xem `du -sh ~/Library/Application\ Support/Code/User/workspaceStorage`. Có thể xóa khi VS Code đang tắt, chỉ mất trạng thái tab của từng project. Extension thì gỡ trong editor.

### Lần sau gỡ app

Dùng Pearcleaner hoặc AppCleaner thay vì kéo vào Thùng rác. Pearcleaner có tính năng "Orphaned Files" quét cả Caches, Containers, Preferences. Xem lại danh sách trước khi bấm xóa.

---
*Ghi bởi Claude · 2026-11-30* #by-claude
