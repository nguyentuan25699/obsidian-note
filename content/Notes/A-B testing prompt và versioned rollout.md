---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Eval dataset và grader]]"
  - "[[Vòng đời giải pháp AI từ discovery đến retirement]]"
---
> CCAR-P · Domain 4 · Lesson 4.3

> [!summary] Tóm tắt 1 phút
> - **Baseline comparison**: thay đổi chỉ là cải thiện khi **thắng bản production hiện tại** trên cùng cách đo, theo tiêu chí đặt trước; không thì sửa prompt chỉ là đoán.
> - **Target** là vạch số cụ thể (dựa trên benchmark, thí nghiệm trước, chuyên gia), đặt **trước** khi chạy để không bị dời theo kết quả.
> - Eval suite làm baseline: chạy bản production trên bộ task cố định, ghi latency, token, cost/task, tỉ lệ lỗi; ứng viên so với bản ghi này.
> - Mỗi lần đổi **một biến**; chạy lặp để tách cải thiện thật khỏi nhiễu. Độ tự tin tự chấm cao hơn không có nghĩa prompt chính xác hơn.
> - Thứ tự: offline eval cho **mọi** thay đổi → A/B live cho thay đổi lớn → monitoring liên tục. Live A/B không phải bước kiểm tra đầu tiên.
> - Xem kết quả **theo từng segment**: điểm tổng bằng hoặc tốt hơn vẫn có thể che một nhóm bị tụt.
> - Managed Agents: agent ID trần không an toàn ở production → **ghim version**; đổi version đang ghim mới là release.

## Định nghĩa

- **Baseline comparison**: một thay đổi chỉ được coi là cải thiện nếu **thắng phiên bản production hiện tại (baseline)** trên **cùng cách đo**, theo tiêu chí **đặt trước**. Không có điều này thì sửa prompt chỉ là đoán.
- **Target**: vạch số cụ thể, dựa trên benchmark, thí nghiệm trước, nghiên cứu hay chuyên gia; đặt **trước** khi chạy để không bị dời khi có kết quả.
- **Eval suite làm baseline**: chạy production version trên một bộ task cố định, ghi latency, token, cost/task, tỉ lệ lỗi. Ứng viên sau so với bản ghi này. Không có thì không phân biệt được regression thật với nhiễu.

## Chi tiết

### 1. Baseline và target

- Vòng lặp: đổi **một** thứ → đo so với baseline → giữ hoặc bỏ. Thí nghiệm trước cũng là một baseline.
- Mỗi metric cần cả điểm xuất phát và vạch đích.

### 2. So sánh offline trên tập held-out

- Chạy baseline và candidate trên **cùng tập held-out có nhãn**, chấm bằng **cùng grader**, chọn grader khách quan nhất task cho phép:

| Output | Chấm bằng | Vì sao |
| --- | --- | --- |
| Label phân loại (sentiment, priority) | Exact match với nhãn người | Rõ ràng, chạy lại rẻ |
| Tóm tắt có bản tham chiếu | ROUGE-L F1 | Thưởng giữ thông tin chính đúng thứ tự; exact match hỏng vì cách chữ |
| Tốc độ | Response time (ms) | Tiêu chí vận hành, theo dõi **cùng** chất lượng, không thay thế |

- **Volume hơn chất lượng từng case**: ưu tiên nhiều case chấm tự động.
- Model **tự đánh giá độ tự tin** không phải độ đúng. Đồng nghiệp bỏ phiếu "cảm giác" chậm và kém khách quan.

### 3. Giữ so sánh công bằng

- **Mỗi lần chỉ đổi một biến.** Ví dụ audit support-desk: 6 prompt, mỗi cái thêm một pattern vào prompt sạch, trên cùng 44 ticket → quy được tác động (vd bỏ "verify twice" giảm 1/3 cost/ticket).
- **Chạy lặp**: cùng cấu hình vẫn dao động. Ba lần chạy Sonnet 5 giống hệt được 6, 7, 7/25 → chênh một câu là trong nhiễu. Chỉ tính thắng khi biên độ **vượt dao động baseline**. Mức tăng của Opus 5 có 95% CI 3–8 điểm; khác biệt của Sonnet nằm trong nhiễu.
- **Ghim mọi thứ trừ biến đang test**: eval set, grader, model, effort, version prompt cụ thể.
- Managed Agents: agent ID trần → lấy version **mới nhất**; object có `version` → ghim đúng version.
- Test model: chạy **prompt và data thật** của bạn qua từng ứng viên.

### 4. Live A/B test

- Chia traffic thật giữa baseline và candidate; đo kết quả thật (retention, task completion), kiểm soát nhiễu bằng chia ngẫu nhiên.
- Cái giá: mất vài ngày/tuần mới có ý nghĩa thống kê, cần đủ traffic, user tiếp xúc với candidate.

| Phương pháp | Mạnh | Hạn chế |
| --- | --- | --- |
| Offline eval tự động | Nhanh, tái lập, không ảnh hưởng user | Có thể cho tự tin giả nếu khác dùng thật |
| Live A/B test | Kết quả thật, kiểm soát nhiễu | Chậm, cần traffic, chỉ test thay đổi đã deploy |
| Production monitoring | Bắt lỗi eval bỏ sót | Bị động; user gặp lỗi trước |

- Thứ tự: **offline eval cho mọi thay đổi** → A/B để xác nhận thay đổi lớn → monitoring liên tục.
- **Không phải A/B**: ship cho toàn bộ traffic rồi nhìn một proxy (vd resolution time) → không có control group, không quy được nguyên nhân.
- A/B cho biết metric **có** đổi, không cho biết **vì sao** → kèm review transcript.

### 5. Kết quả theo segment

- Trung bình tổng che các mất mát: thay đổi có thể giúp segment này, hại segment kia mà tổng vẫn tăng.
- Tách theo category, loại input, team, ngôn ngữ, loại khách, độ dài input.
- Ví dụ: rule rộng gửi ticket API/rate-limit sang api-platform làm billing tụt từ 4/5 xuống 2/5, team khác vẫn 5/5; tổng 20 ticket từ 19 còn 17. Nếu rule đó còn sửa nhiều ca route sai khác, tổng có thể **tăng** và che mất billing.

### 6. Versioned rollout (Managed Agents)

- Mỗi `agents.update` tạo một version **immutable** mới; session chọn version theo số; version cũ vẫn còn. `client.beta.agents.versions.list(AGENT_ID)` liệt kê.
- **Canary**: chuyển một phần traffic sang version mới trước khi promote (như feature flag).
- **Promote**: đổi config cho caller production biết dùng version nào — chính thay đổi config này là bản release được review.
- **Roll back**: caller dùng lại số version cũ, không cần deploy; version lỗi vẫn còn để sửa tiếp.
- Rủi ro: `agents.update` **không có quy trình duyệt**, key nào trong workspace cũng gọi được; caller dùng ID trần sẽ nhận version mới ở session kế tiếp. **Ghim version tường minh thì số version ghim trở thành cổng kiểm soát thay đổi.**
- Quy tắc thi: **tạo version = khám phá; đổi pin production = release.**

## Ví dụ

- Prompt routing 88% accuracy → so với điểm của prompt production trên cùng eval set, biên độ target đặt trước.
- 80 case chấm tay vs bộ lớn chấm tự động → chọn bộ lớn.
- Harness dùng agent ID trần → truyền ID kèm version tường minh mỗi session.
- Router v3: refund tăng, shipping giảm → **chưa promote**; sửa rule, chạy lại có điểm theo category.

> [!warning] Bẫy thi
> 1. Độ tự tin tự chấm cao hơn ≠ prompt chính xác hơn.
> 2. Bộ nhỏ chấm tay không mặc nhiên đáng tin hơn.
> 3. Live A/B không phải bước kiểm tra nhanh đầu tiên; offline eval đi trước.
> 4. Điểm tổng bằng/tốt hơn không có nghĩa thay đổi an toàn → xem từng segment.
> 5. Agent ID trần không an toàn ở production → ghim version.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Eval dataset và grader]]
- [[Evaluation metrics cho hệ thống Claude]]
- [[Chẩn đoán lỗi hệ thống Claude]]
- Nguồn: [CertSafari – 4.3 A/B testing prompts](https://www.certsafari.com/anthropic/claude-architect-professional/learn/a-b-testing-prompt-and-model-changes-against-a-baseline)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
