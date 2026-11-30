---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Accuracy-latency trade-offs với effort và fast mode]]"
  - "[[Business value pillars cho giải pháp Claude]]"
---
> CCAR-P · Domain 2 · Lesson 2.1

> [!summary] Tóm tắt 1 phút
> - **Cost per solved task** = tổng tiền để làm xong một task **đúng**, gồm token, các lần thất bại và retry. So model bằng con số này, không bằng giá/token.
> - Model mạnh có thể cần ít turn và ít thinking hơn, nên bù được giá/token cao. Model rẻ mà thất bại vẫn bị tính tiền, cộng thêm retry và chi phí hậu quả.
> - Lineup: Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5. Cả bốn đều 1M context nên kích thước context không quyết định lựa chọn.
> - Muốn giảm chi phí: **hạ effort trước, đổi tier sau**. Default effort khác nhau theo model và không mang sang version mới.
> - Fast mode **không phải model nhỏ hơn**: cùng model, tới 2.5x tốc độ output, giá premium, không cải thiện TTFT.
> - Giới hạn và capability lấy từ **Models API**, không suy ra từ đo latency, system prompt hay billing.
> - Discount 50% của batch áp dụng cho **mọi** model đang active.

## Định nghĩa

**Cost per solved task** = tổng tiền để làm xong một task **đúng**, gồm token, các lần thất bại và các lần thử lại. So sánh model bằng con số này, **không** bằng giá/token.

- Model mạnh hơn có thể cần ít turn và ít thinking hơn → bù được giá/token cao hơn.
- Model rẻ mà thất bại vẫn bị tính tiền token, rồi tính thêm lần retry, cộng chi phí hậu quả phía sau.

## Chi tiết

### 1. Lineup (theo bài học)

| Model (API ID) | Định vị | Latency | Giá / MTok (in/out) | Default effort |
| --- | --- | --- | --- | --- |
| Fable 5.1 (`claude-fable-5-1`) | Reasoning khó, agentic dài hơi | Chậm hơn | $10 / $50 | high |
| Opus 5.5 (`claude-opus-5-5`) | Agentic coding và knowledge work dài | Vừa | $4 / $20 | medium |
| Sonnet 5.5 (`claude-sonnet-5-5`) | Cân bằng tốc độ/trí tuệ tốt nhất | Nhanh | $2 / $10 | high |
| Haiku 5.5 (`claude-haiku-5-5`) | Volume cao, nhạy latency (classify, extract, route) | Nhanh nhất | từ $0.10 / $0.50 | medium |

- Mọi model nhận text + ảnh, trả text, có vision, đa ngôn ngữ, tool use → chọn theo **độ khó, latency, cost**, không theo "chuyên môn".
- Cả 4 đều **1M context window**, max output **128K** → **context size không quyết định lựa chọn**.
- Haiku 5.5: $0.10/MTok input cho prompt đến 100K token; vượt 100K thì $0.50 input / $2.50 output → nhồi tài liệu vào mọi request đắt hơn nhiều.
- Fable 5.1 và Opus 5.5 có **adaptive thinking luôn bật** → điều khiển suy luận bằng **effort**, không tắt thinking.

### 2. Fast mode

- Có trên Opus 5.5, Opus 5, Opus 4.8 (research preview). Tới **2.5x output token/giây**, giá premium ($8 / $40 per MTok trên Opus 5.5).
- **Cùng model, cùng weights** → chất lượng không đổi. Không phải model nhỏ hơn.
- Tăng tốc độ output, **không** cải thiện TTFT → rõ nhất khi stream.
- Bật bằng `speed="fast"` + beta header `fast-mode-2026-02-01` trên beta messages endpoint.

### 3. Chọn model lúc runtime

- Đọc giới hạn và capability từ **Models API**, không hardcode bảng. Mỗi model có `max_input_tokens`, `max_tokens`, object `capabilities` (vd có tắt thinking được không, có web search/code execution không).
- Dùng field `line` (vd `opus`) để nhận diện họ model thay vì parse model ID.

### 4. Chọn điểm xuất phát

- **Capability-first**: bắt đầu Opus 5.5 (mặc định khi không có lý do mạnh khác), tối ưu prompt, rồi hạ effort hoặc hạ model. Chỉ lên Fable khi Opus ở xhigh/max vẫn thiếu.
- **Small-first**: bắt đầu Haiku 5.5, chỉ nâng khi eval chỉ ra thiếu năng lực cụ thể. Hợp prototype, latency chặt, nhạy chi phí, task đơn giản volume cao.
- Bắt đầu nhỏ thì khó phân biệt lỗi do model hay lỗi do setup; bắt đầu cao giúp cô lập lỗi.
- **Effort trước tier**: chi phí cao mà chất lượng ổn → hạ effort trên model hiện tại trước. Chất lượng giảm → trả effort lại trước khi lên tier.
- Default effort khác nhau theo model và **không mang sang**: Opus 5.5 mặc định medium, Opus 5 mặc định high → bỏ trống effort giờ cho mức thấp hơn trước.
- Dựng eval set riêng với prompt và data thật. Benchmark công khai ít giá trị ở nhóm top (Opus và Fable gần như giải hết).

### 5. Số liệu cost per solved task (SWE-bench Pro subset, định hướng)

| Model | Effort | Giải được | Cost / solved task |
| --- | --- | --- | --- |
| Sonnet 5.5 | high (default) | 87.6% | $0.11 |
| Opus 5.5 | low | 87.4% | $0.12 |
| Opus 5.5 | medium (default) | 92.8% | $0.22 |
| Fable 5.1 | high (default) | 92.3% (1 lần chạy) | $1.19 |

- Opus 5.5 default ngang Fable 5.1 (trong sai số giữa các lần chạy) với khoảng **1/5** chi phí.
- Haiku 5.5 đạt 85% GPQA Diamond so với 91% của Opus/Sonnet, với khoảng 1/20 chi phí/câu đúng của Opus → hợp việc volume cao mà output kiểm tra được.
- Thứ hạng có thể đảo với research loop dài. Đo riêng **10% task khó nhất**: vài bài khó có thể chiếm phần lớn chi tiêu (2/20 bài = 43%).

### 6. Tiết kiệm không đánh đổi trí tuệ

- **Message Batches API**: giảm 50% cho việc bulk bất đồng bộ; đa số xong trong 1 giờ nhưng tính trước tối đa 24 giờ. **Mọi model đang active** đều hỗ trợ.
- **Prompt caching**: thường là khoản tiết kiệm đơn lẻ lớn nhất. Đừng tắt để tiết kiệm phí lưu trữ.
- Tránh gọi đồng bộ max effort cho job chạy qua đêm.

### 7. Kiến trúc nhiều model

- **Executor + advisor**: model rẻ làm việc, hỏi model frontier ở quyết định khó. Advisor chỉ giúp nếu được hỏi → đo consult rate ở low effort trước. Ví dụ: Sonnet 5 + advisor Fable 5 đạt trong vòng 10% so với Fable 5 trên SWE-bench Pro với 63% giá. Advisor tool từ chối một số model làm advisor, gồm Haiku 5.5.
- **Orchestrator + workers**: model mạnh lập kế hoạch việc quá lớn cho một context, giao phần bulk cho worker rẻ (Sonnet hay dùng; Haiku nhắm tới sub-agent).
- **Routing**: classifier gửi câu dễ đến model nhỏ, câu khó đến model lớn. Chỉ tiết kiệm khi classifier **đáng tin**; route sai task khó thành thất bại → tốn hơn.
- Thiết kế nhiều tầng phải được chứng minh bằng cost per solved task trên eval của chính bạn.

> [!warning] Bẫy thi
> 1. Giá/token thấp nhất không tự động là rẻ nhất trên mỗi task.
> 2. Fast mode không phải model nhỏ, kém hơn.
> 3. Cắt chi phí: chỉnh **effort trước**, đổi tier sau.
> 4. Discount batch áp dụng cho **mọi** model active.
> 5. Giới hạn và capability lấy từ **Models API**, không từ đo latency, system prompt hay billing.

> [!tip] Mẹo thi
> - Câu hỏi về context/capability → Models API.
> - Job bulk qua đêm, không ai chờ → Batches API trên model mà eval cho thấy đủ tốt, bật caching.
> - Giảm chi phí → effort sweep trước, đổi tier sau.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Accuracy-latency trade-offs với effort và fast mode]]
- [[Tối ưu cost và latency cho Claude]]
- [[Từ bài toán nghiệp vụ đến giải pháp Claude]]
- Nguồn: [CertSafari – 2.1 Choosing a Claude model](https://www.certsafari.com/anthropic/claude-architect-professional/learn/choosing-a-claude-model-lineup-trade-offs-and-starting-points)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
