[← Docs](../README.md) / [Tools](./README.md)

# 🔌 MCP Tools — Model Context Protocol

## MCP là gì?

**Model Context Protocol** là chuẩn mở do Anthropic đề xuất cuối 2024 (ổn định 2025), cho phép LLM giao tiếp với **dịch vụ bên ngoài** qua một interface thống nhất.

Nó trả lời câu hỏi: *"Làm sao Claude (hoặc bất kỳ LLM nào) kết nối với database, API, filesystem, mà không cần mỗi app tự viết adapter riêng?"*

```
┌─────────────┐     MCP      ┌──────────────┐
│ Claude Code │◀────────────▶│ MCP Server   │
│  (client)   │   JSON-RPC   │  (database,  │
└─────────────┘              │  API, etc.)  │
                             └──────────────┘
```

## Triết lý

- **Tách biệt**: client (Claude Code) và server (service) không biết chi tiết của nhau.
- **Capability-based**: server khai báo *tools*, *resources*, *prompts*.
- **Ngôn ngữ-bất-khả-tri**: viết server bằng Python/TS/Go/Rust đều được.
- **Compose được**: 1 client có thể kết nối nhiều server đồng thời.

## MCP cung cấp gì?

| Capability | Mô tả |
|---|---|
| **Tools** | Function mà LLM gọi được (giống built-in tools) |
| **Resources** | File/data mà LLM có thể đọc (URI-addressable) |
| **Prompts** | Template prompt được định nghĩa sẵn |
| **Sampling** | Server yêu cầu ngược LLM thực thi task |

## Transport

MCP server có thể chạy qua:
- **stdio** — server là process con, giao tiếp qua stdin/stdout (phổ biến nhất)
- **HTTP + SSE** — remote server, giao tiếp qua HTTP
- **WebSocket** — bi-directional

## Cài đặt MCP server trong Claude Code

### Cách 1: settings.json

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
        "args": [
          "-y",
          "@modelcontextprotocol/server-postgres",
          "postgresql://localhost:5432/mydb"
        ]
      }
    }
  }
}
```

### Cách 2: CLI
```bash
claude mcp add github npx -y @modelcontextprotocol/server-github
claude mcp add postgres npx -y @modelcontextprotocol/server-postgres postgresql://...
claude mcp list
claude mcp remove github
```

### Cách 3: HTTP remote (2026)
```bash
claude mcp add atlassian --transport http https://mcp.atlassian.com
```

## MCP tool tên như thế nào trong Claude?

Tool MCP xuất hiện trong danh sách với prefix `mcp__<server>__<tool>`:

```
mcp__github__create_pull_request
mcp__postgres__query
mcp__playwright__navigate
mcp__Atlassian__searchJiraIssuesUsingJql
```

Claude Code thường **defer** các MCP tool — không nạp schema ngay, chỉ khi cần (qua `ToolSearch`) để tiết kiệm context.

## Các MCP server phổ biến (2026)

### Dev tools
| Server | Package | Dùng cho |
|---|---|---|
| **filesystem** | `@modelcontextprotocol/server-filesystem` | Truy cập filesystem ngoài workspace |
| **git** | `@modelcontextprotocol/server-git` | Ops git nâng cao |
| **github** | `@modelcontextprotocol/server-github` | Issues, PRs, Actions |
| **gitlab** | `@modelcontextprotocol/server-gitlab` | GitLab API |
| **sentry** | `@sentry/mcp-server` | Error tracking |

### Databases
| Server | Dùng cho |
|---|---|
| `server-postgres` | PostgreSQL |
| `server-sqlite` | SQLite |
| `server-mongodb` | MongoDB |
| `server-redis` | Redis |

### Web & Search
| Server | Dùng cho |
|---|---|
| **Playwright** | Browser automation, scraping SPA |
| **Firecrawl** | Crawl site, render JS |
| **Exa** | Semantic search |
| **Context7** | Docs thư viện theo version |
| **Brave Search** | Search web alternative |

### SaaS & Productivity
| Server | Dùng cho |
|---|---|
| **Slack** | Đọc/gửi message |
| **Notion** | Pages, databases |
| **Atlassian** | Jira, Confluence |
| **Google Drive** | Files, Docs, Sheets |
| **Linear** | Issue tracking |
| **Figma** | Design files |
| **Microsoft Learn** | Docs Microsoft/Azure |

### AI/ML
| Server | Dùng cho |
|---|---|
| **Pinecone** | Vector DB |
| **Weaviate** | Vector DB |
| **HuggingFace** | Models & datasets |

Xem cập nhật: [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers).

## Ví dụ: thêm Playwright MCP

```bash
claude mcp add playwright npx -y @playwright/mcp
```

Trong Claude:
```
> mở https://example.com, lấy title và screenshot
```

Claude sẽ gọi:
```
mcp__playwright__navigate(url="https://example.com")
mcp__playwright__get_title()
mcp__playwright__screenshot()
```

## Permission cho MCP tools

Giống tool thường, pattern:
```json
{
  "allowedTools": [
    "mcp__github__*",           // mọi github tool
    "mcp__postgres__query",     // chỉ query, không ghi
    "mcp__playwright__*"
  ],
  "deniedTools": [
    "mcp__github__delete_*"
  ]
}
```

## Viết MCP server riêng

Nếu bạn muốn expose service nội bộ cho Claude, viết MCP server rất đơn giản với SDK:

```python
from mcp.server import Server
from mcp.types import Tool, TextContent

server = Server("my-service")

@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="search_wiki",
            description="Search internal wiki",
            inputSchema={
                "type": "object",
                "properties": {"query": {"type": "string"}},
                "required": ["query"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name, arguments):
    if name == "search_wiki":
        results = wiki.search(arguments["query"])
        return [TextContent(type="text", text=str(results))]

if __name__ == "__main__":
    import mcp.server.stdio
    mcp.server.stdio.run(server)
```

SDK có Python, TypeScript, Go, Rust. Xem [modelcontextprotocol.io](https://modelcontextprotocol.io).

## MCP vs Skill vs Plugin

| | Mô tả |
|---|---|
| **MCP** | Process/service bên ngoài, expose tool qua protocol |
| **Skill** | File markdown + helper script, nạp vào context Claude |
| **Plugin** | Bundle gồm MCP + Skills + Hooks + Subagents, install 1 lệnh |

Xem thêm [03/mcp-servers.md](../03-tinh-nang/mcp-servers.md), [03/skills.md](../03-tinh-nang/skills.md), [07/plugins.md](../07-cap-nhat-moi/plugins.md).

---
**Hoàn thành mục Tools.** Tiếp: [03. Tính năng nâng cao →](../03-tinh-nang/README.md)
