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
> CCAR-P · Cheat sheet · Domain 4 – Evaluation, Testing & Optimization (16%)

## Định nghĩa

Một trang ôn nhanh cho Domain 4 – Evaluation, Testing & Optimization (16%): gặp tình huống nào trong đề thì chọn gì, những con số cần nhớ, và các câu "nghe đúng mà sai". Cần chi tiết thì bấm vào note ở cột cuối.

## Chi tiết

### Gặp tình huống → chọn

| Tình huống trong đề | Chọn | Note |
| --- | --- | --- |
| Chấm label phân loại | Exact match / F1 | [[Evaluation metrics cho hệ thống Claude]] |
| Chấm tóm tắt có bản tham chiếu | ROUGE-L | [[Evaluation metrics cho hệ thống Claude]] |
| Chấm tone, empathy | LLM grader (Likert) + người hiệu chỉnh | [[Eval dataset và grader]] |
| Target latency | Percentile + gọi tên đồng hồ | [[Evaluation metrics cho hệ thống Claude]] |
| So hai config | Cost per completed task ở accuracy cố định | [[Evaluation metrics cho hệ thống Claude]] |
| Bộ nhỏ chấm tay vs bộ lớn tự động | Bộ lớn tự động | [[Eval dataset và grader]] |
| Prompt mới hơn vài điểm sau 1 lần chạy | Chạy lặp, so với dao động baseline | [[A-B testing prompt và versioned rollout]] |
| Điểm tổng tăng | Vẫn xem từng segment | [[A-B testing prompt và versioned rollout]] |
| Release Managed Agents an toàn | Ghim version, canary, đổi pin là release | [[A-B testing prompt và versioned rollout]] |
| JSON đổi cấu trúc trên input sạch | Prompt thiếu quy định → ghim cấu trúc + example | [[Chẩn đoán lỗi hệ thống Claude]] |
| Gọi nhầm tool | Viết lại mô tả theo "khi nào dùng" | [[Chẩn đoán lỗi hệ thống Claude]] |
| Chất lượng giảm sau khi hạ effort | Trả effort về, rồi mới lên tier | [[Chẩn đoán lỗi hệ thống Claude]] |
| Giảm cost không mất chất lượng | Caching, cắt token, batch | [[Tối ưu cost và latency cho Claude]] |
| Việc bulk qua đêm | Message Batches | [[Tối ưu cost và latency cho Claude]] |
| Bị cắt ở `max_tokens` | Nâng `max_tokens` (vd 64,000) | [[Tối ưu cost và latency cho Claude]] |
| Bật telemetry mà không thấy dữ liệu | Chưa chọn exporter | [[OpenTelemetry cho Claude Code và Agent SDK]] |
| Cap chi tiêu cho session | Session budget | [[OpenTelemetry cho Claude Code và Agent SDK]] |

### Số cần nhớ

- Cache read: ~1/10 giá input đa số model, 1/20 Opus/Sonnet 5.5, 1/40 Fable/Mythos 5.1; hòa vốn TTL 1 giờ khoảng 1 turn/30.
- Keep-alive cache: `max_tokens: 0`, mỗi 4 phút.
- Batch: 100,000 request hoặc 256 MB/batch; kết quả giữ 29 ngày.
- Low-then-re-run: rẻ hơn khoảng 40% với cùng pass rate (cần verifier).
- OTel: metrics interval 60 giây, logs 5 giây.
- Usage & Cost API: bucket 1m (60/1440), 1h (24/168), 1d (7/31).

### Nghe đúng mà sai

- "Cosine similarity cao là đúng" → sai, chỉ là nhất quán.
- "Thời gian trung bình thấp là nhanh" → sai, dùng percentile.
- "Có LLM grader thì khỏi cần người" → sai.
- "A/B là bước kiểm tra đầu tiên" → sai, offline eval trước.
- "TTL 1 giờ luôn rẻ hơn" → sai.
- "Batch làm nhanh hơn" → sai, rẻ hơn và chậm hơn.
- "Tăng export interval giảm số series" → sai, phải bỏ attribute.

## Liên quan

- MOC: [[CCAR-P MOC]]
- Toàn bộ bẫy thi: [[CCAR-P bẫy thi tổng hợp]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
