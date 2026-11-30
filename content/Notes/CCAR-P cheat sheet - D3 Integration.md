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
> CCAR-P · Cheat sheet · Domain 3 – Integration (19%)

## Định nghĩa

Một trang ôn nhanh cho Domain 3 – Integration (19%): gặp tình huống nào trong đề thì chọn gì, những con số cần nhớ, và các câu "nghe đúng mà sai". Cần chi tiết thì bấm vào note ở cột cuối.

## Chi tiết

### Gặp tình huống → chọn

| Tình huống trong đề | Chọn | Note |
| --- | --- | --- |
| Agent chọn sai giữa hai tool giống nhau | Gộp hoặc namespace (không phải tool search) | [[Capability bloat trong tool configuration]] |
| Catalog 20+ tool, mỗi turn dùng ít | Tool search, `defer_loading` | [[Tool search và progressive discovery]] |
| CI headless khép kín | Allowlist + `dontAsk` | [[Capability bloat trong tool configuration]] |
| MCP server chuyển token user sang API khác | Token passthrough → kiểm audience, token riêng cho downstream | [[MCP authorization và per-user credentials]] |
| 403 `insufficient_scope` | Step-up với hợp scope | [[MCP authorization và per-user credentials]] |
| Kiểm soát phải thấy mọi tool call | Hook (không phải `canUseTool`) | [[MCP authorization và per-user credentials]] |
| Agent không được thấy secret | Inject credential tại egress / proxy terminate TLS | [[MCP authorization và per-user credentials]] |
| UI cảm giác chậm | Streaming (chỉ cải thiện TTFT) | [[Accuracy-latency trade-offs với effort và fast mode]] |
| Cần nhanh hơn, giữ chất lượng, chịu giá | Fast mode | [[Accuracy-latency trade-offs với effort và fast mode]] |
| Chi phí theo workspace/model | Usage & Cost API | [[Telemetry và monitoring strategy cho Claude agents]] |
| Chi phí theo user, mọi provider | OTel (chỉ báo cáo) / gateway (cưỡng chế cap) | [[Telemetry và monitoring strategy cho Claude agents]] |
| Kho dưới ~200K token | Đưa nguyên vào prompt + caching | [[Retrieval strategy - full context, embeddings, BM25, hybrid]] |
| Hỏi bằng ID, mã lỗi chính xác | BM25 hoặc hybrid (tăng trọng số BM25) | [[Retrieval strategy - full context, embeddings, BM25, hybrid]] |
| Chunk mất ngữ cảnh | Contextual retrieval (cho cả embedding và BM25) | [[RAG pipeline - ingestion, contextual retrieval và reranking]] |
| Dữ liệu đổi nhanh hơn index | Just-in-time retrieval | [[Retrieval strategy - full context, embeddings, BM25, hybrid]] |
| Một app, một hệ thống, mình kiểm schema | Direct tool | [[MCP, direct tools hay agent-to-agent]] |
| Nhiều client dùng chung, vendor có server | MCP server | [[MCP, direct tools hay agent-to-agent]] |
| Cần phán đoán và toolset riêng | Another agent | [[MCP, direct tools hay agent-to-agent]] |

### Số cần nhớ

- 50 tool ≈ 10–20K token; chọn tool kém đi khi quá khoảng 30–50 tool.
- Tool search giảm hơn 85% token definitions; `ENABLE_TOOL_SEARCH=auto` ngưỡng 10%.
- Hybrid mặc định 80% semantic / 20% BM25; rerank 150 → giữ 20; reranking thêm 100–200 ms.
- Retrieval thất bại top-20: 5.7% → 3.7% → 2.9% → 1.9% (giảm 67%).
- Contextual retrieval: ngữ cảnh 50–100 token/chunk, khoảng $1.02/triệu token tài liệu.
- Usage & Cost API: dữ liệu sau ~5 phút, poll ~1 lần/phút; cost chỉ bucket ngày.

### Nghe đúng mà sai

- "`allowedTools` giới hạn agent" → sai, chỉ pre-approve.
- "Prompt caching chữa context bloat" → sai, chỉ giảm giá.
- "`canUseTool` thấy mọi call" → sai, chỉ call chưa được quyết ở bước trước.
- "Biến HTTP_PROXY là ranh giới mạng" → sai.
- "Bỏ `input_type` vì model tự xử lý" → sai.
- "Entry MCP chỉ có `url` chạy được" → sai, thiếu `type` bị đọc là stdio.
- "MCP connector của Messages API chạy được server local" → sai, chỉ remote HTTPS.

## Liên quan

- MOC: [[CCAR-P MOC]]
- Toàn bộ bẫy thi: [[CCAR-P bẫy thi tổng hợp]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
