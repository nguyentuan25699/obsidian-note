---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Task decomposition patterns]]"
  - "[[MCP, direct tools hay agent-to-agent]]"
---
> CCAR-P · Domain 1 · Lesson 1.4 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Multi-agent**: nhiều instance Claude, mỗi cái có context riêng. Thường gồm một **coordinator** (lập kế hoạch, giao việc, tổng hợp) và các **subagent** (làm việc trong context riêng, trả về kết quả rút gọn).
> - Câu hỏi quan trọng nhất là **có nên tách không**. Mặc định là một agent; prompt tốt hơn cho một agent thường cho kết quả tương đương.
> - Cái giá: khoảng **3–10x token** và thường **lâu hơn**. Cái mua được là độ kỹ (coverage), không phải tốc độ hay tiết kiệm.
> - Chỉ tách khi có lý do: context pollution, việc song song độc lập, hoặc cần chuyên môn hóa (20+ tool, các mode xung đột).
> - Tách **theo context**, không tách theo role (planner/implementer/tester).
> - Subagent chỉ thấy brief → brief phải đủ objective, output format, tools, boundaries. Không khai báo `tools` thì subagent **thừa hưởng mọi tool** của parent, không bị giới hạn.
> - Managed Agents: delegation chỉ **1 cấp** (agent được liệt kê không tự điều phối subagent của nó), tối đa 25 child thread; predefined subagent bị **ghim version**, cập nhật nó không làm coordinator tự dùng bản mới.

## Định nghĩa

**Multi-agent system**: nhiều instance Claude, mỗi cái có **context riêng**, phối hợp để hoàn thành một việc. Thường có một **coordinator** (lập kế hoạch, giao việc, tổng hợp) và các **subagent** (làm việc trong context riêng, chỉ trả về kết quả rút gọn).

Câu hỏi thiết kế quan trọng nhất: **có nên tách không?** Mặc định là **một agent**; prompt tốt hơn cho một agent thường cho kết quả tương đương.

## Chi tiết

### 1. Cái giá của việc tách

- Multi-agent thường tốn khoảng **3–10x token** so với một agent cho cùng việc (context lặp ở nhiều agent, tin nhắn điều phối, tóm tắt bàn giao).
- Thường **chạy lâu hơn** tổng thể vì tổng lượng tính toán tăng. Song song mua được **độ kỹ (thoroughness)**, không phải tốc độ.
- Managed Agents có **session budget** giới hạn tổng chi tiêu, kể cả workflow.

### 2. Ba lý do để tách

| Lý do | Dấu hiệu khi dùng một agent | Cái giá |
| --- | --- | --- |
| Context pollution | Một subtask thêm hơn ~1000 token tài liệu mà task chính không cần (vd cả lịch sử đơn hàng khi đang chẩn đoán lỗi kỹ thuật) | Bàn giao có thể mất chi tiết nếu tiêu chí trích xuất không rõ |
| Parallel breadth | Các khía cạnh độc lập (research nhiều nguồn, test nhiều component) | Tốn nhiều token hơn; thường lâu hơn |
| Specialisation | 20+ tools, tool từ các domain không liên quan, hoặc các mode hành vi xung đột | Routing phức tạp; route sai cho kết quả kém |

Không có dấu hiệu nào → giữ một agent.

### 3. Vạch ranh giới ở đâu

- Tách theo **context**, **không theo role**.
- Tách theo role (planner, implementer, tester, reviewer) tạo "trò chơi tam sao thất bản": mỗi lần bàn giao mất chi tiết. Một thí nghiệm cho thấy agent tốn token điều phối nhiều hơn làm việc.
- Ranh giới tốt: các hướng research độc lập, component có API contract rõ, việc verify kiểu black-box chỉ chạy test.
- Ranh giới xấu: các giai đoạn tuần tự của cùng một feature, component gắn chặt, việc phụ thuộc shared state.
- Agent build feature **cũng nên viết test** cho nó, vì nó đang giữ context.

### 4. Coordinator và context cô lập

- Mỗi subagent bắt đầu một conversation mới. Tool call và kết quả trung gian nằm trong nó; **chỉ final message trả về parent**.
- Cô lập là cô lập **conversation, không phải môi trường**: trong Managed Agents, mọi agent trong session dùng chung sandbox, filesystem, vault credentials. Mỗi agent chạy trong **session thread** riêng (event stream cô lập context). Thread tồn tại lâu, coordinator có thể hỏi tiếp.
- Chọn công cụ:
    - **Subagent**: một việc phụ mà tài liệu làm việc không nên lẫn vào cuộc chính.
    - **Agent team teammate**: nhiều session phối hợp, có task list chung và nhắn tin qua lại. **Experimental, tắt mặc định**.
    - **Scripted/dynamic workflow**: việc quá lớn so với vài subagent.

### 5. Fan-out song song

- Subagent độc lập có thể chạy cùng turn; cả batch xong trong thời gian của cái **chậm nhất**, không phải tổng.
- Coordinator phải **gọi tất cả trong cùng một turn**. Gọi tuần tự thì mất song song; gộp thành một subagent thì mất cả song song lẫn instruction tập trung.
- Hệ thống multi-agent research của Anthropic: lead agent chia query thành các facet, mỗi facet một subagent → chính xác hơn hẳn một agent, đổi lại tốn hơn.

### 6. Viết brief cho subagent

Subagent chỉ thấy: system prompt của nó, context cấp project (vd CLAUDE.md) và task message. Nó **không thấy** các turn của coordinator, yêu cầu của user, file đã đọc, quyết định đã ra. Brief mơ hồ như "tìm root cause" hay "giờ kiểm module kia" sẽ hỏng.

Brief tự đủ gồm 4 phần:

1. **Objective**: việc cụ thể, kèm các sự thật liên quan từ context của coordinator.
2. **Output format**: chính xác phải trả gì (final message là tất cả những gì coordinator thấy).
3. **Tools**: bộ tối thiểu cần dùng, đặt trên subagent definition.
4. **Boundaries**: không được đụng vào gì, khi nào dừng.

- `description` của subagent quyết định khi nào coordinator gọi nó; mô tả mơ hồ → route sai.
- **Không khai báo field `tools` = subagent thừa hưởng mọi tool dành cho subagent.** Reviewer read-only → chỉ `Read` và `Grep`, không thể sửa nhầm.

### 7. Cấu hình theo từng nền tảng (phần 2)

**Managed Agents – block `multiagent`** (type `multiagent_20261001`). Subagents và dynamic workflows **bật mặc định**, có thể thêm advisor.

| Cách | Ai điều khiển | Chọn khi | Lưu ý |
| --- | --- | --- | --- |
| Subagents | Agent giao việc, đọc report; thread còn nên hỏi tiếp được | Cần follow-up hoặc specialist có prompt/tool riêng | Chỉ **1 cấp**; tối đa **25 child thread**/session (tính cả thread idle) |
| Dynamic workflows | Agent viết chương trình chạy nhiều agent theo phase ở background | Audit, migration, deep research, cross-check | Không follow-up được; đặt **session budget** |
| Advisor | Một agent làm, hỏi advisor model giữa turn | Cần phán đoán mạnh hơn ở bước plan/review | Chỉ primary thread được hỏi; tính tiền theo giá advisor |

- **Predefined agent**: tạo trước, liệt kê theo ID, có model/system prompt/tools/MCP/skills riêng. **Inline agent**: định nghĩa lúc giao việc, thừa hưởng của coordinator, **bật mặc định**.
- Muốn specialist có tool mà coordinator không có → phải là **predefined** (inline không thu hẹp được).
- Chỉ cho dùng agent đã liệt kê: `inline_agents: {"type": "disabled"}` ở **cả** `subagents` và `workflows`; mỗi list khi đó cần ít nhất 1 agent, không thì **400**. `subagents.predefined_agents` và `workflows.predefined_agents` là hai list riêng.
- **Pinning**: tham chiếu bị ghim vào version tại lúc tạo/cập nhật coordinator. Sửa subagent sau đó **không tự áp dụng** cho đến khi cập nhật list của coordinator.
- Liệt kê một agent có `multiagent` riêng → **400** (chỉ 1 cấp). Tối đa **20 agent khác nhau**/list. Mọi agent trong list phải ghim cùng `inference_geo` với coordinator, hoặc không agent nào ghim.

**Agent SDK – `AgentDefinition`** (khai báo trong option `agents`, hoặc file markdown ở `.claude/agents/`; thêm `Agent` vào `allowed_tools` để giao việc không cần duyệt):

| Field | Bắt buộc | Vai trò |
| --- | --- | --- |
| `description` | Có | Tín hiệu routing |
| `prompt` | Có | System prompt: vai trò, chuyên môn, ràng buộc |
| `tools` | Không | Allowlist; không khai báo = thừa hưởng tất cả |
| `disallowedTools` | Không | Denylist; `mcp__server` bỏ mọi tool của server đó |
| `model` | Không | Alias (`haiku`, `inherit`) hoặc model ID |
| `maxTurns` | Không | Giới hạn turn; chạm giới hạn thì output đánh dấu **partial** |

**Claude Code**: Subagents (việc phụ, trả một bản tóm tắt) · Agent teams (session ngang hàng nhắn tin cho nhau, experimental, tắt mặc định) · Dynamic workflows (script chạy nhiều subagent và cross-check).

## Ví dụ

- Feature checkout với 4 agent theo role → để **một agent** implement và viết test; chỉ tách việc thật sự cô lập như black-box test runner.
- Coordinator chỉ nhận summary nhưng vẫn mở được `findings.md` → vì các agent chung sandbox và filesystem.
- Review PR song song bằng 3 subagent → gọi cả 3 trong **cùng một turn**.
- Chỉ helper được dùng GitHub MCP → predefined researcher liệt kê dưới `subagents`.
- Tìm root cause test chập chờn mà giữ context chính sạch → subagent.

> [!warning] Bẫy thi
> 1. "Chia cho nhiều agent song song thì nhanh hơn và rẻ hơn" → sai: tốn 3–10x token, thường lâu hơn; lợi ích là độ kỹ.
> 2. "Mỗi role một agent" → sai: tách theo context.
> 3. "Không khai báo `tools` thì subagent bị giới hạn" → sai: thừa hưởng tất cả.
> 4. "Cập nhật predefined subagent thì coordinator tự dùng bản mới" → sai: pinning.
> 5. "Coordinator có thể liệt kê một agent tự điều phối subagent của nó" → sai: chỉ 1 cấp.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Task decomposition patterns]]
- [[Capability bloat trong tool configuration]]
- Nguồn: [CertSafari – 1.4 phần 1: When to split and how to brief subagents](https://www.certsafari.com/anthropic/claude-architect-professional/learn/multi-agent-system-design-when-to-split-and-how-to-decompose) · [phần 2: Configuring coordinators and subagents](https://www.certsafari.com/anthropic/claude-architect-professional/learn/multi-agent-orchestration-in-managed-agents-the-agent-sdk-and-claude-code)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
