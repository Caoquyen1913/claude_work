[← Docs](../README.md)

# 📘 01. Tổng quan Claude Code

## Claude Code là gì?

**Claude Code** là công cụ dòng lệnh (CLI) chính thức của **Anthropic** để lập trình với sự hỗ trợ của mô hình Claude. Nó biến Claude thành một "agent engineer" có thể đọc codebase, chạy lệnh shell, chỉnh sửa file, gọi API, và hoàn thành task nhiều bước một cách tự chủ.

Khác với các IDE assistant như GitHub Copilot hay Cursor (hoạt động chủ yếu ở lớp autocomplete/chat), Claude Code là một **agentic harness**: nó có vòng lặp tool use, hệ thống permission, memory, hooks, và có thể tự điều phối subagent.

```mermaid
flowchart TB
    DEV[👤 Developer] -->|prompt| CLI
    
    subgraph CLI["🧰 Claude Code CLI (harness)"]
        direction TB
        SP[📝 System prompt + CLAUDE.md + Skills]
        MOD[🧠 Claude model<br/>Opus/Sonnet/Haiku 4.x]
        TL[🔄 Tool loop<br/>Read · Write · Bash · Grep · ...]
        EXT[🪝 Hooks · Subagents · MCP · Memory]
        SP --> MOD --> TL --> EXT
    end
    
    CLI -->|file edits, commands, PRs| TARGET[💾 Codebase / Shell / Git / Web]
    
    style DEV fill:#e0f2ff
    style CLI fill:#fff4e0
    style TARGET fill:#e0ffe0
```

## Triết lý thiết kế

Anthropic công bố Claude Code đầu năm 2025 với quan điểm:

1. **"Unix philosophy cho AI"** — một CLI đơn giản, làm việc trong terminal, kết hợp tốt với các công cụ có sẵn (git, npm, grep…).
2. **Tool use là trung tâm** — LLM không chỉ trả lời, mà *hành động* qua tool. Mô hình càng mạnh, càng nên cho nó nhiều "đòn bẩy" qua tool.
3. **Context engineering > prompt tweaking** — xem [05-context-engineering](../05-context-engineering/README.md).
4. **Permission rõ ràng** — mặc định hỏi trước khi làm điều khó hoàn tác (ghi file, chạy lệnh, push git). Xem [Permission & safety](../06-harness-engineering/permission-safety.md).
5. **Mở rộng qua file, không qua plugin binary** — Skills, hooks, subagents, commands đều là file markdown/JSON trong `.claude/` → version control được, dễ share.

## So sánh nhanh

| Tính năng | Claude Code | Cursor | GitHub Copilot |
|---|---|---|---|
| Giao diện chính | CLI + IDE ext | IDE (fork VSCode) | IDE extension |
| Agent loop tự chủ | ✅ Sâu | ⚠️ Composer mode | ⚠️ Workspace |
| Tool use tùy biến | ✅ MCP, Skills, hooks | ⚠️ Giới hạn | ❌ |
| Subagents | ✅ | ❌ | ❌ |
| Headless / CI | ✅ `claude -p` | ❌ | ⚠️ |
| Memory file | ✅ CLAUDE.md + auto | ⚠️ .cursorrules | ❌ |
| Offline config | ✅ file-based | ⚠️ | ❌ |

## Các thành phần cốt lõi

Khi làm việc với Claude Code, bạn sẽ gặp 7 thành phần chính. Mỗi cái có chương riêng:

| Thành phần | Mô tả | Xem |
|---|---|---|
| **Tools** | Built-in tools (Read, Bash, Grep…) | [02-tools](../02-tools/README.md) |
| **Slash commands** | `/help`, `/clear`, custom | [03/slash-commands](../03-tinh-nang/slash-commands.md) |
| **Hooks** | Script chạy tự động quanh event | [03/hooks](../03-tinh-nang/hooks.md) |
| **Subagents** | Agent con có context riêng | [03/subagents](../03-tinh-nang/subagents.md) |
| **Skills** | Bundle kiến thức + workflow | [03/skills](../03-tinh-nang/skills.md) |
| **MCP servers** | Kết nối dịch vụ bên ngoài | [03/mcp-servers](../03-tinh-nang/mcp-servers.md) |
| **Memory** | CLAUDE.md + auto memory | [03/memory-system](../03-tinh-nang/memory-system.md) |

## Chương con

1. [Cài đặt & môi trường](./cai-dat.md)
2. [Kiến trúc agent loop](./kien-truc.md)
3. [Cách sử dụng cơ bản](./cach-su-dung-co-ban.md)
4. [Cấu hình & settings.json](./cau-hinh-settings.md)

---
**Tiếp theo:** [Cài đặt →](./cai-dat.md)
