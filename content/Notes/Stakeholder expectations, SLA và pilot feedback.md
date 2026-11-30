---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Truyền đạt architecture trade-offs cho stakeholder]]"
  - "[[Telemetry và monitoring strategy cho Claude agents]]"
---
> CCAR-P · Domain 6 · Lesson 6.3

> [!summary] Tóm tắt 1 phút
> - Đặt kỳ vọng dựa trên **trần và mục tiêu, không phải bảo đảm**. Rate limit và spend cap là mức tối đa, không phải capacity giữ chỗ; burst ngắn có thể lỗi dù dưới tổng/phút.
> - Chỉ **Priority Tier** có mục tiêu uptime 99.5%, và chỉ cho capacity đã cam kết trên một model version. Lời hứa availability = tier + model version + capacity; thiếu một trong ba là nói quá.
> - Phân biệt lỗi: 429 rate limit (có `retry-after`); 429 spend cap của tier (không có `retry-after`, kéo dài tới 00:00 UTC ngày 1 tháng sau, trừ khi lên tier); 400 do limit tự đặt.
> - Sự cố xem ở status.claude.com. Thông báo capacity constraint không phải outage và không lên status page.
> - Retirement báo trước ít nhất 60 ngày, nhưng không áp dụng chung: Bedrock và Google Cloud tự đặt lịch riêng.
> - User phàn nàn chất lượng giảm: kiểm theo thứ tự sự cố → limit → regression đo được → dao động bình thường; chạy eval so baseline trước khi rollback.

## Định nghĩa

Đặt kỳ vọng của stakeholder dựa trên **trần (ceiling) và mục tiêu (target), không phải bảo đảm**. Rate limit và spend cap là **mức tối đa**, và chỉ **Priority Tier** có mục tiêu uptime.

**Lời hứa về availability = tier + model version + capacity.** Con số 99.5% mà thiếu một trong ba là nói quá.

## Chi tiết

### 1. Service tier

| Tier | Dành cho | Hứa gì | Khoảng trống |
| --- | --- | --- | --- |
| Standard | Mặc định mọi request | Best-effort availability | Không có mục tiêu uptime; có thể lỗi overload lúc cao điểm |
| Priority Tier | Cần cam kết capacity | Nhắm **99.5%** uptime | Chỉ phủ capacity đã cam kết; phần vượt rơi về standard |
| Batch | Việc bất đồng bộ | Việc chờ được | Không cho đường đi tương tác, nhạy latency |

- Cam kết Priority Tier nêu: input token/phút, output token/phút, thời hạn (1, 3, 6 hoặc 12 tháng), và **một** model version.
- Cache read/write và inference chỉ ở US tính vào cam kết theo trọng số riêng.
- Priority Tier **không hỗ trợ** một số model hiện tại (thân bài nêu Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5; đoạn trích nguồn chỉ nêu Fable 5.1 và Haiku 5.5) → kiểm model trước khi hứa.

### 2. Rate limit và spend cap

- Limit đến từ **usage tier** của tổ chức; tổ chức tự lên tier theo lịch sử sử dụng; tổ chức mới có thể bắt đầu ở Evaluation tier.
- Workspace đặt được limit tự đặt **thấp hơn** → pilot của team này không ăn mất dư địa của team khác.
- Rate limit Messages API: **RPM, ITPM, OTPM** theo từng class model. Cửa sổ cưỡng chế **ngắn hơn tên gọi** (bài không nêu độ dài chính xác) → burst có thể lỗi dù tổng/phút chưa vượt.
- Với đa số model, chỉ **input token không cache** tính vào ITPM → caching tăng throughput thực tế mà không cần đổi tier.
- Xin limit cao hơn trong Console khi đã dùng ít nhất **50%** limit hiện tại.
- Spend cap tháng theo tier: Start **$500**; Build **$1,000**; Scale **$200,000**; Custom không có cap (thỏa thuận với account team).

| Chạm giới hạn | HTTP và lỗi | Tín hiệu | Cách lấy lại quyền |
| --- | --- | --- | --- |
| Rate limit (RPM/ITPM/OTPM) | 429 `rate_limit_error` | Có header `retry-after` | Chờ đúng số giây rồi thử lại |
| Spend cap tháng của tier | 429 `rate_limit_error` | `error_code` `enforced_spend_limit_reached`, **không có** `retry-after` | 00:00 UTC ngày 1 tháng sau, hoặc lên tier cao hơn |
| Spend limit tự đặt | 400 `invalid_request_error` | Message bắt đầu "You have reached your specified API usage limits" | Nâng hoặc bỏ limit |

Chạm spend cap của tier là **dừng dùng**; SDK retry đều thất bại cho đến khi có quyền lại.

### 3. Tiêu chí ký trước khi có SLA

Chọn model cân 3 yếu tố, đưa cho stakeholder như **quyết định kinh doanh**:

- **Capabilities**: tính năng workflow cần.
- **Speed**: tốc độ cần, và có chấp nhận giá premium không (fast mode trên Opus 5.5/5/4.8: tới 2.5x tốc độ output).
- **Cost**: ngân sách phát triển và production, cũng quyết định usage tier và spend cap cần.

- Số tham số và nơi host weights **không phải** tiêu chí.
- Uptime và response time thuộc tiêu chí đã ký như metric vận hành, khớp với **tier thực sự mua**.
- **Mở lại tiêu chí sau launch** vì model bên dưới thay đổi: test lại task khi model tốt lên; prompt và guardrail tune cho model cũ có thể kìm model mạnh hơn. Eval suite giữ việc đàm phán lại dựa trên bằng chứng.

### 4. Truyền thông khi sự cố và khi model nghỉ hưu

- Sự cố phía Anthropic: **status.claude.com** (cập nhật real-time về phạm vi, tác động, xử lý cho sự cố đã xác nhận).
- Tài khoản và billing: **Support** (biểu tượng tin nhắn ở Help Center, hoặc "Get help" trong Console). Tách hai kênh này trong runbook.
- **Không phải outage**: capacity constraint (quản lý tải bình thường, không đăng trên status page) và 429 (tổ chức bạn chạm limit).
- Thông báo retirement: ít nhất **60 ngày** cho model phát hành công khai, qua email và docs.
- **Deprecated**: vẫn chạy nhưng đã có model thay và ngày retirement. **Retired**: mọi request đều lỗi.
- Tìm key còn gọi model deprecated: export trang Usage của Console thành CSV theo API key và model.
- Ngày retirement áp cho Claude API, Claude Platform on AWS, Microsoft Foundry. **Bedrock và Google Cloud tự đặt lịch riêng.** Traffic hiện có không được miễn; retirement chặn cả API request, không chỉ Console.

### 5. Vòng phản hồi pilot

- **Lời mời**: giải thích vì sao chọn họ, yêu cầu cụ thể (dùng cho một task thật; báo cái gì chạy tốt, gây khó chịu, gây bất ngờ), và nói feedback dùng để làm gì.
- **Thu thập**: **một kênh riêng có người phụ trách** theo dõi 48 giờ đầu; trả lời công khai.
- **Nhắc**: lời nhắc **thứ Sáu hằng tuần** hỏi công cụ đã giúp gì; ảnh chụp hoặc vài câu là đủ, không cần họp.
- **Quan sát**: usage analytics (active user, session, chi tiêu); sụt giảm có thể là dấu hiệu vướng mắc.
- **Phân loại**: capability gap, vấn đề limit/quota, sửa prompt/config, hay phàn nàn chất lượng cần kiểm bằng eval.
- **Báo lại**: tóm tắt hằng tuần các quyết định đã đưa ra từ feedback để nhóm pilot thấy hệ quả; gom câu hỏi để tiết kiệm thời gian reviewer.

### 6. Suy giảm thật hay dao động bình thường

Kiểm nguyên nhân theo **thứ tự cố định, rẻ nhất trước**:

1. **Sự cố đã xác nhận**: có entry đang mở trên status.claude.com?
2. **Capacity hoặc limit**: có response overload hay 429? Cả hai **không phải** vấn đề chất lượng.
3. **Regression đo được**: eval suite trên build hiện tại có điểm thấp hơn baseline? **Chỉ điều này** mới biện minh rollback hay đổi prompt.
4. **Dao động bình thường**: thêm ví dụ được báo vào eval set và báo cáo cái đã đo.

- Định nghĩa trước mức dao động chấp nhận được trong tiêu chí đã ký (vd "câu chữ có thể khác nhưng nội dung không khác"). Tính nhất quán là một tiêu chí riêng.
- Không có eval thì debug là bị động, không phân biệt được regression với nhiễu.

## Ví dụ

- Standard → mặc định, best effort, không có số uptime, có thể overload lúc cao điểm. Priority Tier trong cam kết → nhắm 99.5% cho một model version. Traffic vượt cam kết → rơi về standard. Batch → việc chờ được.
- Có rate limit cao thì được hứa gì về availability? → Không gì ngoài best effort; rate limit chỉ là trần.
- Model mới mạnh hơn ra mắt → chạy lại eval suite theo tiêu chí đã ký, test lại task, sửa prompt/guardrail đang kìm model.
- Overload lúc cao điểm trên Standard → chưa báo sự cố; đó là quản lý tải bình thường, không lên status page.
- Model sắp retire → traffic API trực tiếp và nền tảng khác Bedrock/Vertex phải migrate trước ngày retire; Bedrock/Google Cloud theo lịch của họ.
- User phàn nàn chất lượng giảm → chạy eval suite so baseline; chỉ rollback nếu điểm giảm. Số lời phàn nàn, ticket Support, tự tay tái hiện không chứng minh được regression.

> [!warning] Bẫy thi
> - Priority Tier không bảo đảm 99.5% cho mọi traffic trên mọi model; chỉ capacity đã cam kết trên một model version.
> - Rate limit không phải capacity được giữ chỗ hay mức tối thiểu được bảo đảm; burst ngắn có thể lỗi dưới tổng/phút.
> - Không phải 429 nào cũng hết khi retry: 429 do spend cap của tier không có `retry-after`, kéo dài đến 00:00 UTC ngày 1 tháng sau (trừ khi lên tier).
> - Ngày retirement không áp dụng chung; nền tảng đối tác tự đặt lịch.
> - Thông báo capacity constraint không phải outage và không lên status.claude.com.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Truyền đạt architecture trade-offs cho stakeholder]]
- [[A-B testing prompt và versioned rollout]]
- [[Business value pillars cho giải pháp Claude]]
- Nguồn: [CertSafari – 6.3 Stakeholder expectations, SLAs, limits and pilot feedback](https://www.certsafari.com/anthropic/claude-architect-professional/learn/stakeholder-expectations-and-slas-for-claude-solutions)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
