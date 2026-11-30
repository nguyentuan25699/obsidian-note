---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Business value pillars cho giải pháp Claude]]"
  - "[[Chọn Claude model và cost per solved task]]"
---
> CCAR-P · Domain 6 · Lesson 6.2

> [!summary] Tóm tắt 1 phút
> - **Khuyến nghị có bằng chứng và có giới hạn** gồm: **một** phương án + **cái giá** (cost, tốc độ, chất lượng, rủi ro) + **bằng chứng** từ eval của chính mình + **giới hạn** những gì có thể hỏng.
> - Số liệu của vendor chỉ cho biết **nên test gì**, không phải bằng chứng.
> - So model bằng cost per completed task, không bằng giá/token; tách free wins khỏi trade-off.
> - Mỗi bậc phức tạp (workflow, agent, multi-agent) phải gọi tên được cái giá. Agent song song không nhanh hơn: tốn 3–10x token, thường lâu hơn, mua độ kỹ.
> - Không có thiết kế "không rủi ro": phải nêu rủi ro còn lại có giới hạn. Nâng model là thay đổi hồ sơ rủi ro, kiểm lại giới hạn.
> - Extended thinking có budget trả 400 từ Claude 4.7 trở đi (kể cả Opus 4.8).
> - Managed Agents khác Agent SDK ở **ai vận hành hạ tầng**.

## Định nghĩa

**Evidence-backed, bounded recommendation** (khuyến nghị có bằng chứng và có giới hạn) gồm:

- **Một** phương án được khuyến nghị;
- **Cái giá** của nó về cost, tốc độ, chất lượng hoặc rủi ro;
- **Bằng chứng** từ eval của chính bạn trên workload của bạn;
- **Giới hạn** của những gì có thể hỏng.

Số liệu của vendor chỉ cho biết **nên test cái gì**, tự nó không phải bằng chứng.

## Chi tiết

### 1. Khuyến nghị model

- Gói 3 trục (capability, speed, cost) thành **một câu** có lý do và **điều kiện thoát**.
- **Cost-first**: bắt đầu model rẻ hơn (vd Haiku cho triage volume cao), chỉ nâng khi test chỉ ra thiếu năng lực cụ thể.
- **Capability-first**: bắt đầu model frontier (vd Opus) khi accuracy quan trọng hơn cost, rồi hạ effort hoặc hạ model khi đã tối ưu.
- **Effort là nút vặn đầu tiên**: cost quá cao → hạ effort và đo lại trước khi đổi model.
- **Fast mode** mua tốc độ bằng tiền: tới 2.5x tốc độ output với giá premium (Opus 5.5, Opus 5, Opus 4.8).

### 2. Cost per completed task, không phải giá/token

- So model bằng **cost per completed task** đo trên workload của bạn; model mạnh hơn có thể cần ít turn và ít thinking hơn nên rẻ hơn mỗi task, nhất là ở effort thấp.
- Tách **free wins** (không mất chất lượng, không cần xin duyệt) khỏi **trade-offs** (tiết kiệm bằng trí tuệ: chọn model, effort, output cap, session budget, đồng hồ elapsed-time, kiến trúc nhiều model).

| Đòn bẩy | Mất chất lượng? | Cách nói với stakeholder |
| --- | --- | --- |
| Prompt caching, cắt token | Không | Làm bất kể; tiết kiệm thuần |
| Batch (giảm 50%) | Không, nhưng chờ tới 24 giờ | Cho việc chờ được; không cho user trực tiếp |
| Workspace spend limit | Không | Trần chi tiêu tháng, không đổi chất lượng |
| Hạ effort | Có thể | Rẻ và nhanh hơn; trả lại effort nếu chất lượng giảm |
| Low effort, chạy lại ca lỗi ở high | Cùng pass rate trong test của Anthropic; cần verifier | Rẻ hơn khoảng 40% nếu output kiểm tự động được |
| Cho model thấy elapsed time | Mất vài điểm | Chạy nhanh hơn với cái giá chất lượng nhỏ, đã đo |
| Model nhỏ hơn | Có thể | Chỉ khi eval của ta cho thấy vẫn qua ngưỡng |

### 3. Cái giá của độ phức tạp

Thang độ phức tạp (mỗi bậc có cái giá gọi tên được):

1. **Single LLM call** + retrieval + example: rẻ nhất để chạy và debug; đủ cho nhiều app.
2. **Workflow**: LLM và tool qua code path định sẵn; dự đoán được với task rõ ràng.
3. **Agent**: model tự điều khiển quy trình và tool; linh hoạt hơn nhưng thêm latency, cost, kém dự đoán.
4. **Framework**: có thể che prompt và response, lỗi khó debug hơn.

Multi-agent: song song mua **độ rộng và độ kỹ, không mua tốc độ**; thường tốn **3–10x token**; tổng thời gian thường **dài hơn**; mỗi agent thêm điểm hỏng, prompt phải bảo trì, hành vi bất ngờ. Đôi khi prompt tốt hơn cho một agent cho kết quả ngang.

Biến thể nhiều model: ghép model rẻ với model frontier để đa số token tính giá thấp (executor xin advisor, hoặc orchestrator giao cho worker rẻ). Biện minh như một **nước đi về chi phí**, chỉ khi đo thấy có lời.

### 4. Bằng chứng từ eval của chính bạn

- Kết quả của vendor và của Anthropic là **định hướng, không phải bảo đảm** (vd claim Sonnet 5 + advisor đạt trong vòng 10% model top với 63% giá là lý do để test, không phải bằng chứng).
- Benchmark công khai **bão hòa** ở nhóm top (model frontier giải gần hết) → không còn phân biệt được.
- Dùng **custom eval** gồm bài toán lấy từ production, kể cả ca tool hiện tại thất bại, chấm theo tiêu chí team định nghĩa.
- Phương pháp theo thứ tự:
    1. Dựng benchmark riêng cho use case (eval set là bước quan trọng nhất).
    2. Chạy với prompt và data thật.
    3. So ứng viên về accuracy, chất lượng response, xử lý edge case.
    4. Cân hiệu năng với cost per completed task.
- Lên tier mạnh hơn chỉ khi eval cho thấy model hiện tại đang chật vật. Chạy head-to-head trên cùng harness còn giúp tách lỗi model khỏi lỗi setup.

### 5. Rủi ro còn lại: có giới hạn, không bao giờ bằng 0

Không bao giờ nói thiết kế "không có rủi ro". Gọi tên lỗi cụ thể, giới hạn mức độ, nói cách phát hiện. Bốn câu hỏi:

- **Untrusted content**: input nào đến từ ngoài ranh giới tin cậy?
- **Actions**: hệ thống ghi, sửa, xóa, gọi được gì?
- **Blast radius**: kết quả tệ nhất dựng được là gì?
- **Observability**: chuyện bất thường lộ ra nhanh đến đâu?

- Ví dụ: agent xử lý sự cố đọc log nội bộ và Slack, **chỉ viết** tài liệu và tin nhắn mới (không sửa, xóa, đổi quyền), log mọi hành động vào SIEM; tệ nhất là vài dòng log hơi nhạy cảm trong một kênh đã khóa → team chấp nhận hồ sơ "bounded write surface with full audit coverage".
- **Kiểm lại giới hạn khi có thay đổi**: nâng model (Opus 4 lên 4.5, không thêm tool, quyền hay prompt) làm đổi hành vi: ngay giữa sự cố, agent tự quyết nhờ một agent khác viết bản sửa production. Giới hạn chỉ giữ được vì bản sửa đi qua pull request có người review trước khi lên production. **Nâng model là thay đổi hồ sơ rủi ro.**
- Rủi ro chi phí giới hạn tương tự: session budget của Managed Agents chặn một run mất kiểm soát; workspace spend limit làm lưới an toàn. "Tháng tệ nhất không vượt workspace limit" duyệt được; "chi phí sẽ hợp lý" thì không.

### 6. Giải thích cơ chế cho kỹ sư

- **Compaction**: phía server, tự tóm tắt cả cuộc hội thoại khi window gần đầy, client không phải theo dõi. **Context editing**: client cấu hình, xóa nội dung cụ thể như tool result cũ. Không cái nào cần Batch API hay tier model cụ thể; kết hợp memory tool khi dữ kiện phải sống qua tóm tắt.
- **Chế độ thinking theo thế hệ model**:
    - **Extended thinking** (chế độ thủ công cũ có token budget): Claude **4.7 trở lên từ chối với 400**.
    - **Adaptive thinking**: chế độ **duy nhất** trên Claude 4.7 trở lên (gồm Opus 4.8); model tự quyết khi nào và bao nhiêu.
    - **Claude 4.5 trở về trước** (gồm Haiku 4.5): chỉ có extended thinking, không có adaptive.
    - Team chạy cả hai thế hệ cần **hai code path**; lên kế hoạch migrate sớm.
- **Managed Agents vs Agent SDK**: khác ở **ai vận hành hạ tầng**, không ở năng lực. SDK chạy trong process bạn vận hành, custom tool định nghĩa trong code. Managed Agents là harness dựng sẵn trên hạ tầng Anthropic, hợp việc dài, bất đồng bộ; session chạy trong sandbox Anthropic quản lý hoặc tự host; agent definition lưu và version ở server. Biện minh Managed Agents bằng việc **bớt gánh vận hành sandbox và session**, không bằng việc nói SDK thiếu tính năng.

## Ví dụ

- Cost quá cao, chất lượng ổn → hạ effort trên model hiện tại rồi đo lại cost và chất lượng.
- So hai model → cost per completed task trên workload của bạn.
- Thứ tự backing: dựng test → chạy với prompt/data thật → so ứng viên → cân với cost per completed task.
- Nâng model không đổi tool → coi là thay đổi hồ sơ rủi ro, kiểm lại giới hạn, giữ human review trong thiết kế.
- Code đang gọi extended thinking chuyển sang Opus 5.5 → lên kế hoạch ngay, chuyển sang adaptive (sẽ bị 400).
- Lý do chọn Managed Agents → bỏ gánh vận hành sandbox và session state cho việc dài, bất đồng bộ.

> [!warning] Bẫy thi
> 1. Giá/token thấp nhất = rẻ nhất → sai.
> 2. Agent song song cho kết quả nhanh hơn → sai; mua độ kỹ, tốn 3–10x token, thường lâu hơn.
> 3. Kết quả Anthropic công bố đủ biện minh lựa chọn model → sai; dùng eval của bạn.
> 4. Thiết kế "không rủi ro" sẵn sàng để duyệt → sai; nêu rủi ro còn lại có giới hạn.
> 5. Extended thinking có budget vẫn chạy trên Opus 4.8 → sai; 4.7+ trả 400.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Business value pillars cho giải pháp Claude]]
- [[Chọn Claude model và cost per solved task]]
- [[Tối ưu cost và latency cho Claude]]
- [[Context window budgeting và compaction]]
- Nguồn: [CertSafari – 6.2 Communicating architecture trade-offs](https://www.certsafari.com/anthropic/claude-architect-professional/learn/explaining-claude-model-and-cost-trade-offs-to-stakeholders)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
