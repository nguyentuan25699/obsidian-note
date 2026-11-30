---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Prompt caching và Agent Skills]]"
  - "[[Business value pillars cho giải pháp Claude]]"
---
> CCAR-P · Domain 4 · Lesson 4.5

> [!summary] Tóm tắt 1 phút
> - Hai nhóm đòn bẩy, **lấy free wins trước**: free wins giảm chi phí không giảm chất lượng; trade-off hy sinh một phần chất lượng nên phải xác nhận bằng eval. Số liệu của Anthropic chỉ định hướng, phải kiểm trên workload của mình.
> - Free wins: **prompt caching** (thường tiết kiệm nhiều nhất; cache write 1.25x input cho phần mới), token hygiene, Message Batches, workspace spend limit làm lưới an toàn.
> - Kiểm cache-read share (nhắm khoảng 80%+); chọn TTL theo khoảng cách giữa các request. TTL 1 giờ không phải lúc nào cũng rẻ hơn.
> - Token hygiene không phải đòn bẩy nào cũng chắc tiết kiệm; có đòn bẩy context tốn hơn tiết kiệm → đo.
> - Batch: 50% giá, **chậm hơn** (tới 24 giờ), không dùng cho việc có người chờ.
> - `max_tokens` là trần: nâng lên 64,000 không làm request đắt hơn.
> - Trade-off sau cùng: hạ effort (cắt token response, không cắt history tích lũy), model nhỏ hơn. Low-then-re-run chỉ dùng khi có verifier.

## Định nghĩa

Tối ưu theo 2 nhóm đòn bẩy, **lấy free wins trước**:

- **Free wins**: giảm chi phí **mà không giảm chất lượng**.
- **Trade-offs**: tiết kiệm bằng cách hy sinh một phần chất lượng → xác nhận tác động bằng eval.

Số liệu của Anthropic là nội bộ và mang tính định hướng; mọi đòn bẩy phải kiểm trên workload của bạn.

| Đòn bẩy | Nhóm | Cái giá |
| --- | --- | --- |
| Prompt caching | Free win | Cache write 1.25x input cho nội dung mới |
| Token hygiene | Free win | Không ảnh hưởng chất lượng, nhưng có một đòn bẩy context tốn hơn tiết kiệm |
| Message Batches | Free win | Latency (tới 24 giờ) |
| Workspace spend limit | Free win (lưới an toàn) | Không; chặn chi tiêu mất kiểm soát |
| Model nhỏ hơn hoặc effort thấp hơn | Trade-off | Một phần năng lực |
| Output cap, session budget, đồng hồ elapsed-time | Trade-off | Run có thể dừng giữa chừng hoặc điểm thấp hơn |

Free win không hiệu quả thì chất lượng vẫn y nguyên; trade-off đi quá đà thì lộ ra ở task success thấp hơn. **Prompt caching** thường cho mức giảm lớn nhất.

## Chi tiết

### 1. Caching và agent loop

- Agent loop gửi lại toàn bộ history mỗi turn: task 40 turn gửi turn 1 bốn mươi lần → chi phí tăng gần theo **bình phương** số turn. Caching không ngừng việc gửi lại, nó làm việc gửi lại **rẻ**.
- Giá đọc cache: khoảng 1/10 giá input trên đa số model; **1/20** trên Opus 5.5 và Sonnet 5.5; **1/40** trên Fable 5.1 và Mythos 5.1. Prefix cache còn được xử lý nhanh hơn → giảm cả latency.
- **Health check**: agent loop trung vị khoảng **84%** input từ cache; loop tốt trả full price cho dưới 1% input. **Dưới ~80% là có thứ đang làm vỡ cache.**
- Prefix phải khớp **từng byte**; đổi nội dung đặt trước prefix ổn định là vỡ cache.
- Ví dụ: manual 30,000 token trong system prompt + một breakpoint → giảm cost và latency. Đặt manual sau câu hỏi, xoay vòng đoạn trích, hay hạ `max_tokens` thì không giúp.

### 2. TTL 5 phút hay 1 giờ

- Mặc định 5 phút, mỗi lần đọc làm mới miễn phí. Write TTL 1 giờ = 2x input (so với 1.25x).
- Miss ở TTL nào cũng tính cả prefix theo giá write.
- **Chọn theo khoảng cách giữa các request, không theo độ dài session.**

| Kiểu khoảng cách | Chọn |
| --- | --- |
| Turn cách nhau vài giây | 5 phút mặc định |
| ~1 trong 20+ khoảng rơi vào 5 phút–1 giờ; ít cái quá 1 giờ | 1 giờ |
| ~60%+ khoảng nghỉ dài vượt cả 1 giờ | 5 phút mặc định |
| 1–2/20 khoảng trong 5 phút–1 giờ, không cái nào quá ~30 phút (Opus/Sonnet 5.5) | 5 phút, giữ ấm |
| Mỗi turn đều có khoảng nghỉ (Opus/Sonnet 5.5) | 1 giờ |
| Nghỉ vài phút (Fable 5.1) | 5 phút, giữ ấm |
| Nghỉ gần một giờ (Fable 5.1) | 1 giờ |

- Điểm hòa vốn khoảng **1 turn trong 30**; ở 1/10, giữ 5 phút tốn hơn 54%. Turn cách vài giây thì mặc định rẻ hơn 1 giờ khoảng 19% trên Sonnet 5.5.
- **Keep-alive**: gửi lại request trước với `max_tokens: 0`, không `stream`, cùng prefix và header, mỗi **4 phút** (đồng hồ tính từ lúc bắt đầu request). Bị từ chối khi có `thinking.type: "enabled"`, structured outputs, forced tool choice, hoặc top-level compaction → khi đó mua TTL 1 giờ.

### 3. Token hygiene

- Cắt instruction thừa, tool output dài dòng, history cũ; viết ngắn gọn và yêu cầu Claude trả lời ngắn gọn. Nhưng Claude không tự lấp chỗ chỉ dẫn mơ hồ → **đừng cắt chi tiết cần thiết**.
- Audit prompt theo model đang chạy; instruction viết cho model cũ có thể thừa.
- Cắt input: resize ảnh và defer tool definition (tool search) giảm thêm 26% và 21% trong một job triage đo được, cộng dồn với caching.
- Đòn bẩy vòng đời context: **context editing** (vd xóa ≥ 2,000 token khi prompt vượt 20,000, giữ 3 tool use gần nhất), **compaction** (tóm tắt ở một cỡ đặt trước, vd 50,000 token), **memory tool** (lưu trạng thái phải sống qua việc xóa).
- **Cảnh báo**: context editing **tốn hơn tiết kiệm** trong run đo được, vì xóa làm đổi prompt và vỡ cache sau điểm xóa → đo cost/task có và không có nó.

### 4. Message Batches

- **50%** giá chuẩn cho mọi usage; đổi latency lấy giảm giá. Mỗi request có `custom_id` + tham số chuẩn; kết quả lấy bất đồng bộ.
- Đa số xong trong 1 giờ; chỉ **đảm bảo** khi mọi request xong hoặc đủ 24 giờ; batch chưa xong trong 24 giờ thì hết hạn.
- Giới hạn: tối đa **100,000 request hoặc 256 MB**/batch; kết quả giữ **29 ngày**; `max_tokens` ≥ 1.
- Bị từ chối trong batch: `stream: true` (kết quả về một file), `speed` (fast mode), `max_tokens: 0` để làm ấm cache. Có thể vượt nhẹ workspace spend limit.
- Hợp: eval lớn, moderation, phân tích dữ liệu, sinh hàng loạt, chấm điểm ban đêm. Không hợp: chat tương tác (cần stream).

### 5. Trade-off: effort và model tier

- Sau free wins: **hạ effort trước** (khi cost cao mà chất lượng ổn). Ví dụ Opus 5.5 ở low nhanh hơn medium 84% trên DRACO nhưng thấp hơn 13.3 điểm.
- Chất lượng giảm → trả effort về trước khi thử cách khác.
- So model bằng **cost per completed task** (gồm retry và sửa), không per token. Output volume cao kiểm tra được → thử Haiku 5.5 trước.
- **Lên model mới gần như miễn phí**: trong đo đạc của Anthropic, model mới hơn giải ít nhất bằng số task, thường rẻ hơn mỗi task giải được.

### 6. Chặn chi tiêu

- **`max_tokens`** là **trần cứng** cho tổng output (thinking + response), không phải mục tiêu. Quá thấp → `stop_reason: max_tokens`, mất việc. Nâng lên **64,000**: chỉ 2 trong ~14,000 turn vượt mức đó, cost per solved task gần như không đổi (phần không dùng không bị tính tiền).
- Agent loop: đa số run rẻ, vài run đắt → **session budget** của Managed Agents + **workspace spend limit** làm lưới an toàn. Task budgets: ngân sách tường minh cho model mới (beta).
- Cho model biết thời gian quan trọng và hiện elapsed time → giảm thời gian chạy 7–47%, đổi vài điểm.
- **Low-then-re-run**: chạy tất cả ở low, chỉ chạy lại các ca thất bại ở high — **chỉ khi kết quả kiểm tra được** (test, verifier).

| Policy (SWE-bench Pro subset) | Giải được | Cost/task |
| --- | --- | --- |
| Low, ca lỗi chạy lại ở high | ~97% | ~$0.17 |
| Medium, ca lỗi chạy lại ở high | ~97% | ~$0.24 |
| Tất cả high | 95.3% | $0.29 |

Áp dụng vì **tiết kiệm**, không vì pass rate tăng. Không dùng được cho việc mở (vd marketing copy) vì không có verifier phát hiện lỗi.

### 7. Thứ tự quyết định nhanh

1. Bật prompt caching; kiểm cache-read share (nhắm ~80%+).
2. Chọn TTL theo khoảng cách request.
3. Cắt token; đo các đòn bẩy vòng đời context theo từng task.
4. Đưa mọi việc không tương tác vào batch.
5. Đặt `max_tokens`, session/task budget, workspace spend limit.
6. Chỉ sau đó: hạ effort, model nhỏ hơn, chấp nhận trade-off — phán bằng cost per completed task và eval.

## Ví dụ

- Cache hit 62%, các turn cách nhau vài giây → có thứ đang làm vỡ cache (vd nội dung thay đổi đặt trước prefix ổn định); không phải TTL.
- Bot support với manual 30k, request mỗi 30–90 giây → thêm breakpoint `cache_control` ephemeral trên manual.
- Agent qua đêm 3 giờ, turn cách vài giây, Sonnet 5.5 → giữ 5 phút mặc định.
- Chấm 50,000 ticket ban đêm, không ai chờ → Message Batches (khoảng nửa giá).
- Context đầy, phải giữ trạng thái quan trọng → server-side compaction + context editing + memory tool (không phải low effort, batch, hay max effort).
- Các lần thử kết thúc ở `stop_reason: max_tokens` → nâng `max_tokens` lên 64,000.

> [!warning] Bẫy thi
> - "TTL 1 giờ luôn rẻ hơn" → sai.
> - "Hạ effort giữ context window khỏi đầy" → sai; effort cắt token response, không cắt history tích lũy.
> - "Mọi đòn bẩy token hygiene chắc chắn tiết kiệm" → sai; đo.
> - "Batch làm nhanh hơn" → sai; rẻ hơn và chậm hơn.
> - "Nâng `max_tokens` lên 64,000 làm mọi request đắt hơn" → sai.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Prompt caching và Agent Skills]]
- [[Context window budgeting và compaction]]
- [[Accuracy-latency trade-offs với effort và fast mode]]
- [[Business value pillars cho giải pháp Claude]]
- Nguồn: [CertSafari – 4.5 Optimizing Claude cost and latency](https://www.certsafari.com/anthropic/claude-architect-professional/learn/prompt-caching-and-free-cost-wins-on-claude)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
