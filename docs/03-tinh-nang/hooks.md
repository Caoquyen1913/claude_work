[← Docs](../README.md) / [Tính năng](./README.md)

# 🪝 Hooks

**Hook** là script chạy tự động bởi Claude Code trước/sau các sự kiện. Chúng cho phép bạn **áp đặt rule** mà không phụ thuộc vào LLM tuân thủ.

## Lifecycle event timing

```mermaid
sequenceDiagram
    participant U as User
    participant H as Hooks
    participant C as Claude
    participant T as Tool
    
    U->>H: UserPromptSubmit
    H->>C: (inject context)
    C->>C: Think + decide
    C->>H: PreToolUse
    H->>H: Permission check
    alt blocked
        H-->>C: deny
    else allowed
        H->>T: Execute
        T-->>H: result
        H->>H: PostToolUse<br/>(format, lint, test)
        H-->>C: result + side effects
    end
    C->>C: Loop until done
    C->>H: Stop
    H->>U: Notification
```

> "Hook là cách duy nhất đáng tin cậy để đảm bảo một hành vi xảy ra. System prompt chỉ là yêu cầu — hook là luật."

## Triết lý

LLM có thể "quên" instruction. Hook thì không. Nếu bạn muốn:
- **Chắc chắn** file TS được format sau mỗi Edit
- **Chắc chắn** không chạy `rm -rf`
- **Chắc chắn** inject context mới vào mỗi prompt
- **Chắc chắn** notify sau khi xong

→ dùng hook, đừng viết "please do X" trong CLAUDE.md.

## Các hook events (2026)

| Event | Khi nào fire | Dùng để |
|---|---|---|
| **UserPromptSubmit** | User gửi prompt | Inject context, validate prompt |
| **PreToolUse** | Trước khi Claude gọi tool | Chặn, modify, log |
| **PostToolUse** | Sau khi tool chạy xong | Format, lint, verify |
| **Stop** | Claude turn kết thúc | Notify, auto-save |
| **SubagentStop** | Subagent kết thúc | Gom result |
| **SessionStart** | Mở session mới | Setup env, load state |
| **SessionEnd** | Đóng session | Cleanup, export log |
| **Notification** | Claude cần attention | Send desktop notif, slack |
| **PermissionRequest** | Cần approve permission | Auto-approve theo rule |
| **PreCompact** | Trước khi compact history | Lưu snapshot |

## Cấu hình trong settings.json

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": ".claude/hooks/block-danger.sh"
      },
      {
        "matcher": "Write|Edit",
        "command": ".claude/hooks/backup.sh"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": ".claude/hooks/format.sh"
      }
    ],
    "Stop": [
      {
        "command": "terminal-notifier -message 'Claude done'"
      }
    ]
  }
}
```

### Matcher
- Tool name hoặc regex: `Bash`, `Write|Edit`, `mcp__github__.*`
- Bỏ `matcher` → hook fire mọi lần

## Environment variables truyền vào hook

Hook nhận env:

| Biến | Ý nghĩa |
|---|---|
| `$CLAUDE_TOOL_NAME` | Tên tool (cho PreToolUse/PostToolUse) |
| `$CLAUDE_TOOL_INPUT` | JSON input đầy đủ |
| `$CLAUDE_FILE_PATH` | Path nếu tool là file op |
| `$CLAUDE_BASH_COMMAND` | Lệnh bash nếu tool là Bash |
| `$CLAUDE_USER_PROMPT` | Prompt user (UserPromptSubmit) |
| `$CLAUDE_SESSION_ID` | ID session |
| `$CLAUDE_PROJECT_DIR` | Project root |

## Output & control flow

Hook script giao tiếp qua:
- **Exit code 0** → allow, continue bình thường
- **Exit code ≠ 0** → block (PreToolUse) hoặc error
- **Stdout JSON** → nếu JSON, Claude Code parse để làm action đặc biệt

### JSON output schema

```json
{
  "decision": "approve" | "block",
  "reason": "...",
  "inject": "Text bổ sung vào context"
}
```

Output thường được thêm dưới dạng message vào conversation → **đừng output lượng lớn** không cần thiết (chiếm context).

## Ví dụ thực tế

### 1. Chặn lệnh nguy hiểm

`.claude/hooks/block-danger.sh`:
```bash
#!/bin/bash
cmd="$CLAUDE_BASH_COMMAND"
if echo "$cmd" | grep -qE "rm -rf /|:\(\)\{|mkfs"; then
  echo "Blocked dangerous command: $cmd" >&2
  exit 1
fi
exit 0
```

### 2. Auto-format sau Edit

`.claude/hooks/format.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
case "$file" in
  *.ts|*.tsx|*.js|*.jsx) prettier --write "$file" 2>/dev/null ;;
  *.py)                  ruff format "$file" 2>/dev/null ;;
  *.go)                  gofmt -w "$file" 2>/dev/null ;;
  *.rs)                  rustfmt "$file" 2>/dev/null ;;
esac
exit 0
```

### 3. Inject context vào mỗi prompt

`.claude/hooks/inject.sh`:
```bash
#!/bin/bash
cat <<EOF
{
  "inject": "Reminder: dùng pnpm, không npm. DB schema mới ở prisma/schema.prisma."
}
EOF
```

### 4. Auto-run test sau Write

`.claude/hooks/run-test.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
if [[ "$file" == *.test.ts ]]; then
  npx jest "$file" 2>&1 | tail -20
fi
```

Claude sẽ thấy output test → tự fix nếu fail → đây là **feedback loop** (xem [06/feedback-loops.md](../06-harness-engineering/feedback-loops.md)).

### 5. Notify khi xong

```json
{
  "hooks": {
    "Stop": [
      { "command": "osascript -e 'display notification \"Claude done\"'" }
    ]
  }
}
```

### 6. Defer permission (headless)

2026 thêm khả năng hook trả về **"defer"** — trì hoãn quyết định cho hook khác:

```bash
#!/bin/bash
echo '{"decision": "defer", "reason": "Wait for human approval"}'
```

## Hook cost

- Hook chạy **external process** → context Claude không tính token hook.
- **Trừ khi** hook output (stdout) được inject vào conversation → khi đó tính token.

## Best practices

1. **Giữ hook nhanh** — mỗi call trì hoãn agent loop.
2. **Output tối thiểu** — tránh inject nhiều text.
3. **Idempotent** — chạy lại được không sao.
4. **Commit `.claude/hooks/`** — team dùng chung.
5. **Test hook riêng** — set `$CLAUDE_FILE_PATH=xx; .claude/hooks/format.sh`.
6. **Dùng hook cho guardrail**, không phải logic chính — logic nên ở Skill/prompt.

## Debug hooks

```bash
# Xem hook đã fire chưa
tail -f ~/.claude/logs/hooks.log

# Trong session
/hooks     # list hooks loaded
```

---
**Tiếp theo:** [Subagents →](./subagents.md)
