---
date: 2026-11-30
type: moc
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[index|Home]]"
  - "[[CCDV-F MOC]]"
  - "[[Agentic coding MOC]]"
---
Ôn thi **Claude Certified Architect – Professional (CCAR-P)** của Anthropic: 38 lesson, 7 domain. Mỗi note dưới đây tóm tắt một lesson (lesson 2 trang được gộp vào một note), giữ thuật ngữ tiếng Anh như trong đề. Nguồn: [CertSafari – CCAR-P learn](https://www.certsafari.com/anthropic/claude-architect-professional/learn).

## Bắt đầu từ đây

Sợi chỉ xuyên suốt cả 7 domain: **bắt đầu từ cách đơn giản nhất, đo bằng số liệu trên eval của chính mình, chỉ thêm độ phức tạp khi có bằng chứng.** Khi phân vân giữa các đáp án, đáp án đúng thường là cách rẻ hơn, đơn giản hơn, có eval chứng minh, và dùng code (hook, gate, cấu hình) thay vì dựa vào prompt cho những việc bắt buộc.

| Domain | Chủ đề | Lesson | Trọng số đề |
| --- | --- | --- | --- |
| D3 | Integration | 8 | 19% |
| D1 | Solution Design & Architecture | 6 | 17% |
| D4 | Evaluation, Testing & Optimization | 6 | 16% |
| D5 | Governance, Safety & Risk Management | 5 | 14% |
| D6 | Stakeholder Communication & Lifecycle | 5 | 14% |
| D2 | Models, Prompting & Context Engineering | 5 | 13% |
| D7 | Developer Productivity & Operational Enablement | 3 | 7% |

> [!tip] Cách đọc
> Mỗi note mở đầu bằng khối **Tóm tắt 1 phút**, sau đó là Định nghĩa → Chi tiết → Ví dụ (đáp án checkpoint) → **Bẫy thi** → Liên quan. Ôn nhanh: đọc cheat sheet của từng domain ở mục Ôn tập, rồi lướt các khối "Tóm tắt 1 phút".

## Khái niệm

### Domain 1 – Solution Design & Architecture (17%)

1. [[Từ bài toán nghiệp vụ đến giải pháp Claude]] — process-first, solution shape, build path, model tier, success criteria
2. [[Agent loop và feedback loop]] — `stop_reason`, ai chạy tool, hooks, graded outcomes
3. [[Augmented LLM, Workflow và Agent]] — ai quyết bước tiếp theo, chọn pattern
4. [[Multi-agent design và subagent]] — khi nào tách, brief subagent, `multiagent` block, `AgentDefinition`
5. [[Task decomposition patterns]] — chaining, routing, parallelization, orchestrator-workers
6. [[Business value pillars cho giải pháp Claude]] — cost, efficiency, SLA, productivity, transformation

### Domain 2 – Models, Prompting & Context Engineering (13%)

1. [[Chọn Claude model và cost per solved task]] — lineup, fast mode, Models API, effort trước tier
2. [[System prompt, prompt template và guardrails]] — role-first, template, jailbreak, prompt injection, hallucination, prompt leak
3. [[Few-shot và Chain-of-thought prompting]] — example tốt, CoT, extended thinking, tài liệu dài
4. [[Context window budgeting và compaction]] — cái gì chiếm window, đo token, compaction, context editing
5. [[Prompt caching và Agent Skills]] — TTL, breakpoint, 20-block lookback, SKILL.md

### Domain 3 – Integration (19%)

1. [[Capability bloat trong tool configuration]] — quá nhiều tool, gộp, namespace, scope, permission modes
2. [[MCP authorization và per-user credentials]] — OAuth 2.1, PRM, CIMD, token passthrough, vault, thứ tự permission
3. [[Accuracy-latency trade-offs với effort và fast mode]] — các đồng hồ latency, effort sweep
4. [[Telemetry và monitoring strategy cho Claude agents]] — span tree, managed settings, Usage & Cost API, rate limit
5. [[RAG pipeline - ingestion, contextual retrieval và reranking]] — chunking, Voyage, contextual BM25, citations
6. [[Retrieval strategy - full context, embeddings, BM25, hybrid]] — khi nào cần RAG, hybrid 80/20, just-in-time
7. [[MCP, direct tools hay agent-to-agent]] — 3 cách tích hợp, transport, MCP connector
8. [[Tool search và progressive discovery]] — `defer_loading`, `ENABLE_TOOL_SEARCH`, Skills

### Domain 4 – Evaluation, Testing & Optimization (16%)

1. [[Evaluation metrics cho hệ thống Claude]] — 5 chiều đo, percentile, attack success rate
2. [[Eval dataset và grader]] — golden answer, edge case, code/LLM/human grader
3. [[A-B testing prompt và versioned rollout]] — baseline, segment, canary, version pin
4. [[Chẩn đoán lỗi hệ thống Claude]] — grounding, prompt, tool, model
5. [[Tối ưu cost và latency cho Claude]] — free wins, TTL, batches, `max_tokens`, low-then-re-run
6. [[OpenTelemetry cho Claude Code và Agent SDK]] — 3 tín hiệu, content gates, API traces, session budget

### Domain 5 – Governance, Safety & Risk Management (14%)

1. [[Input và output guardrails cho ứng dụng Claude]]
2. [[Least privilege và sandboxing cho Claude agents]]
3. [[LLM failure modes]]
4. [[Human approval checkpoints trong Claude Code và Agent SDK]]
5. [[HIPAA, GDPR và data residency cho Claude]]
6. [[Bias, fairness và AI transparency]]

### Domain 6 – Stakeholder Communication & Lifecycle Management (14%)

1. [[Discovery và requirement gathering cho giải pháp Claude]]
2. [[Truyền đạt architecture trade-offs cho stakeholder]]
3. [[Stakeholder expectations, SLA và pilot feedback]]
4. [[Architecture documentation và CLAUDE.md]]
5. [[Vòng đời giải pháp AI từ discovery đến retirement]]

### Domain 7 – Developer Productivity & Operational Enablement (7%)

1. [[Claude Code settings, scopes và permission rules]]
2. [[Claude Code workflow - explore, plan, implement, commit]]
3. [[Chẩn đoán cấu hình Claude Code]]

## Ôn tập

Cheat sheet theo domain, mỗi trang đọc khoảng 5 phút:

- [[CCAR-P cheat sheet - D1 Solution Design]]
- [[CCAR-P cheat sheet - D2 Models, Prompting, Context]]
- [[CCAR-P cheat sheet - D3 Integration]]
- [[CCAR-P cheat sheet - D4 Evaluation & Optimization]]
- [[CCAR-P cheat sheet - D5 Governance & Safety]]
- [[CCAR-P cheat sheet - D6 Stakeholder & Lifecycle]]
- [[CCAR-P cheat sheet - D7 Developer Productivity]]

- [[CCAR-P bẫy thi tổng hợp]] — gom mọi "bẫy thi" của 38 lesson trên một trang
- Lưu ý: model name, giá và số liệu benchmark lấy theo bài học của CertSafari (bản thân trang nguồn có chỗ dùng tên model không thống nhất). Đối chiếu với tài liệu chính thức của Anthropic trước khi thi.

## Liên quan

- [[CCDV-F MOC]] — chứng chỉ Developer Foundations
- [[Agentic coding MOC]]
- [[Claude Code]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
