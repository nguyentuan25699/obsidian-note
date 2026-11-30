---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[CCAR-P bẫy thi tổng hợp]]"
---
> CCAR-P · Cheat sheet · Domain 1 – Solution Design & Architecture (17%)

## Định nghĩa

Một trang ôn nhanh cho Domain 1 – Solution Design & Architecture (17%): gặp tình huống nào trong đề thì chọn gì, những con số cần nhớ, và các câu "nghe đúng mà sai". Cần chi tiết thì bấm vào note ở cột cuối.

## Chi tiết

### Gặp tình huống → chọn

| Tình huống trong đề | Chọn | Note |
| --- | --- | --- |
| Một call làm tốt | Augmented LLM call (retrieval + example) | [[Augmented LLM, Workflow và Agent]] |
| Các bước cố định, biết trước | Prompt chaining + gate bằng code | [[Task decomposition patterns]] |
| Loại input khác hẳn nhau | Routing | [[Task decomposition patterns]] |
| Các việc khác nhau, độc lập | Parallelization – sectioning | [[Task decomposition patterns]] |
| Cùng một việc, cần độ tin cậy cao | Parallelization – voting | [[Task decomposition patterns]] |
| Subtask chỉ biết lúc chạy | Orchestrator-workers | [[Task decomposition patterns]] |
| Tiêu chí rõ, sửa thì tốt lên đo được | Evaluator-optimizer | [[Augmented LLM, Workflow và Agent]] |
| Bước không đoán trước được | Agent (có điều kiện dừng) | [[Augmented LLM, Workflow và Agent]] |
| Context lẫn lộn, việc song song độc lập, 20+ tool | Cân nhắc multi-agent, tách theo context | [[Multi-agent design và subagent]] |
| Muốn tự viết loop, kiểm soát từng request | Messages API | [[Từ bài toán nghiệp vụ đến giải pháp Claude]] |
| Cần built-in tools, hooks, chạy trên hạ tầng của mình | Agent SDK | [[Từ bài toán nghiệp vụ đến giải pháp Claude]] |
| Việc chạy dài, không muốn vận hành hạ tầng | Managed Agents | [[Từ bài toán nghiệp vụ đến giải pháp Claude]] |
| Hành vi bắt buộc phải luôn xảy ra | Hook, không dùng prompt | [[Agent loop và feedback loop]] |
| Nhiều call tool nhỏ / context lẫn / việc bulk không ai chờ | Programmatic tool calling / subagent / Batches | [[Task decomposition patterns]] |

### Số cần nhớ

- Multi-agent: khoảng 3–10x token so với một agent.
- Managed Agents: delegation 1 cấp, tối đa 25 child thread/session, tối đa 20 agent khác nhau/list.
- Graded outcomes: `max_iterations` mặc định 3, tối đa 20.
- Cache-read share trung vị khoảng 84%; dưới khoảng 80% nghi cache vỡ.
- Batch: 50% giá, đa số xong trong 1 giờ, tối đa 24 giờ.
- Fast mode: tới 2.5x tốc độ output, giá premium.

### Nghe đúng mà sai

- "Có tool hoặc nhiều call là agent" → sai, phải là model tự quyết bước tiếp.
- "Hai check khác nhau chạy song song là voting" → sai, đó là sectioning.
- "Multi-agent nhanh hơn, rẻ hơn" → sai, tốn hơn và thường lâu hơn.
- "Không khai báo `tools` thì subagent bị giới hạn" → sai, thừa hưởng tất cả.
- "`bash`, `computer` chạy phía Anthropic" → sai, app của bạn chạy.
- "Giá/token thấp nhất là rẻ nhất" → sai, đo cost per completed task.

## Liên quan

- MOC: [[CCAR-P MOC]]
- Toàn bộ bẫy thi: [[CCAR-P bẫy thi tổng hợp]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
