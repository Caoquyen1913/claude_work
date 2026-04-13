[← Docs](../README.md) / [Tổng quan](./README.md)

# 🏗️ Kiến trúc Claude Code — Agent Loop

## Vòng lặp agent (Agent Loop)

Claude Code hoạt động theo một vòng lặp đơn giản nhưng mạnh mẽ — thường được gọi là **ReAct loop** (Reason + Act):

```mermaid
flowchart TD
    U[👤 User Prompt] --> CTX[📦 Build Context<br/>system + CLAUDE.md + tools + history]
    CTX --> CLAUDE[🧠 Claude API<br/>thinking + tool_use]
    CLAUDE --> DEC{Có tool_use?}
    DEC -->|Text only| OUT[💬 Output cho user]
    DEC -->|Tool call| HOOK1[🪝 PreToolUse Hook]
    HOOK1 --> PERM{Permission<br/>check}
    PERM -->|Denied| HISTORY
    PERM -->|Allowed| EXEC[⚙️ Execute Tool]
    EXEC --> HOOK2[🪝 PostToolUse Hook]
    HOOK2 --> HISTORY[📝 Append tool_result<br/>to history]
    HISTORY --> CLAUDE
    OUT --> END([End turn])

    style U fill:#e1f5ff
    style CLAUDE fill:#ffd8a8
    style EXEC fill:#c3f0ca
    style OUT fill:#ffe0e0
```

```
┌─────────────────────────────────────────────────┐
│                                                 │
│   ┌──────────┐                                  │
│   │  USER    │  1. Gửi prompt                   │
│   │  PROMPT  │                                  │
│   └────┬─────┘                                  │
│        │                                        │
│        ▼                                        │
│   ┌──────────────────────────────────┐          │
│   │ Build context:                   │          │
│   │  • system prompt                 │          │
│   │  • CLAUDE.md (project + user)    │          │
│   │  • tool schemas                  │          │
│   │  • message history               │          │
│   │  • skills nạp (nếu có)           │          │
│   └────┬─────────────────────────────┘          │
│        │                                        │
│        ▼                                        │
│   ┌──────────────────────────────────┐          │
│   │ 2. Gọi Claude API                │          │
│   │    (thinking + tool_use block)   │          │
│   └────┬─────────────────────────────┘          │
│        │                                        │
│        ▼                                        │
│   ┌──────────────────────────────────┐          │
│   │ 3. Claude trả về:                │          │
│   │    (a) text → hiện cho user      │          │
│   │    (b) tool_use → thực thi       │          │
│   └────┬─────────────────────────────┘          │
│        │                                        │
│        ▼                                        │
│   ┌──────────────────────────────────┐          │
│   │ 4. Hook PreToolUse  ──► có chặn? │          │
│   │ 5. Permission check ──► hỏi user?│          │
│   │ 6. Execute tool                  │          │
│   │ 7. Hook PostToolUse              │          │
│   └────┬─────────────────────────────┘          │
│        │                                        │
│        ▼                                        │
│   ┌──────────────────────────────────┐          │
│   │ 8. Append tool_result vào history│          │
│   └────┬─────────────────────────────┘          │
│        │                                        │
│        └──── loop lại bước 2 ──┐                │
│                                ▼                │
│                          (cho đến khi           │
│                           Claude chỉ trả text)  │
└─────────────────────────────────────────────────┘
```

### Ví dụ cụ thể

User nói: *"tìm function `parseUser` và xóa tham số `legacy`"*

| Turn | Claude nghĩ | Tool gọi |
|---|---|---|
| 1 | Cần tìm file chứa `parseUser` | `Grep(pattern="parseUser")` |
| 2 | Có 3 file. Đọc file chính | `Read("src/user.ts")` |
| 3 | Thấy signature, sửa | `Edit("src/user.ts", old, new)` |
| 4 | Kiểm tra có caller nào truyền `legacy` | `Grep(pattern="parseUser\\(")` |
| 5 | Có 2 caller, sửa | `Edit(...)` × 2 |
| 6 | Chạy test | `Bash("npm test")` |
| 7 | OK. Trả text báo xong | *(không tool)* → dừng |

## Các lớp trong harness

Claude Code không chỉ là "API call + tool exec". Nó có nhiều lớp xen giữa:

```
┌────────────────────────────────────────┐
│ User input                             │
└────────────┬───────────────────────────┘
             ▼
┌────────────────────────────────────────┐
│ UserPromptSubmit hook                  │  ← có thể inject context
└────────────┬───────────────────────────┘
             ▼
┌────────────────────────────────────────┐
│ Context assembler                      │
│  • load CLAUDE.md (project + user)     │
│  • auto-load skills theo trigger       │
│  • compact history nếu gần limit       │
└────────────┬───────────────────────────┘
             ▼
┌────────────────────────────────────────┐
│ Claude API (model 4.6 / 4.5 / 4)       │
│  + extended thinking                   │
│  + prompt caching                      │
└────────────┬───────────────────────────┘
             ▼
┌────────────────────────────────────────┐
│ Tool dispatcher                        │
│  ├ PreToolUse hook                     │
│  ├ permission check (settings + UI)    │
│  ├ run tool (built-in / MCP / subagent)│
│  └ PostToolUse hook                    │
└────────────┬───────────────────────────┘
             ▼
┌────────────────────────────────────────┐
│ Output renderer                        │
│  • markdown → terminal                 │
│  • diff viewer                         │
│  • status line                         │
└────────────────────────────────────────┘
```

Chi tiết từng hook type xem [03-tinh-nang/hooks.md](../03-tinh-nang/hooks.md).

## Quản lý context

Context window của Claude 4.6 là **200k token** (mặc định) hoặc **1M token** (mô hình `claude-opus-4-6[1m]`). Claude Code dùng nhiều kỹ thuật để "không lãng phí" số token này:

| Kỹ thuật | Mô tả |
|---|---|
| **Prompt caching** | System prompt + tool schemas + CLAUDE.md được cache ở server Anthropic, không tính phí lại |
| **Auto compaction** | Khi history gần limit, tự tóm tắt các turn cũ |
| **Subagent isolation** | Task con giao cho subagent → context chính không bị đầy |
| **Just-in-time load** | Chỉ load file/skill khi cần, không preload toàn repo |
| **Deferred tools** | Tool schema MCP chỉ load khi cần (qua ToolSearch) |

Xem sâu hơn: [05-context-engineering](../05-context-engineering/README.md).

## Mô hình được dùng

Mặc định (tháng 4/2026):
- **Default**: `claude-sonnet-4-6` — nhanh, rẻ, đủ dùng cho hầu hết task
- **Opus mode** (`/model opus`): `claude-opus-4-6` — mạnh nhất, đắt hơn
- **Haiku** (`/model haiku`): `claude-haiku-4-5` — siêu nhanh, cho task đơn giản
- **1M context**: `claude-opus-4-6[1m]` hoặc thêm flag `--1m`

Xem [07-cap-nhat-moi/models-claude-4-x.md](../07-cap-nhat-moi/models-claude-4-x.md).

## Ý niệm chính

Claude Code = **LLM + harness**. Mô hình (LLM) là động cơ; harness là khung xe, phanh, vô-lăng. Phần "khung xe" này chính là nội dung của [06-harness-engineering](../06-harness-engineering/README.md).

---
**Tiếp theo:** [Cách sử dụng cơ bản →](./cach-su-dung-co-ban.md)
