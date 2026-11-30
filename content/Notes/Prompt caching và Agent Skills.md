---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Context window budgeting và compaction]]"
  - "[[Claude Code]]"
---
> CCAR-P · Domain 2 · Lesson 2.5

> [!summary] Tóm tắt 1 phút
> - **Prompt caching** lưu phần đầu (prefix) của prompt đến một **breakpoint** (`cache_control`, hoặc automatic caching tự đặt) để request sau dùng lại → nhanh và rẻ hơn. Hợp với nhiều example, context nền lớn, việc lặp lại, hội thoại nhiều turn.
> - TTL mặc định 5 phút, tính từ **lúc bắt đầu** request; TTL 1 giờ có giá write 2x. Breakpoint **không tốn tiền**, tối đa 4 (automatic và explicit dùng chung giới hạn 4 slot và 20-block lookback).
> - Xếp prompt từ ổn định đến biến động: tools → system → reference/examples → conversation → biến của từng request. Đổi tầng nào thì mất cache tầng đó và mọi tầng sau.
> - Sửa tool definitions mới mất toàn bộ cache; đổi `tool_choice` chỉ mất cache phần messages. Không đặt giá trị thay đổi (vd timestamp) tại breakpoint.
> - Loop dài bị miss dù chưa hết hạn là do 20-block lookback → thêm breakpoint thứ hai.
> - **Agent Skill**: thư mục có SKILL.md (instruction + metadata) và resource tùy chọn; load theo nhu cầu qua nhiều cuộc chat, theo 3 mức. Khác prompt là chỉ dẫn một lần trong một chat.
> - `name` tối đa 64 ký tự, cấm "claude"/"anthropic" ở bất kỳ đâu; `description` phải nêu cả **what** và **when**. Custom Skill trên claude.ai chỉ dành cho người upload.

## Định nghĩa

- **Prompt caching**: lưu lại phần đầu (prefix) của prompt để request sau dùng lại, khỏi xử lý lại → nhanh và rẻ hơn.
    - **Prefix**: phần đầu prompt, đọc theo thứ tự đến một điểm.
    - **Cache breakpoint**: nơi prefix được cache kết thúc; đặt bằng marker `cache_control`, hoặc automatic caching tự đặt.
    - **Hit**: prefix đến breakpoint đã có trong cache → dùng lại. **Miss**: xử lý cả prompt, prefix được cache khi response bắt đầu.
- **Agent Skill**: một thư mục chứa instruction, metadata và resource tùy chọn (script, template). Claude tự dùng khi phù hợp. Prompt là chỉ dẫn một lần trong một cuộc chat; Skill load theo nhu cầu qua nhiều cuộc chat.

Workload hợp caching: nhiều example, context nền lớn, việc lặp lại với instruction cố định, hội thoại nhiều turn.

## Chi tiết

### 1. TTL

- Mặc định **5 phút**; mỗi lần dùng làm mới TTL miễn phí.
- TTL **1 giờ** có giá write **2x** base input.
- Thời gian tính **từ lúc bắt đầu request** ghi/đọc entry, không phải lúc response kết thúc. Stream 4 phút → chỉ còn ~1 phút cho request tiếp dùng lại.

### 2. Giá (per MTok, theo bài)

| Model | Base input | Write 5m | Write 1h | Hit/refresh |
| --- | --- | --- | --- | --- |
| Opus 5.5 | $4 | $5 | $8 | $0.20 |
| Sonnet 5.5 | $2 | $2.50 | $4 | $0.10 |
| Haiku 5.5 (prompt ≤ 100k) | $0.10 | $0.125 | $0.20 | $0.01 |
| Fable 5.1 | $10 | $12.50 | $20 | $0.25 |

- Hệ số hit: 0.05x base trên Opus 5.5, Sonnet 5.5; 0.025x trên Fable 5.1, Mythos 5.1; 0.1x model khác.
- Ví dụ system prompt 20,000 token trên Sonnet 5.5: $0.04/request không cache, $0.05 lần write đầu, $0.002 mỗi hit → **lời ngay từ lần dùng lại đầu tiên**.
- **Breakpoint miễn phí**; chỉ trả tiền write, read và input không cache.
- **Độ dài tối thiểu**: 512 token trên Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1; một số model cũ (vd Haiku 4.5) cần tới 4,096. Ngắn hơn thì không cache dù có `cache_control`.

### 3. Automatic vs explicit caching

- **Automatic**: một field `cache_control` top-level; hệ thống đặt breakpoint ở block cacheable cuối và dời theo khi hội thoại dài ra.
- **Explicit**: `cache_control` trên từng block, kiểm soát chi tiết (vd các phần thay đổi với tốc độ khác nhau).
- **Tối đa 4 breakpoint**/request; automatic chiếm 1 slot.
    - Đã có 4 explicit → **400** (không còn slot cho automatic).
    - Block cuối có marker explicit với TTL khác → **400**. Cùng TTL thì không sao.
- Pattern phổ biến: explicit breakpoint ở system prompt + automatic cho phần hội thoại. TTL 1 giờ: `"ttl": "1h"`.
- Giá, độ dài tối thiểu, thứ tự và **20-block lookback** áp dụng như nhau cho cả hai cách. Hỗ trợ mọi model active.

### 4. 20-block lookback

- Khi miss tại breakpoint, hệ thống đi lùi tìm prefix dài nhất mà request trước đã ghi, nhưng **chỉ trong 20 vị trí**.
- Lỗi điển hình: một breakpoint duy nhất ở cuối agent loop dài (25+ block tool call/tool result mỗi turn) → entry cũ nằm ngoài tầm 20 vị trí. **Không hết hạn, chỉ là không với tới.**
- Cách chữa: thêm **breakpoint explicit thứ hai** ở/gần lần write cuối; mỗi breakpoint có lookback riêng. Dời breakpoint duy nhất lên block đầu không giúp; automatic caching một mình cũng không giúp.
- Chẩn đoán: miss trong hội thoại dài mà phần đầu không đổi → nghĩ đến lookback, không phải hết hạn.

### 5. Bố cục prompt theo module

- Xếp từ ổn định nhất đến biến động nhất: **tool definitions → system instructions → reference context và examples → conversation → biến per-request ở cuối**.
- Thứ bậc cache: **tools → system → messages**. Đổi ở tầng nào làm mất cache tầng đó và mọi tầng sau, không bao giờ tầng trước.

| Thay đổi | Làm mất cache |
| --- | --- |
| Sửa tool definitions | Toàn bộ |
| Bật/tắt web search hoặc citations | System + messages |
| Đổi `tool_choice` | Chỉ messages |
| Đổi `disable_parallel_tool_use` | Chỉ messages |
| Có/không có ảnh | Chỉ messages |
| Đổi tham số thinking | Messages luôn mất; tools và system cũng mất trên model render config thinking trước chúng |

- **Deferred tools** (tool search) không nằm trong prefix system; khi được tìm thấy, definition được thêm vào history sau prefix → cache vẫn hit.
- Lỗi hay gặp: timestamp hoặc biến khác nằm tại breakpoint → hash đổi liên tục, lookback không tìm thấy gì. Đặt breakpoint ở cuối module tĩnh, biến đặt sau.
- Lookback chỉ tìm entry mà request trước **đã ghi**.
- Template: text cố định đặt trước mọi slot biến, để điền biến chỉ đổi phần đuôi.

### 6. Agent Skills và SKILL.md

- Có sẵn Skill cho PowerPoint, Excel, Word, PDF; custom Skill đóng gói quy trình riêng của tổ chức.
- **Frontmatter YAML, 2 field bắt buộc**:
    - `name`: tối đa **64 ký tự**; chỉ chữ thường, số, gạch ngang; không XML tag; **không chứa "anthropic" hoặc "claude"**.
    - `description`: không rỗng; tối đa **1024 ký tự**; không XML tag; phải nói Skill làm **gì** và **khi nào** dùng, kèm từ mà user hay gõ.
    - Không cần field nào khác, không cần version, không có độ dài tối thiểu cho description.
- Ví dụ tên: `processing-pdfs` hợp lệ; `analyzing-spreadsheets` hợp lệ; `claude-pdf-helper` bị từ chối (từ cấm); `pdf_helper` bị từ chối (gạch dưới); `PDF-Tools` bị từ chối (chữ hoa). Tránh tên mơ hồ như `helper`, `utils`.
- Description là cách Claude chọn trong có thể 100+ Skill; mô tả mơ hồ như "Helps with documents" hiếm khi được kích hoạt.

| Nơi dùng | Cách thêm | Ai dùng được |
| --- | --- | --- |
| Claude API | Skills API (`/v1/skills`), dùng qua `skill_id` cùng code execution | Mọi thành viên workspace |
| Claude Code | Thư mục SKILL.md trong `~/.claude/skills/` hoặc `.claude/skills/` | Cá nhân, hoặc thành viên project |
| claude.ai | Upload zip ở Settings > Features | **Chỉ người upload**; admin không chia sẻ/quản lý tập trung |

- **Bảo mật**: Skill có thể điều khiển tool call hoặc chạy code → chỉ cài từ nguồn tin cậy, audit mọi file đi kèm.

### 7. Progressive disclosure (3 mức load)

| Mức | Khi nào load | Chi phí | Nội dung |
| --- | --- | --- | --- |
| 1: Metadata | Luôn, lúc khởi động | ~100 token/Skill | name + description |
| 2: Instructions | Khi được kích hoạt | Dưới 5k token | Thân SKILL.md |
| 3+: Resources | Khi cần | 0 cho đến khi truy cập | File tham khảo đọc khi cần; script chạy qua bash, chỉ output vào context |

- Script rẻ và nhất quán hơn tự sinh code tương đương; mã nguồn không vào context.
- Best practice: SKILL.md là mục lục, thân **dưới 500 dòng**; chi tiết tách sang file liên kết (FORMS.md, REFERENCE.md); tách reference theo domain (`reference/finance.md`); reference chỉ **sâu 1 cấp** từ SKILL.md; file reference > 100 dòng có mục lục.

> [!warning] Bẫy thi
> - TTL 5 phút tính từ **lúc bắt đầu** request.
> - Breakpoint không tốn tiền.
> - Automatic và explicit chung giới hạn 4 slot và 20-block lookback.
> - Đổi `tool_choice` chỉ mất cache messages; chỉ **sửa tool definitions** mới mất toàn bộ.
> - Không đặt giá trị thay đổi tại breakpoint.
> - "claude" và "anthropic" bị cấm ở **bất kỳ đâu** trong tên Skill.
> - Custom Skill trên claude.ai chỉ dành cho người upload.
> - Description phải có cả **what** và **when**.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Context window budgeting và compaction]]
- [[Tool search và progressive discovery]]
- [[Tối ưu cost và latency cho Claude]]
- Nguồn: [CertSafari – 2.5 Prompt reuse with caching, modular prompts and Agent Skills](https://www.certsafari.com/anthropic/claude-architect-professional/learn/prompt-caching-and-modular-prompt-layout)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
