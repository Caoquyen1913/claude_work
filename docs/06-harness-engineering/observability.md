[← Docs](../README.md) / [Harness Eng](./README.md)

# 👁️ Observability

"You can't improve what you can't see." — applicable cho agent cũng như phần mềm thường. Nhưng agent khó observe hơn: phi xác định, multi-turn, tool chaining, prompt thay đổi kết quả.

## 3 trụ cột observability (cổ điển)

1. **Logs** — text event rời rạc
2. **Metrics** — số đếm/đo có aggregation
3. **Traces** — chuỗi hành động có nhân-quả

LLM-agent cần **cả 3** + **prompt/response capture**.

## Những thứ đáng log trong agent

### Per API call
- Model name, version
- Input tokens, output tokens, cached tokens
- Latency (TTFT, TTL, total)
- Cost USD ước tính
- Stop reason (end_turn, max_tokens, ...)
- Prompt hash (để group)
- Response preview (hash/truncated)

### Per tool call
- Tool name
- Input args (sanitize secret)
- Output (truncated)
- Duration
- Exit code / error
- Permission decision (auto/ask/deny)

### Per turn
- User message
- Assistant message (text)
- Tools used
- Token tracked
- Cost cumulative

### Per session
- Session ID
- Start/end timestamp
- Total cost
- Total turns
- Model mix
- Final outcome (success/fail)

### Error events
- Exception type
- Stacktrace
- Context (what was tried)
- Retry count

## Claude Code observability

Claude Code log tại `~/.claude/logs/`:
```
~/.claude/logs/
├── sessions/<session-id>.jsonl    # full transcript
├── tools.log                       # tool calls
├── hooks.log                       # hook exec
└── errors.log
```

Xem bằng:
```bash
claude --log-level debug
/logs
```

Metrics:
```
/cost        # token + USD session
/stats       # turn count, tool use breakdown
```

## Distributed tracing

Multi-agent → cần trace context propagation.

Ideal:
```
trace_id: abc-123
  span: main agent turn
    span: tool Read
    span: tool Agent(explore)
      span: subagent turn 1
        span: tool Grep
        span: tool Read
      span: subagent turn 2
        ...
```

Dùng OpenTelemetry + semantic convention cho GenAI (2025+ có chuẩn `gen_ai.*` attribute).

## Prompt/Response capture

Đặc thù LLM:
- Capture **full prompt** (system + tools + history + user)
- Capture **full response** (text + tool_use block)
- Diff giữa turn để xem context evolve

**Sanitize** PII, secret trước khi store.

Tools:
- **Langfuse** — open source, tốt cho LLM tracing
- **Helicone** — proxy-based, capture mọi Anthropic/OpenAI call
- **Braintrust** — eval + trace
- **Arize Phoenix** — open source
- **LangSmith** — của LangChain

## Replay & eval

Observability tốt cho phép **replay**:
```
session.load("abc-123").replay(model="claude-opus-4-6")
```

Dùng cho:
- Debug bug intermittent
- Compare model version
- Regression test (golden dataset)

## Metrics quan trọng

| Metric | Dùng để |
|---|---|
| **Cost/session** | Budget health |
| **Tokens/turn** | Context bloat detection |
| **Tool call/turn** | Agent chệch hướng? |
| **Retry rate** | Tool quality |
| **Permission deny rate** | UX friction |
| **Turn to done** | Efficiency |
| **User cancel rate** | Quality fail |
| **Error rate by tool** | Tool nào hay fail |

## Dashboard example

```
Last 24h:
- Sessions: 342
- Avg turns: 8.4
- Avg tokens/session: 42k
- Avg cost/session: $0.31
- Cost/user/day: $2.14
- P95 latency: 4.2s

Top tools by usage:
1. Read (1820)
2. Edit (942)
3. Bash (601)
4. Grep (433)
5. Agent (211)

Error rate:
- Edit: 3.2% (string mismatch)
- Bash: 5.1% (exit != 0)
```

## Debugging strategies

### 1. "Why did agent do X?"
→ Xem system prompt + context tại thời điểm đó + response raw.

### 2. "Why did agent NOT do X?"
→ Thường vì description không đủ gợi ý, hoặc context không expose info.

### 3. "Why is context so big?"
→ Analyze turn-by-turn token usage, find bloat (tool result quá dài?).

### 4. "Why so many retries?"
→ Tool description kém, hoặc error message không actionable.

### 5. "Why wrong answer?"
→ Verify input context (có đúng file được Read?), verify few-shot, tăng CoT.

## Alerting

- **Cost spike** — alert khi > 2× baseline
- **Error rate spike** — > 10% tool errors
- **Hung session** — no tool call in 5 min
- **Infinite loop** — same tool called N times với same args

## Privacy

- Scrub email, credit card, SSN pattern từ log
- Redact file content ≠ project (home dir, /etc)
- Hash user identifier
- Retention policy (30/60/90 ngày)

## Observability không chỉ cho debug

Nó còn cho:
- **Pricing optimization** — tool nào ăn token nhiều
- **UX improvement** — chỗ user hay cancel
- **Model selection** — Opus có xứng giá 3× Sonnet cho task này?
- **Dataset curation** — log thành golden set cho eval

## Tools thực tế

| Tool | Use |
|---|---|
| Claude Code built-in logs | Debug session cụ thể |
| Langfuse | Multi-session analytics |
| Helicone | Cost tracking |
| Datadog APM (với OTel) | Enterprise |
| Honeycomb | High-cardinality trace |

## Best practices

1. **Log everything** — disk rẻ, debug đắt.
2. **Structured logs** (JSON) — queryable.
3. **Correlate** qua session_id, trace_id.
4. **Metrics + dashboards** — không chỉ log.
5. **Sanitize** before store.
6. **Alert** trên anomaly.
7. **Eval từ log** — replay test.

---
**Tiếp theo:** [Case study: Claude Code →](./case-study-claude-code.md)
