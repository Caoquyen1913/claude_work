[← Docs](../README.md) / [Tính năng](./README.md)

# 🖥️ IDE Integration

Claude Code chạy được trong terminal standalone, nhưng **tích hợp với IDE** giúp:
- Terminal nhúng ngay trong editor
- Inline diff preview
- Click-to-jump line reference
- Phím tắt mở Claude nhanh
- Auto-import file đang mở vào context

## VS Code

### Cài đặt
```
ext install anthropic.claude-code
```

Hoặc search "Claude Code" trong Extensions Marketplace.

### Tính năng
- **Cmd/Ctrl+Esc** — mở Claude terminal panel
- **Cmd/Ctrl+Shift+P** → "Claude Code: ..." — toàn bộ command
- **Inline diff** — edit của Claude hiện dưới dạng diff inline, click accept/reject
- **@ file** — pick file từ workspace qua autocomplete
- **Auto context** — file đang mở tự vào context với tag `@current-file`
- **Status bar** — model đang dùng, token count
- **Quick fix** — click lỗi linter → "Fix with Claude"
- **Codelens** — test file có codelens "Run with Claude"

### Settings
```json
{
  "claudeCode.model": "claude-sonnet-4-6",
  "claudeCode.permissionMode": "default",
  "claudeCode.autoAttachCurrentFile": true,
  "claudeCode.showInlineDiff": true,
  "claudeCode.statusLine": true
}
```

## JetBrains (IntelliJ, PyCharm, GoLand, WebStorm, Rider…)

### Cài đặt
Marketplace → "Claude Code"

### Tính năng
Tương tự VS Code: tool window, inline diff, shortcut, file reference.

## Cursor

Cursor tự detect Claude Code nếu `claude` có trong PATH. Dùng song song với Cursor composer.

Mapping:
- Cursor composer → chat nhẹ, inline
- Claude Code → agent tự chủ, tool use sâu, subagent, hook

Nhiều người dùng cả 2.

## Zed

Zed có **native Claude Code integration** từ cuối 2025 — không cần extension. Mở Zed, Cmd+Shift+P → "Claude Code".

Tính năng đặc biệt:
- Collaborative — nhiều dev cùng xem Claude session
- Terminal + assistant panel unified

## Neovim

```lua
-- lazy.nvim
{
  "anthropics/claudecode.nvim",
  config = function()
    require("claudecode").setup({
      keymap = {
        chat = "<leader>cc",
        diff = "<leader>cd",
      }
    })
  end
}
```

Tính năng:
- `:ClaudeChat` — mở buffer chat
- `:ClaudeDiff` — xem diff của suggestion
- `<leader>cc` — shortcut

## Emacs

```elisp
(use-package claude-code
  :config
  (global-set-key (kbd "C-c a") 'claude-code-open))
```

## Terminal standalone

Không IDE cũng được — chạy `claude` trong terminal, dùng:
- iTerm2 / Alacritty / Kitty / Wezterm / Windows Terminal
- tmux/screen session để persist

## Desktop app

Từ 2025, Anthropic phát hành **Claude Code Desktop** (macOS, Windows):
- GUI gói sẵn CLI
- Visual diff viewer đẹp
- Multi-session tabs
- Built-in file explorer
- Không cần cài terminal

Tải từ [claude.com/code](https://www.anthropic.com/claude-code).

## Web app

[claude.ai/code](https://claude.ai/code) — chạy Claude Code trong browser.

Giới hạn:
- Không access filesystem local (chỉ sandbox)
- Không install MCP stdio
- OK cho demo, review repo public

## So sánh

| | VS Code ext | JetBrains | Zed | Neovim | Desktop app | Web |
|---|---|---|---|---|---|---|
| Terminal nhúng | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Inline diff | ✅ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ |
| File access | local | local | local | local | local | sandbox |
| MCP | ✅ | ✅ | ✅ | ✅ | ✅ | limited |
| Multi-session | ⚠️ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ |

## Best practices

1. **Chọn 1 IDE chính** — đừng nhảy qua lại.
2. **Dùng keybinding mở Claude nhanh** — Cmd+Esc / `<leader>cc`.
3. **Auto-attach current file** — đừng phải gõ path mỗi lần.
4. **Inline diff on** — thấy thay đổi trước khi accept.
5. **Mở terminal Claude trong tab riêng** — dễ switch.

---
**Tiếp theo:** [Headless mode →](./headless-mode.md)
