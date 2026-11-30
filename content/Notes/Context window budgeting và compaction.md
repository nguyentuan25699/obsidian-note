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
  - "[[Context Engineering Best Practice]]"
---
> CCAR-P · Domain 2 · Lesson 2.4 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Context window là một ngân sách chung**: system prompt, tool definitions, history (gồm tool result, ảnh, tài liệu) và output của turn (gồm extended thinking) đều rút từ cùng một quỹ.
> - Caching chỉ đổi **giá** của token; prefix đã cache vẫn chiếm chỗ trong window.
> - Chỉ khi riêng phần input vượt window mới bị lỗi 400. API **không tự cắt** history cũ.
> - Đo token đúng phải cộng cả `input_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`.
> - Khi trả tool result phải gửi lại thinking block nguyên vẹn, kèm signature.
> - Session dài: **compaction** (tóm tắt các turn cũ, server-side là cách chính) và **context editing** (xóa nội dung theo rule, vd tool result cũ). Mỗi lần xóa hay tóm tắt làm vỡ cache từ điểm đó trở đi.
> - Bẫy với server-side tool như web search: `cache_read_input_tokens` gồm cả lượt đọc từ call nội bộ của tool (vd context thật 63,000 hiện thành 334,400), làm SDK compaction chạy quá sớm. Chữa: dùng token counting endpoint, hoặc tránh SDK compaction khi dùng nhiều server tool.

## Định nghĩa

**Context window** là **một ngân sách token chung**. System prompt, tool definitions, message history (gồm tool result, ảnh, tài liệu) và output của turn (gồm extended thinking) đều rút từ cùng một quỹ.

**Caching đổi giá của token, không đổi việc token có bị tính hay không**: prefix đã cache vẫn chiếm chỗ trong window.

**Compaction** (tóm tắt các turn cũ) và **context editing** (xóa nội dung theo rule) là hai công cụ giữ session dài không tràn window.

## Chi tiết

### 1. Cái gì chiếm window

| Thành phần | Tính vào window? | Ghi chú |
| --- | --- | --- |
| System prompt | Có | Gửi mỗi request |
| Tool definitions | Có | Có mặt kể cả khi không tool nào được gọi |
| Messages (tool result, ảnh, tài liệu) | Có | Tăng dần mỗi turn vì turn cũ được giữ nguyên |
| Output, gồm extended thinking | Có | Giới hạn bởi `max_tokens` (tới 128k trên model 1M) |
| Prefix đã cache (`cache_read_input_tokens`, `cache_creation_input_tokens`) | Có | Chỉ ảnh hưởng giá |

- Model hiện tại (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1) có window 1M; model cũ như Sonnet 4.5 (deprecated) là 200k. Trên model 1M, cả window tính giá chuẩn, trừ Haiku 5.5 tăng giá với prompt > 100k token.
- Window to không có nghĩa nên lấp đầy: **context rot** — recall và độ chính xác giảm khi token tăng → ngân sách thấp hơn trần nhiều, cắt sớm.

### 2. Chuyện gì xảy ra ở giới hạn

- **Riêng input đã vượt window** → mọi model trả `400 invalid_request_error` ("prompt is too long"), không sinh gì.
- **Input vừa nhưng input + `max_tokens` vượt window**:
    - Model Claude 4.5 trở lên (gồm Opus 4.8) **nhận request**; nếu chạm giới hạn thì dừng với `stop_reason: "model_context_window_exceeded"`.
    - Model cũ hơn trả validation error, trừ khi bật beta header `model-context-window-exceeded-2025-08-26`.
- API thuần **không tự bỏ turn cũ** hay nới window. claude.ai có thể tự quản (kiểu FIFO), API thì giữ mọi turn. Code bỏ qua `stop_reason` sẽ coi output bị cắt là đầy đủ.

### 3. Thinking token qua các turn

- Trong turn sinh ra: thinking tính vào `max_tokens`, tính tiền như output, tính vào rate limit.
- Các turn sau, tùy họ model:
    - Opus 4.5+, Sonnet 4.6+, Haiku 5.5, Fable, Mythos **giữ** thinking block cũ theo mặc định → chiếm window và tính tiền như input ở mọi request sau.
    - Opus/Sonnet cũ và Haiku đến 4.5 **tự strip** → không chiếm window.
- **Quy tắc cứng khi dùng tool**: lúc trả tool result, **phải** kèm thinking block của assistant turn đó, **nguyên vẹn, có signature**. API kiểm signature và báo lỗi nếu bị sửa. Đây là trường hợp duy nhất bắt buộc gửi lại thinking.
- **Context awareness**: Sonnet 5, Sonnet 4.6, Sonnet 4.5, Haiku 4.5 nhận tag `<budget:token_budget>` và cảnh báo dung lượng còn lại sau tool call. Opus 4.7+, Sonnet 5.5, Haiku 5.5, Fable, Mythos thì không; các model này dùng task budgets (beta).

### 4. Đo token

- **Trước khi gọi**: endpoint token counting (`client.messages.count_tokens(...)`) nhận cùng input như message request, trả số input token.
- **Sau khi gọi**: object `usage`. Input chia ra `input_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens` — **cả 3 đều tính vào window**. Dashboard chỉ cộng `input_tokens` sẽ báo thiếu nghiêm trọng khi bật cache.
- Giới hạn của token counting:
    - Không nhận server tools (web search, code execution), MCP connector, ảnh/PDF dạng URL hoặc file source (gửi base64 để đếm). Với request có server tool/MCP → đọc `usage` của response thật.
    - Là **ước tính**, bỏ qua logic cache (`cache_control` không có tác dụng).
    - Tokenizer khác nhau theo model: Fable và Mythos dùng tokenizer của Opus 4.7, đếm nhiều hơn khoảng **30%** → so số đếm trước khi migrate.
    - Miễn phí nhưng có rate limit theo tier (5,000 RPM ở Start).

### 5. Giảm áp lực context từ tool

| Kỹ thuật | Giảm cái gì | Hợp nhất khi |
| --- | --- | --- |
| Tool search | Tool definitions load sẵn | Toolset lớn (20+), mỗi turn dùng ít |
| Programmatic tool calling | Round trip `tool_result` | Chuỗi call chạy được thành một script trong sandbox |
| Prompt caching | **Giá** của tool definitions lặp lại | Toolset ổn định qua nhiều request (vẫn chiếm window) |
| Context editing | `tool_result` cũ | Hội thoại dài, kết quả đầu đã cũ |

- **Không hiệu quả**: chuyển sang model 1M, tăng `max_tokens`, rút ngắn tên tool.
- Giải pháp cấu trúc: giao việc khám phá dài dòng cho **subagent** có window riêng, chỉ kết quả rút gọn quay về.

### 6. Compaction (phần 2)

Compaction thay các turn cũ bằng bản tóm tắt. **Server-side compaction** là chiến lược chính (beta cho Claude 4.6+ và Claude Mythos Preview).

| Cách | Ai quyết thời điểm | Code phải viết | Chạy nền? | Dùng khi |
| --- | --- | --- | --- | --- |
| Compaction on demand | Bạn (gửi request) | Loop xin tóm tắt và thay vào | Có | Muốn tự kiểm soát thời điểm, hoặc phải giữ các turn gần nhất kèm thinking |
| Compaction tại token threshold | API, tại ngưỡng bạn đặt | Một tham số trên request thường | Không (chạy trong request vượt ngưỡng) | Muốn API tự quản trong request thường |
| Client-side SDK compaction | Bạn | Call tóm tắt, prompt, viết lại history | Có | Đã có summarizer riêng thay cả history |

- Ưu tiên on-demand khi có: là lựa chọn server duy nhất **giữ thinking** của các turn được giữ lại.
- Threshold compaction: các turn chèn lại trên Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5 phải bỏ thinking.
- Compaction là một bước sampling thêm → tính vào rate limit và tiền. Server-side thường được ưu tiên hơn client-side.
- Client-side SDK compaction: TypeScript và Ruby SDK qua `tool_runner` với `compaction_control`. Tổng SDK = `input_tokens + cache_creation_input_tokens + cache_read_input_tokens + output_tokens`. `context_token_threshold` mặc định **100,000**. Ví dụ history giảm từ ~100k xuống ~2–3k. Có thể đặt `model` rẻ hơn hoặc `summary_prompt` riêng; nếu tự viết `summary_prompt` thì yêu cầu output bọc trong `<summary></summary>`.
- Hợp: task nhiều file dài, research có lưu tiến độ ra ngoài. Không hợp: task cần nhớ chính xác chi tiết đầu hoặc trạng thái nhiều biến.

> [!warning] Tổng SDK không phải lúc nào cũng đúng
> Với server-side tool (vd web search), `cache_read_input_tokens` gồm cả lượt đọc từ các call nội bộ của tool. Ví dụ context thật 63,000 token hiện thành 334,400 → compaction chạy quá sớm. Cách chữa: dùng token counting endpoint, hoặc tránh SDK compaction khi dùng nhiều server tool.

### 7. Context editing (phần 2)

Xóa nội dung theo rule khi vượt ngưỡng, **trước** khi prompt đến Claude; không tóm tắt.

- **Tool result clearing** (`clear_tool_uses_20250919`): hợp agent dùng nhiều tool; xóa tool result cũ nhất trước, thay bằng placeholder. `clear_tool_inputs: true` xóa cả tham số call. Setting: `trigger` (vd input_tokens 30,000), `keep` (vd 3 tool use gần nhất), `clear_at_least` (vd 5,000 token), `exclude_tools` (vd `web_search`).
- **Thinking block clearing** (`clear_thinking_20251015`): `keep` = `{type: "thinking_turns", value: N}` giữ N turn gần nhất, hoặc `"all"`. Mặc định giữ hết ở Opus 4.5+, Sonnet 4.6+, Haiku 5.5+, Fable, Mythos; model cũ chỉ giữ turn cuối.
- Client **giữ history đầy đủ, không sửa**; API áp edit ở mỗi request. **Không xóa** nội dung đã clear ở phía bạn.
- Trên Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5, context management phía server không làm invalid thinking block; sửa turn cũ phía client có thể làm invalid thinking ở mọi turn sau.
- Kết hợp **memory tool**: Claude được cảnh báo gần ngưỡng và lưu dữ kiện quan trọng vào file memory trước khi bị clear.
- Xem trước bằng token counting endpoint với cùng `context_management`: response cho `input_tokens` sau khi clear (vd 25,000) và `context_management.original_input_tokens` trước khi clear (vd 70,000).

### 8. Context management và prompt cache

Mọi thay đổi cắt cache hit tại điểm thay đổi đầu tiên; mỗi lần clear/compaction tốn một cache write → chỉ đáng khi edit đủ lớn.

| Hành động | Ảnh hưởng cache | Cách chỉnh |
| --- | --- | --- |
| Tool result clearing | Invalidate prefix mỗi lần clear | Đặt `clear_at_least` đủ lớn |
| Thinking clearing | Giữ = giữ cache; xóa = invalidate từ điểm đó | `keep: "all"` có lợi cho cache; `thinking_turns` nhỏ có lợi cho window |
| Compaction | Bản tóm tắt là nội dung mới phải cache | Đặt `cache_control` ở cuối system prompt |

- Có breakpoint ở block cuối system prompt → system prompt vẫn đọc từ cache sau compaction, chỉ bản tóm tắt phải write.
- Nội dung tĩnh đặt trước (tools, system, examples), đánh dấu cuối bằng `cache_control`. Không đặt breakpoint trên user message thay đổi, không đặt trên mọi block.

## Ví dụ

- 40,000 token cached + 5,000 uncached, không gọi tool → chiếm **45,000** token window (đáp án checkpoint, suy ra từ quy tắc phần đã cache vẫn tính vào window).
- Chat dài qua API thuần → mọi turn cũ còn nguyên, code của bạn phải tự quản.
- Input vừa, input + `max_tokens` tràn trên Opus 4.8 → **được nhận**, dừng với `model_context_window_exceeded` nếu chạm.
- Bật web search, cần số input mỗi request → đọc `usage` response thật, cộng 3 field input.
- 45 tool: tool search, programmatic tool calling, prompt caching giải 3 nguồn chi phí; tăng `max_tokens`, đổi model 1M, rút tên thì không.
- Session 3 giờ mất kết quả đầu → server-side compaction.

> [!warning] Bẫy thi
> - Prefix đã cache **vẫn** tính vào window; caching không giải phóng chỗ.
> - 400 chỉ xảy ra khi **riêng input** vượt window.
> - API thuần không tự cắt history.
> - Thinking block trên Haiku 5.5 tồn tại qua turn và làm tăng input cost — đây là thay đổi so với Haiku 4.5, không phải bug.
> - Xóa thinking không miễn phí: invalidate cache tại điểm xóa.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Prompt caching và Agent Skills]]
- [[Tool search và progressive discovery]]
- [[LLM failure modes]]
- Nguồn: [CertSafari – 2.4 phần 1: Context window budgeting](https://www.certsafari.com/anthropic/claude-architect-professional/learn/context-window-budgeting-what-counts-and-how-to-measure-it) · [phần 2: Compaction and context editing](https://www.certsafari.com/anthropic/claude-architect-professional/learn/managing-long-conversations-compaction-context-editing-and-cache-trade-offs)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
