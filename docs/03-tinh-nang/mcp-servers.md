[← Docs](../README.md) / [Tính năng](./README.md)

# 🔌 MCP Servers — Cấu hình thực tế

Giới thiệu MCP protocol đã có ở [02/mcp-tools.md](../02-tools/mcp-tools.md). File này tập trung vào **cách dùng thực tế**: config, authentication, quản lý, troubleshoot.

## Các cách thêm MCP server

### 1. CLI (đơn giản nhất)
```bash
claude mcp add <name> <command> [args...]

# Ví dụ
claude mcp add github npx -y @modelcontextprotocol/server-github
claude mcp add playwright npx -y @playwright/mcp
claude mcp add postgres npx -y @modelcontextprotocol/server-postgres "postgresql://localhost/mydb"
```

### 2. Sửa settings.json
```json
{
  "mcp": {
    "servers": {
      "github": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
      }
    }
  }
}
```

### 3. HTTP remote (2026)
```bash
claude mcp add atlassian --transport http https://mcp.atlassian.com
claude mcp add notion --transport http https://mcp.notion.com
```

Remote MCP dùng OAuth — lần đầu sẽ mở browser để xác thực.

## Scope: user vs project

```bash
claude mcp add <name> ... --scope user     # ~/.claude/settings.json
claude mcp add <name> ... --scope project  # ./.claude/settings.json
claude mcp add <name> ... --scope local    # ./.claude/settings.local.json (gitignored)
```

- **user**: áp dụng mọi project
- **project**: share với team qua git
- **local**: cá nhân, chứa secret

## Quản lý

```bash
claude mcp list               # tất cả server
claude mcp status <name>      # trạng thái running/error
claude mcp remove <name>
claude mcp restart <name>
claude mcp logs <name>        # xem log
```

Trong session:
```
/mcp                         # list
/mcp reconnect <name>        # restart kết nối
```

## Các server dùng hàng ngày (suggestions 2026)

### GitHub
```bash
GITHUB_TOKEN=ghp_xxx claude mcp add github \
  npx -y @modelcontextprotocol/server-github
```

Tool: create PR, review, list issue, merge, workflow status.

### Context7 — Tra cứu docs thư viện
```bash
claude mcp add context7 npx -y @upstash/context7-mcp
```

Claude có thể hỏi: "Lấy docs mới nhất của Next.js 15 về Server Actions" → context7 fetch đúng version.

### Playwright — Browser automation
```bash
claude mcp add playwright npx -y @playwright/mcp
```

Navigate, screenshot, click, fill form — test UI hoặc scrape SPA.

### Firecrawl — Web scraping
```bash
FIRECRAWL_API_KEY=xxx claude mcp add firecrawl \
  npx -y @firecrawl/mcp
```

Crawl site, convert HTML → markdown, render JS.

### Exa — Semantic search
```bash
EXA_API_KEY=xxx claude mcp add exa \
  npx -y @exa/mcp
```

Search ngữ nghĩa, neural search — tốt hơn keyword search cho research.

### Postgres
```bash
claude mcp add pg npx -y @modelcontextprotocol/server-postgres \
  "postgresql://user:pass@localhost:5432/db"
```

Query schema, run SELECT safely.

### Sentry
```bash
SENTRY_TOKEN=xxx claude mcp add sentry \
  npx -y @sentry/mcp-server
```

List recent errors, lấy stacktrace, correlate với commit.

### Atlassian (Jira + Confluence)
Remote OAuth:
```bash
claude mcp add atlassian --transport http https://mcp.atlassian.com
```

### Slack
```bash
SLACK_TOKEN=xoxb-xxx claude mcp add slack \
  npx -y @modelcontextprotocol/server-slack
```

### Notion
```bash
claude mcp add notion --transport http https://mcp.notion.com
```

## Authentication patterns

### Env var direct
```json
{
  "env": { "API_KEY": "sk-..." }
}
```
⚠️ Đừng commit — dùng `settings.local.json`.

### Env var reference
```json
{
  "env": { "API_KEY": "${MY_API_KEY}" }
}
```
Đọc từ shell env → commit được settings.json.

### OAuth (remote MCP)
Lần đầu connect, Claude Code mở browser. Token lưu trong `~/.claude/auth/`.

## Permission cho MCP tool

```json
{
  "allowedTools": [
    "mcp__github__create_pull_request",
    "mcp__github__list_issues",
    "mcp__postgres__query",
    "mcp__playwright__*"
  ],
  "deniedTools": [
    "mcp__github__delete_*",
    "mcp__postgres__execute"
  ]
}
```

## Troubleshoot

### Server không connect
```bash
claude mcp logs <name>       # xem error
claude mcp restart <name>
```

Thường là:
- Node version cũ (cần ≥20)
- Env var thiếu
- Port conflict (với HTTP MCP)

### Tool không xuất hiện
Claude Code **defer** MCP tool — bạn phải gọi `ToolSearch` trước. Hoặc check `/mcp` để xác nhận server đã connect.

### Tool trả về lỗi
Xem raw error qua `claude mcp logs`. MCP server thường log stderr rất chi tiết.

## Viết MCP server của bạn

Xem [02/mcp-tools.md#viết-mcp-server-riêng](../02-tools/mcp-tools.md) cho code ví dụ.

## Marketplace / Plugin

Từ 2026 Anthropic có **plugin marketplace** — bundle MCP + Skills + Subagents trong 1 lệnh install:

```bash
claude plugin install awesome/webdev-kit
```

Xem [07/plugins.md](../07-cap-nhat-moi/plugins.md).

---
**Tiếp theo:** [Skills →](./skills.md)
