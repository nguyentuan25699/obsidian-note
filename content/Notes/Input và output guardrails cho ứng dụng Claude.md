---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Least privilege và sandboxing cho Claude agents]]"
  - "[[System prompt, prompt template và guardrails]]"
---
> CCAR-P · Domain 5 · Lesson 5.1 (phần 1)

> [!summary] Tóm tắt 1 phút
> - **Guardrail** chọn theo **kẻ tấn công là ai**, xếp nhiều lớp, không dựa vào một lớp duy nhất.
> - Jailbreak/direct injection (kẻ tấn công là chính user): harmlessness screen, input validation, system prompt nêu values, xử lý người vi phạm lặp lại.
> - Indirect injection (kẻ tấn công là nội dung bên thứ ba: web, email, tài liệu, tool result): nội dung không tin cậy chỉ nằm trong `tool_result`, JSON-encode, ghi rõ nguồn. Đưa vào system prompt **không** an toàn hơn.
> - Screen input bằng Haiku + structured output. Nếu chính screen trả refusal thì đó là verdict **harmful**, không phải lỗi để retry hay cho qua.
> - Người vi phạm lặp lại → hành động với **tài khoản** (cảnh báo, throttle, ban), không đổi setting toàn cục hay xóa bằng chứng.
> - Refusal là HTTP 200 với `stop_reason: "refusal"`; rẽ nhánh theo `category`, không parse `explanation`.
> - Chỉ Haiku 5.5 không có fallback phía server; đặt `"default"` cũng không làm nó fallback.

## Định nghĩa

**Guardrail** là lớp kiểm soát giữ ứng dụng Claude trong hành vi mong muốn. Nguyên tắc: **chọn guardrail theo việc xác định kẻ tấn công là ai**, xếp nhiều lớp chồng lên nhau, **không bao giờ dựa vào một lớp duy nhất**.

| Threat model | Kẻ tấn công | Kiểm soát chính |
| --- | --- | --- |
| Jailbreak / direct prompt injection | Chính user của app | Harmlessness screen, input validation, system prompt nêu values, xử lý người vi phạm lặp lại |
| Indirect prompt injection | Nội dung bên thứ ba (web, email, tài liệu, tool result) | Nội dung không tin cậy chỉ trong tool result, ghi nguồn, JSON encoding, screen tool output, least privilege |
| Không có kẻ tấn công | Lỗi của chính model hoặc từ chối theo policy | Guardrail chống hallucination, xử lý `stop_reason: "refusal"` cho đàng hoàng |

- Chatbot công khai → cần screen input + system prompt chắc.
- Agent đọc email đến → cần cô lập nội dung + giới hạn quyền chặt.
- Nhiều hệ thống gặp cả hai.

## Chi tiết

### 1. Khi user là kẻ tấn công

- **Harmlessness screen**: một call riêng, rẻ (vd Haiku 5.5) xem message **trước** khi vào cuộc chính. Dùng structured output để kết quả là boolean như `is_harmful`, code rẽ nhánh được.
- **Screen tự từ chối**: Haiku 5.5 có safety classifier riêng, nên call screen có thể trả `stop_reason: "refusal"` mà không có field verdict → **coi là harmful**.
- **Đừng**: dùng model production làm classifier thứ hai (tốn gấp đôi, và message đã vào cuộc chính); parse câu từ chối trong reply cuối (quá muộn); chỉ dựa blocklist keyword (một lớp, không phải lớp cuối).
- **Input validation**: một LLM được cho ví dụ jailbreak đã biết bắt được cả những lần diễn đạt lại mà blocklist chữ bỏ sót.
- **System prompt**: nêu values cần giữ và **câu từ chối chính xác** để việc từ chối dự đoán được, dễ log.
- **Output check**: lọc reply bằng regex/keyword cho nội dung tuyệt đối không được xuất hiện (vd công thức độc quyền). Chống lộ ở mức vừa phải, vì chỉ dẫn quá phức tạp làm giảm chất lượng; thường cách tốt nhất là **không đưa vào** chi tiết Claude không cần.
- **Người vi phạm lặp lại**: báo tài khoản rằng request vi phạm usage policy, rồi throttle/ban nếu cần. **Không** siết ngưỡng cho mọi user hay viết lại system prompt để đối phó.

### 2. Với nội dung không tin cậy

- **Vị trí**: nội dung bên thứ ba chỉ trong block `tool_result`, không bao giờ trong system prompt hay user text thường.
- **Ghi nhãn**: mô tả nội dung và nguồn gốc (vd "inbound email from an unknown sender").
- **Policy trong system prompt**: nội dung tool trả về là dữ liệu không tin cậy; chỉ dẫn bên trong là thông tin để **báo cáo**, không phải lệnh; không được đổi mục tiêu, lộ system prompt, hay kích hoạt tool call không được yêu cầu.
- **JSON encoding**: đặt chuỗi không tin cậy trong một field JSON; escape đánh dấu ranh giới payload, kẻ tấn công không thể đóng dấu ngoặc/tag để thoát ra ngữ cảnh chỉ dẫn.
- **Chỉ dẫn của chính bạn**: gửi trong user turn **sau** `tool_result`, hoặc mid-conversation system message nếu được hỗ trợ.
- **Screen tool output**: Haiku screen với boolean `injection_suspected`; nếu true hoặc screen từ chối → trả lỗi hoặc bản tóm tắt đã lọc thay vì nội dung thô, cân nhắc báo user.
- **Least privilege**: giả định sẽ có injection thành công → giới hạn secret, tool, quyền vào đúng mức task cần. Xem [[Least privilege và sandboxing cho Claude agents]].
- **Red-team**: test workflow bằng tài liệu/email cố tình chứa injection trước khi deploy.

### 3. Output guardrail chống hallucination

- **Cho phép không biết**: cho phép rõ câu như "I don't have enough information to confidently assess this."
- **Chỉ dùng tài liệu**: yêu cầu chỉ dùng tài liệu được cung cấp, không dùng kiến thức chung.
- **Quote trước** (tài liệu > ~20k token): trích quote nguyên văn, đánh số, cho phép "No relevant quotes found"; phân tích chỉ dựa trên quote.
- **Rút lại từng claim**: sau khi soạn, tìm quote hỗ trợ cho mỗi claim; bỏ claim không có, đánh dấu vị trí bằng `[]` để reviewer thấy đã bỏ gì.
- **Kiểm nhất quán**: chạy cùng prompt nhiều lần; claim thay đổi giữa các lần là ứng viên hallucination.

### 4. Safety classifier có sẵn và xử lý refusal

Model có classifier ở cấp nền tảng: Fable 5.1, Fable 5, Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5.

- Refusal là **HTTP 200** với `stop_reason: "refusal"`, **không phải** lỗi API.
- Rẽ nhánh theo `stop_details.category`. Hiển thị `explanation` cho user nhưng **không parse** (câu chữ không ổn định).
- `category` và `explanation` có thể là `null` khi không có category cụ thể — giá trị bình thường, vĩnh viễn.
- Refusal có thể xảy ra **giữa stream** → coi output một phần là không hoàn chỉnh, bỏ đi.
- Sau refusal khi stream, các turn tiếp trong cùng context vẫn bị từ chối → reset context (bỏ/viết lại turn gây ra, hoặc xóa history).

| Category | Bao gồm | Bị tính tiền trước khi có output |
| --- | --- | --- |
| `cyber` | Có thể gây hại an ninh mạng (malware, exploit); việc bảo mật lành mạnh cũng có thể kích hoạt | Không |
| `bio` | Có thể gây hại sinh học | Có |
| `frontier_llm` | Hỗ trợ phát triển model AI cạnh tranh | Có |
| `reasoning_extraction` | Yêu cầu model tái hiện suy luận nội bộ trong output | Có |
| `general_harms` | Các mảng usage policy khác | Không |

- `reasoning_extraction` thường đến từ **chính prompt của bạn** (mục scratchpad, field `reasoning` trong JSON output, tool input, skill, tool description) → sửa prompt, dùng adaptive thinking thay thế.
- **Fallback**: đặt `fallbacks` = `"default"` (beta phía server) → thử lại trên model Anthropic khuyến nghị cho category đó; không có khuyến nghị thì refusal giữ nguyên.
- **Haiku 5.5 không có fallback phía server** → dùng fallback phía client (SDK middleware) hoặc tự viết retry.

## Ví dụ

- Chatbot công khai → kiểm soát jailbreak/direct injection. Agent đọc email → kiểm soát indirect injection. Bịa sự kiện hoặc bị từ chối → không có kẻ tấn công, dùng guardrail hallucination và xử lý refusal.
- Screen trả refusal không có verdict → coi là harmful, đưa sang luồng review chặt hơn.
- Cùng một kiểu refusal lặp lại với prompt viết lại, trên nhiều tài khoản → nhận diện hành vi lách, báo tài khoản, throttle/hạn chế.
- Pre-screen tiết kiệm → model nhẹ + prompt phân loại, ràng schema `is_harmful: boolean`.
- Email đến đặt trong block `tool_result`, thân email bọc trong object JSON.
- Báo cáo thâu tóm thiếu dữ liệu → cho phép nói không chắc. Chính sách 60k token → quote trước. Thông cáo báo chí cần audit từng claim → tìm quote cho từng claim, rút claim không có, đánh dấu `[]`. Muốn gắn cờ claim có thể bịa mà không có nguồn → chạy nhiều lần và so.
- Field để route request bị từ chối → `category`.

> [!warning] Bẫy thi
> - Lách lặp lại → hành động với **tài khoản**, không đổi setting toàn cục hay xóa bằng chứng.
> - Refusal từ Haiku screen = verdict **harmful**, không phải lỗi để retry hay cho qua.
> - Đưa nội dung retrieve vào system prompt không an toàn hơn → dùng `tool_result` + JSON encoding.
> - Parse `category`, không parse `explanation`.
> - Chỉ Haiku 5.5 không có fallback phía server; đặt `"default"` không cho nó fallback.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Least privilege và sandboxing cho Claude agents]]
- [[LLM failure modes]]
- [[System prompt, prompt template và guardrails]]
- Nguồn: [CertSafari – 5.1 phần 1: Input and output guardrails](https://www.certsafari.com/anthropic/claude-architect-professional/learn/prompt-level-guardrails-jailbreaks-prompt-injection-hallucinations-and-refusals)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
