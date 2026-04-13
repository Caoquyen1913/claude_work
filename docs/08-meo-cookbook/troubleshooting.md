[← Docs](../README.md) / [Cookbook](./README.md)

# 🔧 Troubleshooting

Sự cố phổ biến & cách fix.

## Permission

### "Permission denied" khi subagent gọi tool

**Nguyên nhân**: subagent không inherit full permission của parent.

**Fix**: trong `.claude/settings.json`:
```json
{ "allowedTools": ["Read", "Write", "Edit", "Bash", "Grep", "Glob", "WebSearch", "WebFetch"] }
```

Hoặc định nghĩa explicit trong agent frontmatter:
```markdown
---
tools: Read, Write, Edit, Bash
---
```

### "Tool not allowed by settings"

Check:
```bash
claude --print-settings
```

Và `/permissions` trong session.

### Interactive approval không trigger

Kiểm tra `permissionMode`:
- `bypassPermissions` → không bao giờ hỏi
- `default` → hỏi cho L1+
- `plan` → read-only

## Context

### "Context length exceeded"

**Fix**:
1. `/compact` thủ công
2. `/clear` nếu đổi task
3. Dùng subagent cho heavy research
4. Switch model `claude-opus-4-6[1m]` (1M context)

### Claude "quên" instruction từ đầu session

- Prompt quá dài → attention degrade giữa
- Đặt instruction quan trọng ở **đầu system prompt** hoặc **cuối user prompt**
- Dùng hook `UserPromptSubmit` inject reminder mỗi turn

### `/cost` cao bất thường

- Tool output dài → nhét context
- Check log: `~/.claude/logs/sessions/<id>.jsonl`
- Enable prompt caching (auto)
- Hạn chế long paste

## Tool calls

### Claude không gọi tool dự kiến

**Check**:
1. Tool description có ambiguous?
2. Name có match user intent?
3. Tool có trong current session (`/hooks`, `/mcp`)?
4. MCP tool có **defer** → phải `ToolSearch` trước
5. Permission deny silently?

### Bash command hang

- Timeout default 2 phút
- Lệnh interactive (yêu cầu input) → block forever
- Fix: bash `< /dev/null` hoặc thêm flag non-interactive
- Hoặc `run_in_background=true` + `Monitor`

### Edit fail với "string not unique"

- Thêm context xung quanh `old_string` để unique
- Hoặc dùng `replace_all=true` nếu muốn replace mọi chỗ

### WebFetch fail với auth URL

WebFetch không handle OAuth/cookie. Dùng MCP:
- `mcp__Atlassian__*` cho Jira/Confluence
- `mcp__github__*` (hoặc `gh` CLI qua Bash) cho GitHub private
- `mcp__Notion__*` cho Notion

## Hooks

### Hook không fire

1. `/hooks` check hook đã load chưa
2. `matcher` regex có match tool name?
3. File có `chmod +x`?
4. Check `~/.claude/logs/hooks.log`

### Hook chặn hết mọi lệnh

Check exit code. `exit 1` = block. Phải `exit 0` cho allow.

Hoặc dùng JSON output:
```bash
echo '{"decision": "allow"}'
exit 0
```

### PostToolUse hook làm chậm

- Hook chạy sync, block loop
- Giữ hook <1 giây
- Cho logic nặng vào background: `script.sh &`

## MCP

### MCP server không connect

```bash
claude mcp logs <server-name>
```

Thường là:
- Node/npm version cũ
- Env var thiếu
- Package chưa install (`npx -y` auto, nhưng đôi khi fail)
- Port conflict (HTTP MCP)

### MCP tool không xuất hiện

1. `/mcp` xác nhận server connected
2. Tool có thể **deferred** → `ToolSearch(query="select:<tool>")`
3. Check permission không deny

### OAuth flow không mở browser

- Check browser default
- Run `claude mcp auth <server>` thủ công
- Token lưu ở `~/.claude/auth/`

## Subagents

### Subagent không thấy conversation history

**By design**. Subagent context fresh. Prompt phải **self-contained**:
```python
Agent(
  prompt="""
  Context: [tóm tắt lại thông tin parent có]
  Task: [...]
  Output: [...]
  """
)
```

### Subagent loop vô hạn

- Thiếu stop condition trong prompt
- `max-turns` config trong agent definition
- `TaskStop(task_id)` để cancel

### Background task stuck

```python
TaskList()            # check status
TaskOutput(task_id)   # xem output
TaskStop(task_id)     # cancel nếu stuck
```

## Session

### `/compact` mất context quan trọng

- Compact với hint: `/compact giữ chi tiết về [X]`
- Backup trước: PreCompact hook archive history
- Lần sau: ghi quan trọng vào CLAUDE.md (persistent)

### Session crash, mất work

- `claude -c` continue session trước
- Session history ở `~/.claude/logs/sessions/`
- Git commit thường xuyên là cứu cánh

### Resume sai session

```bash
claude --list-sessions
claude -r <session-id>
```

## Model

### Output quality giảm đột ngột

- Check context size `/cost`
- `/clear` nếu session dài
- Switch `/model opus` cho task khó
- Check có skill nhiễu không: `/agents`, `/skills`

### Output tiếng Anh thay vì tiếng Việt

- System prompt / CLAUDE.md nói rõ ngôn ngữ
- Prompt cuối cùng quyết định — gõ tiếng Việt

### Claude bị lặp

- Temperature thấp quá → tăng
- Context có turn loop → `/clear`
- Prompt ambiguous → viết rõ hơn

## CLI issues

### `claude` command not found

```bash
npm install -g @anthropic-ai/claude-code
# check PATH
echo $PATH | grep -q $(npm bin -g) && echo "OK"
```

### `claude --version` old

```bash
npm update -g @anthropic-ai/claude-code
# hoặc trong session
/update
```

### Windows: không chạy shell script

Claude Code Windows dùng Git Bash. Đảm bảo:
- Git for Windows installed
- `.sh` script có LF line ending (không CRLF)
- File có `#!/bin/bash` shebang

## Performance

### Claude chậm

- `/fast` toggle
- Giảm context size
- Switch Haiku cho task đơn giản
- Check network (API ở US, vùng châu Á có latency)

### Tool execution chậm

- Bash lệnh chậm → run background
- Hook chậm → optimize
- MCP tool chậm → check server log

## Git

### "Pre-commit hook failed"

Đừng bypass (`--no-verify`). Fix lý do:
```
> chạy pre-commit hook thủ công và fix lỗi
```

### Merge conflict

Claude Code tránh destructive ops. Giải quyết conflict thủ công hoặc:
```
> giúp tôi giải quyết merge conflict trong [file]
```

### Commit empty

Thường vì hook fail → không commit. Check:
```bash
git status
cat .git/hooks/pre-commit
```

## Debug mode

```bash
claude --log-level debug
```

Xem:
- Full tool call với args
- Hook execution
- Permission decision
- Model call metadata

Log ở stdout + `~/.claude/logs/`.

## Xin giúp đỡ

1. `/bug` — report bug tới Anthropic
2. `/doctor` — diagnose issue
3. GitHub: [anthropics/claude-code/issues](https://github.com/anthropics/claude-code/issues)
4. Discord: `/join-discord`
5. Docs: [docs.claude.com/claude-code](https://docs.claude.com/en/docs/claude-code)

---
**Tiếp theo:** [Demo project →](./demo-project.md)
