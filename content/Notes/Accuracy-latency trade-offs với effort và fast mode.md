---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Chọn Claude model và cost per solved task]]"
  - "[[Tối ưu cost và latency cho Claude]]"
---
> CCAR-P · Domain 3 · Lesson 3.3

> [!summary] Tóm tắt 1 phút
> - "Latency" có nhiều **đồng hồ**: TTFT (chờ chữ đầu tiên), total generation time (chờ xong), OTPS (tốc độ sinh), agent elapsed time (tổng qua mọi turn và tool). Xác định đồng hồ trước khi tin một claim về latency.
> - **Streaming** chỉ cải thiện TTFT, không làm tổng thời gian sinh nhanh hơn.
> - **Fast mode** tăng OTPS, không giảm accuracy nhưng đắt hơn; không phải model nhỏ.
> - **Effort** (`output_config.effort`) là nút chỉnh chính giữa chất lượng và tốc độ/chi phí. Effort không điều khiển độ dài câu trả lời; `max` effort không bảo đảm sâu hay đầy đủ. Tra cứu đơn giản của subagent → `low`.
> - Chạy **sweep mới** trên eval của mình, không dùng setting cũ hay "theo cảm giác"; so bằng cost per solved task. Rẻ nhất mỗi attempt chưa chắc rẻ nhất mỗi task giải được khi pass rate thấp.
> - Chạy low effort rồi chạy lại ca lỗi ở high chỉ dùng được khi kết quả **kiểm tự động được**.

## Định nghĩa

"Latency" có nhiều **đồng hồ** khác nhau, và mỗi đòn bẩy chỉ chỉnh được một vài đồng hồ:

- **Time to first token (TTFT)**: chờ bao lâu thì thấy chữ đầu tiên.
- **Total generation time**: chờ bao lâu thì câu trả lời xong.
- **Output tokens per second (OTPS)**: tốc độ sinh khi đã bắt đầu.
- **Agent elapsed time**: tổng thời gian qua mọi turn và round trip tool.

## Chi tiết

### 1. Đòn bẩy và đồng hồ nó chỉnh

| Đòn bẩy | Đồng hồ thay đổi | Cái giá |
| --- | --- | --- |
| Model tier nhỏ hơn (vd Haiku) | Tổng thời gian và cost | Năng lực ở task khó |
| Hạ `output_config.effort` | Tổng thời gian | Một phần năng lực |
| Prompt/output ngắn hơn, `max_tokens` | Tổng thời gian | Bị cắt nếu cap quá chặt |
| Streaming | **Chỉ TTFT / cảm nhận** | Không mất gì; tổng thời gian không đổi |
| Fast mode (`speed="fast"`) | OTPS, **không** TTFT | Giá premium; trí tuệ không đổi |

Ba nhóm:

- **Free wins** (streaming, cắt token thừa): không giảm chất lượng.
- **Trade-off thật** (model nhỏ, effort thấp, cap chặt): giảm suy luận.
- **Fast mode**: nhóm thứ ba — cùng độ chính xác, giá cao hơn.

### 2. Chọn tier

- **Cost-first**: bắt đầu Haiku, test kỹ, chỉ nâng khi thiếu năng lực cụ thể. Hợp latency chặt, nhạy cost, task đơn giản volume cao. Haiku là lựa chọn điển hình cho real-time và subagent.
- **Capability-first**: bắt đầu Opus rồi hạ dần; hợp suy luận phức tạp khi accuracy quan trọng hơn cost.
- **Effort thường là đòn bẩy tốt hơn đổi tier**: giữ được model mà prompt đã được tune.

### 3. Effort (`output_config.effort`)

- Áp lên **mọi output token**: thinking, tool call và tham số, text. Hoạt động có hoặc không có thinking.
- Effort thấp → ít tool call hơn và ngắn gọn hơn → run agent ngắn hơn.
- Đặt trong **`output_config`**, **không** trong object thinking.

| Mức | Hành vi / dùng khi |
| --- | --- |
| `max` | Suy luận sâu nhất; tốn nhiều cho lợi ít |
| `xhigh` | Agentic/coding chạy dài |
| `high` | Mặc định ở đa số model; suy luận phức tạp |
| `medium` | Mặc định ở Opus 5.5 và Haiku 5.5; cân bằng tốc độ, cost, chất lượng |
| `low` | Thinking tối thiểu; task đơn giản, subagent |

- Effort là **gợi ý mềm**: Claude vẫn tự quyết từng request có think hay không; không mức nào đảm bảo có thinking block.
- **Effort không điều khiển độ dài câu trả lời hiển thị** → muốn ngắn/dài thì prompt.
- **Caching**: effort được render vào prompt, đổi giữa các request làm mất cache breakpoint → giữ một mức cho mỗi conversation. Per-message effort (beta) giữ được cache khi được hỗ trợ.
- Effort thấp mà suy luận nông ở bài khó → **nâng effort**, đừng lách bằng prompt.

### 4. Streaming, fast mode, hiển thị thinking

- **Streaming** chữa "cảm giác bị đơ", **không** chữa "batch chạy quá lâu".
- **Fast mode**: cùng weights, tới 2.5x tốc độ output, giá premium; bật bằng `speed="fast"` + beta header; có trên Opus 5.5, Opus 5, Opus 4.8. Giúp với output dài, ít giúp với câu trả lời ngắn đang chờ TTFT.
- **Thinking `display: "omitted"`**: thinking vẫn chạy đầy đủ, block trả về với field thinking rỗng; `signature` giữ thinking mã hóa cho multi-turn. Lợi chính: chữ text đầu tiên đến sớm hơn khi stream. Suy luận **không** bị cắt.
- **Không** tắt thinking hay đặt `budget_tokens` nhỏ cố định để tăng tốc bài khó. Budget lớn hơn cũng không làm latency thấp hơn.

### 5. Biện minh cấu hình bằng sweep

- Chạy **effort sweep mới** trên eval của bạn; đừng mang setting từ model cũ (các mức được hiệu chỉnh lại giữa các thế hệ).
- So bằng **cost per completed/solved task**, không per token.
- **Re-run failures**: chạy low trước, chỉ chạy lại các ca thất bại ở high (khi output kiểm tra được) → Anthropic báo khoảng **40%** rẻ hơn với cùng pass rate (số nội bộ, định hướng).
- Chặn run agent bằng output cap, session budget, giới hạn elapsed time. Cho model biết elapsed time giảm thời gian chạy **7–47%** trong test của Anthropic, đổi lấy chút điểm.
- Setup advisor/nhiều model thêm khoảng 1–2 call frontier mỗi task trên đường găng.
- RAG top-k và reranking cũng là trade-off accuracy-latency, nên đưa vào sweep.

**Ví dụ sweep** (nội bộ, 370 task repo):

| Config | Giải được | Cost/attempt | ≈ Cost/solved (tự tính: cost/attempt ÷ pass rate) |
| --- | --- | --- | --- |
| Opus 5.5 low | 74.8% | $0.35 | $0.47 |
| Opus 5.5 medium | 86.6% | $0.84 | $0.97 |
| Opus 5.5 high | 88.4% | $1.38 | $1.56 |
| Opus 5.5 xhigh | 91.1% | $4.11 | $4.51 |
| Sonnet 5.5 high | 77.8% | $0.33 | $0.42 |
| Sonnet 5.5 medium | 62.7% | $0.16 | $0.26 |

Từ Opus medium lên xhigh: thêm ~4.5 điểm pass rate, thêm ~$3.27/attempt → cost/solved từ ~$0.97 lên $4.51.

> [!warning] Bẫy thi
> - **Xác định đồng hồ** mà đòn bẩy tác động trước khi tin một claim về latency.
> - Fast mode ≠ model nhỏ: không giảm accuracy, nhưng đắt hơn.
> - Streaming ≠ tổng thời gian sinh nhanh hơn.
> - Effort ≠ điều khiển độ dài output.
> - `max` effort không đảm bảo sâu hay đầy đủ; tra cứu đơn giản của subagent → `low`.
> - Rẻ nhất mỗi attempt ≠ rẻ nhất mỗi task giải được khi pass rate thấp.
> - Ưu tiên sweep mới thay vì setting cũ hoặc "theo cảm giác".

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Chọn Claude model và cost per solved task]]
- [[Tối ưu cost và latency cho Claude]]
- [[Business value pillars cho giải pháp Claude]]
- Nguồn: [CertSafari – 3.3 Accuracy-latency trade-offs](https://www.certsafari.com/anthropic/claude-architect-professional/learn/effort-and-model-choice-trading-accuracy-for-latency-and-cost)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
