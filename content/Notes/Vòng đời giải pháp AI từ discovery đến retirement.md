---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Discovery và requirement gathering cho giải pháp Claude]]"
  - "[[A-B testing prompt và versioned rollout]]"
---
> CCAR-P · Domain 6 · Lesson 6.5

> [!summary] Tóm tắt 1 phút
> - Giải pháp AI **không xong khi code chạy được**: architect sở hữu nó từ "có nên tồn tại không" đến lúc nghỉ hưu.
> - 6 phase: discovery → design → handoff → monitoring → iteration → retirement. Mỗi phase giao cho phase sau **một artifact cụ thể**; phase không gọi tên được output thì phase sau phải đoán, và phỏng đoán quay lại thành làm lại.
> - Thứ tự quan trọng: runbook production, caching hay khóa model/prompt trước khi có requirement là sai. Artifact của discovery là success criteria, acceptance test, evaluation set.
> - Build surface chọn theo ai vận hành loop: Client SDK, Agent SDK, Managed Agents. Khách không muốn chạy hạ tầng → Managed Agents.
> - Handoff: test định nghĩa thế nào là "xong", và phải trả lời được câu hỏi về feedback loop.
> - Iteration: capability eval leo dần; capability đạt gần 100% thì chuyển vào regression suite, không bỏ. Regression eval phải gần 100%; capability tăng mà regression tụt thì fix, không ship.
> - Retirement: model không chạy tiếp sau ngày retire chỉ vì mình chưa migrate. Tải event và file cần trước khi xóa session; file upload, memory store, vault phải xóa riêng. Đọc usage trước khi session idle thì tổng chưa đầy đủ.

## Định nghĩa

Giải pháp AI **không bao giờ xong khi code chạy được**. Architect sở hữu nó từ câu hỏi "có nên tồn tại không", qua hành vi sau launch, đến lúc nghỉ hưu. **Mỗi phase giao cho phase sau một artifact cụ thể**; phase nào không gọi tên được output thì phase sau phải đoán, và các phỏng đoán quay lại thành làm lại.

| Phase | Câu hỏi cốt lõi | Giao tiếp |
| --- | --- | --- |
| Discovery | Vấn đề gì, cho ai, thế nào là thành công? | Success criteria, acceptance test, evaluation set |
| Design | Kiến trúc và build surface nào đáp ứng tiêu chí? | Một thiết kế mà test kiểm được hành vi |
| Handoff | Engineering build và sửa an toàn được không? | Test định nghĩa "xong", kèm thiết kế |
| Monitoring | Có chạy tốt cho user thật với chi phí chấp nhận được? | Kết quả đo được so với tiêu chí |
| Iteration | Ship, fix, hay stop? | Version mới, hoặc quyết định retirement |
| Retirement | Kết thúc công việc của mình hoặc model bên dưới thế nào? | Migration sang thay thế, giữ hồ sơ |

- Các phase là **vòng lặp**: iteration quay lại design và handoff cho mỗi version mới; monitoring chạy suốt khi live; model retirement có thể kích hoạt retirement từ ngoài vòng.
- Từ vựng khi ship (migration, versioning, rate limit, feature flag) mỗi thứ thuộc một phase cụ thể và phải lên kế hoạch ở đó.

## Chi tiết

### 1. Discovery

- Sản phẩm: use case, success criteria đo được, evaluation set.
- Tiêu chí phải là số (vd F1 target trên 10,000 bài held-out + latency 200ms cho 95% response).
- Eval set phản chiếu phân bố task thật, gồm edge case như input rỗng hoặc quá dài. Test case cụ thể giải quyết chỗ mơ hồ của spec trước khi nó thành các bản implement không tương thích.
- **Không thuộc discovery**: chọn model production, khóa system prompt (design), prompt caching/batching (tối ưu chi phí, sau design), runbook (handoff).

### 2. Design: chọn build surface

Câu hỏi quyết định: **ai vận hành agent loop và runtime của nó**.

| Surface | Có gì | Ai vận hành | Chọn khi |
| --- | --- | --- | --- |
| Client SDK (Messages API) | Truy cập API trực tiếp; tự viết tool loop | Bạn | Cần loop tùy biến, kiểm soát chi tiết |
| Agent SDK | Thư viện chạy binary Claude Code, có built-in tools, permissions, sessions, hooks | Bạn, trong process bạn chạy | Cần tool file/lệnh/search có sẵn mà không viết loop |
| Managed Agents | Harness được host chạy loop, trong sandbox Anthropic quản lý hoặc tự host | Anthropic host harness | Việc dài bất đồng bộ, khách hàng không muốn chạy hạ tầng agent |

- Agent SDK **vẫn chạy trên server của bạn**. Nếu "không hạ tầng" là ràng buộc cứng → Managed Agents.
- Managed Agents dùng được **self-hosted sandbox**: tool execution ở lại hạ tầng khách hàng trong khi Anthropic host harness.

### 3. Handoff

- Artifact then chốt: test cụ thể đến mức "một người lạ cũng nói được đạt hay trượt". Test tiếp tục dùng sau launch để chặn thay đổi sau này.
- Câu hỏi cổng sẵn sàng: **Understanding**, **Testing** (gồm edge case như thiếu dữ liệu, giá trị 0), **Access** (build này phục vụ ai kém), **Responsibility** (rủi ro lạm dụng và AI disclosure), **Feedback loop** (làm sao biết nó chạy tốt sau khi ship).
- Không ai trả lời được câu feedback loop → monitoring không có gì để đo.

### 4. Monitoring

- Đo success criteria của discovery trên dùng thật, cộng cost và các lỗi mà test set không đoán trước được.
- Managed Agents có object `usage` cộng dồn trên session (token, cache read/creation, `list_cost` tính bằng cent, `active_seconds`). **Đọc sau khi status session là `idle`**, khi tổng đã chốt.
- Cưỡng chế chi tiêu bằng **session budget** (trần cứng nền tảng áp), không bằng tự poll usage rồi stop session.
- Event cần theo dõi:
    - `session.status_idled`: session đang chờ (vd chờ duyệt);
    - `session.budget_reached`, `session.status_terminated`: chạm budget hoặc bị kết thúc;
    - `deployment_run.failed`, `deployment.paused`: run theo lịch không khởi động được;
    - job review offline: hành vi vượt quyền được cấp.
- Webhook có thể bị lỡ → liệt kê session theo lịch nữa.
- Review transcript chỉ phát hiện vấn đề **sau khi** call đã chạy; phòng ngừa đến từ giới hạn lúc thiết kế.

### 5. Iteration: ship, fix, hay stop

- **Ship**: đạt tiêu chí và giữ được trên production.
- **Fix**: có khoảng trống đo được cụ thể và bản làm lại đóng được nó; rollback là fix nhanh.
- **Stop**: giải pháp không mang lại giá trị đủ để giữ → chuyển sang retirement.
- Nguyên tắc: **prototype thoải mái, ship có chọn lọc**.
- **Capability eval** bắt đầu với pass rate thấp, là mục tiêu để leo lên. **Regression eval** phải đạt gần **100%**; giảm là có thứ hỏng.
- Cải thiện capability mà tụt regression → **fix**, bất kể demo đẹp đến đâu.
- Capability eval bão hòa → **chuyển vào regression suite**, đừng bỏ.
- Ghim version và tăng traffic dần.
- Trước mỗi release: deploy, chia sẻ với vài user thật, thực hiện **một** thay đổi dựa trên bằng chứng, thêm test kiểm nó.

### 6. Retirement

- Hai dạng: nghỉ hưu **công việc của chính mình** (quyết định stop, cần dám deprecate) và **model retirement** (theo lịch model).
- Model đã retire thì request đến nó **lỗi**; migrate trong khoảng giữa thông báo deprecation và ngày retirement. Team có eval migrate trong vài ngày; không có eval thì mất vài tuần test.
- Kết thúc giải pháp Managed Agents:
    - **Session history (events)**: giữ đến khi xóa session → copy event sang log của bạn qua events API trước.
    - **File session tạo ra**: bị xóa cùng session → tải về file cần trước.
    - **File upload, memory store, vault**: **không** bị xóa cùng session → xóa riêng.
- Tên model, ngày, model thay thế trong bảng của bài cần đối chiếu với tài liệu deprecation chính thức của Anthropic.

## Ví dụ

- Ghép phase–artifact: Discovery → success criteria, acceptance test, eval set; Design → kiến trúc và build surface test kiểm được; Monitoring → kết quả đo với user thật; Iteration → quyết định ship/fix/stop; Retirement → migration, giữ hồ sơ.
- Trợ lý triage ticket, sản phẩm của discovery → success criteria đo được (accuracy routing, latency) + eval set có edge case.
- Agent đối soát ngân hàng (bất đồng bộ, không hạ tầng agent, dữ liệu ở lại nội bộ) → Managed Agents với self-hosted sandbox.
- Điều tra đa hệ thống dài, bất đồng bộ, không hạ tầng → Managed Agents.
- Agent đọc file, chạy lệnh, sửa code mà không tự viết loop → Agent SDK.
- Definition of done cho trợ lý nhắc lịch → test SMS nhắc với trigger 24 giờ cụ thể và hành vi xác định khi không có số điện thoại.
- Status session để ghi tổng → `idle`.
- Support agent: capability 40% → 72%, regression 99% → 93% → **Fix**.

> [!warning] Bẫy thi
> - Thứ tự quan trọng: đáp án đặt runbook, caching hay khóa model/prompt trước khi có requirement là sai.
> - Sản phẩm "tiến độ" của discovery là runbook production hay setup caching → sai.
> - Agent SDK cho khách hàng không chịu chạy hạ tầng → sai; Managed Agents.
> - Capability eval gần 100% có thể bỏ → sai; chuyển vào regression suite.
> - Model vẫn chạy sau retirement cho đến khi mình migrate → sai.
> - Đọc usage của session trước khi idle → tổng chưa đầy đủ.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Discovery và requirement gathering cho giải pháp Claude]]
- [[A-B testing prompt và versioned rollout]]
- [[Stakeholder expectations, SLA và pilot feedback]]
- [[OpenTelemetry cho Claude Code và Agent SDK]]
- Nguồn: [CertSafari – 6.5 AI solution lifecycle phases](https://www.certsafari.com/anthropic/claude-architect-professional/learn/ai-solution-lifecycle-discovery-design-and-handoff)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
