---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Augmented LLM, Workflow và Agent]]"
  - "[[Business value pillars cho giải pháp Claude]]"
---
> CCAR-P · Domain 1 · Lesson 1.1

> [!summary] Tóm tắt 1 phút
> - **Process-first**: hiểu quy trình và tìm chỗ "đau" trước, chọn model và kiến trúc sau. 6 bước theo thứ tự: map process → chọn bước giao Claude → solution shape → build path → model tier → success criteria gắn business outcome.
> - Đáp án đúng thường chỉ **thay đúng bước đang hỏng**, không dựng lại cả quy trình quanh LLM.
> - Chatbot không phải "một task, một prompt, một điểm chất lượng": phải tách thành nhiều task (phân loại, tra cứu, trả lời…), mỗi task có prompt và eval riêng.
> - Solution shape: chọn **cái đơn giản nhất chạy được**, theo thứ tự augmented LLM → workflow → agent. Quy trình chạm nhiều hệ thống không tự động có nghĩa là cần agent.
> - Build path khác nhau ở **ai vận hành runtime**: Messages API (bạn tự viết loop), Agent SDK (loop chạy trong process của bạn), Managed Agents (Anthropic host). Agent SDK và Managed Agents không thay thế được cho nhau.
> - Model tier: Haiku rẻ và nhanh (hợp cả hội thoại nhanh khi ngân sách chặt), Sonnet dùng hằng ngày, Opus cho agentic phức tạp, Fable năng lực cao nhất. Muốn giảm chi phí thì chỉnh effort thường tốt hơn đổi model.
> - Success criteria: metric của từng task phải nối được với một business metric; không nối được thì là vanity metric.

## Định nghĩa

Thiết kế giải pháp Claude theo kiểu **process-first**: hiểu quy trình nghiệp vụ và tìm chỗ "đau" trước, rồi mới chọn model và kiến trúc. Claude chỉ nhận những bước mà nó thực sự giúp được, theo cách đơn giản nhất.

Thứ tự 6 bước:

1. Map process (vẽ lại quy trình hiện tại)
2. Quyết định bước nào giao cho Claude
3. Chọn solution shape
4. Chọn build path
5. Chọn model tier
6. Gắn success criteria với business outcome

## Chi tiết

### 1. Map process

- Bài toán thường đến dưới dạng **lời phàn nàn**, không phải spec: "ticket hay bị route sai", "queue tràn", "mất hàng giờ tóm tắt bằng tay".
- Hỏi: hiện tại làm thế nào, cái gì quyết định kết quả (vd SLA tier), đã có rule nào chưa.
- **Tìm chỗ automation hiện tại đang hỏng.** Mỗi lần người phải sửa tay là một chi phí đếm được, và là ứng viên để giao cho Claude.
- **Tách composite interaction thành task riêng.** Chatbot hỗ trợ thực ra gồm nhiều task: greeting, product information, conversation management, quote generation. Mỗi task có prompt và eval riêng. Không thể test "cả con chatbot" như một khối.

### 2. Khi nào nên (và không nên) dùng LLM

Dấu hiệu nên dùng LLM thay cho ML truyền thống (ví dụ phân loại ticket):

- Ít labelled data (vài chục ví dụ là đủ)
- Category thay đổi thường xuyên
- Input phi cấu trúc, hoặc class được định nghĩa bằng điều kiện thay vì ví dụ
- Cần giải thích được quyết định
- Đa ngôn ngữ mà không muốn mỗi ngôn ngữ một model

Với support chat: nhiều câu hỏi giống nhau, cần trực 24/7, cần chịu được đợt cao điểm mà không tuyển thêm người.

**Có thể không cần Claude**: bài toán classification ổn định, đủ nhãn, một ngôn ngữ, model truyền thống đã giải tốt.

**Giới hạn của LLM cần thiết kế né:**

- Output là chuỗi token "hợp lý nhất", không phải tra cứu đã kiểm chứng.
- Hallucination tập trung ở: citation trông như thật, con số/tên chính xác, sự kiện sau knowledge cutoff, dữ liệu riêng của công ty.
- Câu bịa trông trôi chảy y như câu đúng.
- Cách chữa: thêm retrieval, web search hoặc tool cho dữ liệu mới/nội bộ; thêm **gate** (người hoặc code) ở chỗ không tự kiểm được output.

### 3. Solution shape (từ đơn giản đến phức tạp)

| Shape | Là gì | Dùng khi |
| --- | --- | --- |
| Augmented LLM | Một model call + retrieval, tools, memory. RAG là shape này | Một call là giải xong (vd route ticket: trả về label + lý do) |
| Workflow | LLM và tool được điều phối qua code path định sẵn | Các bước cố định, biết trước |
| Agent | LLM tự quyết quy trình và cách dùng tool | Các bước phụ thuộc input, không biết trước (vd sửa code chạm số file không biết trước) |

Quy tắc: dùng shape đơn giản nhất chạy được; chỉ thêm độ phức tạp khi có bằng chứng. Agent đổi latency và cost lấy hiệu quả, nên mỗi bậc nâng lên phải tự chứng minh.

Xem chi tiết: [[Augmented LLM, Workflow và Agent]].

### 4. Build path

| Build path | Mức kiểm soát | Cho bạn gì |
| --- | --- | --- |
| Messages API (Client SDK) | Nhiều nhất | Tự viết agent loop, tự chạy tool và hạ tầng (hoặc dùng beta tool runner). Hợp workflow ngắn, dễ debug vì thấy rõ prompt/response |
| Agent SDK | Trung bình | Loop và tool execution chạy trong process của bạn. Có sẵn built-in tools của Claude Code, permissions, sessions, hooks, subagents |
| Managed Agents | Ít phải vận hành nhất | Anthropic host loop, tool execution và runtime. Hợp task chạy vài phút đến vài giờ. Có self-hosted sandbox cho yêu cầu compliance/data residency |
| Claude Code CLI | Không áp dụng | Giao diện terminal cho dev tương tác và việc một lần |

- **Artifacts** (trong app Claude) cho người không biết code tự làm app nội bộ đơn giản. Dành công sức kỹ sư cho quy trình cần tích hợp hệ thống.

### 5. Model tier

| Nhu cầu | Bắt đầu với | Workload điển hình |
| --- | --- | --- |
| Latency và giá thấp nhất | Haiku | Real-time, volume cao, sub-agent |
| Tốc độ và năng lực hằng ngày | Sonnet | Code, phân tích dữ liệu, viết nội dung, agentic tool use |
| Agentic phức tạp | Opus | Coding tự động nhiều giờ, refactor lớn, computer use |
| Năng lực cao nhất | Fable | Phiên agent hàng giờ, deep research nhiều bước |

- **Effort** là setting theo từng model, đổi độ sâu suy luận lấy latency/cost. Chỉnh effort thường là đòn bẩy tốt hơn đổi model.
- Hai chiến lược khởi đầu: **cost-first** (Haiku, chỉ nâng khi thấy thiếu năng lực cụ thể) hoặc **capability-first** (Opus, rồi hạ effort/hạ model khi tối ưu).
- Thiết kế trộn model rất phổ biến: tier rẻ cho bước bulk (routing), tier mạnh cho bước khó.

Xem thêm: [[Chọn Claude model và cost per solved task]].

### 6. Success criteria

- Phải **specific, measurable, achievable, relevant**. "Relevant" nghĩa là mỗi tiêu chí truy được về một business outcome mà tổ chức đang theo dõi.
- **Task criteria** đo việc của model (vd intent accuracy ≥ 95%, quote đúng 100%).
- **Business-impact criteria** đo thứ doanh nghiệp trả tiền.
- Mỗi task metric phải giải thích được nó đẩy business metric nào. Không giải thích được thì đó là **vanity metric**.
- Đặt target cùng team sở hữu quy trình, không chỉ với kỹ sư.

Benchmark bài học nêu:

- Support chat: deflection rate 70–80%, CSAT ≥ 4/5, average handling time thấp hơn người.
- Ticket routing: tăng 10–20% ticket xử lý/agent, escalation < 20%, giảm 10–15% cost/ticket. Escalation thấp là dấu hiệu route ban đầu chính xác.

## Ví dụ

- Chatbot bảo hiểm → tách thành greeting, product info, conversation management, quote generation, mỗi task một prompt + eval.
- Pipeline support chỉ sai ở bước route theo keyword → **chỉ thay bước routing**, giữ nguyên SLA lookup và bước post.
- Widget flash-sale (dưới 1 giây, ngân sách chặt, troubleshooting nhiều lượt) → Haiku trước, nâng khi chứng minh được thiếu.
- Refactor legacy nhiều giờ, ưu tiên đúng hơn rẻ → Opus.
- Model mặc định toàn công ty cho code, phân tích, soạn thảo → Sonnet.
- (Suy luận từ nguyên tắc của bài, bài không có đáp án cho ca này) Pilot đạt accuracy 97% nhưng cost/ticket không đổi → kiểm tra metric accuracy có thực sự nối với business outcome không. Bài khuyên báo cáo routing accuracy đặt cạnh escalation rate và cost/ticket mà nó nhằm giảm.

> [!warning] Bẫy thi
> 1. Coi chatbot là một task với một prompt và một điểm chất lượng → sai, phải tách task.
> 2. Quy trình chạm nhiều hệ thống thì cần agent tự động → sai, bắt đầu từ shape đơn giản nhất.
> 3. Managed Agents và Agent SDK thay thế được cho nhau → sai, khác ở **ai vận hành runtime**.
> 4. Hội thoại nhiều lượt thì phải Sonnet/Opus → sai, Haiku hợp với hội thoại nhanh, ngân sách chặt.
> 5. Dựng lại cả quy trình quanh LLM → đáp án đúng thường chỉ thay **đúng bước đau**.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Agent loop và feedback loop]]
- [[Business value pillars cho giải pháp Claude]]
- Nguồn: [CertSafari – 1.1 Translating business problems into Claude solutions](https://www.certsafari.com/anthropic/claude-architect-professional/learn/from-business-problem-to-claude-solution-design)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
