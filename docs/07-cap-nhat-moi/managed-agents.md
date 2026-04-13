[← Docs](../README.md) / [Cập nhật mới](./README.md)

# ☁️ Claude Managed Agents

## Giới thiệu

**Managed Agents** là dịch vụ mới của Anthropic (2026), cho phép bạn **định nghĩa agent qua API và để Anthropic host toàn bộ tool loop, state, và execution**. Không cần tự chạy harness trên server của mình.

Endpoint: `/v1/agents/...` (Claude API).

Về cơ bản: Anthropic biến Claude Code harness thành **một service API** mà ứng dụng của bạn gọi vào.

## Vị trí trong hệ sinh thái

```
┌─────────────────────────────────────────────┐
│  3 cách dùng Claude cho agentic workflow    │
├─────────────────────────────────────────────┤
│                                             │
│  1. Claude Code CLI                         │
│     └─ chạy local, interactive, dev-focus   │
│                                             │
│  2. Claude Agent SDK                        │
│     └─ tự host trong code Python/TS         │
│                                             │
│  3. Managed Agents  ← file này              │
│     └─ Anthropic host, gọi qua API          │
│                                             │
└─────────────────────────────────────────────┘
```

## Khác biệt với các lựa chọn khác

|  | Claude Code CLI | Agent SDK | Managed Agents |
|---|---|---|---|
| **Host** | Máy user | Code bạn | Anthropic |
| **State lưu ở** | Local disk | Code bạn quản lý | Anthropic cloud |
| **Config qua** | `.claude/` files | Python/TS code | REST API |
| **Tool execution** | Local process | Code bạn | Anthropic runtime |
| **Scaling** | 1 user | Bạn tự scale | Auto-scale |
| **Tool set** | Full + MCP | Full + MCP | Subset hosted |
| **Customization** | Rất cao | Rất cao | Trung bình |
| **Latency** | Local fast | Tùy server | Thêm 1 hop |
| **Cost model** | Token usage | Token + infra | Token + per-run fee |
| **Best for** | Dev workflow | Custom app | Simple integration, production agents |

## Khi nào chọn Managed?

### ✅ Dùng Managed khi
- Cần chạy agent như **service** cho app (chatbot, automation)
- Không muốn quản lý infra (server, state store, retry logic)
- Muốn **scale tự động** với traffic
- Cần **Anthropic-managed tools** (hosted code interpreter, web browse)
- Team không có DevOps bandwidth
- Compliance: muốn Anthropic handle data residency, auditing

### ❌ Không dùng Managed khi
- Cần custom tool phức tạp (MCP local, filesystem nhà bạn)
- Cần control chi tiết prompt/system prompt
- Workload dev-time (dùng Claude Code CLI)
- Không muốn vendor lock-in
- Cost-sensitive (Agent SDK thường rẻ hơn với volume lớn)

## Kiến trúc

```mermaid
flowchart LR
    APP[📱 Your App] -->|POST /v1/agents/runs| ANT[☁️ Anthropic API]
    
    subgraph ANT["Anthropic cloud"]
        RT[Agent Runtime]
        ST[(State store)]
        TL[Tool executor<br/>hosted tools]
        MOD[🧠 Claude 4.6]
        RT --> ST
        RT --> TL
        RT --> MOD
    end
    
    ANT -->|events/stream| APP
    TL -.custom tool via webhook.-> APP
    
    style ANT fill:#fff4e0
    style APP fill:#e0f2ff
```

## API cơ bản

### Tạo agent
```http
POST https://api.anthropic.com/v1/agents
Content-Type: application/json
x-api-key: sk-ant-...

{
  "name": "customer-support-bot",
  "model": "claude-sonnet-4-6",
  "system_prompt": "You are a support agent for AcmeCorp...",
  "tools": [
    { "type": "web_search" },
    { "type": "code_execution" },
    {
      "type": "custom",
      "name": "lookup_order",
      "description": "Look up order by ID",
      "input_schema": { ... },
      "executor": {
        "type": "webhook",
        "url": "https://api.acme.com/claude-tools/lookup-order",
        "auth": { "type": "bearer", "token_env": "ACME_TOKEN" }
      }
    }
  ],
  "memory": { "enabled": true, "scope": "per_user" }
}
```

Trả về `agent_id`.

### Run agent
```http
POST https://api.anthropic.com/v1/agents/{agent_id}/runs

{
  "input": "Where is my order #12345?",
  "user_id": "user_abc123",
  "stream": true
}
```

### Stream events
```
event: run.started
data: {"run_id": "run_xyz"}

event: text.delta
data: {"text": "Let me check..."}

event: tool.invoked
data: {"tool": "lookup_order", "args": {"order_id": "12345"}}

event: tool.result
data: {"result": {...}}

event: text.delta
data: {"text": "Your order shipped yesterday..."}

event: run.completed
data: {"output": "...", "usage": {...}}
```

### List runs
```http
GET /v1/agents/{agent_id}/runs?user_id=user_abc123
```

### Retrieve run
```http
GET /v1/agents/{agent_id}/runs/{run_id}
```

## Hosted tools (Anthropic-managed)

Managed Agents cung cấp các tool chạy trên infra Anthropic — không cần bạn implement:

| Tool | Mô tả |
|---|---|
| `web_search` | Search web, sandboxed |
| `web_fetch` | Fetch URL với timeout, cache |
| `code_execution` | Python sandboxed (pandas, numpy, matplotlib) |
| `file_io` | Virtual filesystem per run/user |
| `computer_use` | Screenshot + click (preview) |
| `image_generation` | Tích hợp với image model |

Bạn chỉ cần **enable** trong agent config, không lo sandbox/scale.

## Custom tools via webhook

Với tool riêng của bạn, Managed Agents gọi **webhook**:

```json
{
  "type": "custom",
  "name": "check_inventory",
  "description": "Check product stock",
  "input_schema": { ... },
  "executor": {
    "type": "webhook",
    "url": "https://your-api.com/tools/check-inventory",
    "auth": { "type": "bearer", "token_env": "MY_TOKEN" },
    "timeout_ms": 5000
  }
}
```

Khi Claude gọi tool, Anthropic POST tới URL với payload, nhận response, đưa vào conversation.

Lưu ý:
- Webhook phải có **authentication** (Anthropic provide HMAC signature để verify)
- **Rate limit** webhook side
- **Idempotency key** để handle retry

## Memory

Managed Agents hỗ trợ built-in memory với scope:

- `none` — stateless, mỗi run độc lập
- `per_session` — nhớ trong 1 conversation
- `per_user` — nhớ xuyên conversation cho 1 user
- `global` — shared (hiếm dùng, có rủi ro)

Anthropic tự quản lý file/state cho memory — bạn không cần store riêng.

```json
{
  "memory": {
    "enabled": true,
    "scope": "per_user",
    "retention_days": 30,
    "encryption": "at_rest"
  }
}
```

## Authentication cho end user

Nếu agent của bạn serve nhiều user (multi-tenant), cần pass user identity:

```json
{
  "input": "...",
  "user_id": "user_abc123",
  "user_metadata": {
    "tier": "premium",
    "language": "vi"
  }
}
```

User memory + rate limit + audit được tách riêng per user.

## Permissions & safety

Managed Agents runtime enforce:
- Tool whitelist per agent
- Max turns per run
- Max token per run
- Timeout per tool call
- Domain whitelist cho web_fetch
- Content filtering (Anthropic defaults + custom rules)

Config:
```json
{
  "limits": {
    "max_turns": 20,
    "max_tokens_per_run": 50000,
    "max_duration_seconds": 300
  },
  "safety": {
    "content_filter": "standard",
    "pii_redaction": true
  }
}
```

## Observability

Managed Agents cung cấp dashboard tại console.anthropic.com:
- Run list với filter
- Run detail (full transcript, tool calls, cost)
- Metrics (success rate, latency, cost/run)
- Error log
- User-level analytics

Hoặc pull qua API:
```http
GET /v1/agents/{id}/runs?status=failed&from=...&to=...
GET /v1/agents/{id}/metrics
```

## Pricing model

Managed Agents tính phí:
1. **Token usage** — giống API call thường
2. **Hosted tool usage** — ví dụ code_execution tính theo CPU/memory
3. **Storage** — memory state, run history
4. **Per-run fee** — small fixed fee để cover runtime

Tùy model + config, 1 run ~ 1.5-3× raw token cost.

Trade-off: đắt hơn raw API, rẻ hơn tự host + DevOps.

## Integration patterns

### Pattern 1: Chatbot trong app web

```typescript
// Backend endpoint
app.post('/api/chat', async (req, res) => {
  const stream = anthropic.agents.runs.stream({
    agent_id: 'agent_support_bot',
    input: req.body.message,
    user_id: req.user.id,
  })
  
  for await (const event of stream) {
    res.write(`data: ${JSON.stringify(event)}\n\n`)
  }
  res.end()
})
```

Frontend dùng EventSource để stream.

### Pattern 2: Email/ticket triage

```python
def handle_ticket(ticket):
    run = anthropic.agents.runs.create(
        agent_id="agent_triage",
        input=ticket.body,
        user_id=ticket.customer_id,
    )
    if run.output.classification == "urgent":
        escalate(ticket)
    else:
        send_automated_reply(ticket, run.output.reply)
```

### Pattern 3: Background batch processing

```python
for doc in documents:
    run = anthropic.agents.runs.create(
        agent_id="agent_summarizer",
        input=doc.content,
    )
    doc.summary = run.output
    doc.save()
```

### Pattern 4: Slack bot

```python
@slack.event("message")
def handle(event):
    run = anthropic.agents.runs.create(
        agent_id="agent_slack_helper",
        input=event.text,
        user_id=event.user,
    )
    slack.send(event.channel, run.output)
```

## Managed Agents vs Assistants API (OpenAI)

Khái niệm tương đương với **OpenAI Assistants API** (launched 2023). Cả 2 cung cấp:
- Persistent agent definition
- Hosted tool execution
- Stateful threads
- File handling

Khác biệt:
- Anthropic có extended thinking, longer context
- OpenAI có GPT-4.5/o3 mix
- API shape khác nhau (không drop-in replacement)

Nhiều team dùng cả 2, abstract qua library (LiteLLM, LangChain).

## Limits hiện tại (2026-04)

- Max agents per org: 1000
- Max runs per agent per day: tùy tier
- Webhook response size: 256KB
- Webhook timeout: 30s
- Memory per user: 100MB
- Run max duration: 600s
- Tool count per agent: 64

Số cụ thể theo plan + thay đổi — check docs official.

## Roadmap (theo Anthropic public statement)

- **Agent Teams via API** (2026-Q3 dự kiến) — multiple agent coordinate qua managed runtime
- **Marketplace hosted agents** — use agent do người khác publish
- **Fine-tune per org** — custom behavior
- **Hybrid mode** — mix hosted + local tools

## Tương lai: Claude Code + Managed

Hiện tại 3 lựa chọn tách biệt. Dự đoán: Claude Code CLI sẽ **support managed agents** như một MCP-like provider — config agent trong `.claude/agents/<name>.md` với flag `managed: true`, runtime đẩy execution lên Anthropic.

Khi đó, dev workflow local và production deployment có thể **share 1 agent definition**.

## Tài nguyên

- docs.claude.com/en/agents/managed
- API reference: docs.claude.com/en/api/agents
- Examples: github.com/anthropics/anthropic-cookbook/tree/main/managed-agents

## Takeaways

1. **Managed Agents** = Anthropic host toàn bộ agent runtime, bạn chỉ gọi API
2. Khác Claude Code (dev) và SDK (self-host) — dùng cho **production service**
3. Hosted tools (web, code exec, file IO) built-in, khỏi lo sandbox
4. Custom tool qua webhook với HMAC auth
5. Built-in memory, observability, safety guard
6. Đắt hơn raw API nhưng rẻ hơn tự build + maintain
7. Tốt nhất cho: chatbot, triage bot, batch processing, Slack/Discord bots
8. Chưa tốt cho: dev workflow (dùng CLI), custom-everything (dùng SDK)

---
**Tiếp theo:** [Prompt caching →](./prompt-caching.md)
