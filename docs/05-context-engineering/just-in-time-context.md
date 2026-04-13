[← Docs](../README.md) / [Context Eng](./README.md)

# ⚡ Just-in-Time Context (JIT)

## Ý tưởng

Thay vì **preload** mọi thứ có thể cần ("phòng hờ"), chỉ **load khi thật sự cần** — giống JIT compilation trong máy ảo.

> "Load context lazily. The model knows what it needs better than you do."  
> — Anthropic engineering blog, 2025

## Vì sao không preload?

Ta hay muốn "cho model biết tất cả để nó khỏi nhầm":
- Toàn bộ file CLAUDE.md (5000 từ)
- Tất cả tool descriptions
- Long system prompt
- Full codebase summary
- Toàn bộ wiki dự án

Hậu quả:
- Context 50k+ ngay trước khi task bắt đầu
- Model chìm trong noise
- Cost tăng
- Latency tăng
- Cache hit giảm (mỗi thay đổi nhỏ invalidate cache)

## JIT principle trong Claude Code

### 1. Deferred tool schemas
Tools MCP không nạp ngay. Chỉ tên xuất hiện trong `<system-reminder>`:

```
Deferred tools: WebFetch, WebSearch, mcp__github__*, ...
```

Claude cần dùng → gọi `ToolSearch`:
```
ToolSearch(query="select:WebSearch")
```

Schema của WebSearch được load → tool callable. Các tool khác vẫn deferred.

### 2. Lazy skill invocation
Skills không auto-load toàn bộ. Mỗi skill có description + trigger. Claude quyết định nạp khi task match.

### 3. File-based memory
`MEMORY.md` = index nhẹ (~2000 token). Detail memory = file riêng, load bằng reference:

```
Memory index:
- [user_role](user_role.md)
- [testing_pref](feedback_testing.md)
...
```

Claude Read file cụ thể khi cần.

### 4. Subagent spawning
Task phụ → subagent → context chính không phình.

### 5. `@file` tag
User tag file → Claude Read just-in-time, không preload.

## Ví dụ cụ thể

### Bad: preload
```
Prompt: "Bạn có thông tin sau về dự án..."
[Paste 50 file docs, 20k token]

User: "version trong package.json?"
→ model tốn 20k context cho 1 câu trả lời.
```

### Good: JIT
```
Prompt: "Bạn là assistant. Có tool Read, Grep, Bash."

User: "version trong package.json?"
→ Claude: Read("package.json") → trả "1.2.3"
Total context: ~2k.
```

## Implementation pattern

Nếu bạn tự build agent:

```python
# Tool schema cho "tài liệu"
def get_doc(name: str) -> str:
    """Read a document from the docs folder by name."""
    return open(f"docs/{name}.md").read()

# Thay vì preload mọi doc vào prompt
agent = Agent(
    system="Bạn có tool get_doc. Docs available: api, auth, schema, deploy.",
    tools=[get_doc, ...]
)
```

Claude chỉ gọi `get_doc("auth")` khi câu hỏi về auth.

## JIT cho long document

Khi xử lý document dài (1000 trang PDF):

### Bad
```
Paste toàn bộ PDF vào context (1M token, $$)
```

### Good
```
1. Split PDF thành chapters
2. Tạo index: "Chương 1: ..., Chương 2: ..."
3. Claude có tool read_chapter(n)
4. Claude đọc index → quyết định chapter nào cần → gọi tool
```

Tiết kiệm 90% token cho câu hỏi chỉ cần 1-2 chapter.

## JIT cho tool use

Cùng logic áp cho tool:

### Bad
```
System prompt: [50 tool schemas, 15k token]
```

### Good
```
System prompt: Core tools (Read, Bash, Grep, ...) + "others available via ToolSearch"
```

Claude Code dùng approach này.

## Trade-offs

### Pros
- Context nhẹ → model focus tốt
- Cache hit cao (prefix ổn định)
- Cost thấp
- Scale được tốt hơn

### Cons
- Thêm round-trip (tool call để load)
- Claude phải biết "nên load gì" — cần description tốt
- Debug khó hơn (không biết trước context sẽ ra sao)

## Khi KHÔNG nên JIT

- Task nhỏ, 1 shot (overhead > saving)
- Info luôn cần (config, user profile) — cứ preload
- Latency critical (mỗi tool call thêm 1-2 giây)

## Best practices

1. **Default là JIT**. Preload chỉ khi có lý do mạnh.
2. **Tool description rõ "when to use"** — Claude cần hint routing.
3. **Index file nhẹ** luôn có sẵn để Claude biết gì tồn tại.
4. **Cache prefix stable** — đừng đẩy dynamic content vào đầu.
5. **Monitor**: khi nào Claude retry nhiều tool → có thể thiếu hint.

## Relationship với các concept khác

- **Agentic retrieval** = JIT cho docs
- **Subagent** = JIT cho scope (push nặng ra ngoài)
- **Skills** = JIT cho domain knowledge
- **MCP deferred tools** = JIT cho tool schemas
- **Memory file-based** = JIT cho long-term knowledge

Tất cả đều biểu hiện của 1 nguyên tắc: **defer, don't preload**.

---
**Tiếp theo:** [Memory & state →](./memory-va-state.md)
