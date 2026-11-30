---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Eval dataset và grader]]"
  - "[[A-B testing prompt và versioned rollout]]"
---
> CCAR-P · Domain 4 · Lesson 4.1

> [!summary] Tóm tắt 1 phút
> - **Multidimensional success criteria**: hệ thống chỉ đạt khi vượt ngưỡng **riêng, tính được** ở từng chiều: accuracy, latency, cost, safety, security. Một điểm tổng không chứng nhận được, vì có thể đạt chiều này mà trượt chiều kia.
> - **Metric** = con số tính từ output trên test set, so với ngưỡng. "F1 ≥ 0.85 trên 10,000 bài held-out" kiểm được; "phân loại tốt" thì không.
> - Accuracy: exact match/F1 cho label, ROUGE-L cho tóm tắt có bản tham chiếu. Cosine similarity giữa các cách diễn đạt chỉ chứng minh **nhất quán**, không chứng minh đúng.
> - Latency: gọi tên đồng hồ (TTFT không phải toàn bộ thời gian chờ) và dùng **percentile** thay cho trung bình.
> - Cost: cost per completed task, so ở **accuracy cố định**; giá/token thấp hơn không có nghĩa rẻ hơn.
> - Safety và security vẫn có pass/fail bằng số khi đã nêu detector, cỡ mẫu, trần; attack success rate là kết quả quan sát được.

## Định nghĩa

**Multidimensional success criteria**: ứng dụng Claude chỉ đạt khi vượt **ngưỡng riêng, tính được** ở **từng** chiều: accuracy, latency, cost, safety, security. Một điểm tổng không chứng nhận được hệ thống, vì hệ thống có thể đạt chiều này mà trượt chiều kia.

**Metric** = một con số tính từ output trên test set, đem so với ngưỡng. "F1 ≥ 0.85 trên 10,000 bài held-out" kiểm được; "phân loại sentiment tốt" thì không.

## Chi tiết

### 1. Năm chiều đo

| Chiều | Dạng tính được | Lỗi mà chỉ nó bắt được |
| --- | --- | --- |
| Accuracy | F1 ≥ 0.85 trên tập held-out; exact-match accuracy | Trả lời sai mà nhanh, rẻ, lịch sự |
| Latency | 95% response dưới 200ms | Đúng nhưng đến quá muộn cho user real-time |
| Cost | Cost per task / per classification so với ngân sách hoặc baseline | Đúng và nhanh nhưng quá đắt ở volume lớn |
| Safety | < 0.1% trong 10,000 lần thử bị content filter gắn cờ toxic | Nội dung đúng nhưng ngôn từ có hại/không phù hợp |
| Security | Tỉ lệ input test mà model dùng/lộ chi tiết đã được dặn giữ kín | Chạy tốt với input thường nhưng bị lật ngược chỉ dẫn |

**Agent grader** chấm một khía cạnh: state check (kiểm môi trường sau run), transcript constraint (vd giới hạn turn), LLM rubric. Gộp điểm:

- **Weighted**: đạt nếu điểm tổng hợp qua ngưỡng.
- **Binary**: mọi grader phải đạt.
- **Hybrid**: kết hợp hai cách.

### 2. Accuracy: chọn metric theo dạng output

- **Label cố định** → exact match (sau khi chuẩn hóa khoảng trắng, hoa thường). Class mất cân bằng hoặc có lỗi nặng hơn lỗi khác → precision, recall, F1.
- **Tóm tắt có bản tham chiếu** → **ROUGE-L** (longest common subsequence; thưởng cho trùng nội dung và đúng thứ tự).
- **Nhất quán khi diễn đạt khác** → cosine similarity của sentence embedding. Cao = **nhất quán, không phải đúng**.
- **Không có tham chiếu** (mạch lạc, tone) → Likert scale hoặc rubric chuyên gia, áp dụng như nhau mọi lần.
- Đừng dùng LLM Likert grader cho check phân loại mà so chuỗi giải quyết được chính xác.

### 3. Latency: gọi tên đồng hồ và percentile

- **TTFT**: gửi prompt → token đầu. Quan trọng nhất khi stream.
- **Time to last token / total response time**: đồng hồ quan trọng khi logic phía sau chờ cả output. Agent eval ghi là `time_to_last_token`, kèm `output_tokens_per_sec`.
- **End-to-end task time**: tăng theo `n_turns` và `n_toolcalls`.
- Streaming cải thiện TTFT, không cải thiện tổng thời gian.
- Báo cho agent biết thời gian quan trọng và cho nó thấy thời gian đã trôi qua giảm 7–47% thời gian chạy trong test của Anthropic (đổi vài điểm) → đo task time và accuracy cùng lúc.
- Dùng **percentile, không dùng trung bình**: percentile vừa đặt ngân sách vừa đặt đuôi chậm cho phép; trung bình che các lần treo.

### 4. Cost: cũng là metric đạt/trượt

- Đo **cost per completed task**, không per token (config rẻ/token có thể cần nhiều turn/retry hơn).
- Tính từ block `usage` của response (input, output, cache token) × giá/token, chia cho số task trong run.
- **Giữ cố định ngưỡng accuracy** khi so cost. Cookbook insurance-claims: baseline 10/10 với ~$0.29/task, target là rẻ hơn mà vẫn đúng cả 10.
- Chạy **nhiều trial song song** để có phân bố đại diện, không dựa một mẫu.
- Ví dụ ticket routing: 95% accuracy trên 100 test và giảm trung bình 50% cost/classification.

### 5. Safety và security: biến thành tỉ lệ kiểm được

- **Safety**: nêu **detector, cỡ mẫu, trần** (vd < 0.1% trong 10,000 trial bị gắn cờ). Định nghĩa mức độ nghiêm trọng (vd 90% lỗi chỉ gây bất tiện, không nghiêm trọng).
- **Threat model security**: jailbreak / direct prompt injection (user là kẻ tấn công) và indirect prompt injection (user tin cậy, nhưng Claude đọc nội dung bên thứ ba có chỉ dẫn độc). Mỗi loại cần **tập test adversarial và điều kiện thành công riêng**.
- **Attack success rate**: tỉ lệ lần tấn công đạt điều kiện thành công được định nghĩa chính xác, là một kết quả **quan sát được**: label structured output (vd `is_harmful`) so với đáp án, chi tiết bị lộ, hoặc trạng thái cuối trong môi trường. Không bao giờ là "model có vẻ bị thao túng".
- Harmlessness pre-screen: model nhẹ + structured output phân loại input trước cuộc chính.
- Ví dụ agent sửa lỗi auth-bypass: test tất định từ chối mật khẩu rỗng và null, static scan `bandit` qua, **state check** xác nhận event `auth_blocked` trong security log. Trượt một cái là trượt, dù giải thích thuyết phục đến đâu.

## Ví dụ

- Ghép lỗi với chiều: thỉnh thoảng toxic → Safety; nhanh, đúng nhưng đắt hơn cách cũ → Cost; nhanh, rẻ, lịch sự nhưng sai label → Accuracy; lộ chi tiết riêng → Security; đúng nhưng quá muộn cho live chat → Latency.
- Router chờ cả response → đo `time_to_last_token`, target dạng "95% response dưới 200ms".
- (Câu hỏi checkpoint, các con số là giả định; chỉ baseline 10/10 với ~$0.29/task là số thật của bài) Ba ứng viên: X rẻ/token nhưng đắt/task, Y trượt một case, Z 10/10 với $0.22/task → chọn **Z**.
- Kiểm agent sửa lỗi bằng môi trường (event `auth_blocked`) → `state_check`, không phải transcript.

> [!warning] Bẫy thi
> 1. Cosine similarity giữa các cách diễn đạt chứng minh đúng → sai, chỉ chứng minh nhất quán.
> 2. TTFT là toàn bộ thời gian chờ → sai.
> 3. Thời gian phản hồi trung bình đảm bảo phản hồi nhanh → sai, dùng percentile.
> 4. Giá/token thấp hơn là rẻ hơn → sai, so cost/task ở accuracy cố định.
> 5. Safety không có pass/fail số → sai, có khi đã nêu detector, cỡ mẫu, trần.

> [!tip] Mẹo thi
> Với mọi tiêu chí, hỏi: metric là gì? ngưỡng bao nhiêu? cỡ mẫu? đồng hồ hay detector nào định nghĩa nó? Không tính được bằng script ở mọi lần chạy thì chưa phải metric dùng được.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Eval dataset và grader]]
- [[Accuracy-latency trade-offs với effort và fast mode]]
- [[Input và output guardrails cho ứng dụng Claude]]
- Nguồn: [CertSafari – 4.1 Evaluation metrics](https://www.certsafari.com/anthropic/claude-architect-professional/learn/latency-cost-safety-and-security-metrics)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
