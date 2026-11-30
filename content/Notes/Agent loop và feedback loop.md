---
date: 2026-11-30
type: note
tags:
  - ccar-p
  - by-claude
draft: false
related:
  - "[[CCAR-P MOC]]"
  - "[[Augmented LLM, Workflow và Agent]]"
  - "[[Claude Code]]"
---
> CCAR-P · Domain 1 · Lesson 1.2

> [!summary] Tóm tắt 1 phút
> - **Agent loop**: dựng input → Claude trả text và/hoặc **tool call** → tool chạy → kết quả gửi lại bằng `tool_result` → lặp. Vòng dừng khi response **không còn tool call**; response đó là output cuối.
> - Claude giống người quản lý chỉ ra lệnh; **việc chạy lệnh là của hệ thống bên ngoài**.
> - Client tool, kể cả các tool có schema của Anthropic như `bash`, `text_editor`, `computer`, vẫn **do app của bạn chạy**. Chỉ `web_search`, `web_fetch`, `code_execution`, `tool_search` chạy phía Anthropic.
> - Phải xử lý **mọi** `stop_reason`, không chỉ `end_turn`. `pause_turn` nghĩa là chưa xong: gửi lại conversation để Claude chạy tiếp.
> - Hành vi **bắt buộc** đặt trong code (hook), không đặt trong prompt: `PreToolUse` chặn hoặc sửa call trước khi chạy, `PostToolUse` xử lý sau khi chạy.
> - Feedback loop: agent tự chấm điểm chính mình là sai. Dùng grader ở **context riêng** chấm theo rubric (graded outcomes của Managed Agents).
> - Luôn đặt **iteration cap** cho outcome loop: `max_iterations` mặc định 3, tối đa 20.

## Định nghĩa

**Agent loop** là vòng lặp: dựng input → Claude trả lời bằng text và/hoặc **tool call** → tool chạy → kết quả gửi lại Claude → lặp lại. Vòng dừng khi Claude trả về một response **không còn tool call nào**; response đó là output cuối.

Hiểu đơn giản: Claude giống người quản lý chỉ ra lệnh ("hãy tra đơn hàng này"), còn việc thực sự chạy lệnh là của hệ thống bên ngoài.

## Chi tiết

### 1. Ba phần của loop

- **Input** không chỉ là tin nhắn của user: mỗi call gồm prompt, system prompt, tool definitions, conversation history. Quyết định thiết kế: expose tool nào, chỉ dẫn gì, giữ bao nhiêu history. Agent SDK mở đầu run bằng `SystemMessage` subtype `init`.
- **Processing** chạy theo **turn**: một lượt đánh giá rồi thực thi là một turn; agent có thể chạy nhiều turn.
- **Output**: trong Agent SDK là `AssistantMessage`, rồi `ResultMessage` (text cuối, token usage, cost, session ID). **Phải check subtype của `ResultMessage`**, vì run có thể dừng do chạm giới hạn chứ không phải thành công.

### 2. `stop_reason` (khi tự viết loop với Messages API)

| `stop_reason` | Nghĩa | App làm gì |
| --- | --- | --- |
| `tool_use` | Claude muốn chạy tool | Chạy tool, gửi `tool_result`, gọi lại |
| `end_turn` | Đã trả lời xong | Thoát loop, trả output |
| `max_tokens`, `stop_sequence`, `refusal` | Dừng vì lý do khác | Thoát và xử lý riêng từng loại |
| `pause_turn` | Server tool chạm giới hạn số vòng | **Gửi lại conversation** (kèm response đang pause) để Claude chạy tiếp |

- Messages API: bạn tự viết loop, ra quyết định theo `stop_reason`.
- Managed Agents: có sẵn harness (không cần tự viết loop, tool execution, runtime), hợp việc chạy dài, bất đồng bộ.

### 3. Ai thực thi tool?

**Claude không bao giờ tự chạy tool.** Nó chỉ phát ra yêu cầu có cấu trúc; thứ khác bên ngoài model chạy.

| Loại tool | Ai chạy | Việc của bạn |
| --- | --- | --- |
| User-defined client tool | App của bạn | Chạy, trả `tool_result`, điều khiển loop |
| Anthropic-schema client tool (`memory`, `bash`, `text_editor`, `computer`, `browser`) | **App của bạn** | Như trên. Claude gọi đáng tin hơn vì được train trên signature này |
| Server tool (`web_search`, `web_fetch`, `code_execution`, `tool_search`) | Anthropic | Bật trong request, đọc kết quả, gửi lại khi `pause_turn`. **Không tự dựng `tool_result`** |

- Client tool tốn thêm một round trip mỗi lần gọi.
- Server tool có thể chạy nhiều lần search/code trong một request; response về đã có block `server_tool_use` hoàn tất.
- Gọi song song server tool + client tool: response là `tool_use`, trong đó `server_tool_use` chưa có kết quả; API chỉ chạy nó sau khi bạn trả kết quả client tool.

### 4. Khi nào cần tool?

Dùng tool khi text không tự làm được:

- Hành động có side effect (gửi email, cập nhật record)
- Dữ liệu mới hoặc bên ngoài
- Output phải theo cấu trúc cố định (schema)
- Gọi vào hệ thống có sẵn (API, database, filesystem)

Không cần tool: tóm tắt, dịch, hỏi đáp kiến thức chung (latency của tool còn lớn hơn bản thân việc).

- **Design smell**: dùng regex để bóc một quyết định từ output → lẽ ra quyết định đó phải là một tool call.
- **MCP server** expose nhiều hệ thống qua một protocol chuẩn, khỏi viết code tích hợp riêng từng cái. Trong Managed Agents, MCP server khai báo trên agent, credential cấp theo session.
- Đường tắt sai: dán dữ liệu hệ thống vào system prompt (bản cũ, không hành động được); dựng sẵn decision tree (mất đi khả năng model tự chọn bước tiếp theo).

### 5. Chọn cỡ model cho bước processing

- Mặc định: bắt đầu bằng Haiku nhanh và rẻ, test trên input thật, chỉ nâng ở chỗ test chỉ ra thiếu năng lực.
- Chọn model quyết định phần lớn cost và latency → là quyết định kiến trúc.
- Anti-pattern: dùng model lớn nhất + effort tối đa cho mọi input; gán model ngẫu nhiên; thay LLM bằng classifier riêng (mất khả năng suy luận edge case).
- Quy tắc thi: kịch bản có trần chi phí + yêu cầu chất lượng → bắt đầu rẻ, benchmark, nâng khi có bằng chứng.

### 6. Feedback loop (từ ít đến nhiều cấu trúc)

1. **Tool result** trả sự thật kiểm tra được (kết quả test, lỗi validator, lỗi schema). Kết quả chỉ ghi "done" thì Claude không có gì để sửa theo.
2. **Hooks (Agent SDK)**: code chạy bất kể model quyết định gì.
    - `PreToolUse`: chặn, sửa hoặc block call trước khi chạy.
    - `PostToolUse`: chạy sau khi tool xong.
    - Mỗi `HookMatcher` ghép một pattern (vd `Write|Edit`) với danh sách callback; code mẫu có thêm matcher `Bash` và tham số `timeout`. Ví dụ: `PostToolUse` khớp `Edit|Write` ghi audit mỗi lần đổi file.
3. **Graded outcomes (Managed Agents)**: `user.define_outcome` đặt mô tả + rubric.
    - Một **grader riêng ở context window riêng** chấm artifact, để cách làm của agent không làm lệch phán quyết.
    - Feedback của grader quay lại agent cho vòng sau (chính là pattern evaluator-optimizer có sẵn trong harness).
    - `max_iterations`: tùy chọn, mặc định **3**, tối đa **20**. Là điều kiện dừng để không sửa mãi.
    - Rubric phải cụ thể, kiểm được độc lập; rubric mơ hồ cho điểm nhiễu.

| Kết quả grader | Bước tiếp |
| --- | --- |
| `satisfied` | Session chuyển idle |
| `needs_revision` | Vòng mới kèm feedback |
| `max_iterations_reached` | Một turn xác nhận cuối rồi idle |
| `failed` | Idle; rubric không áp được cho deliverable |
| `interrupted` | Session bị ngắt khi đang chạy outcome |

## Ví dụ

Yêu cầu "ghi log mọi lần sửa file": viết trong system prompt thì phụ thuộc model tuân thủ từng turn; dùng hook `PostToolUse` matcher `Edit|Write` thì luôn được thực thi.

> [!warning] Bẫy thi
> - Tool Anthropic-schema (`bash`, `text_editor`, `computer`) **vẫn do app của bạn chạy**. Chỉ `web_search`, `web_fetch`, `code_execution`, `tool_search` chạy phía Anthropic.
> - `pause_turn` **không phải** response đã xong → gửi lại conversation.
> - Hành vi bắt buộc phải bằng **code (hook)**, không bằng prompt.
> - Agent tự chấm điểm mình là sai → dùng grader ở context riêng.
> - Luôn đặt **iteration cap** cho outcome loop.
> - Xử lý **mọi** `stop_reason`, không chỉ `end_turn`.

## Liên quan

- MOC: [[CCAR-P MOC]]
- [[Từ bài toán nghiệp vụ đến giải pháp Claude]]
- [[Augmented LLM, Workflow và Agent]]
- [[Human approval checkpoints trong Claude Code và Agent SDK]]
- Nguồn: [CertSafari – 1.2 End-to-end agent architecture](https://www.certsafari.com/anthropic/claude-architect-professional/learn/end-to-end-claude-architecture-input-processing-output-and-feedback-loops)

---
*Ghi bởi Claude · 2026-11-30* #by-claude
