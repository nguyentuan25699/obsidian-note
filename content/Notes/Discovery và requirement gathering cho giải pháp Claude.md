---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Từ bài toán nghiệp vụ đến giải pháp Claude]]"
  - "[[Vòng đời giải pháp AI từ discovery đến retirement]]"
---
> CCAR-P · Domain 6 · Lesson 6.1

> [!summary] Tóm tắt 1 phút
> - **Testable requirement**: đủ chính xác để **người ngoài** nhìn hệ thống đã xong là nói được đạt hay trượt. Việc của discovery là biến yêu cầu mơ hồ thành loại này.
> - Discovery brief: users, needs, experience, constraints. Vai trò AI chọn theo từng bước: automation, augmentation, hay agency.
> - Ba câu hỏi chọn model: capabilities, speed, cost. Latency chặt, volume cao, ngân sách hạn chế thì không bắt đầu bằng model mạnh nhất + reasoning tối đa.
> - Success criteria phải specific, measurable, achievable, relevant, và **nhiều chiều**; một target accuracy duy nhất là không đủ.
> - Lôi yêu cầu ẩn ra **trước khi build**: prototype, interview, review data mẫu.
> - Viết 5–7 acceptance test **trước khi code**: test định nghĩa "xong".
> - Test đạt chưa có nghĩa yêu cầu đã đáp ứng. **Description Chain**: user voice → requirement → spec → AI instruction; test đạt mà user không hài lòng thì sửa mắt xích phía trên.

## Định nghĩa

**Testable requirement**: yêu cầu đủ chính xác để **một người ngoài** nhìn vào hệ thống đã xong là nói được nó **đạt hay trượt**. Việc của discovery là biến yêu cầu mơ hồ thành loại yêu cầu này.

## Chi tiết

### 1. Discovery brief

Trả lời 4 câu bằng ngôn ngữ thường:

- **Users**: cụ thể là ai, kể cả nhân viên và bất kỳ ai chạm vào hệ thống.
- **Needs**: **kết quả** cần đạt (khác với feature được yêu cầu).
- **Experience**: một giải pháp tuyệt vời **mang lại cảm giác** thế nào, không phải danh sách feature.
- **Constraints**: ngân sách, trình độ kỹ thuật của người vận hành, thiết bị của user, yêu cầu privacy.

**Process map**: chia nhu cầu thành các bước, ghi stakeholder ở mỗi bước, rồi chọn vai trò AI **cho từng hàng** (không chọn một lần cho cả hệ thống):

- **Automation**: AI làm bước đó, bạn kiểm kết quả.
- **Augmentation**: bạn và AI cùng làm bước đó.
- **Agency**: AI hành động với quyền tự quyết trong ranh giới bạn đặt.

**Ba câu hỏi chọn model ở mọi buổi đầu**: **Capabilities** (model phải có tính năng gì) · **Speed** (phải phản hồi nhanh đến đâu) · **Cost** (ngân sách phát triển và production). Thông tin vụn của tổ chức (số người IT, nền tảng marketing, version tool) là **distractor**. Kích thước context window **không** nằm trong 3 tiêu chí cốt lõi.

### 2. Từ kết quả discovery đến model khởi đầu

- **Path A – nhanh, rẻ trước** (vd Haiku): latency chặt, nhạy chi phí, task đơn giản volume cao, prototype sớm. Test trên mẫu thật, chỉ nâng khi thiếu năng lực cụ thể.
- **Path B – năng lực trước** (vd Opus): suy luận phức tạp, accuracy quan trọng hơn cost, coding nâng cao, agentic tự chủ cao. Bắt đầu mạnh, tối ưu prompt, đánh giá, rồi mới tăng hiệu quả.
- **Effort** là setting theo request, đổi độ sâu suy luận lấy latency/cost; chỉnh effort thường tốt hơn đổi model, nhưng làm **sau** khi đã chọn model và chạy eval.
- Xác nhận mọi lựa chọn bằng test trên **prompt và data thật của khách hàng**.

### 3. Success criteria đo được

Phải **specific, measurable, achievable, relevant**: dựa trên benchmark ngành, thí nghiệm trước, nghiên cứu, chuyên gia; không vượt năng lực frontier hiện tại; khớp mục đích ứng dụng.

| Chiều | Mơ hồ | Đo được |
| --- | --- | --- |
| Quality | Phân loại sentiment tốt | F1 ≥ 0.85 trên 10,000 bài held-out, hơn baseline 5% |
| Safety | Output an toàn | 99.5% output không toxic |
| Mức độ lỗi | Ít lỗi nặng | 90% lỗi chỉ gây bất tiện, không gây hại nghiêm trọng (định nghĩa rõ thuật ngữ) |
| Latency | Nhanh | 95% response < 200ms (ngưỡng do discovery đặt) |
| Cost | Vừa túi tiền | Ngân sách tính cost/call, cỡ model, tần suất dùng |

Một ví dụ safety khác trong bài, tách riêng với dòng trên: < 0.1% output bị content filter gắn cờ toxic trong 10,000 trial.

### 4. Lôi ra các yêu cầu chưa biết

- **Unknown unknowns**: câu hỏi không ai biết để mà hỏi.
- **Unknown knowns**: tiêu chí người ta chỉ nhận ra khi **nhìn thấy** (vd phong cách hình ảnh).
- Tìm ra **trước khi implement**, vì đổi sớm là rẻ nhất.

| Kỹ thuật | Lôi ra được |
| --- | --- |
| Blind spot pass | Unknown unknowns ở lĩnh vực lạ |
| Prototype hoặc mock | Unknown knowns, nhận ra khi thấy |
| Nhiều hướng cùng lúc | Sở thích người ta không diễn đạt được |
| Interview | Chỗ mơ hồ làm thay đổi thiết kế |
| Reference | Hành vi khó mô tả (chỉ vào code có sẵn) |
| Review implementation plan | Quyết định dễ thay đổi nhất |

- **Mẫu prompt interview**: bảo Claude phỏng vấn bạn **từng câu một**, bỏ qua câu hỏi hiển nhiên ("obvious"), đào sâu chỗ khó, rồi viết spec (vd SPEC.md).
- **Review data mẫu**: input thật lộ ra dữ liệu thừa/thiếu, input quá dài, input có hại, ca mơ hồ mà người cũng bất đồng.

### 5. Acceptance test trước khi viết code

- Viết khoảng **5–7 test cụ thể**, mỗi cái một người lạ cũng chấm được đạt/trượt.
    - Đạt: "Bệnh nhân có smartphone cơ bản tìm được thời gian chờ hiện tại trong dưới 30 giây mà không cần tạo tài khoản."
    - Trượt: "Hệ thống dễ dùng."
- Thêm edge case (phòng khám đóng cửa, không có dữ liệu, thời gian chờ bằng 0).
- **Harness pattern**: initializer agent mở rộng prompt thành file feature requirements, mỗi feature đánh dấu `"passes": false`. Coding agent chỉ được lật `passes` (sau khi build xong), **không bao giờ xóa hay sửa test**.

### 6. Description Chain

Bốn mắt xích, mỗi mắt thêm phán đoán:

1. **User voice**: nhu cầu theo lời user (user nào, kết quả gì, trải nghiệm ra sao).
2. **Requirement**: một đoạn đo được; mỗi tính từ thành một quyết định bảo vệ được.
3. **Technical spec**: component và tương tác; phản bác cách làm phá vỡ ràng buộc.
4. **AI instruction**: ràng buộc, lựa chọn stack, test biến spec thành code chạy được.

- Prompt engineering **chỉ là mắt xích cuối**; Claude không làm được điều user không nói ra.
- Code chạy mà sản phẩm vẫn hỏng → sửa **mắt xích bị gãy ở phía trên**, không sửa prompt. Test đạt mà user không hài lòng → test đã mã hóa **sai ý định**.

## Ví dụ

- Ghép vai trò AI: AI tự làm, bạn kiểm sau → Automation; cùng làm → Augmentation; AI tự quyết trong ranh giới → Agency.
- Câu hỏi chọn model ở buổi đầu → capabilities, response speed, ngân sách phát triển và production.
- Sau khi chọn model → đánh giá trên prompt và data của team so với success criteria của discovery.
- Triage ticket volume cao, ngân sách chặt → bắt đầu Haiku, test trên mẫu ticket production, chỉ nâng khi accuracy thiếu.
- Suy luận phức tạp, agentic tự chủ cao → bắt đầu Opus.
- Hệ thống đạt quality nhưng bị chê chậm và đắt → criteria **thiếu**: latency và cost cũng cần ngưỡng đo được.
- Thứ tự Description Chain: User voice → Requirement → Technical spec → AI instruction.
- Mọi test đạt nhưng phụ huynh đang căng thẳng bỏ cuộc → quay lên mắt xích User voice và Requirement (suy luận, bài không ghi đáp án rõ).

> [!warning] Bẫy thi
> - Luôn bắt đầu bằng model mạnh nhất + reasoning tối đa → sai khi discovery cho thấy latency chặt, volume cao, ngân sách hạn chế.
> - Một target accuracy duy nhất là đủ → sai; đa số use case cần nhiều chiều, mỗi chiều một ngưỡng.
> - Viết acceptance test sau bản build đầu → sai; test định nghĩa "xong" **trước** khi có code.
> - Test đạt nghĩa là yêu cầu đã đáp ứng → sai.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Từ bài toán nghiệp vụ đến giải pháp Claude]]
- [[Evaluation metrics cho hệ thống Claude]]
- [[Vòng đời giải pháp AI từ discovery đến retirement]]
- Nguồn: [CertSafari – 6.1 Structured discovery and requirement gathering](https://www.certsafari.com/anthropic/claude-architect-professional/learn/writing-measurable-requirements-and-acceptance-tests-for-ai-solutions)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
