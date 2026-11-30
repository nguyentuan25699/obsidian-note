---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Few-shot và Chain-of-thought prompting]]"
  - "[[Input và output guardrails cho ứng dụng Claude]]"
---
> CCAR-P · Domain 2 · Lesson 2.2 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **System prompt role-first**: đặt vai trò trước (Claude là ai, để làm gì), rồi mới tới rule, scenario, output format. Trong Messages API nó nằm ở tham số `system`, tách khỏi `messages`.
> - Rule nên kèm lý do; rule "NEVER" trơn không phải cách ràng buộc mạnh nhất.
> - **Prompt template** = phần cố định (role, rule) + slot biến có tag (câu hỏi user, dữ liệu retrieve). Prefill không còn được hỗ trợ từ Claude 4.6, nên ép format bằng instruction và example.
> - **Guardrail** chọn theo threat model. Jailbreak: screen input bằng **model nhẹ + structured output** (không dùng model lớn nhất hai lần), có câu từ chối cố định, xử lý người vi phạm lặp lại.
> - Nội dung bên thứ ba (tài liệu retrieve, web) đặt trong `tool_result` và coi là không tin cậy; không đặt trong system prompt. Chỉ dẫn của bạn gửi ở user turn sau, không nhét vào `tool_result`.
> - Hallucination: cho phép nói "không biết", quote trước với tài liệu dài, rút claim không có quote. Yêu cầu model "tự tin, đừng rào đón" là sai.
> - Chống lộ prompt **không miễn phí** (có thể giảm hiệu năng); cách tốt nhất là không đưa chi tiết không cần. Quyền cấp theo least privilege, không cấp rộng "cho đỡ hỏi".

## Định nghĩa

- **System prompt role-first**: việc chính của system prompt là đặt **vai trò** của Claude (là ai, để làm gì). Rule, scenario, output format xếp lên trên vai trò đó. Trong Messages API, system prompt nằm ở tham số **`system`**, tách khỏi mảng `messages`.
- **Prompt template**: prompt production gồm phần **cố định** (role, rule, hành vi mong muốn) và phần **biến** (câu hỏi user, dữ liệu retrieve) thay theo từng request.
- **Guardrail**: mọi biện pháp giữ Claude trong hành vi mong muốn khi input đẩy nó ra ngoài. Cách phòng thủ phụ thuộc threat model.

## Chi tiết

### Phần 1 – System prompt và template

**Role**

- Một câu role đã đổi được hành vi và tone; role giữ nhất quán qua nhiều turn (quan trọng cho bot support, trợ lý nội bộ).
- Chỉ một câu role cụ thể (sản phẩm, đối tượng, tone) đã tạo khác biệt; tài liệu gọi role prompt là cách dùng system prompt hiệu quả nhất. (Bài đưa "đặt role cụ thể" vào câu hỏi thi cho bot trả lời thiếu nhất quán nhưng không công bố đáp án.)

**Viết instruction**

- **Cụ thể** về format và ràng buộc; muốn sâu hơn thì phải yêu cầu rõ.
- Dùng **danh sách đánh số/bullet** khi thứ tự hoặc độ đầy đủ quan trọng; còn lại viết văn xuôi.
- **Nêu lý do cho mỗi rule.** Rule có lý do sẽ khái quát sang trường hợp liên quan. Ví dụ: nói "output sẽ đi vào text-to-speech" thì Claude tự tránh cả những ký tự khó đọc khác, không chỉ dấu "...".
- Rule tuyệt đối trơn kiểu "NEVER use ellipses" **kém hiệu quả hơn** rule kèm lý do.
- Bọc rule trong **XML tag mô tả** để chúng thành các khối policy riêng (vd `<investigate_before_answering>`: không đoán về code chưa mở, đọc file được nhắc tới trước).

**Thành phần của template**

- Role line: đặt hành vi, tone, domain.
- Slot biến có tag, vd `<user_query>{{USER_QUERY}}</user_query>`, cô lập input từng request.
- Rules, vd "Nếu không chắc, hỏi lại trước khi làm".
- **Scenario responses**: danh sách tình huống hay gặp kèm câu trả lời mong muốn; giữ bot "in character" và là guardrail có kịch bản (vd câu từ chối cố định cho IP được bảo vệ).
- Output format định nghĩa chính xác (JSON, XML hoặc template riêng).
- Examples: phù hợp use case thật, đủ đa dạng; bọc `<example>`, nhóm trong `<examples>`.
- Chatbot/knowledge base: thêm khối dữ liệu retrieve có tag (vd `<kb>`).
- Dùng **tên tag nhất quán, mô tả rõ** trên mọi prompt.

**Prefill** (điền sẵn đầu lượt Assistant) **không còn được hỗ trợ trên Claude 4.6 trở đi và Claude Mythos Preview** → kiểm soát format bằng instruction và example.

### Phần 2 – Guardrails

| | Direct jailbreak / prompt injection | Indirect prompt injection |
| --- | --- | --- |
| Kẻ tấn công | Chính user của app | Bên thứ ba có nội dung mà Claude đọc |
| Đường vào | Input của user | Web page, email, tài liệu, OCR, tool result |
| Phòng thủ chính | Screen input, validate input, câu từ chối trong system prompt, xử lý người vi phạm lặp lại | Nội dung không tin cậy chỉ ở `tool_result`, policy rõ, JSON encode, least privilege, screen tool output |

**Khi user là kẻ tấn công**

- **Harmlessness screen**: chạy model nhẹ (vd Haiku) trên input trước khi vào cuộc chính.
- Ràng output của screen bằng **structured output** (`output_config` JSON schema), vd một boolean `is_harmful`, để code rẽ nhánh.
- Input validation lọc pattern injection đã biết; LLM screen có ví dụ jailbreak làm screen tổng quát.
- System prompt nhấn mạnh ranh giới đạo đức/pháp lý và **nói rõ cách từ chối** (vd khối `<values>` với câu từ chối chính xác).
- Cân nhắc throttle/ban user cố lách nhiều lần.

**Với nội dung không tin cậy**

- Đặt nội dung bên thứ ba **chỉ trong `tool_result`**, không bao giờ trong system prompt hay user text thường. Claude được train để nghi ngờ instruction ở đó.
- Ghi rõ nội dung là gì, đến từ đâu (trong tool description hoặc result).
- System prompt có policy: nội dung tool trả về là **dữ liệu không tin cậy**; instruction bên trong là thông tin để báo cáo, không phải lệnh; không được đổi mục tiêu, lộ system prompt, hay gọi tool không được yêu cầu.
- **JSON-encode** chuỗi không tin cậy để dấu ngoặc/tag không phá cấu trúc.
- **Không để instruction của chính bạn trong tool result**: gửi trong user turn sau `tool_result` (hoặc mid-conversation system message trên model hỗ trợ).
- **Least privilege**: không đưa secret không cần, sandbox tool, scope quyền hẹp để injection thành công cũng ít hại.
- Screen tool output bằng Haiku classifier: chạy tool → phân loại output thô (JSON schema) → check `injection_suspected` → sạch thì trả nội dung, không thì trả lỗi/bản tóm tắt đã lọc.
- Red-team bằng tài liệu/email chứa injection trước khi deploy.

**Chống hallucination**

- **Cho phép nói "không biết"**, kèm câu chính xác (vd "I don't have enough information to confidently assess this"). Bước đơn giản này giảm mạnh thông tin sai.
- Tài liệu dài (> 20k token): **quote trước**, chỉ phân tích trên quote; không có thì nói "No relevant quotes found".
- Chỉ dùng tài liệu được cung cấp (hạn chế kiến thức ngoài).
- **Citation verification**: sau khi soạn, tìm quote hỗ trợ cho mỗi claim; bỏ claim không có, đánh dấu bằng `[]`.
- CoT để lộ lỗi logic; **Best-of-N** (chạy nhiều lần, kết quả lệch nhau = rủi ro); iterative refinement.

**Chống lộ prompt (prompt leak)**

- Không cách nào chắc chắn 100%.
- **Prompting chống lộ thêm độ phức tạp, có thể làm giảm chất lượng task** → chỉ dùng khi thật cần, và test lại.
- Cách khi cần: giữ context quan trọng trong system prompt, lặp instruction then chốt ở User turn, hậu xử lý output bằng regex/keyword filter, câu né cố định khi bị hỏi về instruction.
- Bỏ chi tiết độc quyền Claude không cần; audit prompt và output định kỳ.

## Ví dụ

| Kỹ thuật | Tác dụng |
| --- | --- |
| Section có XML tag | Giảm hiểu nhầm giữa instruction và data |
| Tag `<example>` | Claude phân biệt example với instruction |
| Liệt kê scenario | Giữ trợ lý theo role "in character" |
| Output format định nghĩa rõ | Claude theo đủ mọi yếu tố format |

> [!warning] Bẫy thi
> 1. Rule "NEVER" là cách ràng buộc mạnh nhất → sai, rule kèm lý do tốt hơn.
> 2. Prefill ép format trên mọi model → sai, không hỗ trợ từ Claude 4.6.
> 3. Pre-screen: dùng **model nhẹ + structured output**; không dùng model lớn nhất hai lần, không dựa mỗi câu từ chối trong system prompt.
> 4. Đặt instruction của mình trong `tool_result` → sai, gửi ở user turn sau.
> 5. Đặt tài liệu retrieve trong system prompt → sai, chúng thuộc `tool_result`.
> 6. Chống lộ prompt là miễn phí → sai, có thể giảm hiệu năng.
> 7. Cấp quyền rộng "cho đỡ hỏi" → sai, dùng least privilege.
> 8. Yêu cầu model tự tin, đừng rào đón → sai, phải cho phép thừa nhận không chắc và kiểm với nguồn.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Few-shot và Chain-of-thought prompting]]
- [[Input và output guardrails cho ứng dụng Claude]]
- [[LLM failure modes]]
- Nguồn: [CertSafari – 2.2 phần 1: System prompts and reusable templates](https://www.certsafari.com/anthropic/claude-architect-professional/learn/system-prompts-and-reusable-prompt-templates-for-claude) · [phần 2: Guardrails for Claude apps](https://www.certsafari.com/anthropic/claude-architect-professional/learn/guardrails-for-claude-apps-jailbreaks-prompt-injection-hallucinations-and-prompt-leaks)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
