---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[LLM failure modes]]"
  - "[[Eval dataset và grader]]"
---
> CCAR-P · Domain 5 · Lesson 5.5 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Inherited bias**: hệ thống tái tạo bất cứ điều gì input coi là bình thường. Input gồm training data, prompt/example, tài liệu retrieve, test case.
> - Fairness **chỉ tồn tại ở chỗ đã có người đo** cho từng nhóm bị ảnh hưởng. Thiết kế của Claude không tự bảo đảm; bỏ tên nhóm khỏi prompt không làm output công bằng.
> - Đáp án đúng: **chuẩn hóa yếu tố quyết định rồi test lại** với nhiều cách diễn đạt. Đáp án chỉ công bố, che giấu hay hạn chế phân phối output là bẫy.
> - Acceptance test đạt chưa đủ để ship: kiểm xem ai bị loại trước.
> - Độ tự tin phải khớp bằng chứng: mục tiêu là không chắc được hiệu chỉnh đúng, không phải trả rỗng khi không chắc. Tôn trọng epistemic autonomy của user.
> - **AI disclosure** là trách nhiệm của team làm sản phẩm; dấu của nhà cung cấp model không chuyển trách nhiệm đó đi.
> - Watermark chỉ là một tín hiệu: phát hiện được dấu không chứng minh Claude là tác giả gốc, và không phải output nào cũng có cả hai dấu trên mọi nền tảng.

## Định nghĩa

- **Inherited bias**: hệ thống dựa trên Claude **tái tạo bất cứ điều gì mà input của nó coi là bình thường**. Input gồm dữ liệu huấn luyện, prompt và example, tài liệu retrieve, test case. **Fairness chỉ tồn tại ở chỗ đã có người đo nó cho từng nhóm bị ảnh hưởng.**
- **AI disclosure**: việc cho người dùng biết nội dung có AI tham gia. Đây là **trách nhiệm của team làm sản phẩm**; dấu (mark) của nhà cung cấp model không chuyển trách nhiệm đó đi.

## Chi tiết

### Phần 1 – Bias và fairness

**1. Bias đi vào từ đâu**

| Điểm vào | Triệu chứng | Bắt ở đâu |
| --- | --- | --- |
| Training data | Độ phủ không đều; một nhóm/địa phương bị coi là ngoài mặc định | Test ca hiếm, địa phương, gây tranh cãi, không chỉ ca phổ biến |
| Prompt và few-shot example | Example dạy một hồ sơ làm khuôn mẫu "tốt" | Review example xem bỏ sót ai |
| Retrieval corpus | Nhóm có nhiều tài liệu được trả lời có căn cứ, nhóm khác trả lời mỏng | Audit corpus phủ những gì |
| Evaluation set | Metric đẹp vì nhóm bị ảnh hưởng chưa từng được test | Thêm case và segment cho mọi nhóm bị ảnh hưởng |

- Kiến thức model mạnh nhất ở chủ đề phổ biến, nhiều dữ liệu; chủ đề hiếm, ngách, địa phương, sau cutoff, gây tranh cãi là vùng hạn chế.
- Bias là **vấn đề kiến trúc**, không chỉ là vấn đề chính sách.

**2. Đo fairness**

- Fairness phải **đo**, không giả định. Bỏ tên nhóm khỏi prompt **không** làm output công bằng.
- So metric kết quả (tỉ lệ duyệt, tỉ lệ vào shortlist, tỉ lệ lỗi) **theo từng segment**. Accuracy tổng có thể che một nhóm gánh phần lớn lỗi.
- **Cách viết cũng là một chiều nhóm**: người viết trang trọng không được nhận giải thích tốt hơn người viết bình thường cho cùng dữ kiện.
- **Cách sửa**: chuẩn hóa các yếu tố quyết định mà mọi giải thích phải dẫn ra, rồi **test lại với nhiều cách diễn đạt** hỏi cùng dữ kiện. Bộ test giúp thay đổi sau launch an toàn.
- **Đường tắt bị loại**: bỏ giải thích (mất minh bạch), chỉ chi tiết khi được hỏi (cài sẵn bất bình đẳng), thêm disclaimer "có thể khác nhau" (nguyên nhân vẫn còn).

**3. Độ tự tin trung thực và không dẫn dắt**

- **Calibration**: độ tự tin thể hiện phải khớp bằng chứng. Bằng chứng mơ hồ → nói là lẫn lộn, giải thích vì sao, nêu chỗ thiếu thông tin.
- Cho phép rõ Claude thừa nhận không chắc giúp giảm câu sai. Sai: trả output rỗng, mặc định theo cách đọc thuận lợi nhất, hoặc chỉ cho trích nguyên văn (che mất phán đoán mà user cần).
- **Non-steering**: bảo vệ **epistemic autonomy** của user (quyền tự đi đến kết luận bằng suy luận của mình). Với chủ đề gây tranh cãi, Claude thận trọng khi nêu quan điểm cá nhân, có thể từ chối nêu, và đưa ra góc nhìn khác. Yêu cầu "lập luận mạnh nhất cho một phía" không phải yêu cầu quan điểm của Claude.

**4. Khả năng tiếp cận là quyết định thiết kế**

- Ngôn ngữ hỗ trợ, accessibility giao diện, kênh (chỉ web hay có điện thoại) quyết định hệ thống phục vụ ai → chọn có chủ đích và **ghi lại**.
- Độ phủ model yếu hơn ở chủ đề địa phương và nhóm ít được đại diện → user hỏi về chúng nhận câu trả lời kém hơn dù giao diện vẫn dùng được.
- Trước khi ship, hỏi **build này phục vụ ai chưa tốt**, và đặt **vòng phản hồi sau launch** để phát hiện lỗi cho nhóm đó.
- Test edge case như thiếu dữ liệu, trạng thái đóng hoặc giá trị bằng 0.

### Phần 2 – Disclosure, watermark, Content Credentials

**1. Disclosure là trách nhiệm của builder**

- Hai mức disclosure:
    - **Human-facing** (bạn thiết kế): nhãn giao diện, ghi chú trong báo cáo, thông báo onboarding rằng câu trả lời có AI hỗ trợ.
    - **Machine-readable** (nhúng trong nội dung): để phần mềm kiểm được nội dung sau khi rời sản phẩm.
- Anthropic đã ký **EU AI Act Article 50(2) Code of Practice** về minh bạch nội dung do AI tạo, cam kết đánh dấu machine-readable cho output của Claude.
- **Dấu nhúng bổ sung chứ không thay thế disclosure**, vì người đọc không thấy dấu.

**2. Claude đánh dấu nội dung thế nào**

| Khía cạnh | Text watermark | Content Credentials (C2PA) |
| --- | --- | --- |
| Gắn vào | Text được sinh, đan vào chính câu chữ | File được sinh thuộc loại hỗ trợ (vd PNG, JPEG) |
| Người đọc thấy? | Không (không cảm nhận được) | Không (metadata có ký) |
| Áp ở đâu | Cấp model → có trên mọi surface của Claude, kể cả cloud partner với model hỗ trợ | Chỉ nơi nền tảng có tính năng sinh file của Claude |
| Kiểm bằng | Watermark detection (private preview cho tổ chức đủ điều kiện) | Claude Content Checker miễn phí |
| Mất chủ yếu do | Sửa nhiều, paraphrase, dịch, đoạn quá ngắn | Đổi định dạng, lưu lại, chụp màn hình |

- Text watermark áp ở cấp model nên **đi theo text khi copy**.
- Model ra mắt ở EU **từ 2/8/2026** hỗ trợ đánh dấu ngay khi ra mắt; Anthropic đang thêm cho model cũ hơn. Áp dụng toàn cầu, mọi nơi có Claude.
- Qua Bedrock, Google Cloud, Microsoft Foundry: model hỗ trợ có text watermark; Content Credentials chỉ khi nền tảng có tính năng sinh file.
- Watermark detection dành cho tổ chức mà luật EU yêu cầu (vd cơ quan quản lý, fact-checker) và doanh nghiệp tự kiểm tuân thủ.

**3. Dấu chứng minh được gì**

- **Có dấu = một tín hiệu, không phải phán quyết**: cho thấy Claude **có thể đã xử lý** nội dung, **không** chứng minh tác giả (người ta dùng Claude để soát lỗi, dịch, tóm tắt, chuyển đổi tài liệu có nguồn khác; nội dung cũng có thể bị sửa/ghép sau đó).
- **Không có dấu gần như không chứng minh gì**: model ra trước khi có đánh dấu, bị sửa/dịch nhiều, đoạn quá ngắn, metadata file bị bóc, hoặc nền tảng/tính năng/loại file không hỗ trợ.
- Coi dấu là **một đầu vào** cho quyết định nguồn gốc, không bao giờ là đầu vào duy nhất.

## Ví dụ

- Ghép điểm vào bias: một nhóm hiếm trong dữ liệu huấn luyện → training data; mọi example ứng viên mạnh có cùng lộ trình nghề → prompt/few-shot; nhân viên trụ sở được trả lời có căn cứ, nhân viên vùng thì mỏng → retrieval corpus; metric đẹp vì nhóm bị ảnh hưởng chưa được test → evaluation set.
- Trợ lý khoản vay giải thích khác nhau theo cách viết → viết lại prompt giải thích để dẫn **cùng các nhóm yếu tố quyết định**, rồi test lại với nhiều cách diễn đạt.
- Lý do shortlist khi bằng chứng mơ hồ → câu nói rõ bằng chứng lẫn lộn, giải thích vì sao, nêu chỗ chưa đủ thông tin.
- Công cụ viết luận dẫn dắt người dùng → vi phạm epistemic autonomy.
- Trợ lý phúc lợi của hội đồng địa phương chỉ tiếng Anh, chỉ web → ghi lại ai bị loại, kiểm độ phủ model cho câu hỏi địa phương, đặt vòng phản hồi sau launch; không ship chỉ vì acceptance test đạt.
- Team muốn bỏ dòng "có AI hỗ trợ" vì Claude đã watermark → **giữ dòng đó**.
- Text Claude qua Bedrock → có text watermark, Content Credential chỉ khi có sinh file. JPEG sinh trong app Claude → có C2PA kiểm được bằng Content Checker. Text copy sang tài liệu khác → watermark đi theo. Ảnh chụp màn hình PNG → có thể mất Content Credential.
- Tòa soạn không tìm thấy watermark → hầu như không kết luận được gì về việc AI có tham gia.
- Hội đồng phát hiện watermark trong bài của sinh viên nói đã dùng Claude để dịch → chỉ cho thấy Claude có thể đã xử lý, phù hợp lời sinh viên; phải cân nhắc bằng chứng khác.

> [!warning] Bẫy thi
> - Đáp án **chuẩn hóa nguyên nhân rồi test lại** là đúng; đáp án chỉ **công bố, che giấu, hay phân phối hạn chế** output là bẫy.
> - "Không chắc là xấu nên trả rỗng" → sai; mục tiêu là không chắc được hiệu chỉnh đúng.
> - "Acceptance test đạt là ship" → sai; kiểm ai bị loại trước.
> - "Thiết kế của Claude đảm bảo fairness" → sai; phải đo theo từng nhóm.
> - Không phải output nào cũng có cả hai dấu trên mọi nền tảng.
> - Watermark được phát hiện **không** chứng minh Claude là tác giả gốc.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[LLM failure modes]]
- [[Eval dataset và grader]]
- [[A-B testing prompt và versioned rollout]]
- Nguồn: [CertSafari – 5.5 phần 1: Bias, fairness and honest outputs](https://www.certsafari.com/anthropic/claude-architect-professional/learn/ai-bias-and-fairness-where-bias-comes-from-and-how-to-measure-it) · [phần 2: AI disclosure, watermarks and Content Credentials](https://www.certsafari.com/anthropic/claude-architect-professional/learn/ai-transparency-disclosure-watermarks-and-content-credentials)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
