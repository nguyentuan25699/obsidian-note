---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Claude Code settings, scopes và permission rules]]"
  - "[[Least privilege và sandboxing cho Claude agents]]"
---
> CCAR-P · Domain 5 · Lesson 5.4 (2 phần)

> [!summary] Tóm tắt 1 phút
> - **Processor phụ thuộc surface**: Anthropic xử lý trên Claude API, Platform on AWS (tính tiền qua AWS Marketplace nhưng Anthropic vận hành), Microsoft Foundry; cloud provider xử lý trên Bedrock và Google Cloud Agent Platform, nên theo điều khoản của provider dù chạy model Claude.
> - **ZDR**: không lưu prompt và response sau khi trả response, nhưng **vẫn nhận** request dùng feature không eligible. Chỉ **HIPAA readiness** mới trả 400 cho feature đó.
> - HIPAA readiness cần BAA, là **vĩnh viễn** (không bật thử rồi tắt), chỉ phủ đúng org đã chấp nhận và feature eligible. Không phủ Workbench hay Enterprise mặc định. Org HIPAA-ready không cần thêm ZDR: bỏ feature đi.
> - Pilot Covered Model trong org ZDR: bật retention 30 ngày cho một workspace (override theo workspace).
> - GDPR: DPA nằm sẵn trong Commercial Terms.
> - Residency: `inference_geo` đặt theo request; workspace geo **cố định khi tạo**. Inference chỉ ở US giá 1.1x.
> - FedRAMP chứng nhận **môi trường** (C4G, Bedrock GovCloud, Vertex Assured Workloads), không chứng nhận model; gọi model qua đường khác không thừa hưởng FedRAMP.

## Định nghĩa

- **Data processor** (bên xử lý dữ liệu) **phụ thuộc vào surface triển khai**:
    - **Anthropic** xử lý trên Claude API, Claude Platform on AWS, Claude in Microsoft Foundry → áp dụng ZDR và HIPAA của Anthropic.
    - **Cloud provider** xử lý trên Amazon Bedrock và Google Cloud Agent Platform → dùng tài liệu compliance của provider đó.
    - Claude Platform on AWS tính tiền qua AWS Marketplace, mở từ AWS Console, **nhưng Anthropic vận hành** → theo chính sách retention của first-party API.
- **Zero Data Retention (ZDR)**: Anthropic **không lưu** prompt và response sau khi trả response. Là **lời hứa về lưu trữ, không phải bộ lọc request**.
- **HIPAA readiness**: điều kiện để xử lý **PHI** (thông tin sức khỏe được bảo vệ): có **BAA** đã ký + organization bật HIPAA. Không phải cơ chế xóa dữ liệu; nó áp encryption, access control, audit logging.
- **GDPR**: đến từ **DPA** (Data Processing Addendum, gồm Standard Contractual Clauses) nằm sẵn trong Commercial Terms of Service.
- Cam kết nền: dữ liệu được giữ **không dùng để train** nếu không có cho phép rõ ràng. Nội dung hội thoại mặc định không được giữ, trừ **Covered Models** (bắt buộc giữ 30 ngày).

## Chi tiết

### Phần 1 – ZDR và HIPAA

**1. ZDR**

- Bật theo yêu cầu qua sales, **theo từng organization**; org mới tạo dưới cùng account **không thừa hưởng**.
- **Áp dụng**: Messages API và Token Counting API (với feature được đánh dấu eligible); Claude Code dùng API key từ Commercial org (metrics logging nếu bật thì ngoại lệ); Claude Platform on AWS theo yêu cầu.
- **Không áp dụng**: Claude Console (gồm playground), Claude Managed Agents (transcript còn đến khi xóa), Free/Pro/Max, giao diện Teams và Enterprise, Claude for Excel, tích hợp bên thứ ba. Claude Code trên Claude Enterprise có gói ZDR riêng.
- Org ZDR **không hỗ trợ CORS** → app trên browser cần backend proxy.
- API **vẫn nhận** feature không eligible (thường là feature có trạng thái như code execution) dưới ZDR; dữ liệu đó theo chính sách retention riêng của feature → quy trình review của bạn phải tự bắt.

**2. HIPAA readiness**

- **Đừng dùng ZDR và HIPAA readiness thay cho nhau**: org xử lý PHI dùng HIPAA readiness, không cần thêm ZDR.
- Bật: tự phục vụ trên trang Data retention của Console (tải BAA và HIPAA Implementation Guide, chấp nhận với tư cách đại diện pháp lý); BAA đàm phán riêng đi qua sales. Gắn với đúng version BAA đã tải.
- **Vĩnh viễn**: admin không tắt được.
- **Cưỡng chế**: org HIPAA gửi feature không eligible → **400 `invalid_request_error`** nêu tên feature. Sửa: bỏ feature rồi gửi lại; bật ZDR **không** sửa được. Client-side tool đánh dấu "not blocked" vẫn được nhận nhưng nằm ngoài HIPAA readiness.
- **Phạm vi PHI**: nội dung message, ảnh/PDF đính kèm, tên file/metadata gắn với message được bảo vệ. Tên workspace, thông tin user, billing, support ticket không được kỳ vọng chứa PHI.
- **Bẫy JSON schema**: structured outputs và tool `strict: true` biên dịch schema thành grammar được cache riêng, **không có bảo vệ PHI** → không đưa chi tiết bệnh nhân vào tên property, giá trị enum/const, regex pattern.

| Khía cạnh | ZDR | HIPAA readiness |
| --- | --- | --- |
| Prompt/output | Không lưu sau response | Bảo vệ bằng encryption, access control, audit log |
| Cách bật | Yêu cầu qua sales, theo org | Tự phục vụ (BAA chuẩn) hoặc sales (BAA đàm phán) |
| Feature không eligible | **Được nhận**; theo retention của feature | **Bị từ chối 400** |
| Claude Platform on AWS | Có ZDR theo yêu cầu | Không có |

**3. BAA bao phủ và không bao phủ đâu**

- BAA chỉ bao **đúng organization đã chấp nhận nó**, và chỉ các feature eligible.
- **Không bao phủ**: Claude Console gồm Workbench (bật HIPAA từ Console settings được, nhưng PHI xử lý **qua** Console không được bảo vệ); gói consumer Free/Pro/Max (kể cả khi bác sĩ dùng chung); Claude Enterprise chuẩn **cho đến khi** Primary Owner bật HIPAA compliance ở Data and privacy và chấp nhận BAA; nói chung là beta feature và tích hợp bên thứ ba (admin chịu trách nhiệm với Enterprise Skills và connector gửi dữ liệu ra ngoài).
- **Mẫu tuân thủ**: một org HIPAA **riêng** gọi Claude API, **chỉ dùng feature eligible** → lỗi 400 tự chặn feature không eligible.

**4. Claude Code dưới HIPAA**

- **Không** được bao phủ bởi HIPAA readiness của API org.
- Chỉ được bao phủ trên **Claude Enterprise đã HIPAA-ready**: Primary Owner áp HIPAA configuration, dev đăng nhập bằng tài khoản Enterprise và kết nối **trực tiếp** Claude API.
- **Không eligible**: Bedrock, Google Cloud Agent Platform, Foundry, Claude Platform on AWS, Claude apps gateway, LLM gateway hoặc `ANTHROPIC_BASE_URL` tùy chỉnh, Console API key hoặc federation credential.
- Managed settings cưỡng chế đường đi: `forceLoginMethod: "claudeai"`, `forceLoginOrgUUID`, `allowedProviders: ["anthropic"]`, `cleanupPeriodDays: 30`.
- HIPAA configuration tắt WebFetch (web search vẫn chạy), cloud session và Remote Control, `/feedback` và `/bug`, publish artifact; MCP tool search cũng tắt nên MCP tool load sẵn.

**5. Covered Models trong org ZDR**

- **Covered Models**: Fable 5.1, Mythos 5.1, Fable 5, Mythos 5. Bắt buộc **giữ 30 ngày**, không dùng được dưới ZDR trừ khi Anthropic cho phép rõ.
- API **không tự bật** retention: request không tuân thủ lỗi 400 "must have data retention enabled".
- **Cách pilot**: override **cấp workspace**. Trang Data retention → chọn workspace (không phải Default Workspace, vốn luôn theo setting org) → chọn Standard data retention (30 ngày) → Save → chấp nhận điều khoản. Chỉ có hiệu lực sau khi chấp nhận; workspace khác vẫn ZDR.
- HIPAA readiness **không phải** cách mở khóa model (nó vĩnh viễn và dành cho PHI). Trên Enterprise HIPAA-ready có HIPAA configuration, member dùng được Covered Models trong Claude Code và Cowork dưới BAA.

### Phần 2 – GDPR, data residency, FedRAMP

**1. GDPR đến từ DPA trong hợp đồng**

- Chấp nhận Commercial Terms = chấp nhận DPA; không cần ký riêng hay bật công tắc nào (khác HIPAA phải có admin chấp nhận BAA trong Console).
- DPA phủ sản phẩm thương mại (Claude API, Claude for Work); gói consumer có điều khoản riêng.
- Trên Bedrock hoặc Google Cloud, **cloud provider là processor** → review GDPR cho deployment Bedrock bắt đầu từ **thỏa thuận AWS**, không phải DPA của Anthropic.
- DPA định nghĩa quan hệ processor; **chạy inference ở đâu và lưu dữ liệu ở đâu được cấu hình riêng**.

**2. Data residency: 4 kiểm soát**

- `inference_geo`: nơi chạy inference, giá trị `"us"` hoặc `"global"`, đặt theo request (hoặc mặc định workspace); mặc định `"global"`.
- **Workspace geo**: nơi lưu dữ liệu at rest và nơi xử lý ở endpoint (transcode ảnh, code execution); hiện chỉ có `"us"`.

| Kiểm soát | Quyết định gì | Đặt ở đâu | Đổi sau được? |
| --- | --- | --- | --- |
| `inference_geo` | Nơi inference cho một request | Body `POST /v1/messages` | Theo từng request |
| `allowed_inference_geos` | Geo workspace được dùng; geo khác lỗi | Console hoặc Admin API `data_residency` | Có |
| `default_inference_geo` | Giá trị dùng khi request bỏ trống | Console hoặc Admin API `data_residency` | Có |
| Workspace geo | Lưu trữ at rest, xử lý endpoint | Trang tạo workspace | **Không** (cố định khi tạo; muốn đổi phải tạo workspace mới) |

- Field response `usage.inference_geo` cho biết inference **thực sự** chạy ở đâu → log làm bằng chứng.
- `inference_geo` chỉ chạy trên **Claude 4.6 trở lên**; Opus/Sonnet/Haiku 4.5 và cũ hơn trả 400.
- Batch API: mỗi request đặt giá trị riêng được.
- Allowlist workspace làm residency **cưỡng chế được cho mọi key** (một dev quên tham số không đẩy traffic ra ngoài geo cho phép). Request nêu geo ngoài allowlist → **lỗi, không lặng lẽ định tuyến lại**.
- Org từng opt-out global routing được tự chuyển sang `["us"]` cho cả hai setting.
- Inference chỉ ở US tính **1.1x** giá chuẩn ở mọi loại token (Claude 4.6+). Rate limit **dùng chung** mọi geo: ghim "us" không thêm capacity.

**3. FedRAMP: chứng nhận môi trường, không chứng nhận model**

- FedRAMP và DoD Impact Level chứng nhận **dịch vụ cloud**; model là thành phần phần mềm chạy trong môi trường được cấp phép. Câu đúng là "môi trường nào chạy Claude và được cấp phép mức nào?", không phải "Claude có FedRAMP High không?".
- Đường FedRAMP High: **Claude for Government (C4G)** (ứng dụng FedRAMP High của chính Anthropic, Anthropic ký hợp đồng và tính tiền); **Claude qua Amazon Bedrock trong AWS GovCloud (US)** (FedRAMP High và DoD IL4/5, AWS là processor); **Google Vertex với Assured Workloads** (FedRAMP High). Bedrock còn có Claude ở AWS Secret region (IL6). Dữ liệu **ITAR** chỉ xử lý được qua Bedrock.
- **Không được cấp phép**: Claude API chuẩn; Claude Enterprise qua AWS Marketplace; gói consumer.
- Quy tắc: cơ quan đã ở trong ranh giới cấp phép GovCloud → dùng **Bedrock trong GovCloud**. Tài liệu Claude Platform on AWS cũng chuyển workload FedRAMP High và IL4/IL5 sang Bedrock.

**4. Hồ sơ retention mà reviewer compliance sẽ hỏi**

- **Activity Feed**: giữ 6 năm.
- Nội dung chat, file, project trên claude.ai: theo policy của org (Organization settings > Data and privacy), trừ khi user xóa sớm hơn.
- Transcript session local (Claude Code, Cowork): mặc định 6 năm hoặc thời hạn hữu hạn riêng của org. Transcript Cowork remote: 6 năm trừ khi user xóa.
- **Compliance API**: **không** ghi session local dưới ZDR; trong org HIPAA-ready chỉ ghi session local của Claude Code và Cowork, giữ 30 ngày.
- `cleanupPeriodDays` (managed settings): mọi máy xóa dữ liệu session cũ sau cùng số ngày → đặt khớp chính sách hồ sơ.
- Claude for Government: audit log **hash-chained** ghi mọi hành động quản trị.
- Trên Bedrock/Google Cloud, xem tài liệu retention của provider.

## Ví dụ

- Claude Platform on AWS → processor là **Anthropic**, áp retention first-party và ZDR.
- Org HIPAA gửi request có code execution nhận 400 → **bỏ code execution rồi gửi lại** (ZDR không sửa được).
- Bệnh viện muốn xử lý PHI → org HIPAA riêng, gọi API, chỉ feature eligible (không dùng Pro chung, Workbench, Enterprise chưa kích hoạt).
- `allowedProviders` trong managed settings cho Claude Code HIPAA → `anthropic`.
- Pilot Covered Model trong org ZDR → bật retention 30 ngày cho **một workspace**; thứ tự: chọn workspace → Standard data retention + Save → chấp nhận điều khoản → gửi request và xác nhận workspace khác vẫn ZDR.
- Review GDPR cho deployment Bedrock → bắt đầu từ thỏa thuận AWS.
- Ghim inference US cho một request → `inference_geo: "us"`; workspace allowlist `["us"]` mà request ghi `"global"` → lỗi.
- Cơ quan chính phủ cần FedRAMP High/IL4-5 → Claude qua Bedrock trong AWS GovCloud.
- Dưới ZDR, Compliance API không ghi được các session local đó.

> [!warning] Bẫy thi
> 1. ZDR chặn feature không eligible → sai; chỉ HIPAA readiness trả 400.
> 2. Org HIPAA-ready phải có thêm ZDR → sai; bỏ feature đi.
> 3. BAA phủ PHI trên mọi surface của cùng org (Workbench, Enterprise mặc định) → sai.
> 4. Bật thử HIPAA để mở khóa model rồi tắt → sai; vĩnh viễn, dùng override 30 ngày theo workspace.
> 5. Surface quyết định processor: Bedrock/Agent Platform theo điều khoản cloud provider dù chạy model Claude.
> 6. Workspace geo đổi được sau như inference geo → sai.
> 7. Gọi model qua đường nào cũng thừa hưởng FedRAMP → sai; FedRAMP thuộc môi trường.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Claude Code settings, scopes và permission rules]]
- [[OpenTelemetry cho Claude Code và Agent SDK]]
- Nguồn: [CertSafari – 5.4 phần 1: HIPAA, BAAs and ZDR](https://www.certsafari.com/anthropic/claude-architect-professional/learn/hipaa-compliance-on-claude-baa-hipaa-readiness-and-zdr) · [phần 2: GDPR, data residency and FedRAMP](https://www.certsafari.com/anthropic/claude-architect-professional/learn/gdpr-fedramp-and-data-residency-controls-for-claude)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
