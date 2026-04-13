[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 🧰 Claude Agent SDK

## Giới thiệu

**Claude Agent SDK** (trước là "Claude Code SDK") là thư viện programmatic để build agent với Claude — không cần dùng qua CLI `claude`.

Python + TypeScript. Open source. Dưới capo dùng cùng harness với Claude Code.

- [docs.claude.com/en/agents/sdk](https://docs.claude.com/en/agents/sdk)
- GitHub: `anthropics/claude-agent-sdk-python`, `anthropics/claude-agent-sdk-ts`

## Khi nào dùng?

- Build **agent custom** tích hợp vào app của bạn (backend, script, service)
- Cần **programmatic control** hơn CLI cho phép
- Dùng Claude loop trong **web app, Electron, mobile backend**
- Tạo **bot** phản ứng với event (slack, github webhook…)
- **Automation pipeline** không tiện dùng `claude -p`

Nếu task end-to-end giải quyết được với `claude -p` headless → không cần SDK.

## Python quickstart

```bash
pip install claude-agent-sdk
```

```python
from claude_agent import Agent, Tool
import anthropic

# Định nghĩa tool
@Tool(
    name="search_customers",
    description="Search customer database by name or email."
)
def search_customers(query: str) -> list[dict]:
    return db.query("SELECT * FROM customers WHERE name ILIKE %s", [f"%{query}%"])

# Tạo agent
agent = Agent(
    model="claude-sonnet-4-6",
    system_prompt="You are a customer support agent.",
    tools=[search_customers],
)

# Chạy
result = agent.run("Find customer John Doe and summarize their order history.")
print(result.final_text)
print(result.tool_calls)
```

## TypeScript quickstart

```bash
npm install @anthropic-ai/claude-agent
```

```typescript
import { Agent, tool } from "@anthropic-ai/claude-agent";
import { z } from "zod";

const searchCustomers = tool({
  name: "search_customers",
  description: "Search customer database",
  input_schema: z.object({ query: z.string() }),
  handler: async ({ query }) => {
    return await db.customers.find({ name: { $regex: query } });
  }
});

const agent = new Agent({
  model: "claude-sonnet-4-6",
  systemPrompt: "You are a support agent.",
  tools: [searchCustomers],
});

const result = await agent.run("Find John Doe");
console.log(result.finalText);
```

## Features

SDK cung cấp các tính năng harness Claude Code có:

| Feature | SDK support |
|---|---|
| Tool use loop | ✅ |
| Permission model | ✅ (programmatic) |
| Streaming | ✅ |
| Subagent spawn | ✅ |
| Hooks | ✅ |
| MCP client | ✅ |
| Memory file-based | ⚠️ (manual) |
| Skills | ⚠️ (load manual từ folder) |
| Context compaction | ✅ |
| Prompt caching | ✅ |
| Extended thinking | ✅ |

## Permission model programmatic

```python
agent = Agent(
    ...,
    permission_callback=lambda tool, args: (
        "allow" if tool.name.startswith("read_") 
        else "ask"  # trigger callback
    ),
)

# Interactive
agent.on_permission_request(lambda req: ui.confirm(req))
```

## Subagent

```python
explorer = Agent(
    model="claude-haiku-4-5",
    system_prompt="You find things in the database. Read-only.",
    tools=[search_customers, get_orders],
)

main = Agent(
    model="claude-opus-4-6",
    system_prompt="You are the lead agent.",
    tools=[main_tools, ..., explorer.as_tool()],  # explorer là 1 tool
)
```

Parent gọi `explorer` như tool thường, explorer có context riêng.

## MCP integration

```python
agent = Agent(
    ...,
    mcp_servers=[
        {"command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"]},
        {"transport": "http", "url": "https://mcp.atlassian.com"},
    ],
)
```

SDK auto-discover tools từ MCP server, add vào tool registry.

## Streaming UI

```python
async for event in agent.stream("..."):
    if event.type == "text_delta":
        print(event.text, end="")
    elif event.type == "tool_use":
        print(f"[Using {event.tool}]")
    elif event.type == "tool_result":
        pass  # don't print raw
```

## Hooks

```python
@agent.hook("pre_tool_use")
def check_bash(tool_name, args):
    if tool_name == "Bash" and "rm -rf" in args.get("command", ""):
        return {"decision": "block", "reason": "dangerous"}
    return {"decision": "allow"}

@agent.hook("post_tool_use")
def format_after_edit(tool_name, args, result):
    if tool_name == "Edit":
        subprocess.run(["prettier", "--write", args["file_path"]])
```

## Integration patterns

### Web app backend
```python
@app.post("/api/chat")
async def chat(req):
    agent = get_or_create_agent(req.user_id)
    async for chunk in agent.stream(req.message):
        yield chunk
```

### Slack bot
```python
@slack.event("message")
def handle(event):
    result = agent.run(event.text)
    slack.send(event.channel, result.final_text)
```

### CI/CD
```python
def review_pr(pr_number):
    diff = github.get_pr_diff(pr_number)
    result = agent.run(f"Review this PR: {diff}")
    github.post_comment(pr_number, result.final_text)
```

## Anthropic Managed Agents

Từ 2026 Anthropic còn có **Managed Agents API** — endpoint `/v1/agents/...` nơi bạn config agent qua API, Anthropic host tool loop.

```python
client.agents.create(
    name="support-bot",
    model="claude-sonnet-4-6",
    tools=[...],
)

run = client.agents.runs.create(
    agent_id="...",
    input="..."
)
```

Ít control hơn SDK, nhưng zero infra.

## SDK vs Claude Code CLI vs Managed

| | Claude Code CLI | SDK | Managed |
|---|---|---|---|
| Host | User local | User code | Anthropic |
| Config | `.claude/` files | Code | API |
| Best for | Dev workflow | Custom app | Simple integration |
| Customize harness | Medium | High | Low |

Hầu hết dev dùng CLI. SDK khi build thứ nhúng vào app.

## Documentation

- Python: https://github.com/anthropics/claude-agent-sdk-python
- TypeScript: https://github.com/anthropics/claude-agent-sdk-ts
- Examples: https://github.com/anthropics/anthropic-cookbook

---
**Tiếp theo:** [MCP mới →](./mcp-moi.md)
