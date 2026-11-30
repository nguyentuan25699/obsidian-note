---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[RAG pipeline - ingestion, contextual retrieval và reranking]]"
  - "[[Tool search và progressive discovery]]"
---
> CCAR-P · Domain 3 · Lesson 3.6

> [!summary] Tóm tắt 1 phút
> - Không có retrieval tốt nhất mọi nơi; chọn theo **dữ liệu trong kho** và **cách người dùng hỏi**.
> - **Embeddings** khớp theo ý nghĩa; **BM25** khớp từ chính xác (TF-IDF + chuẩn hóa độ dài + bão hòa tần suất). Hỏi bằng ID, mã lỗi chính xác thì embedding khớp kém → BM25 hoặc hybrid.
> - **Hybrid** trộn bằng weighted RRF, mặc định 80% semantic / 20% BM25; kho nhiều ID thì tăng trọng số BM25.
> - Contextual embeddings là bước tăng lớn nhất; reranking thêm 100–200 ms mỗi query.
> - Kho dưới ~200K token không cần RAG chunk + vector.
> - Dữ liệu đổi nhanh hơn tốc độ dựng index → **just-in-time retrieval**: giữ tham chiếu nhẹ (đường dẫn, query lưu sẵn, link), tải bằng tool khi cần. Search bằng tool không phải lúc nào cũng tốt hơn load sẵn.
> - Tool catalog lớn áp cùng logic: `defer_loading`, giữ 3–5 tool hay dùng không defer. BM25 tool search có sẵn không phải semantic search; mô tả thưa thì viết custom embedding search tool.
> - Session dài thì dùng compaction, không tăng `max_tokens` hay upload lại tài liệu.

## Định nghĩa

Không có cách retrieval nào tốt nhất ở mọi nơi. Chọn theo **dữ liệu trong kho** (data shape) và **cách người dùng hỏi** (query pattern).

- **Embeddings**: khớp theo **ý nghĩa** (semantic similarity).
- **BM25**: khớp theo **từ chính xác** (lexical; xây trên TF-IDF, thêm chuẩn hóa theo độ dài tài liệu và bão hòa tần suất từ).
- **Hybrid search**: chạy cả hai rồi trộn kết quả.
- **Just-in-time retrieval**: agent giữ tham chiếu nhẹ (đường dẫn file, query lưu sẵn, link) và chỉ tải dữ liệu bằng tool khi cần, không cần index dựng trước.

## Chi tiết

### 1. Trước hết: kho có vừa prompt không?

- Dưới khoảng **200,000 token (~500 trang)** → đưa nguyên vào prompt; không cần chunk, index hay retrieval.
- **Prompt caching** làm việc này rẻ: Anthropic báo giảm latency hơn 2x, giảm cost tới 90% với prompt đã cache. Tốt nhất khi mọi request chung prefix (vd một handbook mọi cuộc chat đều đọc).
- Vừa window là **giới hạn trên, không phải mục tiêu**: context rot → chọn lọc cái đưa vào cũng quan trọng như dung lượng.

### 2. Embeddings vs BM25

| Retriever | Khớp | Mạnh với | Yếu với |
| --- | --- | --- | --- |
| Embeddings | Ý nghĩa | Câu hỏi diễn đạt khác, mang tính khái niệm | Chuỗi chính xác, ID, mã lỗi |
| BM25 | Từ chính xác | Identifier, SKU, thuật ngữ kỹ thuật | Câu hỏi không dùng từ nào của tài liệu |

- Câu hỏi là identifier chính xác → BM25; câu hỏi khái niệm → embeddings; traffic lẫn lộn → hybrid.
- `input_type`: `query` cho câu hỏi, `document` cho tài liệu; không bỏ trống, không `None`.

### 3. Hybrid search

1. Chia chunk (vài trăm token trở xuống).
2. Tạo TF-IDF encoding và embedding cho từng chunk.
3. Lấy top chunk theo BM25 và theo embedding.
4. Trộn và dedupe bằng **rank fusion**.
5. Đưa top-K chunk vào prompt.

- Reference implementation của Anthropic: lấy **150** candidate từ mỗi retriever, trộn bằng **weighted Reciprocal Rank Fusion**.
- Trọng số mặc định **80% semantic / 20% BM25**, chỉnh được. Kho nhiều identifier (tên hàm, part number, mã lỗi) → tăng BM25; user hay diễn đạt khác → tăng semantic.
- Kể cả ở 80/20, BM25 vẫn đóng góp khoảng 39–45% kết quả cuối trong eval codebase.
- Trước khi thêm retriever thứ hai, kiểm xem có **embedding model chuyên domain** không: `voyage-code-4`, `voyage-law-2`, `voyage-finance-2`. Một số provider cho train tiếp trên dữ liệu riêng.

### 4. Chọn cả stack theo accuracy, latency, cost

- **Contextual retrieval**: Claude gắn ngữ cảnh riêng của chunk trước khi index; giúp khi chunk mất nghĩa ngoài tài liệu (vd hồ sơ SEC không ghi tên công ty hay kỳ). Chi phí trả một lần lúc ingestion: khoảng **$1.02 / triệu token tài liệu** với caching.
- **Reranking**: chấm lại tập candidate lớn, giữ vài cái tốt nhất. Thêm **100–200 ms** và khoảng **$0.002/query**. `rerank-3` chính xác nhất; `rerank-3-lite` tối ưu latency/cost.
- **Hybrid thuần** không cần LLM nhưng phải vận hành Elasticsearch.

| Giai đoạn (eval codebase) | Pass@10 |
| --- | --- |
| Baseline RAG | 87.15% |
| + Contextual embeddings | 92.34% (bước nhảy lớn nhất, ~+5 điểm) |
| + Hybrid search (BM25) | 93.21% |
| + Reranking | 95.26% |

Hướng dẫn chọn:

- Volume cao, nhạy chi phí → **chỉ contextual embeddings** (không có chi phí mỗi query).
- Production cân bằng → thêm hybrid search.
- Chính xác tối đa, chấp nhận chút latency → thêm reranking.
- Contextual embeddings thường cho hiệu năng/đồng tốt nhất.

### 5. Just-in-time retrieval

- Hợp khi dữ liệu đổi **nhanh hơn tốc độ dựng lại index**. `glob` và `grep` của Claude Code đọc file hiện tại, tránh index cũ. Cấu trúc thư mục và cách đặt tên cũng dẫn đường cho agent.
- Cái giá: khám phá lúc chạy chậm hơn tra cứu dựng sẵn; agent cần tool tốt và chỉ dẫn tốt, không thì dùng tool sai và nhồi nhiễu vào context.
- Hybrid: **preload** nội dung ổn định (như `CLAUDE.md`), phần còn lại khám phá khi cần. Hợp nội dung ít thay đổi như pháp lý, tài chính.
- Ví dụ chẩn đoán: embed monorepo mỗi đêm gây citation lỗi thời → chữa bằng **just-in-time retrieval**, không phải index nhanh hơn.

### 6. Cùng logic cho tool catalog và session dài

**Tool catalog** (tool definitions cũng là một "kho"):

- Đánh dấu tool `defer_loading: true` để chỉ load khi được tìm thấy. Biến thể có sẵn: `tool_search_tool_regex_20251119`, `tool_search_tool_bm25_20251119`.
- Tín hiệu thường gặp để dùng: definitions vượt **10K token** hoặc **hơn 10 tool**. Tool search thêm một bước search trước mỗi call → chỉ lời khi tiết kiệm context và độ chính xác chọn tool lớn hơn latency đó.
- Giữ **3–5 tool dùng nhiều nhất không defer**. Catalog nhỏ (vd 8 tool, mỗi cái < 100 token, dùng hầu như mọi request) → load thẳng.
- **Discovery dựa trên embedding**: tự viết search tool trả block `tool_reference` trong `tool_result`; mọi tool được tham chiếu vẫn phải định nghĩa trong mảng `tools` top-level (thường kèm `defer_loading: true`). BM25/regex có sẵn chỉ khớp từ/pattern, hỏng khi mô tả thưa và độ liên quan nằm ở không gian embedding.

**Session dài:**

- **Server-side compaction** là chiến lược chính: cho session chạy tiếp quá giới hạn mà vẫn giữ kết quả cũ.
- Tăng `max_tokens` làm **ít chỗ hơn** cho history (window chứa cả history và output mới).
- Upload lại tài liệu mỗi turn làm window đầy nhanh hơn.

## Ví dụ

- FAQ hiện tại + kế hoạch thêm 2,000 trang → dùng prompt caching bây giờ, thêm retrieval khi kho vượt ~200K token.
- Hay trượt part number chính xác với trọng số 80/20 → **tăng trọng số BM25**.
- Hàng triệu query biên lợi nhuận thấp → chỉ contextual embeddings.
- Core ổn định + archive lớn, cần trả lời nhanh → preload core + khám phá archive bằng tool.
- Session 3 giờ mất kết quả đầu → server-side compaction.

> [!warning] Bẫy thi
> 1. Mọi knowledge base có grounding đều cần RAG chunk + vector → sai dưới ~200K token.
> 2. Embedding khớp tốt identifier chính xác → sai, cần BM25 hoặc hybrid.
> 3. Defer mọi tool, kể cả bộ nhỏ dùng mỗi request → sai.
> 4. Coi BM25 tool search có sẵn là semantic search trên mô tả thưa → sai, viết custom embedding search tool.
> 5. Tăng `max_tokens` hoặc upload lại tài liệu để xử lý session dài → sai, dùng compaction.
> 6. Search bằng tool luôn tốt hơn load sẵn → tùy tốc độ thay đổi và kích thước dữ liệu.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[RAG pipeline - ingestion, contextual retrieval và reranking]]
- [[Tool search và progressive discovery]]
- [[Context window budgeting và compaction]]
- Nguồn: [CertSafari – 3.6 Retrieval strategies matched to data shape](https://www.certsafari.com/anthropic/claude-architect-professional/learn/retrieval-strategy-selection-full-context-embeddings-bm25-and-hybrid-search)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
