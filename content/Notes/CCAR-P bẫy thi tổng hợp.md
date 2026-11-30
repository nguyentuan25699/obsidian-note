---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
---
> CCAR-P · Ôn nhanh trước khi thi

## Định nghĩa

Trang này gom các **bẫy thi** của cả 38 lesson CCAR-P, mỗi dòng là một câu "nghe có vẻ đúng nhưng sai" kèm đáp án đúng. Cần giải thích chi tiết thì bấm vào note gốc ở đầu mỗi nhóm.

Bốn nguyên tắc gỡ được phần lớn câu hỏi:

1. **Đơn giản trước**: một call → workflow → agent → multi-agent; chỉ lên bậc khi có bằng chứng.
2. **Đo bằng eval của mình**: so bằng cost per completed task, không per token; số của vendor chỉ là định hướng.
3. **Cái gì bắt buộc thì dùng code/cấu hình** (hook, deny rule, gate, sandbox, managed settings), không dựa vào prompt hay CLAUDE.md.
4. **Sửa đúng tầng/nguyên nhân**: chẩn đoán trước, chữa sau.

## Chi tiết

### Domain 1 – Solution Design & Architecture

- [[Từ bài toán nghiệp vụ đến giải pháp Claude]]: chatbot không phải một task → tách task; quy trình nhiều hệ thống không tự cần agent; Agent SDK ≠ Managed Agents (khác ở ai vận hành runtime); chỉ thay **đúng bước đau**.
- [[Agent loop và feedback loop]]: `bash`, `text_editor`, `computer` vẫn do **app của bạn** chạy; `pause_turn` chưa xong → gửi lại; hành vi bắt buộc dùng hook; không tự chấm điểm; luôn có iteration cap.
- [[Augmented LLM, Workflow và Agent]]: có tool/nhiều call ≠ agent; hai check khác nhau song song là **sectioning**, không phải voting; check theo rule là programmatic gate, không phải evaluator-optimizer.
- [[Multi-agent design và subagent]]: multi-agent tốn 3–10x token, thường lâu hơn; tách theo **context** không theo role; không khai báo `tools` = thừa hưởng mọi tool; subagent predefined bị **pin version**; delegation chỉ 1 cấp.
- [[Task decomposition patterns]]: chaining không nhanh hơn; orchestrator-workers chỉ khi subtask quyết lúc chạy; batch không thay tool loop; window to hơn không chữa context clutter.
- [[Business value pillars cho giải pháp Claude]]: giá/token thấp ≠ rẻ; batch không hợp SLA tương tác; fast mode trượt pillar cost; làm việc cũ nhanh hơn là productivity, không phải transformation.

### Domain 2 – Models, Prompting & Context Engineering

- [[Chọn Claude model và cost per solved task]]: fast mode là **cùng model**, đắt hơn; giảm chi phí: **effort trước, tier sau**; giới hạn/capability lấy từ **Models API**; batch giảm 50% cho mọi model active.
- [[System prompt, prompt template và guardrails]]: rule kèm lý do tốt hơn "NEVER"; **prefill không còn từ Claude 4.6**; instruction của bạn không đặt trong `tool_result`; tài liệu retrieve không đặt trong system prompt; chống lộ prompt không miễn phí.
- [[Few-shot và Chain-of-thought prompting]]: label drift sửa bằng example đa dạng có tag; thinking block là **tóm tắt**, có thể rỗng; tài liệu dài đặt **lên đầu**, câu hỏi để sau.
- [[Context window budgeting và compaction]]: prefix đã cache **vẫn chiếm window**; 400 chỉ khi **riêng input** vượt; API không tự cắt history; tổng SDK bị server tool thổi phồng; xóa thinking làm vỡ cache.
- [[Prompt caching và Agent Skills]]: TTL tính từ **lúc bắt đầu request**; tối đa 4 breakpoint; loop dài cần breakpoint thứ hai (20-block lookback); đổi `tool_choice` chỉ mất cache messages; tên Skill cấm "claude"/"anthropic"; Skill trên claude.ai chỉ người upload dùng.

### Domain 3 – Integration

- [[Capability bloat trong tool configuration]]: `allowedTools` **chỉ pre-approve**, không giới hạn; tool search không chữa tool trùng; caching không giảm bloat; CLAUDE.md không giữ tool ra ngoài; `bypassPermissions` + denylist **fail open**.
- [[MCP authorization và per-user credentials]]: chuyển tiếp token = **passthrough / confused deputy**; 403 là thiếu scope, không phải hết hạn; `canUseTool` không thấy mọi call (dùng hook); deny vẫn hiệu lực dưới bypass; proxy env var không phải ranh giới.
- [[Accuracy-latency trade-offs với effort và fast mode]]: xác định **đồng hồ** trước; streaming chỉ cải thiện TTFT; effort không điều khiển độ dài output; rẻ mỗi attempt ≠ rẻ mỗi task giải được.
- [[Telemetry và monitoring strategy cho Claude agents]]: ghim endpoint chưa đủ, phải ghim cả exporter selector; `session.id` bật mặc định; `cost_report` chỉ bucket ngày; Usage & Cost API không theo user; OTel chỉ báo cáo, gateway mới cưỡng chế cap.
- [[RAG pipeline - ingestion, contextual retrieval và reranking]]: luôn đặt `input_type`; thêm context cho **cả** embedding và BM25; ngữ cảnh riêng từng chunk; citations **tắt mặc định**; xử lý chunk tuần tự theo tài liệu để giữ cache.
- [[Retrieval strategy - full context, embeddings, BM25, hybrid]]: dưới ~200K token không cần RAG; embedding hay trượt ID chính xác; session dài dùng compaction, không tăng `max_tokens`.
- [[MCP, direct tools hay agent-to-agent]]: entry chỉ có `url` không có `type` bị đọc là stdio; Client SDK không có agent loop; MCP connector chỉ remote HTTPS, chỉ tools; subagent cùng session **chung credential**.
- [[Tool search và progressive discovery]]: defer vẫn phải gửi definition; không defer search tool; `auto` chỉ defer khi vượt ngưỡng; giữ 3–5 tool hay dùng không defer.

### Domain 4 – Evaluation, Testing & Optimization

- [[Evaluation metrics cho hệ thống Claude]]: cosine similarity đo **nhất quán**, không đo đúng; dùng percentile, không dùng trung bình; safety đo được khi có detector + cỡ mẫu + trần.
- [[Eval dataset và grader]]: volume chấm tự động hơn bộ nhỏ chấm tay; LLM grader cần người hiệu chỉnh; một lần chạy có thể là nhiễu.
- [[A-B testing prompt và versioned rollout]]: offline eval trước A/B; xem **từng segment**; agent ID trần không an toàn ở production; đổi pin production mới là release.
- [[Chẩn đoán lỗi hệ thống Claude]]: JSON đổi key là prompt thiếu quy định, không phải hallucination; chất lượng giảm → trả effort trước, rồi lên **một** tier; rate limit gây request lỗi, không gây output khác hình dạng.
- [[Tối ưu cost và latency cho Claude]]: TTL 1 giờ không luôn rẻ hơn; effort thấp không chống đầy context; context editing có thể tốn hơn tiết kiệm; batch rẻ hơn **và chậm hơn**; `max_tokens` 64k không làm request đắt hơn.
- [[OpenTelemetry cho Claude Code và Agent SDK]]: bật telemetry ≠ export; tăng interval không giảm series; `blocked_on_user` dài = người duyệt chậm; `input_tokens` không gồm cache read; cap USD dùng **session budget**, không poll rồi stop.

### Domain 5 – Governance, Safety & Risk Management

- [[Input và output guardrails cho ứng dụng Claude]]: refusal của Haiku screen = **harmful**; refusal là HTTP 200; parse `category`, không parse `explanation`; Haiku 5.5 không có fallback phía server; lách lặp lại → xử lý tài khoản.
- [[Least privilege và sandboxing cho Claude agents]]: `Bash(rm *)` không chặn `/bin/rm` hay `bash -c`; `denyRead` của sandbox không chặn tool Read; sandbox chỉ phủ Bash; credentials đặt ở user/managed settings.
- [[LLM failure modes]]: vừa window ≠ nhớ đầy đủ; model mạnh hơn không chữa indirect injection; phòng thủ prompt mang tính xác suất → red-team + least privilege.
- [[Human approval checkpoints trong Claude Code và Agent SDK]]: bypass chỉ tác động bước 4; allow trơn làm `canUseTool` im lặng; `dontAsk` từ chối ngay; deny rule không gỡ được; policy không áp cho custom tool; deny rủi ro cao của `auto` là cuối cùng.
- [[HIPAA, GDPR và data residency cho Claude]]: **ZDR không chặn** feature không eligible, HIPAA mới trả 400; BAA không phủ Console/Workbench; HIPAA readiness vĩnh viễn; workspace geo không đổi được; FedRAMP thuộc **môi trường**, không thuộc model.
- [[Bias, fairness và AI transparency]]: chuẩn hóa nguyên nhân rồi test lại (không chỉ disclaimer); fairness phải đo theo nhóm; watermark được phát hiện **không** chứng minh tác giả; không có watermark gần như không chứng minh gì.

### Domain 6 – Stakeholder Communication & Lifecycle

- [[Discovery và requirement gathering cho giải pháp Claude]]: không mặc định model mạnh nhất; một target accuracy không đủ; acceptance test viết **trước** code; test đạt mà user không vui → sửa ở thượng nguồn.
- [[Truyền đạt architecture trade-offs cho stakeholder]]: không có thiết kế "không rủi ro"; số Anthropic công bố không thay eval của bạn; nâng model là thay đổi hồ sơ rủi ro; extended thinking trả 400 từ Claude 4.7.
- [[Stakeholder expectations, SLA và pilot feedback]]: chỉ Priority Tier có mục tiêu 99.5%, cho capacity đã cam kết trên một model version; spend-cap 429 không có `retry-after`; capacity constraint không phải outage; ngày retirement của Bedrock/Google Cloud do họ đặt.
- [[Architecture documentation và CLAUDE.md]]: Managed Agents không phải hạ tầng của bạn; tăng effort không giảm cost; `@` import không giảm context; CLAUDE.md thư mục con load khi cần; sửa giữa session cần `/compact`, `/memory` hoặc session mới.
- [[Vòng đời giải pháp AI từ discovery đến retirement]]: không đặt runbook/caching trước requirement; khách không chạy hạ tầng → Managed Agents; capability eval bão hòa → chuyển vào regression suite; đọc `usage` sau khi `idle`.

### Domain 7 – Developer Productivity

- [[Claude Code settings, scopes và permission rules]]: mảng permission **gộp**, deny thắng; managed không phải file convention của team; server-managed không đến provider khác; mặc định **first-wins**; `disableBypassPermissionsMode` ≠ `allowManagedPermissionRulesOnly`; `model` không khóa model.
- [[Claude Code workflow - explore, plan, implement, commit]]: Accept edits không hỏi trước khi sửa file; `@` thư mục chỉ cho danh sách; `PostToolUse` không chặn được; hook không thêm tool; workflow có `prompt` chạy không cần `@claude`.
- [[Chẩn đoán cấu hình Claude Code]]: được đọc ≠ có hiệu lực; matcher mảng dưới `PreToolUse` vô hiệu cả file; connected zero tools → Reconnect rồi debug log; spend-cap 429 không tự hết; autocompact thrashing phải đổi input.

## Liên quan

- MOC: [[CCAR-P MOC]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
