---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Augmented LLM, Workflow và Agent]]"
  - "[[Multi-agent design và subagent]]"
---
> CCAR-P · Domain 1 · Lesson 1.5

> [!summary] Tóm tắt 1 phút
> - **Task decomposition**: chia yêu cầu khó thành subtask, mỗi subtask có call, prompt, tool set hoặc model riêng. Lợi: mỗi phần được tập trung hơn. Giá: thêm call là thêm latency và token, và mỗi lần bàn giao có thể mất context.
> - Câu hỏi trung tâm: **ai quyết các subtask?** Chaining, routing, parallelization: designer cố định lúc build. Orchestrator-workers: model quyết theo từng input lúc chạy.
> - Chaining chạy tuần tự nên **không nhanh hơn**; nó đổi latency lấy accuracy.
> - Routing cần phân loại chính xác và chọn model có chủ đích cho từng nhánh.
> - Agent song song mua coverage và độ tin cậy, không mua tốc độ hay tiết kiệm. Orchestrator-workers tốn N+1 call; có thể ghép orchestrator mạnh với worker rẻ.
> - Khớp giải pháp với nguyên nhân: nhiều call tool nhỏ → programmatic tool calling; context lẫn lộn → subagent hoặc lọc phía code; việc bulk không ai chờ → Message Batches (Batches không thay được tool loop chặt).
> - Context window to hơn **không chữa** context lộn xộn. Subagent không khai báo `tools` thì mất scoping.

## Định nghĩa

**Task decomposition**: chia một yêu cầu khó thành các subtask nhỏ, mỗi subtask do một model call/prompt/tool set/model riêng xử lý.

- **Vì sao giúp**: một call ôm nhiều thứ thì mỗi thứ được chú ý ít hơn; tách ra thì mỗi thứ được tập trung.
- **Cái giá**: thêm call = thêm latency và token; mỗi lần bàn giao có thể mất context.
- **Câu hỏi trung tâm: ai quyết định các subtask?** Chaining, routing, parallelization: designer cố định lúc build. Orchestrator-workers: model quyết theo từng input lúc chạy.

## Chi tiết

### Bảng tổng hợp

| Pattern | Ai quyết subtask | Dùng khi |
| --- | --- | --- |
| Prompt chaining | Designer, chuỗi cố định | Bước cố định rõ ràng; ưu tiên accuracy hơn latency |
| Routing | Designer, theo category | Category khác biệt, phân loại chính xác |
| Parallelization – sectioning | Designer, phần độc lập | Mỗi khía cạnh cần call tập trung |
| Parallelization – voting | Designer, lặp lại | Cần độ tin cậy cao hơn |
| Orchestrator-workers | Orchestrator, theo input | Subtask không đoán trước được |

### 1. Prompt chaining

- Chuỗi bước cố định, mỗi call lấy output call trước làm input. **Gate** = check bằng code giữa các bước.
- Latency cao hơn, đổi lại accuracy cao hơn.
- Ví dụ: biến báo cáo quý thành bảng markdown qua 4 bước extract → convert → sort → render, có check code sau bước 1.
- Claude Code dynamic workflows: một agent call trả list có cấu trúc (qua `schema`), rồi `pipeline` xử lý từng item.

### 2. Routing

- Phân loại input trước, rồi gửi đến bước chuyên biệt có prompt/tool/model riêng.
- Yêu cầu: category khác biệt và phân loại chính xác (LLM hoặc classifier truyền thống). Route sai = gửi việc đến chỗ không được thiết kế cho nó.
- Chọn model theo subtask:
    - **Haiku**: việc tần suất cao, nhạy latency/cost (classification, extraction đơn giản).
    - **Sonnet**: việc đa dụng hằng ngày, kể cả subagent volume cao.
    - **Opus** (hoặc lớp mạnh hơn): việc chậm, nhiều bước, trước đây chưa giải được (phần đuôi khó của workload).
    - Cách ghép này là tổng hợp của bài từ một bài blog, không phải quy tắc chính thức của Anthropic.
- Gán model ngẫu nhiên **không phải** routing. Trong Agent SDK mỗi subagent definition có field `model` tùy chọn.

### 3. Parallelization

- **Sectioning**: subtask độc lập chạy cạnh nhau (vd trả lời user đồng thời screen nội dung độc hại; chấm các khía cạnh khác nhau của eval).
- **Voting**: cùng một task chạy nhiều lần (vd nhiều prompt review lỗ hổng, flag nếu bất kỳ cái nào thấy). Moderation có thể chỉnh ngưỡng vote để cân false positive/false negative.
- Subtask độc lập song song xong trong thời gian của cái chậm nhất, **nhưng** ở cấp hệ thống multi-agent tốn ~3–10x token và thường lâu hơn tổng thể. Lợi ích chính: **thoroughness**.

### 4. Orchestrator-workers

- Model trung tâm đọc task, quyết subtask cho input đó, giao cho worker, tổng hợp.
- Hợp nhất: việc không đoán trước được subtask (vd sửa code không biết trước số file).
- Chi phí **N+1 call** (1 orchestrator + mỗi worker 1). Chất lượng phụ thuộc kế hoạch của orchestrator → dồn công vào prompt orchestrator.
- Mẹo tiết kiệm: orchestrator mạnh (Opus) + worker rẻ (Haiku).
- Tránh khi: task đơn giản một output, đường latency-critical, subtask luôn giống nhau.
- Managed Agents **dynamic workflows**: agent viết chương trình chạy nhiều agent theo phase ở background (audit, migration, deep research, cross-check). Nhớ đặt session budget.

### 5. Tách thành subagent trong Agent SDK

- Định nghĩa qua option `agents` trong code hoặc file markdown ở `.claude/agents/`; agent chính gọi qua **Agent tool**.
- Mỗi subagent có conversation riêng; chỉ final message trả về → giữ output tool cồng kềnh ngoài context chính, kể cả khi không chạy song song.
- `AgentDefinition`: `description` (bắt buộc, dùng để route), `prompt` (bắt buộc), `tools` (allowlist; không khai báo = thừa hưởng tất cả), `disallowedTools` (denylist), `model` (override).
- Ví dụ audit codebase: 3 subagent security, code quality, test coverage chạy đồng thời. Phương án bị loại:
    - Một prompt làm cả 3 tuần tự: context đầy output tool, chất lượng giảm.
    - Một MCP server expose mọi check làm tool: agent có ~20+ tool chọn kém.
    - Context window lớn hơn + extended thinking: chất lượng có thể giảm khi context lớn, nhiều chỗ hơn không chữa được lộn xộn.

### 6. Programmatic tool calling và Batches

- **Programmatic tool calling**: Claude viết code gọi tool của bạn bên trong code execution container. Loop chạy trong container, không phải mỗi call một round trip qua model → giảm latency và token vì dữ liệu được lọc trước khi vào context. Ví dụ: kiểm budget 20 nhân viên trong một script, chỉ trả về người vượt. Cần code execution tool `code_execution_20260120` trở lên.
- **Message Batches API**: bất đồng bộ, độc lập; hợp việc bulk không gấp, đa số xong trong 1 giờ, nhưng kết quả **không đưa được vào bước tiếp theo của loop đang chạy**.
- Một subagent cho mỗi tool call = thêm overhead.

**Khớp giải pháp với nguyên nhân:**

- Nhiều tool call nhỏ trong một bước → programmatic tool calling.
- Việc không liên quan chồng chất trong một context → subagents.
- Việc bulk không ai chờ kết quả → batches.

> [!warning] Bẫy thi
> 1. Chaining **không nhanh hơn**: chạy tuần tự, đổi latency lấy accuracy.
> 2. Agent song song mua coverage và độ tin cậy, không mua tốc độ hay tiết kiệm.
> 3. Orchestrator-workers không phải mặc định; chỉ khi subtask phải chọn lúc chạy.
> 4. Routing cần phân loại chính xác và chọn model có chủ đích.
> 5. Không khai báo `tools` = mất scoping.
> 6. Batches không thay được tool loop chặt.
> 7. Context window to hơn không chữa context clutter; subagent hoặc lọc phía code mới chữa.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Augmented LLM, Workflow và Agent]]
- [[Multi-agent design và subagent]]
- [[Tối ưu cost và latency cho Claude]]
- Nguồn: [CertSafari – 1.5 Task decomposition patterns](https://www.certsafari.com/anthropic/claude-architect-professional/learn/task-decomposition-with-workflow-patterns-chaining-routing-parallelization)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
