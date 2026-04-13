[← Docs](../README.md) / [Harness Eng](./README.md)

# 🔒 Permission & Safety

Agent có tool → agent có quyền lực. Không có permission layer → tai nạn.

## Levels of blast radius

Claude Code phân hành động theo mức **độ không thể hoàn tác** và **phạm vi ảnh hưởng**:

| Level | Ví dụ | Default |
|---|---|---|
| **L0 — Local, reversible** | Read file, Grep, Glob | Auto allow |
| **L1 — Local, reversible với undo** | Edit, Write trong project | Ask (hoặc auto với acceptEdits) |
| **L2 — Local, hard to undo** | `rm`, overwrite file lớn, drop DB table | Ask với cảnh báo |
| **L3 — Shared state** | git push, PR create, Slack send | Ask, xác nhận scope |
| **L4 — Cross-system** | Deploy, DNS change, payment | Ask explicit, approval riêng |

Harness tốt = match permission UX với blast radius.

## Permission modes (Claude Code)

```
default         — ask cho L1+
acceptEdits     — auto L1, ask cho L2+
bypassPermissions — skip all ask (⚠️)
plan            — read-only (L0 only)
```

User toggle tuỳ context. CI thường dùng `acceptEdits` với `allowedTools` chặt.

## allowedTools / deniedTools pattern

Whitelist > blacklist.

```json
{
  "allowedTools": [
    "Read", "Grep", "Glob",
    "Bash(git status)", "Bash(git diff)", "Bash(git log)",
    "Bash(npm test*)", "Bash(npm run lint)",
    "Edit(src/**)", "Write(src/**)"
  ],
  "deniedTools": [
    "Bash(rm -rf:*)",
    "Bash(sudo:*)",
    "Bash(curl:*)",
    "Write(.env*)",
    "Write(.git/**)"
  ]
}
```

Rule:
- Nếu pattern match **denied** → block ngay
- Nếu match **allowed** → run không hỏi
- Không match gì → hỏi user (interactive) hoặc deny (headless)

## Glob patterns cho tool args

- `Bash(git:*)` — bất kỳ subcommand git
- `Edit(src/**)` — chỉ edit trong src
- `mcp__github__create_*` — wildcard MCP tool
- `Bash(npm test*)` — prefix match

## Sandboxing

Beyond permission, isolate **tác động**:

### File sandbox
- Limit write đến project dir
- Prevent symlink escape (`../../etc/passwd`)
- Deny `.git/config`, `.env`, `~/.ssh/*`

### Network sandbox
- Block egress trừ whitelist domain
- Rate limit outbound
- MITM proxy để log traffic

### Process sandbox
- `firejail`, `bubblewrap` (Linux)
- `sandbox-exec` (macOS)
- Container (Docker) cho CI
- Windows: Job Objects

### Time sandbox
- Timeout per tool call
- Total session time limit
- Budget tokens

Claude Code dùng **lightweight sandbox** cho Bash — cần bật explicit `dangerouslyDisableSandbox=true` để bypass.

## Approval flows

### 1. Sync approval
User press y/n. Simple, nhưng block agent.

### 2. Pre-approval (batch)
```
Task A cần: [Write src/*, Bash npm test, Read .env]
Approve all? [y/n]
```
Dùng trong plan mode — approve cả kế hoạch xong chạy.

### 3. Async approval
Headless + hook `defer`: tool call → persist → notify human → human approve → resume. CI + half-auto.

### 4. Trust levels per tool
```json
{
  "trust": {
    "Read": "auto",
    "Write": "ask",
    "Bash": "ask",
    "mcp__github__create_pull_request": "ask",
    "mcp__github__list_issues": "auto"
  }
}
```

## Git safety

Claude Code có quy tắc **cứng** cho git (xem system prompt):

- ❌ `git config` update
- ❌ `push --force` main/master
- ❌ `reset --hard`, `clean -fd`
- ❌ `--no-verify`
- ❌ `--amend` (default — new commit thay vì amend)
- ❌ `git add -A` trên nhánh có secret
- ❌ `rebase -i`, `add -i` (interactive)
- ✅ Confirm trước destructive

Đây là ví dụ **domain-specific safety rules** trong harness.

## Secrets

Không bao giờ để secret trong context nếu tránh được:
- Dùng env var, tool đọc khi cần
- Redact `.env`, `*.pem` trong file listing
- Hook `PreToolUse` detect pattern secret trong content → block

```bash
# Hook detect secret
if grep -qE "(api_key|secret|password|token).*=.*['\"]\\w{20,}" "$CLAUDE_FILE_PATH"; then
  echo "Potential secret in content" >&2
  exit 1
fi
```

## Destructive action confirmation

Rule chung trong system prompt Claude Code:
> "Before destructive or shared-state actions, confirm with the user."

Claude được train follow rule này, nhưng harness cũng enforce qua permission.

## Principle of least privilege

Cho agent **ít quyền nhất** đủ làm task. Đừng mở rộng "vì phòng hờ".

Ví dụ:
- Task là research → chỉ Read/Grep/Glob
- Task là refactor src/ → chỉ Edit(src/**) + Bash(npm test)
- Task là deploy → thêm mcp__vercel__deploy

Subagent càng nên least-privilege — mỗi subagent 1 role hẹp.

## Confidence vs autonomy

Trust level nên scale với **confidence** về action:
- Tool read-only → high autonomy
- Tool reversible → medium
- Tool irreversible → low, require confirm
- Tool cross-system → very low

## Audit trail

Mọi action tốn permission nên log:
- Timestamp
- User session
- Tool name
- Args (sanitized)
- Result
- Approval (by whom/auto)

Log này là **bằng chứng** nếu có tranh chấp, và là **dataset** để cải tiến harness.

## User trust over time

Sau 100 giờ dùng Claude Code không tai nạn, user có xu hướng `bypassPermissions`. Đó là **moment nguy hiểm**.

Harness tốt vẫn **flag action bất thường** dù trong bypass mode: "Claude đang xoá 100 file, xác nhận?".

## Best practices

1. **Whitelist > blacklist**.
2. **Match blast radius với UX**.
3. **Sandbox filesystem, network**.
4. **Never bypass cho tool L3+**.
5. **Audit log** mọi permission decision.
6. **Secret không vào context**.
7. **Subagent least privilege**.
8. **Git safety rule explicit**.
9. **Dry-run cho destructive**.
10. **User trust không xoá nhu cầu guard cơ bản**.

---
**Tiếp theo:** [Feedback loops →](./feedback-loops.md)
