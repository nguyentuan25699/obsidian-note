---
date: 2026-11-30
tags:
  - mac
  - tools
  - android
  - by-claude
draft: false
related:
  - "[[Mac MOC]]"
type: note
---
## Gỡ Android

Gỡ toàn bộ Android (khoảng 10GB) vì không build app Android ở local (dùng Expo Go và EAS). Nếu sau này cần emulator, phải tải lại khoảng 10GB.

```sh
# Kiểm tra emulator có đang chạy không (có kết quả thì tắt trước)
pgrep -fl emulator

# Xóa máy ảo emulator (~/.android) và Android SDK (~/Library/Android)
rm -rf ~/.android ~/Library/Android

# Gỡ Android Studio và cấu hình, cache, log đi kèm
rm -rf "/Applications/Android Studio.app" \
  ~/Library/Application\ Support/Google/AndroidStudio* \
  ~/Library/Caches/Google/AndroidStudio* \
  ~/Library/Logs/Google/AndroidStudio* \
  ~/Library/Preferences/com.google.android.studio.plist

# Xóa cache Gradle
rm -rf ~/.gradle

# Tìm dòng ANDROID_HOME, ANDROID_SDK_ROOT, platform-tools trong cấu hình shell để xóa tay
grep -n -i android ~/.zshrc
```

Nếu chỉ muốn gọn thay vì gỡ hết: mở Android Studio → Device Manager, giữ 1 emulator, xóa phần còn lại. Không xóa tay cả thư mục `.android` khi vẫn build, vì trong đó có `debug.keystore`.

Xóa SDK thì mất luôn `adb`. Nếu vẫn cần debug điện thoại Android qua cáp, cài riêng `adb` (khoảng 30MB):

```sh
brew install --cask android-platform-tools
```

---
*Ghi bởi Claude · 2026-11-30* #by-claude
