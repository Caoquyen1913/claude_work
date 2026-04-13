[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 🔌 MCP — Cập nhật 2025-2026

Giới thiệu MCP cơ bản đã có ở [02/mcp-tools.md](../02-tools/mcp-tools.md). File này tập trung **cập nhật** từ khi MCP ra mắt.

## 2024 — birth
- Anthropic công bố MCP (Nov 2024)
- Protocol spec 1.0
- Servers đầu: filesystem, github, postgres

## 2025-Q1 — GA
- Protocol ổn định
- SDK Python, TypeScript, Go
- MCP Inspector tool (debug)
- Transport: stdio (primary), HTTP/SSE experimental

## 2025-Q2 — Resources & Prompts
- Ngoài `tools`, server có thể expose:
  - **Resources** — URI-addressable data (giống file)
  - **Prompts** — template prompt có slot
- Sampling: server có thể yêu cầu client gọi LLM ngược

## 2025-Q3 — HTTP transport stable
- Remote MCP servers (không cần local process)
- OAuth cho auth
- Các remote server đầu: Atlassian, Notion, Slack

## 2025-Q4 — Security improvements
- Capability negotiation
- Content signing cho tool list
- Tool description verification

## 2026-Q1 — Marketplace & Plugins
- MCP integrated vào plugin bundle
- Searchable registry
- Auto-update support

## 2026-Q1 — Deferred tool schemas
Anthropic (Claude Code specifically) thêm **deferred loading** — tool MCP không nạp schema ngay. Chỉ tên xuất hiện trong system reminder, schema load khi cần qua `ToolSearch`.

```
Deferred tools (listed, schema not loaded):
- mcp__github__*
- mcp__atlassian__*
- ...
```

Giảm context khởi tạo từ ~20k → ~2k cho installation có nhiều MCP.

## Resources (mới, 2025)

MCP server expose **resources** = data file/record có URI:

```python
@server.list_resources()
async def list_resources():
    return [
        Resource(uri="db://schema/users", name="users table schema"),
        Resource(uri="db://schema/orders", name="orders table schema"),
    ]

@server.read_resource()
async def read_resource(uri):
    if uri == "db://schema/users":
        return "id UUID, email TEXT, created_at TIMESTAMP"
```

Client (Claude Code) có thể list và read resource giống đọc file.

Use case: schema DB, docs version cụ thể, logs snapshot…

## Prompts (mới, 2025)

Server-defined prompt templates:

```python
@server.list_prompts()
async def list_prompts():
    return [
        Prompt(
            name="sql-review",
            description="Review SQL query for performance",
            arguments=[{"name": "query", "required": True}]
        )
    ]

@server.get_prompt()
async def get_prompt(name, args):
    if name == "sql-review":
        return [
            Message(role="user", content=f"Review: {args['query']}")
        ]
```

Claude Code invoke: `/mcp:sql-review query="SELECT..."`.

Use case: share prompt template giữa team; tận dụng prompt được optimize.

## Sampling (experimental)

Server yêu cầu client (LLM) thực thi:

```python
@server.request_sampling()
async def summarize_log():
    return await client.sample(
        messages=[{"role": "user", "content": "Summarize this log"}],
        max_tokens=500,
    )
```

Cho phép server "thuê" LLM client để xử lý data mà server không muốn gửi ra bên ngoài.

## Authentication

### 2025-Q3: OAuth cho remote MCP
```bash
claude mcp add atlassian --transport http https://mcp.atlassian.com
# Opens browser, OAuth flow, saves token
```

### 2025-Q4: PAT / API key flows
```json
{
  "env": {
    "API_KEY": "${GITHUB_TOKEN}"
  }
}
```

### 2026-Q1: Scoped tokens
OAuth với scope riêng cho tool type:
- `mcp:read` — chỉ tool read
- `mcp:write` — bao gồm mutation
- `mcp:admin` — full

## Popular servers đến 04/2026

### Dev
- `@modelcontextprotocol/server-github`
- `@modelcontextprotocol/server-gitlab`
- `@modelcontextprotocol/server-filesystem`
- `@modelcontextprotocol/server-git`
- `@sentry/mcp-server`

### Database
- `@modelcontextprotocol/server-postgres`
- `@modelcontextprotocol/server-sqlite`
- `@modelcontextprotocol/server-mongodb`
- `@modelcontextprotocol/server-redis`

### Web & Search
- `@playwright/mcp` — browser automation
- `@firecrawl/mcp` — scraping
- `@exa/mcp` — semantic search
- `@upstash/context7-mcp` — library docs

### SaaS (OAuth/HTTP)
- Atlassian (Jira, Confluence)
- Notion
- Slack
- Google Drive
- Linear
- Microsoft Learn
- Figma

### AI/ML
- Pinecone MCP
- Weaviate MCP
- HuggingFace MCP

### Cloud & Ops
- AWS MCP
- Kubernetes MCP
- Docker MCP
- Cloudflare MCP

## Anthropic-first-party MCP

Anthropic maintain một số MCP server first-party:
- **Microsoft Learn** — docs Microsoft/Azure
- **Anthropic docs MCP** — docs Claude
- **Context7** — library reference

## MCP Inspector

Tool debug official:
```bash
npx @modelcontextprotocol/inspector <command>
```

Connect vào server, thử tool, xem resource, inspect protocol messages.

## Content7 — case study

Context7 là MCP phổ biến để tra cứu docs thư viện theo version cụ thể:

```
> dùng mcp context7 lấy docs Next.js 15 về Server Actions
```

Claude gọi:
```
mcp__context7__resolve_library_id(lib="nextjs")
mcp__context7__get_library_docs(id="...", topic="server-actions", version="15")
```

Trả về docs markdown chính xác version, **fresh** (không stale như training data).

Thay thế tốt cho "Google + đoán version".

## Security considerations

MCP = code thực thi local hoặc remote. Rủi ro:
- Server malicious có thể làm gì với quyền nó có
- Data exfiltration qua sampling
- Prompt injection qua tool description

Mitigation:
- `allowedTools` filter per-MCP
- Review source server trước khi install
- Sandbox filesystem cho local MCP
- Audit log tool call

## Best practices

1. **Start minimal** — cài MCP khi thực sự cần
2. **Scope token hẹp** — đừng grant admin
3. **Dùng MCP official** khi có
4. **Check source** server community
5. **`mcp list` định kỳ** — remove unused
6. **Deferred loading** tự giúp context, không cần tắt MCP

---
**Tiếp theo:** [Agent Teams →](./agent-teams.md)
