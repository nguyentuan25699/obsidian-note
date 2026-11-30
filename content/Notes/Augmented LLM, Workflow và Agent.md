---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Task decomposition patterns]]"
  - "[[Agentic Coding]]"
---
> CCAR-P · Domain 1 · Lesson 1.3

> [!summary] Tóm tắt 1 phút
> - **Augmented LLM**: một model call có thêm retrieval, tools, memory. Đây là "viên gạch" của mọi pattern; pattern chỉ là cách nối các viên gạch.
> - **Workflow**: LLM và tool chạy theo code path định sẵn. **Agent**: model tự quyết bước tiếp theo lúc chạy, dựa trên kết quả tool.
> - Câu hỏi phân biệt duy nhất: **ai quyết bước tiếp theo?** Code → workflow; model → agent. Có tool hay có nhiều call chưa đủ để gọi là agent.
> - Mặc định là **một call đã tối ưu** (retrieval + example). Chỉ thêm workflow hoặc agent khi đo được là một call chưa đủ; "agent tốt hơn nên mặc định dùng agent" là sai.
> - Các workflow pattern: prompt chaining (thêm gate bằng code giữa các bước), routing (chia theo loại input), sectioning (các việc **khác nhau** chạy song song), voting (**cùng một** việc chạy nhiều lần). Hai check khác nhau chạy song song là sectioning, không phải voting.
> - Orchestrator-workers chỉ dùng khi subtask **chỉ quyết được lúc chạy**, theo từng input; subtask biết trước thì dùng sectioning.
> - Evaluator-optimizer cần tiêu chí rõ và vòng sửa cải thiện đo được. Check theo rule (JSON hợp lệ, giới hạn ký tự) là programmatic gate, không phải evaluator-optimizer.

## Định nghĩa

- **Augmented LLM**: một model call được mở rộng bằng **retrieval, tools, memory**. Claude tự viết search query, tự chọn tool, tự quyết giữ thông tin gì. Đây là "viên gạch" của mọi pattern; pattern chỉ là cách nối các viên gạch, không thay thế nó.
- **Workflow**: LLM và tool chạy theo **code path định sẵn**.
- **Agent**: **model tự quyết** bước tiếp theo lúc chạy, dựa trên kết quả tool.

Câu hỏi phân biệt duy nhất: **ai quyết định bước tiếp theo?** Code → workflow. Model → agent.

## Chi tiết

### 1. Workflow vs Agent

| Thuộc tính | Workflow | Agent |
| --- | --- | --- |
| Ai quyết bước tiếp | Code path định sẵn | Model, lúc chạy |
| Độ dự đoán | Cao với task rõ ràng | Thấp hơn; số turn thay đổi |
| Cost và rủi ro | Giới hạn bởi các call bạn viết | Cao hơn; lỗi có thể cộng dồn |
| Hợp khi | Biết trước các bước | Không đoán trước được các bước |

- Có dùng tool hay gọi LLM nhiều lần **không tự biến hệ thống thành agent**.
- Agent loop (Agent SDK): Claude đánh giá trạng thái, xin gọi tool, SDK chạy, kết quả quay lại, dừng khi Claude trả lời không có tool call.
- Agent **thường** có **stopping condition** (vd số vòng tối đa); cần test kỹ trong sandbox, có guardrails, và đủ tin vào quyết định của model.
- Capability phải hợp use case (bot support cần tra đơn hàng, không cần web crawler). Mỗi capability cần interface rõ ràng, có tài liệu.

### 2. Bắt đầu đơn giản

- Mặc định: thiết kế đơn giản nhất chạy được, thường là **một call đã tối ưu** với retrieval + in-context examples.
- Model hiện nay tự suy luận nhiều bước trong một call, nên pipeline bắt chước suy luận đó có thể chẳng thêm gì.
- Mỗi tầng thêm vào = thêm latency, token, điểm hỏng.
- Thêm **workflow** khi một call đo được là thiếu. Thêm **agent** chỉ khi cần model tự ra quyết định.
- Framework (kể cả Agent SDK) có thể che prompt/response, khó debug. Nhiều pattern chỉ vài dòng gọi API trực tiếp. Dùng framework thì phải hiểu nó làm gì bên dưới.

### 3. Các pattern workflow

- **Prompt chaining**: chuỗi bước cố định, mỗi call xử lý output của call trước. Đổi latency lấy accuracy (mỗi call là việc dễ hơn). **Gate** = kiểm tra bằng code giữa các bước (độ dài, schema, field bắt buộc), không phải LLM phán.
- **Routing**: phân loại input rồi gửi đến prompt/tool/process chuyên biệt. Giải quyết việc một prompt tối ưu cho loại input này lại làm hỏng loại khác. Category phải rõ và phân loại phải chính xác. Có thể gửi câu dễ cho model rẻ, câu khó cho model mạnh.
- **Parallelization**:
    - **Sectioning**: các subtask **khác nhau, độc lập** chạy song song (vd check lỗ hổng + check license cùng một đoạn code; guardrail tách thành call riêng).
    - **Voting**: **cùng một task** chạy nhiều lần để có nhiều kết quả (vd nhiều reviewer, flag nếu bất kỳ ai thấy lỗi).
- **Orchestrator-workers**: một LLM trung tâm chia việc, giao cho worker, tổng hợp. Đặc trưng: **subtask được quyết định lúc chạy** theo input. Tránh dùng cho task đơn giản một output, khi latency quan trọng, hoặc subtask dự đoán được (dùng parallelization). Khi worker thành agent đầy đủ có context riêng → đó là multi-agent system.
- **Evaluator-optimizer**: generator tạo → evaluator chấm theo tiêu chí → lặp đến khi đạt. Cần 2 điều kiện: **tiêu chí rõ** và **vòng sửa cải thiện đo được**.
    - Phẩm chất cần phán đoán (tone, sắc thái, đầy đủ) → **LLM evaluator**.
    - Kiểm tra theo rule (JSON hợp lệ, giới hạn ký tự) → **programmatic gate**, không cần LLM thứ hai.
    - Dừng loop bằng **điều kiện đạt (pass condition)**, không để chạy không giới hạn; mỗi vòng thêm call.
    - Hai điều kiện để pattern này hợp: feedback cải thiện kết quả một cách đo được, và một LLM có khả năng đưa ra feedback đó.

### 4. Bảng chọn pattern

| Nếu task… | Dùng |
| --- | --- |
| Một call làm tốt | Single augmented LLM call |
| Chia được thành bước tuần tự cố định | Prompt chaining (+ gates) |
| Có các loại input khác hẳn nhau | Routing |
| Có các phần độc lập | Parallelization – sectioning |
| Cần nhiều lần thử để chắc chắn | Parallelization – voting |
| Subtask phải chọn theo input | Orchestrator-workers |
| Tiêu chí rõ, có feedback thì tốt lên | Evaluator-optimizer |
| Mở, bước không đoán trước | Agent (có stopping condition) |

## Ví dụ

- (Suy luận từ bài, bài không nhắc HR) Trợ lý HR → trước khi chọn pattern, cho call duy nhất một **retrieval tool có interface rõ, có tài liệu tốt**.
- Quy trình invoice bước cố định → workflow (chaining), code giữ thứ tự.
- Copy đa ngôn ngữ có giới hạn ký tự → chaining + programmatic gate.
- Ticket support 3 loại → routing.
- Check lỗ hổng và license đồng thời → sectioning.
- Pipeline luôn chạy cùng 5 review prompt → sectioning, **không phải** orchestrator-workers (subtask cố định).
- Tiêu đề sản phẩm phải là JSON hợp lệ dưới 60 ký tự → programmatic check.
- (Áp nguyên tắc) Bản sửa không tốt hơn bản đầu một cách đo được → evaluator-optimizer không hợp.

> [!warning] Bẫy thi
> - "Agent tốt hơn workflow nên mặc định dùng agent" → sai.
> - "Có nhiều subtask thì cần orchestrator-workers" → sai nếu subtask biết trước; dùng sectioning.
> - "Có bước kiểm chất lượng là evaluator-optimizer" → sai; check theo rule là programmatic gate.
> - "Hai check khác nhau chạy song song là voting" → sai; đó là **sectioning**. Voting = lặp lại **cùng** task.
> - "Có tool/nhiều call là agent" → sai; model phải tự điều khiển quy trình.

> [!tip] Tín hiệu trong đề
> Đề nhấn mạnh "subtask phụ thuộc vào input cụ thể" → orchestrator-workers. Subtask cố định → chaining hoặc parallelization.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Task decomposition patterns]]
- [[Multi-agent design và subagent]]
- [[Agent loop và feedback loop]]
- Nguồn: [CertSafari – 1.3 Workflow, agent and augmented LLM patterns](https://www.certsafari.com/anthropic/claude-architect-professional/learn/augmented-llm-workflows-or-agents-choosing-the-base-pattern)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
