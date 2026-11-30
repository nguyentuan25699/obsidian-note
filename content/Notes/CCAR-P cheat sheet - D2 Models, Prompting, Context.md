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
> CCAR-P · Cheat sheet · Domain 2 – Models, Prompting & Context Engineering (13%)

## Định nghĩa

Một trang ôn nhanh cho Domain 2 – Models, Prompting & Context Engineering (13%): gặp tình huống nào trong đề thì chọn gì, những con số cần nhớ, và các câu "nghe đúng mà sai". Cần chi tiết thì bấm vào note ở cột cuối.

## Chi tiết

### Gặp tình huống → chọn

| Tình huống trong đề | Chọn | Note |
| --- | --- | --- |
| Cost cao, chất lượng ổn | Hạ effort trước, đổi tier sau | [[Chọn Claude model và cost per solved task]] |
| Cần biết giới hạn/capability của model | Models API | [[Chọn Claude model và cost per solved task]] |
| Cần output nhanh hơn, cùng chất lượng | Fast mode (Opus), chấp nhận giá premium | [[Chọn Claude model và cost per solved task]] |
| Bot thiếu nhất quán về tone | Role cụ thể trong system prompt | [[System prompt, prompt template và guardrails]] |
| Ép format output | Instruction + example (không dùng prefill) | [[System prompt, prompt template và guardrails]] |
| Label không nhất quán | Nhiều example đa dạng có tag | [[Few-shot và Chain-of-thought prompting]] |
| Cần audit đầy đủ suy luận | CoT thủ công trong tag | [[Few-shot và Chain-of-thought prompting]] |
| Tài liệu dài (~20k+ token) | Tài liệu lên đầu, quote trước | [[Few-shot và Chain-of-thought prompting]] |
| Session dài sắp đầy window | Server-side compaction; context editing cho tool result cũ | [[Context window budgeting và compaction]] |
| Prefix lặp lại nhiều | Prompt caching, xếp tầng ổn định trước | [[Prompt caching và Agent Skills]] |
| Loop dài bị miss cache dù chưa hết hạn | Thêm breakpoint thứ hai (20-block lookback) | [[Prompt caching và Agent Skills]] |
| Đóng gói quy trình dùng lại | Agent Skill (SKILL.md) | [[Prompt caching và Agent Skills]] |

### Số cần nhớ

- Giá per MTok (in/out): Fable 5.1 $10/$50 · Opus 5.5 $4/$20 · Sonnet 5.5 $2/$10 · Haiku 5.5 $0.10/$0.50 (prompt đến 100k token).
- Default effort: Fable 5.1 high, Opus 5.5 medium, Sonnet 5.5 high, Haiku 5.5 medium.
- Cả 4 model: 1M context, 128K max output.
- Cache: TTL 5 phút (1 giờ giá write 2x); write 5m = 1.25x; tối đa 4 breakpoint; prefix tối thiểu 512 token trên model hiện tại; lookback 20 block.
- Skill: `name` ≤ 64 ký tự, `description` ≤ 1024 ký tự; metadata ~100 token; thân SKILL.md < 500 dòng.
- Compaction SDK: `context_token_threshold` mặc định 100,000.

### Nghe đúng mà sai

- "Prefix đã cache không chiếm window" → sai, cache chỉ đổi giá.
- "Input + max_tokens vượt window là 400" → sai trên Claude 4.5+, chỉ riêng input vượt mới 400.
- "API tự cắt history cũ" → sai.
- "Rule NEVER là ràng buộc mạnh nhất" → sai, rule kèm lý do tốt hơn.
- "Prefill vẫn ép được format" → sai, không hỗ trợ từ Claude 4.6.
- "Đổi `tool_choice` mất toàn bộ cache" → sai, chỉ mất cache messages.
- "Tên Skill có thể chứa claude" → sai.

## Liên quan

- MOC: [[CCAR-P MOC]]
- Toàn bộ bẫy thi: [[CCAR-P bẫy thi tổng hợp]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
