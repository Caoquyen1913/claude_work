[← Docs](../README.md)

# 🎯 03. Tính năng nâng cao

Các tính năng mở rộng biến Claude Code từ một chat-with-tools thành một **agentic platform**. Mỗi cái dưới đây là một lớp độc lập, có thể bật/tắt/tùy biến.

## Mục lục

| File | Mô tả |
|---|---|
| [slash-commands.md](./slash-commands.md) | Built-in & custom slash commands |
| [hooks.md](./hooks.md) | Lifecycle hooks — PreToolUse, PostToolUse, … |
| [subagents.md](./subagents.md) | Định nghĩa subagent, agents folder |
| [mcp-servers.md](./mcp-servers.md) | MCP server config thực tế |
| [skills.md](./skills.md) | Skills system (unified với slash commands 2026) |
| [memory-system.md](./memory-system.md) | CLAUDE.md, auto memory, memory tool |
| [plan-mode.md](./plan-mode.md) | Plan mode — read-only planning |
| [worktree-isolation.md](./worktree-isolation.md) | Git worktree cho subagent |
| [background-tasks.md](./background-tasks.md) | run_in_background, Monitor |
| [ide-integration.md](./ide-integration.md) | VS Code, JetBrains, Zed, Neovim |
| [headless-mode.md](./headless-mode.md) | `claude -p` cho scripting/CI |
| [keybindings.md](./keybindings.md) | Phím tắt tùy biến |

## "Full stack" của Claude Code (theo alexop.dev, 2026)

```mermaid
flowchart LR
    subgraph STACK["🏗️ Claude Code Extension Layers"]
        direction TB
        L1[1. CLAUDE.md<br/>persistent context]
        L2[2. Skills<br/>reusable knowledge]
        L3[3. MCP servers<br/>external services]
        L4[4. Subagents<br/>isolated workers]
        L5[5. Hooks<br/>lifecycle automation]
        L6[6. Slash commands<br/>quick actions]
        L7[7. Plugins<br/>bundle 1-6]
        L8[8. Agent Teams 2026<br/>multi-agent coord]
    end
    
    style L1 fill:#ffe0e0
    style L2 fill:#ffe8d0
    style L3 fill:#fff4c0
    style L4 fill:#e0ffe0
    style L5 fill:#c0ffe0
    style L6 fill:#c0f0ff
    style L7 fill:#d0d0ff
    style L8 fill:#f0c0ff
```

## Khi nào dùng gì?

| Nhu cầu | Dùng |
|---|---|
| Ghi convention dự án | [CLAUDE.md](./memory-system.md) |
| Workflow dùng lại nhiều lần | [Skills](./skills.md) |
| Kết nối dịch vụ ngoài (DB, SaaS) | [MCP servers](./mcp-servers.md) |
| Task nặng, độc lập | [Subagents](./subagents.md) |
| Auto format sau khi edit | [Hooks](./hooks.md) (PostToolUse) |
| Chặn lệnh nguy hiểm | [Hooks](./hooks.md) (PreToolUse) |
| Phím tắt gõ nhanh | [Slash commands](./slash-commands.md) |
| Plan trước khi code | [Plan mode](./plan-mode.md) |
| Refactor lớn cô lập | [Worktree](./worktree-isolation.md) |
| Tự động hoá CI | [Headless](./headless-mode.md) |

---
Bắt đầu: [Slash commands →](./slash-commands.md)
