[← Docs](../README.md) / [Tổng quan](./README.md)

# 🛠️ Cài đặt Claude Code

## 1. Yêu cầu hệ thống

| Yêu cầu | Chi tiết |
|---|---|
| **OS** | macOS 12+, Linux (Ubuntu/Debian/Fedora/Arch), Windows 10/11 (WSL2 hoặc native) |
| **Node.js** | ≥ 20 LTS (cho bản npm) |
| **Git** | ≥ 2.30 (khuyến nghị, nhiều feature phụ thuộc git) |
| **Tài khoản** | Anthropic API key **hoặc** Claude.ai Pro/Team subscription |
| **Shell** | bash, zsh, fish, PowerShell (đều được) |

## 2. Cài đặt bằng npm (phổ biến nhất)

```bash
npm install -g @anthropic-ai/claude-code
```

Kiểm tra:

```bash
claude --version
claude --help
```

## 3. Các cách cài đặt khác

### macOS (Homebrew)
```bash
brew install anthropics/tap/claude-code
```

### Linux (script)
```bash
curl -fsSL https://claude.ai/install.sh | sh
```

### Windows (native, không cần WSL)
```powershell
winget install Anthropic.ClaudeCode
```

Hoặc tải installer `.msi` từ [docs.claude.com/claude-code/install](https://docs.claude.com/en/docs/claude-code).

### Desktop app
Từ cuối 2025, Anthropic phát hành **Claude Code Desktop** (macOS/Windows) — bản GUI gói sẵn CLI + terminal nhúng + visual diff viewer.

### Web app
Truy cập [claude.ai/code](https://claude.ai/code) — chạy Claude Code trong trình duyệt, hữu ích khi ở máy không cài được.

## 4. Xác thực

Lần đầu chạy `claude`, bạn sẽ được hỏi:

```
? Choose authentication method:
  ❯ Anthropic Console (API key)
    Claude.ai Pro/Team subscription (OAuth)
    Amazon Bedrock
    Google Vertex AI
```

### Qua Anthropic API
```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

### Qua OAuth (claude.ai)
Cứ chọn option và Claude Code sẽ mở browser, login, xong.

### Qua Bedrock/Vertex (enterprise)
```bash
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-east-1
# hoặc
export CLAUDE_CODE_USE_VERTEX=1
export CLOUD_ML_REGION=us-east5
```

## 5. IDE Extensions

| IDE | Extension | Cài đặt |
|---|---|---|
| **VS Code** | Claude Code | `ext install anthropic.claude-code` |
| **JetBrains** (IntelliJ, PyCharm, GoLand, WebStorm…) | Claude Code plugin | Marketplace → "Claude Code" |
| **Cursor** | Tự động detect nếu có `claude` trong PATH | — |
| **Neovim** | `claudecode.nvim` | `:Lazy` / `:Packer` |
| **Zed** | Built-in (native) | Settings → Claude Code |

Extension cung cấp: terminal nhúng, inline diff preview, keybinding (Cmd/Ctrl+Esc mở Claude), status bar.

## 6. Khởi chạy lần đầu

```bash
cd your-project
claude
```

Bạn sẽ thấy:

```
 ██████╗██╗      █████╗ ██╗   ██╗██████╗ ███████╗
██╔════╝██║     ██╔══██╗██║   ██║██╔══██╗██╔════╝
██║     ██║     ███████║██║   ██║██║  ██║█████╗
██║     ██║     ██╔══██║██║   ██║██║  ██║██╔══╝
╚██████╗███████╗██║  ██║╚██████╔╝██████╔╝███████╗
 ╚═════╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚══════╝

 Claude Code v2.x — type /help for help

>
```

Thử:
```
> hãy liệt kê file trong thư mục này và tóm tắt dự án
```

## 7. Cấu trúc thư mục sinh ra

Sau khi chạy lần đầu trong 1 project, Claude Code có thể tạo:

```
<project>/
├── .claude/
│   ├── settings.json        # config project (commit được)
│   ├── settings.local.json  # config cá nhân (gitignore)
│   ├── commands/            # custom slash commands
│   ├── agents/              # subagent definitions
│   ├── skills/              # skills
│   └── hooks/               # hook scripts
├── CLAUDE.md                # memory/instruction cho Claude (khuyến nghị commit)
└── ...
```

Thư mục user-global:
```
~/.claude/
├── settings.json            # config global
├── CLAUDE.md                # memory cá nhân áp dụng mọi project
├── commands/                # commands cá nhân
├── agents/
├── skills/
├── keybindings.json
└── memory/                  # auto memory files
```

## 8. Update

```bash
# npm
npm update -g @anthropic-ai/claude-code

# trong Claude Code
/update
```

`/update` sẽ tự pull bản mới và hiển thị changelog.

## 9. Gỡ cài đặt

```bash
npm uninstall -g @anthropic-ai/claude-code
rm -rf ~/.claude   # cẩn thận: xoá cả memory & skills cá nhân
```

---

**Tiếp theo:** [Kiến trúc agent loop →](./kien-truc.md)
