[← Docs](../README.md) / [Cookbook](./README.md)

# 🪝 Cookbook — Hook Scripts

15 hook có sẵn copy-paste. Để ở `.claude/hooks/` và config trong `settings.json`.

## 1. Auto-format TS/JS/Python/Go

`.claude/hooks/format.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
[ -z "$file" ] && exit 0
case "$file" in
  *.ts|*.tsx|*.js|*.jsx|*.json) npx prettier --write "$file" 2>/dev/null ;;
  *.py)                          ruff format "$file" 2>/dev/null ;;
  *.go)                          gofmt -w "$file" ;;
  *.rs)                          rustfmt "$file" 2>/dev/null ;;
esac
exit 0
```

Config:
```json
{
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write", "command": ".claude/hooks/format.sh" }
    ]
  }
}
```

## 2. Chặn lệnh nguy hiểm

`.claude/hooks/block-danger.sh`:
```bash
#!/bin/bash
cmd="$CLAUDE_BASH_COMMAND"
patterns=(
  "rm -rf /"
  ":\(\)\{"
  "mkfs\."
  "dd if=.*of=/dev/"
  "> /dev/sda"
  "chmod -R 777 /"
)
for p in "${patterns[@]}"; do
  if echo "$cmd" | grep -qE "$p"; then
    echo "BLOCKED dangerous pattern: $p" >&2
    exit 1
  fi
done
exit 0
```

```json
"PreToolUse": [
  { "matcher": "Bash", "command": ".claude/hooks/block-danger.sh" }
]
```

## 3. Chặn write `.env`

`.claude/hooks/block-secrets.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
case "$file" in
  *.env*|*.pem|*.key|*id_rsa*|*.p12|*.pfx)
    echo "BLOCKED: attempt to write secret file: $file" >&2
    exit 1
    ;;
esac
exit 0
```

## 4. Auto-run test sau edit test file

`.claude/hooks/run-affected-test.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
if [[ "$file" == *.test.ts || "$file" == *.test.tsx ]]; then
  npx jest "$file" 2>&1 | tail -30
elif [[ "$file" == *.spec.ts ]]; then
  npx vitest run "$file" 2>&1 | tail -30
fi
exit 0
```

## 5. Type check after edit

`.claude/hooks/type-check.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
if [[ "$file" == *.ts || "$file" == *.tsx ]]; then
  npx tsc --noEmit 2>&1 | grep "$(basename $file)" | head -20
fi
exit 0
```

## 6. Inject project context mỗi prompt

`.claude/hooks/inject-context.sh`:
```bash
#!/bin/bash
cat <<EOF
{
  "inject": "Reminder: dự án dùng pnpm (không npm), Next.js App Router, Prisma, Tailwind v4. Schema DB ở prisma/schema.prisma."
}
EOF
```

```json
"UserPromptSubmit": [
  { "command": ".claude/hooks/inject-context.sh" }
]
```

## 7. Desktop notification khi xong

`.claude/hooks/notify.sh`:
```bash
#!/bin/bash
# macOS
if command -v terminal-notifier &>/dev/null; then
  terminal-notifier -title "Claude Code" -message "Task done" -sound Glass
# Linux
elif command -v notify-send &>/dev/null; then
  notify-send "Claude Code" "Task done"
# Windows (Git Bash)
elif command -v powershell.exe &>/dev/null; then
  powershell.exe -Command "New-BurntToastNotification -Text 'Claude Code','Task done'" 2>/dev/null
fi
```

```json
"Stop": [ { "command": ".claude/hooks/notify.sh" } ]
```

## 8. Archive session history trước compact

`.claude/hooks/archive-history.sh`:
```bash
#!/bin/bash
mkdir -p .claude/archive
session_id="${CLAUDE_SESSION_ID:-unknown}"
cp -r "$HOME/.claude/logs/sessions/$session_id.jsonl" \
   ".claude/archive/$(date +%Y%m%d-%H%M%S)-$session_id.jsonl" 2>/dev/null
exit 0
```

```json
"PreCompact": [ { "command": ".claude/hooks/archive-history.sh" } ]
```

## 9. Git pre-edit backup

`.claude/hooks/git-backup.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
[ -z "$file" ] || [ ! -f "$file" ] && exit 0

# Chỉ backup file không tracked hoặc modified
if git ls-files --error-unmatch "$file" &>/dev/null; then
  # file tracked → git đã giữ version, không cần backup
  exit 0
fi
mkdir -p .claude/backup
cp "$file" ".claude/backup/$(basename $file).bak" 2>/dev/null
exit 0
```

## 10. Block commit to main

`.claude/hooks/block-main-commit.sh`:
```bash
#!/bin/bash
cmd="$CLAUDE_BASH_COMMAND"
branch=$(git branch --show-current 2>/dev/null)
if [[ "$cmd" == *"git commit"* ]] && [[ "$branch" == "main" || "$branch" == "master" ]]; then
  echo "BLOCKED: cannot commit directly to $branch. Create a branch first." >&2
  exit 1
fi
exit 0
```

## 11. Log all tool calls

`.claude/hooks/log-tool.sh`:
```bash
#!/bin/bash
mkdir -p .claude/logs
echo "[$(date -Iseconds)] $CLAUDE_TOOL_NAME $CLAUDE_TOOL_INPUT" >> .claude/logs/tools.log
exit 0
```

```json
"PreToolUse": [ { "command": ".claude/hooks/log-tool.sh" } ]
```

## 12. Secret scanning

`.claude/hooks/scan-secrets.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
[ -z "$file" ] && exit 0

# Check common secret patterns
if grep -qE "(api[_-]?key|secret|token|password).*=.*['\"][a-zA-Z0-9]{20,}" "$file" 2>/dev/null; then
  echo "WARNING: potential secret in $file" >&2
  echo '{"decision": "block", "reason": "Potential secret detected. Review before allowing."}'
  exit 1
fi
exit 0
```

## 13. Enforce test before commit

`.claude/hooks/test-before-commit.sh`:
```bash
#!/bin/bash
cmd="$CLAUDE_BASH_COMMAND"
if [[ "$cmd" == *"git commit"* ]]; then
  if ! npm test 2>&1 | tail -5 | grep -q "pass"; then
    echo "BLOCKED: tests failing. Fix before commit." >&2
    exit 1
  fi
fi
exit 0
```

## 14. Auto-update CLAUDE.md timestamp

`.claude/hooks/update-claude-md.sh`:
```bash
#!/bin/bash
# Sau mỗi 10 turn, thêm timestamp vào CLAUDE.md (nếu không có)
# (Skipping body — example concept)
exit 0
```

## 15. Slack notify on error

`.claude/hooks/slack-error.sh`:
```bash
#!/bin/bash
if [ "$CLAUDE_EXIT_CODE" != "0" ]; then
  curl -s -X POST "$SLACK_WEBHOOK_URL" \
    -H "Content-Type: application/json" \
    -d "{\"text\":\"🚨 Claude Code error in $(pwd)\"}"
fi
exit 0
```

## Makefile helper

`.claude/hooks/Makefile`:
```makefile
.PHONY: install test
install:
	chmod +x *.sh
	@echo "Hooks installed"
test:
	@for h in *.sh; do \
	  CLAUDE_FILE_PATH=test.ts ./$$h && echo "$$h OK"; \
	done
```

Chạy `cd .claude/hooks && make install`.

## Best practices

1. **Idempotent** — chạy nhiều lần không vấn đề
2. **Exit 0 cho success** — exit ≠ 0 = block tool (PreToolUse)
3. **Output ngắn** — inject vào context tốn token
4. **Không depend env volatile** — hook chạy headless cũng OK
5. **Test riêng** trước khi enable trong settings.json
6. **Chmod +x** sau khi copy file

---
**Tiếp theo:** [Cookbook Skills →](./cookbook-skills.md)
