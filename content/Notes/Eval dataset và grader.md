---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Evaluation metrics cho hệ thống Claude]]"
  - "[[A-B testing prompt và versioned rollout]]"
---
> CCAR-P · Domain 4 · Lesson 4.2

> [!summary] Tóm tắt 1 phút
> - **Eval test case** = input + output của model + **golden answer** + điểm của grader. Bạn thiết kế dataset qua input và golden answer, thiết kế framework qua cách chấm.
> - Dataset phải **phản chiếu phân bố input thật**, cộng edge case thêm có chủ đích (phân tầng). Thêm nhiều case dễ cùng loại không làm dataset dự đoán tốt hơn.
> - **Volume quan trọng**: nhiều case chấm tự động tốt hơn ít case chấm tay kỹ.
> - Chạy nhiều trial: thay đổi điểm sau một lần chạy có thể chỉ là nhiễu.
> - Chọn grader: **code** cho cái kiểm được bằng rule, **LLM** cho cái cần sắc thái (tone, empathy), **người** để hiệu chỉnh. Có LLM grader vẫn cần người hiệu chỉnh định kỳ.
> - Chấm **kết quả trong môi trường** (vd file, database thực sự đổi), không chỉ đọc transcript. Cosine cao không chứng minh đúng.

## Định nghĩa

**Eval test case** gồm: một input, output của model, một **golden answer** (đáp án chuẩn), và điểm của grader. Bạn thiết kế **dataset** qua input và golden answer, và thiết kế **framework** qua cách chấm output.

## Chi tiết

### 1. Success criteria đi trước

Một tiêu chí chỉ test được khi:

- **Specific**: nêu hành vi cụ thể (không phải "hiệu năng tốt").
- **Measurable**: một con số, hoặc thang định tính áp dụng nhất quán bằng số.
- **Achievable**: dựa trên benchmark, thí nghiệm trước, kiến thức chuyên gia, và trong khả năng model frontier hiện tại.
- **Relevant**: hợp mục đích ứng dụng.

| Tốt | Không tốt |
| --- | --- |
| F1 ≥ 0.85 trên 10,000 bài held-out, hơn baseline 5% | "Nghe bớt máy móc" (không đo được) |
| Trung bình ≥ 4/5 trên rubric completeness, mẫu 500 claim | "Mọi reviewer chấm 5 tuyệt đối" (không khả thi) |
| < 0.1% output bị gắn cờ toxic trong 10,000 trial | "Mọi bản tóm tắt được senior duyệt" (là quy trình, không phải tiêu chí) |

### 2. Test case: traffic thật trước, edge case sau

- Phản chiếu **phân bố input thật**: loại tài liệu, độ dài, cách viết, nhiễu, tỉ lệ.
- Thêm **edge case** có chủ đích: input không liên quan hoặc không tồn tại; input quá dài; input kém, có hại, không liên quan (chat); ca mơ hồ mà người cũng bất đồng.
- Ví dụ theo task: mỉa mai và sentiment lẫn lộn (sentiment); bài nhiều chủ đề, tiêu đề gây hiểu lầm (summarization); lỗi chính tả, chi tiết cá nhân thừa (FAQ); thông tin sức khỏe rõ ràng, giả định, ngầm (privacy).
- Lỗi production thành test case mới → dataset bám theo production.
- **Không giúp dự đoán**: thêm nhiều ví dụ sạch của loại dễ; bản dịch (trừ khi production dùng); dán nhãn lại dữ liệu cũ (tốt cho chất lượng nhãn nhưng không thêm độ phủ).

### 3. Volume, tự động hóa, lặp trial

- Viết câu hỏi và golden answer là chi phí **một lần**; **chấm điểm thì trả ở mọi lần chạy** → chấm tay không scale.
- **Nhiều case chấm tự động tốt hơn ít case chấm tay.**
- Thiết kế để tự động: multiple choice, string match, code-graded, LLM-graded; yêu cầu output bị ràng buộc (vd "output only a number").
- Mỗi lần thử một task là một **trial**. Output thay đổi giữa các lần chạy → chạy nhiều trial mỗi task để thay đổi nhỏ không bị nhầm là cải thiện thật.
- Một số tiêu chí cần lặp theo định nghĩa (tỉ lệ toxic trên 10,000 trial; nhất quán giữa các cách diễn đạt).

### 4. Loại grader

| Grader | Cách | Mạnh | Yếu | Hợp nhất |
| --- | --- | --- | --- | --- |
| Code-based | Exact/regex/fuzzy match; binary test; static analysis; kiểm outcome | Nhanh, rẻ, khách quan, tái lập | Giòn với biến thể hợp lệ; thiếu sắc thái | Câu trả lời phân loại hoặc ngắn, rõ ràng |
| Model-based (LLM) | Rubric, natural-language assertion, pairwise, multi-judge consensus | Linh hoạt, scale, có sắc thái | Không tất định; đắt hơn code; cần người hiệu chỉnh | Tone, câu trả lời mở, check policy tinh tế |
| Human | SME review, spot check, inter-annotator agreement | Chất lượng chuẩn vàng | Đắt, chậm, khó scale | Hiệu chỉnh LLM grader; output chủ quan |

- Code grader: **exact match** (chuẩn hóa rồi so golden answer); **cosine similarity** (đo **nhất quán**, không phải đúng); **ROUGE-L** (tóm tắt so với bản tham chiếu).
- LLM grader: **Likert** (1–5) cho phẩm chất tinh tế như empathy, professionalism; **binary** (yes/no) cho ca tinh tế như "có chứa thông tin sức khỏe cá nhân không?". Ràng output ("Output only the number"). Best practice: chấm bằng **model khác** với model sinh output.

### 5. Gộp grader

- Đa số ứng dụng cần đánh giá nhiều chiều; một task thường có nhiều grader.
- **Weighted**: điểm tổng phải đạt ngưỡng (điểm mạnh bù điểm yếu).
- **Binary**: mọi grader phải đạt.
- **Hybrid**: vd privacy là **hard gate**, tone và completeness tính gộp.
- Chấm **kết quả**, không chỉ transcript: kiểm đặt chỗ có trong database, không phải agent nói "Your flight has been booked."
- Vai trò của người = **hiệu chỉnh** (calibration). Descript chuyển từ chấm tay sang LLM grader với tiêu chí do product định nghĩa, kèm hiệu chỉnh bằng người định kỳ.
- Nguyên tắc: **code kiểm cái kiểm được, LLM phán cái cần sắc thái, một mẫu nhỏ người chấm đều đặn giữ LLM trung thực.**

## Ví dụ

- Tweet mỉa mai: code mẫu của bài gán golden label **negative** kèm chú thích "Edge case: Sarcasm" (bài không giải thích thêm lý do).
- Eval invoice chỉ có PDF sạch → thêm invoice scan, nhiều trang, thiếu thông tin theo tỉ lệ production + edge case.
- Prompt mới hơn 3 điểm sau một lần chạy → chạy nhiều trial cho cả hai version rồi mới so.
- Ghép grader: exact match ↔ label phân loại; cosine ↔ nhất quán diễn đạt; Likert LLM ↔ empathy 1–5; SME ↔ hiệu chỉnh grader.
- Chatbot y tế: không lộ PHI là hard gate (code hoặc binary LLM + người hiệu chỉnh), format cố định check bằng code, tone trấn an chấm Likert LLM đã hiệu chỉnh (suy luận của nguồn, bài không nêu đáp án).

> [!warning] Bẫy thi
> - Thêm nhiều case dễ cùng loại làm dataset dự đoán tốt hơn → sai; phản chiếu phân bố thật + edge case phân tầng.
> - Bộ nhỏ chấm tay kỹ hơn bộ lớn tự động → sai; volume quan trọng.
> - Cosine cao chứng minh đúng → sai.
> - Có LLM grader thì khỏi cần người → sai; cần hiệu chỉnh định kỳ.
> - Thay đổi điểm sau một lần chạy có thể là nhiễu.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Evaluation metrics cho hệ thống Claude]]
- [[A-B testing prompt và versioned rollout]]
- Nguồn: [CertSafari – 4.2 Eval datasets and graders](https://www.certsafari.com/anthropic/claude-architect-professional/learn/evaluation-datasets-test-cases-edge-cases-and-volume)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
