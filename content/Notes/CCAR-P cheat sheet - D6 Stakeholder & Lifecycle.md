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
> CCAR-P · Cheat sheet · Domain 6 – Stakeholder Communication & Lifecycle (14%)

## Định nghĩa

Một trang ôn nhanh cho Domain 6 – Stakeholder Communication & Lifecycle (14%): gặp tình huống nào trong đề thì chọn gì, những con số cần nhớ, và các câu "nghe đúng mà sai". Cần chi tiết thì bấm vào note ở cột cuối.

## Chi tiết

### Gặp tình huống → chọn

| Tình huống trong đề | Chọn | Note |
| --- | --- | --- |
| Buổi discovery đầu tiên | Hỏi capabilities, speed, cost | [[Discovery và requirement gathering cho giải pháp Claude]] |
| Volume cao, ngân sách chặt | Bắt đầu model nhanh và rẻ, nâng khi eval chỉ ra thiếu | [[Discovery và requirement gathering cho giải pháp Claude]] |
| Suy luận phức tạp, accuracy là trên hết | Bắt đầu model mạnh | [[Discovery và requirement gathering cho giải pháp Claude]] |
| Định nghĩa "xong" | 5–7 acceptance test trước khi code | [[Discovery và requirement gathering cho giải pháp Claude]] |
| Test đạt mà user không hài lòng | Sửa mắt xích phía trên (user voice, requirement) | [[Discovery và requirement gathering cho giải pháp Claude]] |
| Trình bày khuyến nghị | Một phương án + cái giá + eval của mình + giới hạn rủi ro | [[Truyền đạt architecture trade-offs cho stakeholder]] |
| Nâng model không đổi tool | Coi là thay đổi hồ sơ rủi ro, kiểm lại giới hạn | [[Truyền đạt architecture trade-offs cho stakeholder]] |
| Cần cam kết uptime | Priority Tier (capacity cam kết, một model version) | [[Stakeholder expectations, SLA và pilot feedback]] |
| 429 không có `retry-after` | Spend cap của tier, chờ sang tháng hoặc lên tier | [[Stakeholder expectations, SLA và pilot feedback]] |
| User phàn nàn chất lượng giảm | Chạy eval so baseline trước khi rollback | [[Stakeholder expectations, SLA và pilot feedback]] |
| Chia sẻ MCP server cho team | Scope project (`.mcp.json`) | [[Architecture documentation và CLAUDE.md]] |
| Viết CLAUDE.md | Chỉ điều không suy ra từ code, dưới ~200 dòng | [[Architecture documentation và CLAUDE.md]] |
| Capability tăng, regression giảm | Fix, không ship | [[Vòng đời giải pháp AI từ discovery đến retirement]] |
| Khách không muốn chạy hạ tầng agent | Managed Agents | [[Vòng đời giải pháp AI từ discovery đến retirement]] |

### Số cần nhớ

- Priority Tier: mục tiêu 99.5% uptime; cam kết 1, 3, 6 hoặc 12 tháng.
- Spend cap tháng: Start $500, Build $1,000, Scale $200,000, Custom không cap.
- Xin limit cao hơn khi đã dùng ít nhất 50% limit hiện tại.
- Retirement báo trước ít nhất 60 ngày.
- Pilot: kênh riêng có người theo dõi 48 giờ đầu; nhắc mỗi thứ Sáu.
- Regression eval phải gần 100%.

### Nghe đúng mà sai

- "Rate limit cao là bảo đảm availability" → sai, chỉ là trần.
- "Capacity constraint là outage" → sai, không lên status page.
- "Có thể nói thiết kế không rủi ro" → sai.
- "Số liệu vendor đủ biện minh" → sai, cần eval của mình.
- "Extended thinking chạy trên Opus 4.8" → sai, 4.7+ trả 400.
- "Tách CLAUDE.md bằng `@` import giảm context" → sai.
- "Agent SDK hợp khách không muốn chạy hạ tầng" → sai, đó là Managed Agents.

## Liên quan

- MOC: [[CCAR-P MOC]]
- Toàn bộ bẫy thi: [[CCAR-P bẫy thi tổng hợp]]

---
*Ghi bởi Claude · 2026-11-30* #by-claude
