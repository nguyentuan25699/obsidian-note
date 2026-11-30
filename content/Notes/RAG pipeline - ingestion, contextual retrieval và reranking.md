---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Retrieval strategy - full context, embeddings, BM25, hybrid]]"
  - "[[Prompt caching và Agent Skills]]"
---
> CCAR-P · Domain 3 · Lesson 3.5 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **RAG**: chia tài liệu thành chunk, embed từng chunk, lưu vector database; khi có câu hỏi thì lấy chunk gần nhất đưa vào prompt. Kho dưới khoảng **200K token** thì đưa nguyên vào prompt + caching, chưa cần RAG.
> - Luôn đặt `input_type` (`document` khi index, `query` khi hỏi); bỏ đi vì "model tự xử lý" là sai.
> - **Contextual retrieval**: trước khi index, viết ngữ cảnh 50–100 token **riêng cho từng chunk** (không dùng tóm tắt chung của tài liệu), áp cho **cả** embedding lẫn BM25.
> - Pipeline lúc query: search cả hai index → fusion → rerank → top-k. Gộp đủ các bước giảm 67% tỉ lệ retrieval thất bại trong test của Anthropic.
> - Chọn k bằng test, không phải "càng ít chunk càng tốt". Quantization hay `output_dimension` chỉ giảm size/cost, không chữa thiếu chunk.
> - Caching vẫn có ích khi câu hỏi khác nhau; xáo thứ tự chunk giữa các tài liệu thì mất cache hit.
> - Citations tắt mặc định: dùng block `search_result` và bật `citations.enabled`. Nhớ: voyage-law-2 chỉ 16k; voyage-context-4 cần `contextualized_embed()`; voyage-multimodal-3.5 cần `multimodal_embed()`.

## Định nghĩa

- **RAG (Retrieval-Augmented Generation)**: chia kho tài liệu thành **chunk**, tạo vector (embedding) cho từng chunk, lưu vào vector database; khi có câu hỏi, lấy các chunk gần nhất đưa vào prompt.
- **Contextual retrieval**: trước khi index, **viết ngữ cảnh của tài liệu vào từng chunk**, để cả vector index lẫn BM25 index tìm được những chunk mà nếu đứng một mình thì vô nghĩa.

## Chi tiết

### Phần 1 – Ingestion

**1. Có cần RAG không?**

- Knowledge base dưới khoảng **200,000 token (~500 trang)** → đưa **nguyên** vào prompt, dùng prompt caching cho nhanh và rẻ.
- Chỉ dùng RAG khi kho tài liệu không còn vừa context window.
- Ingestion: chia chunk (thường vài trăm token trở xuống) → embed từng chunk → lưu vector. Lúc query: thêm chunk gần nhất vào prompt.

**2. Quy tắc chunking**

- **Kích thước, ranh giới, overlap** đều ảnh hưởng retrieval → chỉnh và đo.
- Chia theo heading giữ nguyên subsection; character splitter cắt bất kể nghĩa.
- Bỏ overlap để index nhanh hơn = thay đổi chất lượng retrieval.
- **Mất ngữ cảnh**: chunk "revenue grew by 3%" không biết của công ty nào, quý nào. Hai cách chữa: (a) contextual retrieval; (b) model embedding chunk có ngữ cảnh như `voyage-context-4`.

**3. Embedding model**

Anthropic **không có** embedding model riêng; docs dùng Voyage AI làm ví dụ, nhưng nên so sánh vendor theo: dữ liệu train và độ phù hợp domain, hiệu năng suy luận (tốc độ tra cứu, latency end-to-end), khả năng tùy biến (train trên dữ liệu riêng).

| Model | Hàm gọi | Context length | Chọn khi |
| --- | --- | --- | --- |
| voyage-4-large | `embed()` | 32,000 | Chất lượng tổng quát và đa ngôn ngữ tốt nhất |
| voyage-4 | `embed()` | 32,000 | Cân bằng chất lượng và hiệu quả |
| voyage-4-lite | `embed()` | 32,000 | Ưu tiên latency và cost |
| voyage-code-4 | `embed()` | 32,000 | Kho code hoặc agentic coding |
| voyage-law-2 | `embed()` | **16,000** | Pháp lý |
| voyage-finance-2 | `embed()` | 32,000 | Tài chính |
| voyage-context-4 | **`contextualized_embed()`** | 120,000 với `enable_auto_chunking` | Vector chunk mang ngữ cảnh cả tài liệu |
| voyage-multimodal-3.5 | **`multimodal_embed()`** | 32,000 | Text, ảnh, video cùng lúc |

- Context length có giới hạn: chunk đã contextualize mà retrieve tệ hơn → có thể text thêm vào bị cắt → đổi model window lớn hơn.
- **`input_type` (quan trọng)**: `input_type="document"` cho chunk, `input_type="query"` cho câu hỏi. **Không bỏ trống, không đặt `None`** — Voyage thêm instruction retrieval khác nhau cho từng loại, giúp vector tốt hơn.
- Vector Voyage đã chuẩn hóa độ dài 1 → cosine similarity = dot product; Euclidean cho cùng thứ hạng.
- Giảm kích thước: `output_dtype` int8/uint8 giảm lưu trữ 4x, binary/ubinary 32x (mặc định `float` chính xác nhất); `output_dimension` dùng vector Matryoshka ngắn hơn (vd 256 thay 1024). Các cách này giảm cost/dung lượng nhưng **không chữa** việc thiếu chunk liên quan.

**4. Contextual embeddings và contextual BM25**

- Với mỗi chunk, Claude nhận **cả tài liệu + chunk**, trả về đoạn ngữ cảnh ngắn (thường **50–100 token**) định vị chunk trong tài liệu.
- Ngữ cảnh được **gắn trước chunk trước khi embed** (contextual embeddings) **và trước khi tokenize cho BM25** (contextual BM25).
- Text gốc vẫn ở trong chunk → BM25 vẫn khớp chuỗi chính xác (mã lỗi, product ID), giờ còn khớp được tên, kỳ báo cáo, tên file chỉ xuất hiện chỗ khác trong tài liệu.
- Pipeline hybrid giữ cả index lexical và vector vì embedding có thể bỏ sót chuỗi chính xác.
- Ngữ cảnh phải **riêng cho từng chunk**; gắn cùng một bản tóm tắt chung cho mọi chunk thì lợi rất ít.
- Prompt contextualizer đã được Anthropic test: cả tài liệu trong `<document>` (placeholder `{{WHOLE_DOCUMENT}}` **là tài liệu**), chunk trong `<chunk>`, yêu cầu chỉ trả ngữ cảnh ngắn gọn. Prompt riêng theo domain (vd có glossary) có thể tốt hơn.

**5. Prompt caching khi ingestion**

- Request của mỗi chunk lặp lại cả tài liệu → đặt tài liệu đầu tiên, đánh dấu cuối bằng `cache_control`. Chunk đầu ghi cache, chunk sau đọc với **giảm 90%**.
- Cache sống 5 phút → **xử lý tuần tự các chunk của từng tài liệu**, không xáo trộn giữa các tài liệu.
- Ví dụ: chunk 800 token, tài liệu 8k token, ngữ cảnh 100 token → khoảng **$1.02 / triệu token tài liệu**, trả một lần lúc ingestion. Dataset codebase 737 chunk: input cost từ ~$9.20 xuống ~$2.85.

### Phần 2 – Query time

**Pipeline (thứ tự quan trọng):** search cả hai index (BM25 + vector với `input_type="query"`) → **fuse và dedupe** bằng rank fusion → **rerank** → giữ **top-k** → đưa vào prompt.

- Reranker chấm độ liên quan từng candidate với query. Test của Anthropic: đưa vào **150** candidate, giữ **20** (Cohere reranker). Voyage có `rerank-3` (chính xác nhất) và `rerank-3-lite` (latency/cost thấp), gọi bằng `rerank()`.

| Pipeline | Tỉ lệ retrieval thất bại (top-20) | Giảm |
| --- | --- | --- |
| Standard embeddings | 5.7% | baseline |
| Contextual embeddings | 3.7% | 35% |
| Contextual embeddings + contextual BM25 | 2.9% | 49% |
| + Reranking | 1.9% | **67%** |

Lợi ích giữ được trên mọi embedding model được test (Gemini và Voyage lợi nhiều nhất).

**Chọn k và trade-off reranking**

- Rerank thêm một bước mỗi request, nhưng Claude nhận ít chunk hơn → generation rẻ và nhanh hơn.
- Nhiều candidate hơn → kết quả tốt hơn nhưng reranker chậm và đắt hơn → chọn pool theo latency budget.
- Đưa **20 chunk** tốt hơn 5 và 10 trong test của Anthropic, nhưng không phải luật chung → đo trên dữ liệu của bạn.
- **Pass@k**: chunk liên quan đã biết có nằm trong top k không. Một dataset codebase: embedding thường đạt 81% Pass@5, 90% Pass@20.

**Citable search results**

- Mỗi chunk đưa vào dưới dạng block **`search_result`** với field **bắt buộc** `source`, `title`, `content` (`content` là mảng text block, không ảnh/media). `source` là chuỗi ổn định bất kỳ (URL, hoặc ID nội bộ như `kb://article-1234`).
- **Citations tắt mặc định** → đặt `citations.enabled: true`. Mọi search result trong một request phải cùng setting citations.
- Hai cách đưa vào: (1) custom retrieval tool (vd `search_knowledge_base`) trả `search_result` trong `tool_result` — dùng `tool_choice` để ép gọi nếu retrieval phải luôn chạy; (2) tự lấy chunk và đặt `search_result` trực tiếp trong user message. Không cần prompt đặc biệt để có citation.
- Hỗ trợ mọi model active, trừ Claude Haiku 3.
- Tách ngữ cảnh sinh ra khỏi text chunk gốc có thể cải thiện câu trả lời → kiểm bằng eval.

**Cache phần context retrieve**

- Thứ tự prefix: **tools → system → messages**; nội dung tĩnh trước.
- **Một breakpoint `cache_control` ở cuối phần nội dung tĩnh**; câu hỏi thay đổi đặt sau vẫn không ngăn cache hit. Block `search_result` nhận `cache_control` trực tiếp.
- Sai: breakpoint trên câu hỏi (không cache được gì chung), hoặc trên câu đầu system prompt (tài liệu không được cache).

## Ví dụ

- Knowledge base 150k token, đổi hàng tháng → nhét vào prompt + caching, **không** cần vector database.
- Muốn giữ tìm kiếm lexical chính xác mà thêm grounding tài liệu → gắn **cùng** text ngữ cảnh trước khi tokenize BM25.
- Không thấy citation → vì citations tắt mặc định, chưa đặt `citations.enabled: true`.
- Ba thứ giảm retrieval failure: contextual embeddings, contextual BM25 trên cùng text đã contextualize, reranking. (Temperature, binary quantization, bỏ overlap thì không.)

> [!warning] Bẫy thi
> - Bỏ `input_type` vì "model tự xử lý cả hai" → sai.
> - Chỉ thêm ngữ cảnh cho embedding, để BM25 trên text thô → sai.
> - Dùng tóm tắt chung của tài liệu thay ngữ cảnh riêng từng chunk → sai.
> - Xáo thứ tự chunk giữa các tài liệu → mất cache hit.
> - Dùng quantization/`output_dimension` để chữa thiếu chunk → sai, chỉ giảm size/cost.
> - Đưa càng ít chunk càng tốt → sai, chọn k bằng test.
> - Caching vô ích khi câu hỏi khác nhau → sai.
> - Nhớ: voyage-law-2 chỉ 16k; voyage-context-4 cần `contextualized_embed()`; voyage-multimodal-3.5 cần `multimodal_embed()`.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Retrieval strategy - full context, embeddings, BM25, hybrid]]
- [[Prompt caching và Agent Skills]]
- Nguồn: [CertSafari – 3.5 phần 1: RAG ingestion](https://www.certsafari.com/anthropic/claude-architect-professional/learn/rag-pipeline-design-chunking-embeddings-and-hybrid-indexing) · [phần 2: Reranking, top-k and citable search results](https://www.certsafari.com/anthropic/claude-architect-professional/learn/contextual-retrieval-reranking-and-citable-search-results)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
