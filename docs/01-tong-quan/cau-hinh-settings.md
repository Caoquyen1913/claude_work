[← Docs](../README.md) / [Tổng quan](./README.md)

# ⚙️ Cấu hình Claude Code — settings.json

## Tầng cấu hình

Claude Code đọc cấu hình theo thứ tự ưu tiên (cao → thấp):

1. **CLI flags** — `--model`, `--allowedTools`…
2. **`.claude/settings.local.json`** (project, personal, gitignored)
3. **`.claude/settings.json`** (project, commit được)
4. **`~/.claude/settings.json`** (user global)
5. **Mặc định của Claude Code**

Cái sau ghi đè cái trước.

## Cấu trúc settings.json

```json
{
  "model": "claude-sonnet-4-6",
  "permissionMode": "default",
  "allowedTools": ["Read", "Grep", "Glob", "Bash(git:*)"],
  "deniedTools": ["Bash(rm -rf:*)"],
  "env": {
    "NODE_ENV": "development"
  },
  "mcp": {
    "servers": {
      "playwright": {
        "command": "npx",
        "args": ["-y", "@playwright/mcp"]
      }
    }
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": ".claude/hooks/block-danger.sh"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": "prettier --write $CLAUDE_FILE_PATH"
      }
    ]
  },
  "statusLine": {
    "type": "command",
    "command": ".claude/statusline.sh"
  }
}
```

## Permission modes

| Mode | Mô tả |
|---|---|
| `default` | Hỏi trước khi làm thao tác destructive (ghi file, chạy lệnh) |
| `acceptEdits` | Tự động accept mọi Edit/Write, vẫn hỏi Bash |
| `bypassPermissions` | Không hỏi gì (⚠️ nguy hiểm) |
| `plan` | Plan mode — read-only |

Đặt qua `permissionMode` hoặc CLI flag `--permission-mode`.

## allowedTools / deniedTools

Cú pháp phân quyền theo pattern:

```json
{
  "allowedTools": [
    "Read",                    // mọi Read
    "Bash(git status)",        // chỉ lệnh này
    "Bash(git:*)",             // mọi git subcommand
    "Bash(npm test*)",         // prefix match
    "Edit(src/**)",            // chỉ edit trong src/
    "mcp__playwright__*"       // mọi tool của MCP playwright
  ],
  "deniedTools": [
    "Bash(rm -rf:*)",
    "Bash(sudo:*)",
    "Write(.env*)"
  ]
}
```

Rule:
- Nếu có `allowedTools`, mặc định các tool khác phải **hỏi**.
- `deniedTools` luôn thắng `allowedTools`.

## CLAUDE.md — memory file

`CLAUDE.md` là file markdown được auto-load vào system prompt mỗi session. Dùng để ghi:
- Convention dự án (code style, naming)
- Kiến trúc tổng quan
- Lệnh thường dùng
- Gotchas

Ví dụ `CLAUDE.md`:

```markdown
# Project: MyApp

## Stack
- Next.js 15 App Router, TypeScript strict
- Prisma + Postgres
- Tailwind v4

## Convention
- Component PascalCase, file kebab-case
- Không dùng default export trong src/
- Prefer `zod` cho validation

## Commands
- `pnpm dev` — start dev server
- `pnpm test` — jest
- `pnpm db:migrate` — prisma migrate

## Gotchas
- File `src/lib/auth.ts` có circular dep với `src/db.ts`, tránh import ngược
```

Claude Code tự merge `CLAUDE.md` của:
- User global (`~/.claude/CLAUDE.md`)
- Project (`./CLAUDE.md`)
- Parent directories (nếu có)
- Sub-directory (nếu bạn cd vào sub)

Xem thêm: [03/memory-system.md](../03-tinh-nang/memory-system.md).

## Environment variables quan trọng

| Biến | Mô tả |
|---|---|
| `ANTHROPIC_API_KEY` | API key |
| `ANTHROPIC_MODEL` | Default model |
| `CLAUDE_CODE_USE_BEDROCK` | Dùng AWS Bedrock |
| `CLAUDE_CODE_USE_VERTEX` | Dùng Google Vertex |
| `CLAUDE_PROJECT_DIR` | Override working dir |
| `DISABLE_TELEMETRY` | Tắt telemetry |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Giới hạn output/turn |

## Hooks (quickref)

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Write|Edit", "command": "./hooks/backup.sh" }
    ],
    "PostToolUse": [
      { "matcher": "Bash", "command": "./hooks/log.sh" }
    ],
    "UserPromptSubmit": [
      { "command": "./hooks/inject-context.sh" }
    ],
    "Stop": [
      { "command": "./hooks/notify.sh" }
    ]
  }
}
```

Chi tiết: [03/hooks.md](../03-tinh-nang/hooks.md).

## MCP servers (quickref)

```json
{
  "mcp": {
    "servers": {
      "github": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
      },
      "postgres": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
      }
    }
  }
}
```

Chi tiết: [03/mcp-servers.md](../03-tinh-nang/mcp-servers.md).

## Khuyến nghị thực tế

1. **Commit `.claude/settings.json`** — share config với team.
2. **Gitignore `.claude/settings.local.json`** — config cá nhân (API key, path).
3. **Commit `CLAUDE.md`** — team member và Claude đều đọc.
4. **Đặt `deniedTools` rộng tay** — whitelist an toàn.
5. **Với CI**: dùng `permissionMode: "default"` + `allowedTools` chỉ định chính xác tool cần.

---
**Hoàn thành mục Tổng quan.** Tiếp theo:
- [02. Built-in Tools →](../02-tools/README.md)
- hoặc [03. Tính năng nâng cao →](../03-tinh-nang/README.md)
