---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Capability bloat trong tool configuration]]"
  - "[[Prompt caching và Agent Skills]]"
---
> CCAR-P · Domain 3 · Lesson 3.8

> [!summary] Tóm tắt 1 phút
> - **Monolithic**: mọi tool definition load vào **mọi** request. **Progressive discovery**: chỉ giữ "lối vào" nhẹ (một search tool, hoặc name + description của Skill), definition đầy đủ load khi cần.
> - Tool definition chiếm context như message: load hết từ đầu vừa tốn context vừa làm chọn tool kém.
> - Defer bằng `defer_loading: true`, nhưng mỗi request **vẫn phải gửi** đủ definitions.
> - Không bao giờ defer chính search tool; giữ 3–5 tool hay dùng ở dạng không defer.
> - `ENABLE_TOOL_SEARCH=auto` **không** có nghĩa luôn defer: chỉ defer khi definitions vượt ngưỡng (10% context window).
> - Đáng dùng khi có khoảng 20+ tool; catalog nhỏ mà request nào cũng dùng thì load thẳng.
> - Prompt caching không giải quyết bloat (chỉ giảm giá). Rút gọn mô tả bằng tay không chữa số lượng tool lớn, còn làm search khớp kém.

## Định nghĩa

- **Monolithic strategy**: mọi tool definition load vào context ở **mọi** request, dùng hay không.
- **Progressive discovery**: chỉ giữ các "lối vào" nhẹ trong context (một search tool, hoặc name + description của Skill); definition đầy đủ chỉ load khi cần.

Tool definition chiếm context window y như message.

## Chi tiết

### 1. Cái giá của load hết từ đầu

- Bộ nhiều server (GitHub, Slack, Sentry, Grafana, Splunk) có thể tốn ~**55k token** chỉ cho definition.
- Quy tắc ngón tay cái Agent SDK: **50 tool ≈ 10–20K token**.
- **Độ chính xác chọn tool giảm khi quá ~30–50 tool load cùng lúc.** Vài tool thì còn xa; hàng trăm thì vượt xa.
- Context rot: definition không dùng cũng làm hại phần còn lại của window.
- Window to hơn **không** chữa độ chính xác chọn tool: quan trọng là **có bao nhiêu thứ trong context**, không phải còn bao nhiêu chỗ.

### 2. Tool search hoạt động thế nào

- Giảm footprint definition **hơn 85%**, chỉ load 3–5 tool mà request cần.
- Hai biến thể:
    - Regex (`tool_search_tool_regex_20251119`): Claude viết regex.
    - BM25 (`tool_search_tool_bm25_20251119`): Claude viết query ngôn ngữ tự nhiên.
- Search quét tên tool, mô tả, tên và mô tả argument → mô tả tốt giúp tool **được tìm thấy**.
- Bật: thêm một biến thể search vào danh sách tools, đặt `defer_loading: true` cho tool muốn giữ ngoài context.
- Luồng: search chạy **phía server**, trả block `tool_reference` (mặc định 5 kết quả; Claude đặt được `limit` từ 1 đến 10,000); API tự mở rộng thành definition đầy đủ.
- **Quy tắc then chốt**: `defer_loading` quyết định cái gì **vào context**, không quyết định cái gì nằm trong request. **Mọi request vẫn phải gửi đủ mọi definition**, kể cả cái bị defer.
- Quy tắc trong conversation loop:
    - Trả lại nội dung assistant nguyên vẹn, gồm block `server_tool_use` và `tool_search_tool_result`.
    - **Không bao giờ** gửi `tool_result` cho ID `srvtoolu_...` (API từ chối).
    - Chạy `tool_use` thường của tool được tìm thấy, trả `tool_result` thường.
    - Mảng `tool_references` rỗng = không khớp, không phải lỗi.
- Tool đã tìm thấy vẫn dùng được ở các turn sau mà không cần search lại.
- Deferred tool nằm ngoài prefix system → prompt caching vẫn hoạt động.
- Phải có ít nhất **một tool không defer**, thường chính là search tool. **Không bao giờ defer search tool.**

### 3. Agent SDK: `ENABLE_TOOL_SEARCH` (đặt qua option `env`)

| Giá trị | Hành vi |
| --- | --- |
| không đặt | Search bật, definition defer trên Opus 4.5, Sonnet 4.5, Haiku 4.5 trở lên. Quay về load sẵn với model cũ, `ANTHROPIC_BASE_URL` không phải first-party, hoặc Microsoft Foundry trên Azure |
| `true` | Search luôn bật kể cả base URL không first-party; request hỏng trên proxy không hỗ trợ `tool_reference` |
| `auto` | Chỉ bật khi definition có thể defer chiếm tới **10%** context window; dưới đó load hết |
| `auto:N` | Như auto với ngưỡng riêng (`auto:5` = 5%); N nhỏ thì bật sớm hơn |
| `false` | Tắt; mọi definition load mỗi turn |

Catalog SDK chứa được tới 10,000 tool.

### 4. Chọn chiến lược

Trade-off: tool search thêm **một turn tra cứu** (latency), đổi lại cắt mạnh baseline context. Đáng với khoảng **20+ tool** mà đa số nằm im mỗi turn.

| Tình huống | Chiến lược |
| --- | --- |
| Ít tool, hầu như mọi request đều dùng | Load hết, không search |
| ~20+ tool, đa số nằm im mỗi turn | Tool search, defer phần đuôi dài |
| Catalog lớn, vài tool dùng nhiều | Tool search, giữ 3–5 tool dùng nhiều nhất không defer |
| Toolset lớn cố định qua nhiều request | Prompt caching (giảm cost, không giảm context) |

Có thể kết hợp: tool search giữ bộ tool gọn, caching hạ giá phần còn load.

### 5. Skills: progressive discovery cho "know-how"

- Skill load 3 mức: metadata lúc khởi động → thân SKILL.md khi được kích hoạt → file đi kèm khi được đọc.
- Mỗi Skill tốn khoảng **100 token** context luôn bật (name + description).
- Tool search defer **schema** (hành động). Skill defer **quy trình** (workflow, reference schema, script). Script chạy qua bash, chỉ output vào context.
- Skill cần môi trường code execution. Tool search cần model hỗ trợ; Claude Opus 4.1 trở về trước không hỗ trợ.

### 6. Hybrid loading

- Claude Code load CLAUDE.md từ đầu, dùng `glob` và `grep` để kéo file khác khi cần.
- Khám phá lúc chạy chậm hơn dùng dữ liệu đã lấy sẵn; chỉ dẫn kém có thể phí context vào ngõ cụt.
- Quy tắc: **load cái gần như mọi request cần, defer phần còn lại.**

> [!warning] Bẫy thi
> - Prompt caching **không** giải quyết context bloat: giảm giá, không giảm token hay độ khó chọn tool.
> - Defer mọi tool không phải lúc nào cũng tốt; tool dùng thường xuyên nên load sẵn.
> - Rút gọn mô tả bằng tay không chữa số lượng tool lớn, còn làm search khớp kém.
> - `auto` **không** có nghĩa luôn defer; chỉ defer khi vượt ngưỡng.
> - Defer thì vẫn phải gửi definition trong request.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Capability bloat trong tool configuration]]
- [[Retrieval strategy - full context, embeddings, BM25, hybrid]]
- [[Prompt caching và Agent Skills]]
- Nguồn: [CertSafari – 3.8 Progressive discovery vs monolithic context](https://www.certsafari.com/anthropic/claude-architect-professional/learn/tool-search-vs-loading-every-tool-definition-up-front)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
