---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[LLM failure modes]]"
  - "[[Capability bloat trong tool configuration]]"
---
> CCAR-P · Domain 4 · Lesson 4.4

> [!summary] Tóm tắt 1 phút
> - Output tệ chỉ là **triệu chứng**: gọi tên **tầng** gây ra trước khi sửa, vì sửa sai tầng thì nguyên nhân vẫn còn. Dạng nên dùng: bảng triệu chứng → nguyên nhân khả dĩ → cách sửa.
> - 4 tầng: **grounding** (nói điều input không hỗ trợ), **prompt** (làm đúng chỉ dẫn nhưng chỉ dẫn sai ý), **tools** (mô tả/schema bắt model đoán), **model** (sai cỡ với task).
> - Hallucination, nhất là con số trong RAG: giới hạn vào tài liệu, quote trước, cho phép "không biết", chạy lặp, cite-or-retract.
> - JSON đổi key hoặc cấu trúc trên input sạch là **prompt thiếu quy định**, không phải hallucination.
> - Tool misuse: viết lại mô tả theo "khi nào dùng", dùng `strict: true` và `input_examples`; không đặt chỉ dẫn trong `tool_result`.
> - Chất lượng giảm: đừng nhảy ngay lên model lớn; trả effort về trước, rồi lên **một** tier ở effort mặc định. Câu trả lời đơn giản mà chậm, đắt = model quá cỡ.
> - Rate limit làm request **thất bại**, không làm output đổi hình dạng.

## Định nghĩa

**Symptom-to-layer diagnosis**: output tệ chỉ là **triệu chứng**. Phải gọi tên **tầng** gây ra nó trước khi chọn cách sửa; sửa sai tầng thì nguyên nhân thật vẫn còn.

Bốn tầng lỗi:

- **Grounding**: model nói điều mà input không hỗ trợ (hallucination).
- **Prompt**: model làm đúng chỉ dẫn, nhưng chỉ dẫn không đúng ý người viết.
- **Tools**: mô tả/schema khiến model phải đoán gọi tool nào hoặc gọi thế nào.
- **Model**: model sai cỡ với task, quá yếu hoặc đắt hơn cần.

Dạng chẩn đoán khuyên dùng: bảng **triệu chứng → nguyên nhân khả dĩ → cách sửa**.

## Chi tiết

### 1. Hallucination (tầng grounding)

- Output sai sự thật hoặc mâu thuẫn context; thường trôi chảy, thuyết phục → xác nhận bằng check **không phụ thuộc cách câu trả lời đọc lên**.
- Ba cách xác nhận:
    1. Cho Claude trích **quote nguyên văn** trước task; claim không có quote là đáng nghi.
    2. Chạy cùng prompt nhiều lần; sự kiện thay đổi giữa các lần nhiều khả năng là **sinh ra**, không phải lấy từ nguồn.
    3. **Cite-or-retract**: với mỗi claim, tìm quote hỗ trợ, xóa claim không có; đánh dấu bằng `[]` để reviewer thấy.
- Hỗ trợ debug: bật thinking `display: "summarized"`, đọc suy luận tóm tắt để tìm giả định sai.

| Nguyên nhân | Cách sửa |
| --- | --- |
| Thiếu grounding | Bắt quote trước; chỉ dùng tài liệu được cung cấp, không dùng kiến thức chung |
| Bị ép phải trả lời | Cho phép rõ ràng nói không chắc / "I don't have enough information" |
| Claim không có căn cứ lẫn với claim có căn cứ | Thêm bước cite-or-retract |

Quy tắc thi: chỉ dẫn đẩy model sang kiến thức chung, hoặc đòi luôn phải có câu trả lời cụ thể, **gây ra** hallucination chứ không chữa.

### 2. Prompt failure

- Output làm theo chỉ dẫn nhưng vẫn không như mong muốn; không bịa gì, không tool nào lỗi.
- **Phép thử**: đưa prompt cho đồng nghiệp ít context đọc. Họ hiểu sai thì Claude cũng sẽ hiểu sai.
- **Output format thiếu quy định**: key hay nesting thay đổi dù input sạch và ổn định → prompt không ghim cấu trúc. Sửa: liệt kê chính xác field và nesting, kèm response mẫu; few-shot trong `<example>`.
- **Rule trơn**: chỉ dẫn không có lý do bị áp quá rộng → thêm lý do (vd output được text-to-speech đọc to, thay vì chỉ "NEVER use ellipses").
- **Text cũ hoặc mâu thuẫn**: audit ví dụ có dòng mâu thuẫn ("xác nhận trước mọi refund" vs "xử lý ngay mọi refund đủ điều kiện"), áp dụng quá chữ ("investigate fully" ép 4 tool call cho ticket hỏi tình trạng gói hàng), "verify twice" làm tăng cost/ticket. Model mới làm theo quá chữ thì tốn tiền; text cũ/mâu thuẫn thì mất accuracy. Bỏ mâu thuẫn là phục hồi accuracy.

### 3. Tool misuse

Agent có thể gọi sai tool, sai tham số, gọi quá ít, hoặc xử lý sai response.

| Triệu chứng | Nguyên nhân khả dĩ | Cách sửa |
| --- | --- | --- |
| Gọi tool A khi cần B | Mô tả mơ hồ | Làm sắc mô tả; phân biệt theo **khi nào** dùng mỗi tool |
| Không bao giờ gọi tool của bạn | Trùng tên hoặc schema quá chung | Kiểm tên trùng; thêm `input_examples` |
| Sai kiểu tham số | Model đoán vì schema mơ hồ | `strict: true` (tập hỗ trợ) hoặc `input_examples` |
| Tham số không có trong schema | Sinh thừa khi không strict | Thêm `strict: true` |
| Giá trị ngoài enum | Thiếu strict hoặc enum quá lớn | Thu nhỏ enum hoặc thêm `input_examples` |
| Không chịu làm theo tool result, hoặc hỏi user xác nhận | Chỉ dẫn nằm trong nội dung `tool_result` | Chuyển chỉ dẫn sang user turn sau `tool_result`; result chỉ chứa data |

- Tool trùng → chọn sai; prefix theo service (vd `asana_search`, `jira_search`) giúp tách.
- Từ chối làm theo tool result **không phải lỗi model**: Claude coi chỉ dẫn trong tool result là nội dung có thể không tin cậy.

### 4. Model mismatch

Viết lại prompt hay tool không chữa được khoảng cách năng lực–task. Có hai chiều:

- **Over-provisioned**: đúng nhưng chậm và đắt (vd câu hỏi template volume cao chạy model frontier) → đánh giá tier nhanh nhất, rẻ nhất (Haiku 5.5 cho việc volume cao, nhạy latency, output kiểm tra được).
- **Under-provisioned**: chất lượng không đạt dù prompt và tool rõ ràng:
    1. Kiểm **effort** trước; nếu đã bị hạ thì trả về.
    2. Không được thì thử tier kế tiếp ở effort mặc định.
- Thứ tự tier: Haiku 5.5 → Sonnet 5.5 → Opus 5.5 → Fable 5.1. So bằng **cost per completed task**.
- Test trước khi đổi: benchmark từ prompt và data của bạn, chạy head-to-head với baseline.
- **Regression sau khi đổi model** có thể do prompt/request code viết cho model cũ (vd `budget_tokens` trả 400 trên Opus 5) → audit trước khi kết luận model yếu.
- Số liệu: Fable 5.1 ngang Opus 5.5 trong nhiễu nhưng tốn khoảng 5x mỗi task giải được → chỉ nâng khi có khoảng cách năng lực được chứng minh.

## Ví dụ

- Gọi `search_orders` thay vì `lookup_order` → viết lại cả hai mô tả để nói **khi nào** dùng mỗi cái.
- JSON thay đổi cấu trúc trên input sạch → prompt không ghim cấu trúc (không phải hallucination, không phải rate limit).
- 4 tool call cho "gói hàng của tôi đâu?" → prompt bị áp quá chữ, không phải mô tả tool.
- Chất lượng giảm sau khi hạ effort trên Sonnet 5.5 → trả effort về mặc định và chạy lại eval.
- Câu trả lời đơn giản mà chậm và đắt → model quá lớn, đánh giá Haiku 5.5 so với baseline.

> [!warning] Bẫy thi
> - Con số hallucinate trong RAG: không để model lấp bằng kiến thức chung; giới hạn vào tài liệu, bắt quote, cho phép "không biết".
> - JSON key thay đổi = prompt thiếu quy định, không phải hallucination.
> - Chất lượng giảm: đừng nhảy ngay lên model lớn; trả effort trước, rồi lên **một** tier ở effort mặc định.
> - Trả lời đơn giản mà chậm, đắt: model quá cỡ, không phải cần thêm guardrail hay prompt dài hơn.
> - Rate limit gây request **thất bại**, không gây output **khác hình dạng**.
> - Nguyên tắc chung: **chẩn đoán tầng trước, sửa đúng tầng đó.**

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[LLM failure modes]]
- [[System prompt, prompt template và guardrails]]
- [[Capability bloat trong tool configuration]]
- [[Chọn Claude model và cost per solved task]]
- Nguồn: [CertSafari – 4.4 Diagnosing Claude system failures](https://www.certsafari.com/anthropic/claude-architect-professional/learn/diagnosing-prompt-failures-tool-misuse-and-model-mismatch)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
