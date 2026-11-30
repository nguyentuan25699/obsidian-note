---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Từ bài toán nghiệp vụ đến giải pháp Claude]]"
  - "[[Tối ưu cost và latency cho Claude]]"
---
> CCAR-P · Domain 1 · Lesson 1.6

> [!summary] Tóm tắt 1 phút
> - Giải pháp được biện minh bằng **5 pillar**: cost, efficiency, performance SLA, productivity, transformation. Mỗi quyết định kiến trúc phải nêu được nó đẩy pillar nào và **metric nào chứng minh**; sponsor trả tiền cho kết quả, không cho kiến trúc.
> - Metric chính: cost → cost per completed task; efficiency → tỉ lệ input đọc từ cache, tokens per task; SLA → response time, TTFT, uptime; productivity → output dùng được trên mỗi run hoặc person-hour; transformation → kết quả mà cách cũ không làm được.
> - Đo **cost per completed task**, không đo giá/token.
> - Lấy **free wins** trước (caching, cắt token thừa, batch cho việc hoãn được), sau đó mới tới trade-off (model, effort, output cap).
> - Cache-read share trung vị khoảng 84%; dưới khoảng 80% thì nghi cache bị vỡ.
> - Batch giảm 50% nhưng đánh đổi latency, nên không dùng cho việc có người chờ. Fast mode trên model top cho traffic thường volume cao sẽ trượt cost.
> - Nhân viên làm cùng việc nhanh hơn là **productivity**, chưa phải transformation. Context size, throughput, rate limit hay khảo sát hài lòng không tự chứng minh business value.

## Định nghĩa

Một giải pháp Claude được biện minh bằng **5 business value pillar**. Mỗi quyết định kiến trúc phải nêu được nó đẩy pillar nào và **metric nào chứng minh**. Nhà tài trợ (sponsor) trả tiền cho kết quả, không trả tiền cho kiến trúc.

| Pillar | Metric chính | Đòn bẩy thiết kế |
| --- | --- | --- |
| Cost | Cost per completed task | Chọn model và effort theo cost/task, sau khi đã lấy hết free wins |
| Efficiency | Tỉ lệ input đọc từ cache; tokens per task | Prompt caching, cắt token thừa, batch cho việc hoãn được |
| Performance SLAs | Response time (ms), time to first token, uptime % | Model class, effort, độ dài output, streaming |
| Productivity | Output dùng được / run hoặc / person-hour; task completion rate | Model và loop đưa việc đến deliverable hoàn chỉnh |
| Transformation | Output/quy trình mà cách cũ không làm được | Chọn model theo capability cho task tool cũ thất bại |

**Không phải outcome**: kích thước context window, token throughput, rate limit, số prompt template đã viết, số tool đã tích hợp (đó là thuộc tính nền tảng hoặc sản phẩm phụ). Khảo sát hài lòng của dev sau launch cũng không dùng để quyết định cấp tiền.

## Chi tiết

### Cost

- Đo **cost per completed task**, không đo giá/token. Model đắt hơn có thể thắng vì cần ít turn và ít thinking hơn.
- Lập kế hoạch 2 bước:
    1. **Free wins** (chất lượng không đổi): prompt caching, token hygiene, prompt audit, batch cho việc chờ được.
    2. **Trade-offs** (đổi trí tuệ lấy tiền): chọn model, effort, giới hạn output, session budget, đồng hồ elapsed-time, kiến trúc nhiều model. Phải nói rõ chất lượng mất gì.
- Lấy free wins trước. Mở đầu bằng hạ model = bỏ phí khoản tiết kiệm miễn phí và bắt sponsor chịu rủi ro chất lượng vô ích.

### Efficiency

- **Prompt caching** là đòn bẩy lớn nhất cho agent loop. Mỗi turn gửi lại cả cuộc hội thoại đang dài ra: task 40 turn gửi turn đầu 40 lần → chi phí tăng gần theo **bình phương số turn**.
- Metric: **cache-read share**. Số liệu nội bộ (mang tính định hướng) của Anthropic: trung vị **84%** input đọc từ cache. Loop dưới ~80% nhiều khả năng bị **vỡ cache**. Không cache thì workload dài tốn khoảng 3.1–7.3 lần.
- **Batch (Message Batches API)**: **50%** giá chuẩn, đa số xong trong 1 giờ, giới hạn 24 giờ. Hợp eval ban đêm, sinh nội dung hàng loạt, phân tích back-office. **Không bao giờ** hợp việc có người chờ hoặc có SLA tương tác.
- Efficiency ≠ cost: thiết kế có thể hiệu quả mà vẫn đắt nếu task cần model frontier.

### Performance SLAs

- Target vận hành, vd "95% response < 200ms", uptime %. TTFT quan trọng khi stream.
- **Model class** là đòn bẩy latency chính; Haiku cho workload tần suất cao, nhạy latency/cost.
- **Effort** là nút chỉnh tốc độ và chi phí chính trong một model.
- Ít token input/output hơn → mọi response nhanh hơn. **Streaming** cải thiện cảm nhận phản hồi nhưng không giảm tổng thời gian sinh.
- Giá tham khảo trong bài (per MTok, input/output): Haiku 5.5 $0.10/$0.50 (cho prompt đến 100,000 token); Sonnet 5.5 $2/$10; Opus 5.5 $4/$20; Fable 5.1 $10/$50.

### Productivity

- Đếm việc hoàn thành dùng được trên mỗi run hoặc person-hour. Token, call, turn là **đầu vào**, không phải kết quả.
- Đo ngầm: output có được dùng mà không phải làm lại không?
- Model mạnh hơn có thể tăng việc hoàn thành/run dù số token trông tệ hơn.
- Chỉ thêm loop khi nó tăng việc hoàn thành đủ để bù turn, latency, chi phí thêm.

### Transformation

- Giá trị từ **năng lực mới**, không phải làm việc cũ rẻ hơn/nhanh hơn.
- **Phép thử**: quy trình cũ, dù thêm người thêm thời gian, có tạo ra được kết quả này không?
- Phân biệt: cùng workflow nhanh hơn = productivity; ít giờ tính tiền hơn = cost; cam kết thời gian xử lý = performance SLA.
- Biểu hiện: workflow được thiết kế lại, vai trò chuyển sang việc mới (vd review ngoại lệ), output chưa từng có (vd review **mọi** hợp đồng thay vì lấy mẫu). Chi phí agent giảm cũng có thể biến workflow trước đây quá đắt thành khả thi.
- Bằng chứng: dựng eval set từ production gồm task khó mà tool hiện tại thất bại, đặt tiêu chí trước, báo pass rate trên các task quy trình cũ không làm được.

### Chọn model cho SLA latency

- Câu hỏi thường gặp, volume cao, target dưới 1 giây → bắt đầu với class nhanh nhất, rẻ nhất, chỉnh effort.
- **Fast mode** trên Opus: tới 2.5x tốc độ output, giá premium → đạt latency nhưng **trượt pillar cost** với traffic thường.
- Tắt thinking không phải đòn bẩy chung: một số model chạy adaptive thinking luôn bật; effort mới là nút điều khiển chính thức.
- Nhồi cả knowledge base vào context mỗi request → input token phình, chậm và đắt.

> [!tip] Mẹo thi
> - Kịch bản vừa cần latency vừa cần cost/ticket bền vững → class nhanh nhất, rẻ nhất + chỉnh effort.
> - Business case phải dùng metric sponsor **đang theo dõi**.
> - Batch chỉ thuộc efficiency với việc **không tương tác**.
> - Transformation → tìm workflow được tái cấu trúc hoặc việc trước đây bất khả thi.

> [!warning] Bẫy thi
> 1. Giá/token thấp nhất = cost tốt nhất → sai, dùng cost per completed task.
> 2. Batch là khoản giảm 50% miễn phí cho mọi kế hoạch → sai, đánh đổi latency.
> 3. Fast mode trên model top đáp ứng latency cho traffic thường volume cao → sai, trượt cost.
> 4. Nhân viên làm cùng việc nhanh hơn là transformation → sai, đó là productivity.
> 5. Context size, throughput, rate limit, khảo sát hài lòng chứng minh business value → sai.
> 6. Ít API call hơn tự động là tốt hơn → hỏi pillar nào cải thiện, việc hoàn thành hoặc cost có thực sự đổi không.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Chọn Claude model và cost per solved task]]
- [[Prompt caching và Agent Skills]]
- [[Stakeholder expectations, SLA và pilot feedback]]
- Nguồn: [CertSafari – 1.6 Business value pillars](https://www.certsafari.com/anthropic/claude-architect-professional/learn/business-value-pillars-for-claude-solutions-cost-and-efficiency)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
