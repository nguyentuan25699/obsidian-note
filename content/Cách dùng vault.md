---
date: 2026-11-30
type: note
tags:
  - meta
  - by-claude
draft: false
related:
  - "[[index|Home]]"
---
Vault chia thư mục theo **loại note**, không chia theo chủ đề. Chủ đề do các MOC đảm nhận. Không cần tạo thêm thư mục con.

## Note này để ở đâu?

Trả lời lần lượt 4 câu hỏi, gặp "có" ở câu nào thì dừng ở đó:

1. **Có phải việc riêng tư, không muốn đăng lên web?** (HRBP, việc cá nhân) → `private/`
2. **Có phải việc đang làm, có ngày kết thúc?** (ChiaTien, web thiệp cưới, home server) → `Projects/<tên dự án>/`
3. **Có phải ghi lại một buổi/tuần học cụ thể?** (TOEIC buổi 13, backend tuần 3) → `Logs/<tên khóa học>/`
4. **Còn lại: một khái niệm, kiến thức dùng lâu dài** (Closure, Event loop, Past Simple) → `Notes/`

`MOC/` chỉ chứa mục lục. Chỉ tạo MOC mới khi một chủ đề có từ khoảng 7 note trở lên.

| Thư mục | Chứa gì | Ví dụ | Template |
| --- | --- | --- | --- |
| `Notes/` | Một khái niệm, viết dần qua nhiều lần học | `Closure`, `SQL View` | `note` |
| `Logs/<khóa học>/` | Một buổi/tuần học, viết một lần | `Logs/TOEIC 650/TOEIC-Buoi-05` | `log` |
| `MOC/<nhóm>/` | Mục lục chủ đề, chỉ có link | `MOC/Lập trình/Backend MOC` | `moc` |
| `Projects/<dự án>/` | Việc đang làm, có ngày xong | `Projects/ChiaTien/ChiaTien` | `note` |
| `private/<mảng>/` | Không đăng lên web | `private/HRBP/...` | `note` |
| `attachments/` | Ảnh, file đính kèm (Obsidian tự lưu) | `Pasted image ...png` | |

## Thư mục con: khi nào được tạo?

Chỉ tạo thư mục con khi **mỗi note chắc chắn thuộc đúng một nhóm**, không phải phân vân.

- `Notes/`: **không chia.** Nhiều note thuộc nhiều chủ đề (`cookies`, `CORS`...). Chủ đề đã có tag và MOC lo.
- `Logs/`: **chia theo khóa học**, tên thư mục là tên khóa học (không phải tên chủ đề). Hiện có `TOEIC 650/`, `Backend roadmap/`. Note log vẫn link tới MOC chủ đề tương ứng qua trường `related`. Khóa mới thì tạo thư mục mới, khóa học xong thì để nguyên.
- `Projects/`: **mỗi dự án một thư mục**, trong đó có một note tổng quan cùng tên dự án. Dự án xong thì chuyển cả thư mục vào `Projects/_Archive/`. Dự án chưa muốn công khai thì để `draft: true` hoặc đặt trong `private/`.
- `private/`: chia theo mảng lớn (`HRBP`, `Cá nhân`).
- `MOC/`: **chia theo nhóm giống trang Home**: `Lập trình/`, `AI/`, `Cloud/`, `Tiếng Anh/`, `Tài chính/`, `Công cụ/`. Thêm nhóm mới trên Home thì tạo thư mục cùng tên.
- `attachments/`, `templates/`: không chia.

## Log và Note khác nhau thế nào?

- **Log** trả lời câu hỏi "hôm đó học gì". Viết xong là thôi, không sửa lại.
- **Note** trả lời câu hỏi "X là gì". Mỗi lần học lại thì bổ sung vào chính note đó.
- Log luôn link tới các Note khái niệm đã gặp. Ví dụ buổi 9 ôn lại thì quá khứ đơn: viết `TOEIC-Buoi-09` ghi buổi học, còn kiến thức mới thì bổ sung vào `[[Past Simple]]`, không viết lại từ đầu.

## 4 quy tắc khi viết

1. **Tên note tự giải thích.** Đặt `SQL View`, không đặt `View`. Tên mơ hồ thì không ai link tới.
2. **Mỗi note mới có ít nhất một link tới MOC** (trong trường `related`) **và một link tới note liên quan.**
3. **Tag dùng cho chủ đề lớn** (`frontend`, `backend`, `database`, `azure`, `english`, `finance`), không tạo tag lẻ cho từng khái niệm nhỏ. Loại note đã có trường `type`.
4. **Dùng template khi tạo note** (lệnh "Templates: Insert template"): `note`, `log` hoặc `moc`.

## Đặt tên

- Note khái niệm: tên khái niệm, giữ thuật ngữ gốc tiếng Anh nếu có (`Event loop`, `Shared Responsibility Model`).
- Log: `TOEIC-Buoi-NN` (2 chữ số), `Tuần N - Chủ đề`.
- MOC: `<Chủ đề> MOC`.

---
*Ghi bởi Claude · 2026-11-30* #by-claude
