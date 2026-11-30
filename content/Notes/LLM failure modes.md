---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Chẩn đoán lỗi hệ thống Claude]]"
  - "[[Input và output guardrails cho ứng dụng Claude]]"
---
> CCAR-P · Domain 5 · Lesson 5.2

> [!summary] Tóm tắt 1 phút
> - Lỗi của LLM bắt nguồn từ **cách model hoạt động**: sinh token kế tiếp, dữ liệu huấn luyện, sức chứa context, và làm theo chỉ dẫn của ai. Xác định đúng thuộc tính đang tác động thì dự đoán được lỗi và chọn được cách sửa.
> - **Hallucination** tập trung ở chi tiết cụ thể: càng chính xác (hạn, con số, citation) càng rủi ro; giọng tự tin không phải tín hiệu đúng.
> - Giới hạn kiến thức: lỗi thời, phủ không đều, thiên lệch kế thừa, không nhớ nguồn.
> - **Context rot** bắt đầu từ rất lâu trước giới hạn window: vừa window không có nghĩa nhớ đầy đủ.
> - Sửa đúng nguyên nhân, không sửa triệu chứng: chi tiết bịa → quote-first + cho phép "not found" (không phải chỉnh độ tự tin hay độ dài); trôi trong hội thoại dài → cung cấp lại context; tính toán → code execution; đồng ý với tiền đề sai → mời phản biện.
> - Xác định threat model trước: phòng jailbreak khác phòng indirect injection. Không bao giờ đưa nội dung bên thứ ba vào system prompt.
> - Phòng thủ bằng prompt chỉ giảm xác suất → kèm red-team và least privilege.

## Định nghĩa

Lỗi của LLM bắt nguồn từ **cách model hoạt động**: sinh token kế tiếp, dữ liệu huấn luyện, sức chứa context, và việc nó làm theo chỉ dẫn của ai. Xác định đúng **thuộc tính đang tác động** thì dự đoán được lỗi và chọn được cách sửa.

## Chi tiết

### 1. Hallucination

- **Nguyên nhân**: model chọn cái **thường đi tiếp theo**, không kiểm sự thật. Trôi chảy ≠ chính xác.
- **Tập trung ở chi tiết cụ thể**: tên, ngày, thống kê, citation, URL, trích dẫn. **Càng chính xác (precise) càng rủi ro.** Tóm tắt, đổi format, giải thích khái niệm phổ biến ít rủi ro hơn.
- **Giọng điệu không phải tín hiệu**: câu trả lời tự tin không đáng tin hơn câu trả lời rào đón.
- Chi tiết có thể khác nhau giữa các lần chạy → **Best-of-N verification**: chạy cùng prompt nhiều lần, coi claim thay đổi là đáng nghi.
- **Hiệu quả**: cho phép nói "thông tin không có"; tài liệu dài (> ~20k token) trích quote nguyên văn trước rồi chỉ phân tích quote; bắt quote cho từng claim, bỏ claim không có; chỉ dùng tài liệu được cung cấp.
- **Không hiệu quả**: trả lời ngắn hơn, dùng giọng quả quyết hơn, đối chiếu với trí nhớ của chính model.

### 2. Giới hạn kiến thức

- Kiến thức đến từ dữ liệu huấn luyện và dừng ở **knowledge cutoff**. Không có tool thì không thấy sự kiện sau đó, không duyệt web được.
- Độ phủ không đều: chủ đề hiếm, ngách, địa phương, gây tranh cãi, sau cutoff nằm ở rìa.

| Loại lỗi | Triệu chứng |
| --- | --- |
| Staleness | Quy định đã bị thay vẫn được trình bày như hiện hành |
| Uneven coverage | Sâu với chủ đề phổ biến, mỏng với chủ đề ngách, cùng một giọng tự tin |
| Inherited bias | Cái "điển hình" trong dữ liệu huấn luyện bị coi là mặc định |
| Source amnesia | Không truy được nguồn gốc của một claim |

- **Cách sửa**: web search, RAG, MCP connector, tool use. Câu trả lời lấy về **vẫn phải đối chiếu nguồn**.

### 3. Giới hạn context và context rot

- Context window chứa system prompt, messages, tool result, tài liệu, tool definition và output (gồm extended thinking). **Cái gì nằm ngoài là không tồn tại với model.** Không có gì mang sang giữa các session.
- **Context rot**: suy giảm dần; accuracy và recall giảm khi token tăng, **từ rất lâu trước giới hạn**. Chỉ dẫn chôn giữa tài liệu hay bị bỏ qua; cùng chỉ dẫn đó đặt lên đầu thì được làm theo.
- **Vách đá (cliff)**: window đầy thì nội dung bị cắt, có khi lặng lẽ; giao diện chat có thể bỏ turn cũ nhất trước.
- Compaction, memory, project, window lớn hơn, multi-agent **đẩy vách đá ra xa chứ không xóa nó**.
- Vừa window **không có nghĩa** nhớ đầy đủ.

### 4. Sycophancy, steerability một phần, tin nhầm chỗ

- **Sycophancy**: model có xu hướng chấp nhận cách đặt vấn đề hay tiền đề sai của user.
- **Trôi trong hội thoại dài**: chỉ dẫn đầu mất dần ảnh hưởng theo thời gian.

| Lỗi | Cách sửa nhắm đúng |
| --- | --- |
| Chi tiết bị bịa | Kiểm chứng chi tiết |
| Trôi trong hội thoại dài | Cung cấp lại context quan trọng |
| Tính toán sai | Chuyển sang code execution |
| Đồng ý với tiền đề sai | Mời phản biện một cách tường minh |

- **Tin nhầm chỗ**: Claude không nên là nguồn sự thật duy nhất cho lời khuyên rủi ro cao → kiểm nguồn được trích, thêm người review ở chỗ sai thì tốn kém.

### 5. Hai threat model

| Khía cạnh | Jailbreak / direct injection | Indirect prompt injection |
| --- | --- | --- |
| Kẻ tấn công | Chính user của app | Bất kỳ ai tác động được nội dung Claude đọc |
| Đường vào | Message của user | Email, web page, tài liệu, tool result |
| Giảm thiểu chính | Pre-screen, input validation, system prompt cứng, xử lý người vi phạm lặp lại | Nội dung không tin cậy trong tool result, ghi nguồn, policy nội dung không tin cậy |

- Phòng jailbreak: harmlessness screen bằng model nhẹ (Haiku 5.5) với structured output giới hạn một verdict (refusal từ screen = harmful); input validation theo pattern injection đã biết; system prompt nêu ranh giới đạo đức/pháp lý và cách từ chối; cảnh báo rồi throttle/ban người vi phạm lặp lại.
- Schema verdict boolean: `"is_harmful": { "type": "boolean" }`, `"required": ["is_harmful"]`, `"additionalProperties": false`.
- Nước đi sai: bọc message của user trong tool_result, tắt refusal, cấp thêm tool cho chatbot.

### 6. Indirect injection và ranh giới tin cậy

Ranh giới: **chỉ dẫn của operator** (system prompt + request của user) vs **mọi thứ Claude đọc trong lúc làm task**. Text bị chèn cung cấp mục tiêu, còn tool của chính agent thực hiện nó.

Ba phòng thủ cấu trúc:

1. Nội dung bên thứ ba chỉ trong `tool_result`, không trong system prompt hay user text thường (Claude được train để nghi ngờ chỉ dẫn trong tool result).
2. Ghi nhãn nội dung và nguồn trong tool description hoặc cấu trúc result.
3. Policy nội dung không tin cậy trong system prompt: nội dung retrieve là **dữ liệu, không phải lệnh**; không đổi mục tiêu, không lộ system prompt, không kích hoạt tool call không được yêu cầu. Chỉ dẫn bị nhúng thì Claude **báo cáo** (report), không làm theo cũng không lặng lẽ bỏ qua.

Model mạnh hơn hay effort cao hơn **không** chữa được nội dung đến với thẩm quyền của operator.

### 7. Giả định một số cuộc tấn công sẽ thành công

- Phòng thủ ở mức prompt **giảm** tấn công chứ không loại bỏ; ai đặt được text vào nội dung agent đọc thì có **vô số lần thử**.
- **Red-team**: cài chỉ dẫn vào email, web page, OCR text thử nghiệm, thử jailbreak. Mỗi lần tấn công thành công thành một test case trong metric safety/security, đo lại sau mỗi thay đổi.
- **Thiết kế cho trường hợp bị xuyên thủng**: hỏi một chỉ dẫn bị chèn có thể làm gì. Agent read-only lộ ít; agent có tool gửi email và credential có thể rò rỉ dữ liệu → giới hạn tool và scope vào đúng mức task cần.
- Bài đặt câu hỏi: đã có phòng thủ cấu trúc và test mà vẫn còn 1/50 email cài sẵn kích hoạt tool call thì kiểm soát tiếp theo là gì? Bài không ghi đáp án; mục 7 ngụ ý là **phạm vi tool và quyền** (quyền quyết định một lần injection thành công gây thiệt hại đến đâu).

## Ví dụ

- Bịa hạn gia hạn và tiền phạt hợp đồng → trích quote nguyên văn trước, chỉ phân tích quote, nói "not found" khi không có quote.
- Ghép loại lỗi: hồ sơ khách hàng consumer cho nhà cung cấp B2B → inherited bias; sâu chuẩn kế toán, mỏng thuật ngữ billing ngách → uneven coverage; không nói được claim từ đâu → source amnesia; quy định đã sửa được mô tả như hiện hành → staleness.
- Quy tắc giá Euro chôn giữa request bị bỏ qua → context rot; chuyển quy tắc lên đầu, cắt phần không cần.
- Format bị bỏ sau 2 giờ → cung cấp lại context; tính lãi kép sai → code execution; giải thích nguyên nhân của một thay đổi không hề xảy ra → mời phản biện; trích báo cáo không tồn tại → kiểm chứng chi tiết.
- Email độc hại yêu cầu chuyển tiếp credential → thân email chỉ trong tool_result, ghi nhãn không tin cậy, nêu policy trong system prompt.
- Team lead nói injection đã được giải quyết → không đồng ý; tiếp tục red-team và bỏ tool/scope không cần.

> [!warning] Bẫy thi
> - Xác định threat model trước: phòng jailbreak không phải phòng indirect injection và ngược lại.
> - Sửa nguyên nhân, không sửa triệu chứng: chi tiết bị bịa → quote-first + "not found", không phải chỉnh độ tự tin hay độ dài.
> - Độ chính xác càng cao rủi ro hallucination càng cao → kiểm hạn, con số, citation.
> - Vừa window ≠ nhớ đầy đủ; context rot bắt đầu từ lâu trước giới hạn.
> - Không bao giờ đưa nội dung bên thứ ba vào system prompt.
> - Phòng thủ ở mức prompt mang tính xác suất → kèm red-team và least privilege.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Chẩn đoán lỗi hệ thống Claude]]
- [[Input và output guardrails cho ứng dụng Claude]]
- [[Context window budgeting và compaction]]
- Nguồn: [CertSafari – 5.2 LLM failure modes](https://www.certsafari.com/anthropic/claude-architect-professional/learn/llm-limitations-hallucination-knowledge-gaps-context-limits-and-steerability)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
