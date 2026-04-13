[← Docs](../README.md) / [Tính năng](./README.md)

# 🤖 Headless Mode — Scripting & CI/CD

**Headless mode** = chạy Claude Code **không interactive**, nhận kết quả rồi thoát. Dùng trong script, cron, CI/CD pipeline.

## Cú pháp cơ bản

```bash
claude -p "your prompt" [options]
```

Flag `-p` / `--print`: in output rồi exit.

## Các flag quan trọng

| Flag | Mô tả |
|---|---|
| `-p, --print` | Headless mode |
| `--output-format` | `text` / `json` / `stream-json` |
| `--model` | Override model |
| `--max-turns` | Giới hạn turn |
| `--allowedTools` | Whitelist tools |
| `--permission-mode` | `default`/`acceptEdits`/`bypassPermissions`/`plan` |
| `--continue, -c` | Continue session trước |
| `--resume, -r <id>` | Resume session cụ thể |
| `--system-prompt` | Override system prompt |
| `--append-system-prompt` | Thêm vào system prompt |
| `--cwd` | Set working dir |
| `--add-dir` | Thêm dir vào context |
| `--mcp-config <file>` | MCP config file riêng |

## Output formats

### text (default)
```bash
$ claude -p "version trong package.json là gì?"
1.2.3
```

### json
```bash
$ claude -p "list .ts files" --output-format json
{
  "result": "src/index.ts\nsrc/app.ts\n...",
  "tokens": 1234,
  "cost_usd": 0.0042,
  "model": "claude-sonnet-4-6",
  "duration_ms": 3400
}
```

### stream-json
Stream từng turn dạng JSON line — dùng cho UI hiển thị progress:
```bash
$ claude -p "..." --output-format stream-json
{"type":"turn","content":"..."}
{"type":"tool_use","name":"Read",...}
{"type":"tool_result",...}
{"type":"final","content":"..."}
```

## Ví dụ thực tế

### 1. Script shell
```bash
#!/bin/bash
VERSION=$(claude -p "đọc package.json và trả về version duy nhất" \
  --allowedTools "Read" \
  --output-format text)
echo "Deploying v$VERSION"
```

### 2. Generate changelog trong git hook
`.git/hooks/prepare-commit-msg`:
```bash
#!/bin/bash
MSG_FILE=$1
claude -p "viết commit message theo convention dựa trên git diff --cached" \
  --allowedTools "Bash(git diff:*)" \
  --output-format text > $MSG_FILE
```

### 3. CI — auto-fix linting
`.github/workflows/claude-fix.yml`:
```yaml
jobs:
  fix:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g @anthropic-ai/claude-code
      - name: Run Claude fix
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "chạy npm run lint, fix mọi lỗi có thể" \
            --allowedTools "Read,Edit,Bash(npm:*)" \
            --permission-mode acceptEdits \
            --max-turns 20
      - name: Commit fixes
        run: |
          git config user.email "claude@ci"
          git config user.name "Claude"
          git add -A && git diff --cached --quiet || git commit -m "chore: auto-fix by claude"
          git push
```

### 4. Cron — daily digest
```bash
# crontab
0 9 * * * claude -p "Review commits 24h qua, viết daily digest gửi slack" \
  --allowedTools "Bash(git log:*),mcp__slack__send_message" \
  --cwd /path/to/repo > /var/log/claude-digest.log
```

### 5. PR review bot
```yaml
on:
  pull_request:
    types: [opened, synchronize]
jobs:
  review:
    steps:
      - run: |
          claude -p "review diff giữa PR và base, comment từng issue lên PR" \
            --allowedTools "Bash(gh pr:*),Read,Grep,Glob" \
            --mcp-config ./.claude/ci-mcp.json
```

## Continue / Resume

### Continue last
```bash
claude -p "tiếp tục" -c
```

### Resume by ID
```bash
claude --list-sessions     # lấy ID
claude -p "..." -r <session-id>
```

Hữu ích khi cần context session trước.

## System prompt override

```bash
claude -p "..." --system-prompt "Bạn là DBA chuyên PostgreSQL. Chỉ dùng SQL chuẩn."
```

Hoặc append:
```bash
claude -p "..." --append-system-prompt "Thêm: luôn chạy EXPLAIN trước query."
```

## Permission trong headless

**KHÔNG có user** để approve → phải cấu hình trước:

```bash
# Option 1: allowedTools chặt
claude -p "..." --allowedTools "Read,Grep,Glob"

# Option 2: accept mọi edit
claude -p "..." --permission-mode acceptEdits

# Option 3: bypass (nguy hiểm, chỉ dùng trong sandbox)
claude -p "..." --permission-mode bypassPermissions
```

Defer permission (2026): hook trả về `"defer"` để task dừng chờ human approval — phù hợp workflow half-auto.

## Exit codes

| Code | Ý nghĩa |
|---|---|
| 0 | Success |
| 1 | Error chung |
| 2 | Bad arguments |
| 3 | API error |
| 4 | Permission denied |
| 5 | Max turns reached |
| 6 | Timeout |

Dùng trong script:
```bash
if claude -p "fix bug X" --allowedTools "..." ; then
  echo "OK"
else
  echo "Failed: $?"
fi
```

## Rate limit & cost

Khi run nhiều trong CI, chú ý:
- Anthropic rate limit theo org
- Mỗi task tốn token → tốn tiền
- Bật **prompt caching** (default) để rẻ hơn
- Dùng **Haiku** cho task đơn giản

Xem [07/prompt-caching.md](../07-cap-nhat-moi/prompt-caching.md).

## Best practices

1. **Whitelist tool hẹp** — CI chỉ cho tool cần thiết.
2. **Max turns** — tránh infinite loop ăn tiền.
3. **Output JSON** — parse được trong script.
4. **Log full conversation** khi debug CI failure.
5. **Dùng dedicated MCP config** trong CI — tách khỏi dev.

## Claude Agent SDK

Khi cần tự build agent ngoài Claude Code CLI, Anthropic có **Claude Agent SDK** (Python/TS) — same model, same tool loop, nhưng programmatic API.

```python
from claude_agent import Agent

agent = Agent(model="claude-sonnet-4-6")
result = agent.run(
    prompt="...",
    tools=["Read", "Bash"],
    cwd="/project"
)
print(result.content)
```

Xem [07/agent-sdk.md](../07-cap-nhat-moi/agent-sdk.md).

---
**Tiếp theo:** [Keybindings →](./keybindings.md)
