---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[System prompt, prompt template và guardrails]]"
  - "[[Từ Prompt Engineering đến Context Engineering]]"
---
> CCAR-P · Domain 2 · Lesson 2.3

> [!summary] Tóm tắt 1 phút
> - Leo từng bậc: **zero-shot** (chỉ instruction) → **one-shot** (khi format, tone dễ "cho xem" hơn "mô tả") → **few-shot** (khi một example vẫn thiếu nhất quán, hoặc pattern tinh tế, nhiều edge case).
> - Example phải relevant, diverse, structured (bọc trong tag). Mọi chi tiết trong example đều có thể bị bắt chước.
> - **Label drift** là vấn đề format: sửa bằng nhiều example đa dạng có tag, không sửa bằng giải thích thêm.
> - Classifier không ổn định cần **tăng độ đa dạng** example, không cần thêm example cùng loại.
> - **Chain-of-thought** có 3 mức: basic ("suy nghĩ từng bước") → guided (chỉ rõ các bước) → structured (tag riêng cho reasoning và answer).
> - Thinking block là bản tóm tắt và có thể rỗng, nên không bảo đảm audit trail; cần audit đầy đủ thì dùng CoT thủ công trong tag.
> - Tài liệu dài: đặt tài liệu lên đầu, câu hỏi để sau, yêu cầu quote phần liên quan trước khi trả lời.

## Định nghĩa

- **Zero-shot**: chỉ có instruction.
- **One-shot**: thêm 1 ví dụ; dùng khi format/tone/style dễ "cho xem" hơn "mô tả".
- **Few-shot (multishot)**: thêm nhiều ví dụ đa dạng; dùng khi 1 ví dụ vẫn cho output thiếu nhất quán, hoặc task có pattern tinh tế và edge case.
- **Chain-of-thought (CoT)**: yêu cầu Claude suy luận từng bước trước khi trả lời.

## Chi tiết

### 1. Leo thang từng bậc

- Zero-shot thường đã đủ: nêu format, ràng buộc và **lý do** của từng rule.
- Leo **một bậc mỗi lần**. Example làm prompt dài thêm, và Claude có thể bắt chước **mọi chi tiết** trong đó.
- Few-shot với ảnh không phải lúc nào cũng hiệu quả → tự test.
- **Format/label drift** (ticket này "High", ticket kia "high priority") sửa bằng **example**, không bằng giải thích dài. Một example không tag là cách yếu nhất; **nhiều cặp đa dạng, có tag** là tốt nhất.

### 2. Viết example tốt

Mọi chi tiết trong example (độ dài, cấu trúc, sentiment) đều có thể bị Claude bắt chước như một pattern. Bộ example phải:

- **Relevant**: khớp use case thật về loại input và dạng output.
- **Diverse**: phủ edge case, đủ khác nhau để không tạo pattern ngoài ý muốn.
- **Structured**: mỗi cái trong `<example>`, cả bộ trong `<examples>`, tên tag nhất quán.

Bộ example đồng nhất chỉ chạy tốt với input giống nó và hỏng với mọi thứ khác. Cách sửa là **độ phủ**, không phải thêm example cùng loại: có đủ mọi label, ca biên, cách diễn đạt khác nhau. Đổi example trong prompt moderation là đổi cái gì được cho qua/bị chặn.

### 3. Ba mức CoT

| Mức | Thêm gì | Lợi ích |
| --- | --- | --- |
| Basic | Câu như "Think step-by-step" | Có suy luận, nhưng Claude tự chọn xét gì |
| Guided | Nêu các bước suy luận theo thứ tự | Đảm bảo xét đúng các yếu tố cần |
| Structured | Guided + tag riêng cho reasoning và câu trả lời | Code tách bỏ reasoning, lấy answer sạch |

CoT hữu ích nhất cho phân tích nhiều bước, toán, quyết định cân nhiều yếu tố.

### 4. Extended thinking vs CoT thủ công

- **Extended thinking** là CoT có sẵn, thường nên dùng khi có.
- Bật tùy model: Opus 4.6–4.8 và Sonnet 4.6 tắt cho đến khi đặt **adaptive thinking** (Claude tự quyết khi nào và sâu bao nhiêu); Sonnet 5 bật mặc định.
- Ví dụ: `thinking={"type": "adaptive", "display": "summarized"}` với `max_tokens=16000` (chừa chỗ cho thinking token).
- Thinking block là **bản tóm tắt**, không phải chuỗi suy luận thô. Bỏ `display` (mặc định ở nhiều model) thì field thinking trả về **rỗng**.
- Dùng CoT thủ công trong tag khi không có extended thinking (vd gói free claude.ai) hoặc khi cần người review **toàn bộ** suy luận. Hai cách kết hợp được.
- Thinking tốn tiền và thời gian: tính như **output token** kể cả khi không trả về, tính vào `max_tokens`, thêm latency.
- Có thể khuyến khích ("Please think hard before responding.") hoặc hạn chế ("Answer directly without deliberating.") theo từng message; đo trigger rate, token, latency, chất lượng trước khi ship.

### 5. Bố cục tài liệu dài (từ ~20k token)

1. Đặt **tài liệu dài lên đầu**, trên query, instruction và example → cải thiện hiệu năng mọi model.
2. Bọc mỗi tài liệu: `<documents>` › `<document>` › `<source>` + `<document_content>`.
3. Yêu cầu Claude **trích quote liên quan trước** (trong tag riêng), rồi mới làm task. Quote-first là dạng CoT cho tài liệu dài.

Câu trả lời bỏ sót chi tiết nằm giữa tài liệu → dùng quote grounding + documents-first. **Đừng** gộp thành một tài liệu; cấu trúc nhiều tài liệu sinh ra để xử lý nhiều nguồn.

## Ví dụ

- Label không nhất quán → thêm nhiều cặp ticket–output đa dạng trong tag example.
- Example sentiment đồng nhất → thêm ví dụ tiêu cực, trung tính/lẫn lộn, cấu trúc khác nhau.
- Structured CoT quan trọng trong pipeline vì code parse được tag answer.
- Muốn có text tóm tắt thinking → `display: "summarized"`.

> [!warning] Bẫy thi
> - Label drift là vấn đề format → sửa bằng example đa dạng có tag, không bằng giải thích.
> - Classifier không ổn định cần **đa dạng** example, không cần thêm cùng loại.
> - Thinking block là tóm tắt, có thể rỗng → không đảm bảo audit trail; cần đầy đủ thì CoT thủ công trong tag.
> - Prompt tài liệu dài: **không** đưa câu hỏi lên đầu; tài liệu đi trước.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[System prompt, prompt template và guardrails]]
- [[Context window budgeting và compaction]]
- Nguồn: [CertSafari – 2.3 Few-shot and chain-of-thought prompting](https://www.certsafari.com/anthropic/claude-architect-professional/learn/zero-shot-and-few-shot-prompting-with-claude)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
