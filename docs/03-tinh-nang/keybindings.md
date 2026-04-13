[← Docs](../README.md) / [Tính năng](./README.md)

# ⌨️ Keybindings

Phím tắt trong interactive mode của Claude Code.

## Default bindings

### Input & navigation
| Phím | Hành động |
|---|---|
| `Enter` | Gửi prompt |
| `Shift+Enter` | Xuống dòng trong prompt |
| `↑` / `↓` | Lịch sử prompt (giống shell) |
| `Ctrl+R` | Reverse search lịch sử |
| `Ctrl+A` / `Ctrl+E` | Đầu/cuối dòng |
| `Ctrl+K` | Cắt đến cuối dòng |
| `Ctrl+U` | Xóa đến đầu dòng |
| `Ctrl+W` | Xóa 1 từ |
| `Tab` | Autocomplete command/file |

### Control
| Phím | Hành động |
|---|---|
| `Esc` | Cắt ngang Claude đang chạy |
| `Esc` `Esc` | Quay lại turn trước (edit prompt trước) |
| `Ctrl+C` | Thoát (double-press) |
| `Ctrl+D` | Thoát nếu prompt rỗng |
| `Ctrl+L` | Clear screen (không clear context) |
| `Shift+Tab` | Toggle plan mode |
| `Ctrl+X` | Mở `$EDITOR` để soạn prompt dài |

### Shortcut prefixes
| Prefix | Tác dụng |
|---|---|
| `/` | Mở menu slash command |
| `!` | Chạy shell command trực tiếp |
| `#` | Ghi note vào CLAUDE.md |
| `@` | Tag file/folder vào prompt |

## Tùy biến keybindings

File: `~/.claude/keybindings.json`

```json
{
  "bindings": [
    {
      "key": "ctrl+s",
      "action": "submit"
    },
    {
      "key": "ctrl+p",
      "action": "toggle-plan-mode"
    },
    {
      "key": "alt+m",
      "action": "switch-model"
    },
    {
      "key": "ctrl+alt+c",
      "action": "compact"
    },
    {
      "chord": ["ctrl+k", "ctrl+r"],
      "action": "slash-command",
      "args": "review"
    }
  ]
}
```

### Các action có sẵn

| Action | Mô tả |
|---|---|
| `submit` | Gửi prompt |
| `newline` | Xuống dòng |
| `cancel` | Esc |
| `back-turn` | Quay lại turn trước |
| `toggle-plan-mode` | Plan mode on/off |
| `toggle-fast` | Fast mode on/off |
| `switch-model` | Menu chọn model |
| `clear` | `/clear` |
| `compact` | `/compact` |
| `slash-command` | Gửi slash command (cần `args`) |
| `open-editor` | Mở `$EDITOR` |
| `scroll-up` / `scroll-down` | Cuộn history |
| `copy-last` | Copy message cuối |
| `insert-file` | Picker file (giống @) |

### Chord bindings
Nhiều phím tuần tự (giống VS Code):
```json
{ "chord": ["ctrl+k", "ctrl+c"], "action": "commit" }
```

### Mode-specific
```json
{
  "key": "ctrl+enter",
  "action": "submit",
  "when": "planMode"
}
```

## Platform differences

- **macOS**: `Cmd` = `super` trong config
- **Linux/Windows**: `Ctrl` thường xuyên
- **VS Code ext**: bindings trong VS Code settings (khác)
- **JetBrains plugin**: bindings trong Keymap của IDE

## Xung đột với terminal

Một số phím bị terminal "nuốt":
- `Ctrl+S` — XOFF (flow control) — thường nên disable trong shell: `stty -ixon`
- `Ctrl+Q` — XON
- `Ctrl+Z` — suspend process

Claude Code cố override nhưng đôi khi fail. Chọn chord hoặc phím khác để tránh.

## Help nhanh trong session

```
/keybindings       # list tất cả bindings
```

## Best practices

1. **Dùng skill `keybindings-help`** nếu cần Claude giúp config:
   ```
   > /skill keybindings-help
   ```
2. **Test chord ở prompt rỗng** tránh gõ nhầm trong giữa prompt.
3. **Đồng nhất với IDE binding** nếu chạy Claude trong IDE.
4. **Commit `keybindings.json`** nếu team dùng chung setup.

---
**Hoàn thành mục Tính năng.** Tiếp:
- [04. Prompt Engineering →](../04-prompt-engineering/README.md)
