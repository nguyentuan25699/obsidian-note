---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[MCP, direct tools hay agent-to-agent]]"
  - "[[API authentication]]"
---
> CCAR-P · Domain 3 · Lesson 3.2 (2 phần)

> [!summary] Tóm tắt 1 phút
> - MCP qua HTTP dùng **OAuth 2.1**; STDIO lấy credential từ environment.
> - **Audience-bound token**: token cấp cho đúng một MCP server (theo canonical URI). Server phải từ chối token của server khác và **không chuyển tiếp** token sang dịch vụ khác; chuyển tiếp là token passthrough (confused deputy), tăng thời hạn hay ký mạnh hơn không chữa được.
> - **Per-user identity**: agent hành động với danh nghĩa từng user bằng token của chính user đó, không dùng service account chung. Credential lưu theo từng user (vault).
> - 401 = cần token; 403 `insufficient_scope` = step-up với hợp các scope. Thứ tự đăng ký client: pre-registered → CIMD → DCR (deprecated) → hỏi user.
> - Giữ secret ngoài tầm agent: inject tại egress, proxy terminate TLS. Biến môi trường proxy (`HTTP_PROXY`) **không** ép được mọi traffic qua proxy.
> - Thứ tự permission: hooks → deny → ask → mode → allow → canUseTool. Kiểm soát cần thấy **mọi** call thì đặt trong hook; `canUseTool` chỉ thấy call chưa được quyết ở bước trước.
> - `allowed_tools` không giới hạn agent dưới bypass; chặn thì dùng `disallowed_tools` (deny luôn có hiệu lực). `plan` và `bypassPermissions` khác nhau với việc sửa file.

## Định nghĩa

- **Audience-bound access token**: token được cấp cho **một** MCP server, xác định bằng canonical URI của nó. Server phải **từ chối token cấp cho server khác** và **không bao giờ chuyển tiếp** token nhận được sang dịch vụ khác.
- **Per-user identity**: agent hành động **với danh nghĩa từng user**, dùng token cấp cho chính user đó, thay vì một service account dùng chung.

## Chi tiết

### Phần 1 – OAuth cho MCP

**1. Transport quyết định cơ chế auth**

| Transport | Cơ chế đúng | Lỗ hổng cần tìm |
| --- | --- | --- |
| HTTP-based | OAuth 2.1 theo MCP authorization spec | Server truy cập được không cần token, hoặc nhận một static key dùng chung |
| STDIO | Lấy credential từ environment, không OAuth | Secret bị process khác trong cùng môi trường đọc được |
| Transport khác | Best practice của protocol đó | Không có cơ chế nào |

Chạy OAuth qua browser trong server STDIO là làm thừa.

**2. Discovery**

- Client gửi request chưa xác thực → server trả **`401`** kèm header `WWW-Authenticate` có URL `resource_metadata` (Protected Resource Metadata, PRM), có thể kèm gợi ý `scope`.
- PRM nằm ở `/.well-known/oauth-protected-resource` (ở root hoặc nối thêm path của MCP endpoint). Client **MUST** dùng nó để tìm authorization server.
- Authorization server phải có OAuth 2.0 Authorization Server Metadata hoặc OpenID Connect Discovery; client phải hỗ trợ cả hai.
- Thiếu `code_challenge_methods_supported` = server không hỗ trợ **PKCE** → client **phải dừng**.
- Quy tắc audit: mọi endpoint authorization server dùng HTTPS; mọi redirect URI là localhost hoặc HTTPS. Client vẫn đi tiếp sau khi check thất bại là có lỗ hổng, kể cả khi token lấy được hợp lệ.

**3. Client registration (thứ tự ưu tiên)**

1. Thông tin client đăng ký trước
2. **Client ID Metadata Document (CIMD)**, khi server quảng bá `client_id_metadata_document_supported` → lựa chọn thường dùng khi chưa có quan hệ trước
3. **Dynamic Client Registration (DCR)** qua `registration_endpoint` → **deprecated**, chỉ để tương thích ngược
4. Nhờ user nhập thông tin client

- CIMD: `client_id` là một **HTTPS URL có path**; JSON tại đó phải có `client_id`, `client_name`, `redirect_uris`, và `client_id` phải trùng URL. Authorization server tải document và đối chiếu redirect URI của mỗi request.
- Rủi ro redirect localhost: kẻ tấn công dùng lại metadata URL của client hợp lệ, nghe ở cổng localhost có trong redirect URIs, bắt authorization code sau khi user đồng ý. Giảm thiểu: consent screen hiện hostname của redirect URI, cảnh báo redirect chỉ-localhost, attestation tùy chọn, allowlist domain tin cậy cho tài nguyên nhạy cảm.

**4. Token binding và passthrough**

- Tham số `resource` (gửi ở cả authorization request và token request) phải là **canonical URI** của server: có scheme, không fragment; spec ưu tiên dạng không có dấu `/` cuối. Host trơn không scheme là sai.
- Gửi token chỉ trong header `Authorization: Bearer`, **không bao giờ** trong query string.
- Giữ refresh token bí mật khi truyền và lưu; đừng giả định chắc chắn được cấp.
- MCP server **MUST** kiểm token được cấp cho chính nó.
- **Token passthrough** (chuyển nguyên token của client sang API phía sau) tạo ra **confused deputy**: API phía sau có thể tin token như thể MCP server phát hành. Cách chữa: kiểm audience tại MCP server + **token riêng cho mỗi call xuống dưới**.
- Token ký bởi cùng authorization server **không** hợp lệ cho mọi MCP server của nó.

**5. 401 vs 403 và step-up**

| Status | Nghĩa | Client làm gì |
| --- | --- | --- |
| 401 | Cần authorization hoặc token không hợp lệ | Chạy discovery, lấy token |
| 403 | Token hợp lệ, **thiếu scope** (`insufficient_scope`) | Step-up theo challenge |
| 400 | Request sai | Sửa request; không xác thực lại |

- **Step-up**: xác thực lại với **hợp** (union) của scope đã xin trước đó và scope trong challenge, rồi thử lại request gốc. Giới hạn số lần thử; thất bại vài lần coi là lỗi vĩnh viễn.
- **Scope ban đầu**: dùng gợi ý `scope` trong 401 nếu có. Không có → client xin **mọi** scope trong `scopes_supported` → token quá rộng.
- Tín hiệu audit: 401 thiếu `scope`, hoặc token có scope ghi trước khi từng thử ghi.
- 403 **không phải** hết hạn; đăng nhập lại y như cũ cho ra đúng quyền cũ.

### Phần 2 – Agent hành động với danh nghĩa ai

**1. Service identity dùng chung vs per-user**

- Credential dùng chung: mọi user thừa hưởng mọi thứ credential đó với tới; audit log chỉ thấy một service account, không truy được user nào gây ra hành động.
- **Managed Agents vaults**: một vault giữ credential của **một** end user; gắn bằng `vault_ids` khi tạo session → agent definition dùng chung, credential đổi theo session.
- Loại credential MCP: `mcp_oauth` và `static_bearer`, keyed theo `mcp_server_url`, tự inject. `mcp_oauth` có refresh block thì Anthropic tự refresh. Giá trị credential **write-only**, API không bao giờ trả về.
- **Claude Code**: managed MCP config hỗ trợ OAuth hoặc header per-user.

Ba quy tắc runtime có thể mở lỗ hổng:

1. **Không có credential khớp**: kết nối thử **không xác thực**; chỉ thất bại nếu server yêu cầu auth → server cho phép ẩn danh sẽ lặng lẽ trả dữ liệu ẩn danh.
2. **Nhiều vault khớp**: vault khớp **đầu tiên** thắng. Vault chung đặt trước vault user → mọi call chạy bằng danh tính chung.
3. **Multiagent session**: credential vault áp dụng cho mọi thread; subagent nào khai báo server cũng hành động như cùng user.

**2. Giữ credential ngoài ranh giới của agent**

- Mối đe dọa: agent bị prompt injection mà đang giữ secret thì có thể bị lừa gửi secret ra ngoài.
- **Vault `environment_variable` credentials**: sandbox chỉ giữ placeholder mờ, giá trị thật được thay vào **tại egress** → agent không bao giờ thấy secret.
- `injection_location` chỉ header hẹp hơn inject vào body (body thường dựng từ nội dung không tin cậy).
- Giới hạn: chỉ áp cho request đi ra. Token trả về từ một lần exchange (vd OAuth client-credentials) đến sandbox **không bị che** → thực hiện exchange **ngoài** agent, lưu token kết quả vào vault.
- Pattern Agent SDK tự host:
    - Chạy container với `--network none` (bỏ mọi network interface).
    - Mount Unix socket tới proxy trên host: inject credential, áp allowlist endpoint, log mọi request. Agent chỉ thấy tool interface.
    - Inject vào HTTPS thì proxy phải đọc request → **terminate TLS** (vd mitmproxy), CA của nó phải được tin trong môi trường agent. Forward proxy thường chỉ chuyển tunnel mã hóa, không đọc không inject được.
    - Biến `HTTP_PROXY`/`HTTPS_PROXY` **không phải ranh giới**: ssh thường và đa số database driver bỏ qua chúng. Bỏ network interface mới cưỡng chế được.
    - Service account của agent chỉ có IAM tối thiểu.
- Mẹo: chọn kiểm soát **đứng vững bất kể model quyết gì**: không có đường mạng trực tiếp, credential inject ngoài ranh giới, proxy terminate TLS.

**3. Tầng permission nào quyết định một tool call**

Credential giới hạn agent **có thể** với tới gì; permission flow giới hạn nó **thực sự làm** gì. Thứ tự cố định, bước đầu tiên giải quyết được call thì dừng:

| Thứ tự | Bước | Dưới `bypassPermissions` |
| --- | --- | --- |
| 1 | Hooks | Vẫn chạy; deny vẫn có hiệu lực |
| 2 | Deny rules (`disallowed_tools`) | Vẫn có hiệu lực |
| 3 | Ask rules | Vẫn chuyển call đến `canUseTool` |
| 4 | Permission mode | Duyệt mọi thứ đến được đây, trừ `rm`/`rmdir` trên đường dẫn quan trọng (các call này rơi xuống bước sau) |
| 5 | Allow rules (`allowed_tools`) | Hiếm khi đến |
| 6 | Callback `canUseTool` | Chỉ những call rơi đến cuối |

- Tool không có trong `allowed_tools` ở default mode (vd Write khi chỉ liệt kê Read, Grep) **không bị chặn ngay**; nó rơi xuống permission mode rồi `canUseTool`.
- **`canUseTool` bị che**: chạy cuối và chỉ cho call chưa giải quyết. Call đã tự duyệt không đến nó → callback log/deny có thể bỏ sót phần lớn. Kiểm soát phải thấy **mọi** call → đặt trong **hook**.
- `disallowed_tools`: tên trơn (vd `"Bash"`) gỡ tool khỏi Claude; rule có scope (vd `"Bash(rm *)"`) chặn call khớp ở mọi mode.
- **Plan mode** không phải biến thể của bypass: call sửa file và shell ghi đi đến `canUseTool` bất kể allow rule.
- Chặn mọi MCP tool: `permissions.deny` có `mcp__*`.

## Ví dụ

- MCP server chuyển token của user sang dịch vụ billing → token passthrough (confused deputy); kiểm audience và dùng token riêng cho downstream.
- Thiếu `files:write` khi ghi → `error="insufficient_scope"`; step-up xin `files:read` + `files:write`.
- Client lần đầu, server quảng bá cả CIMD và DCR → dùng `client_id` HTTPS kiểu CIMD.

> [!warning] Bẫy thi
> 1. "Chỉ chuyển tiếp token của user" = passthrough; tăng thời hạn hay ký mạnh hơn không chữa được.
> 2. "`canUseTool` xem mọi call ở mọi mode" → sai; dùng hook.
> 3. "`allowed_tools` giới hạn agent kể cả dưới bypass" → sai; dùng `disallowed_tools` để chặn.
> 4. "Biến môi trường proxy ép mọi traffic qua proxy inject credential" → sai.
> 5. "`disallowed_tools` vô hiệu dưới bypassPermissions" → sai; deny luôn có hiệu lực.
> 6. "`plan` và `bypassPermissions` giống nhau với việc sửa file" → sai.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[MCP, direct tools hay agent-to-agent]]
- [[Capability bloat trong tool configuration]]
- [[Least privilege và sandboxing cho Claude agents]]
- [[Human approval checkpoints trong Claude Code và Agent SDK]]
- Nguồn: [CertSafari – 3.2 phần 1: MCP authorization](https://www.certsafari.com/anthropic/claude-architect-professional/learn/mcp-authorization-requirements-discovery-registration-and-token-binding) · [phần 2: Per-user credentials and permission layers](https://www.certsafari.com/anthropic/claude-architect-professional/learn/finding-mcp-authorization-gaps-scopes-per-user-credentials-and-server-policy)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
