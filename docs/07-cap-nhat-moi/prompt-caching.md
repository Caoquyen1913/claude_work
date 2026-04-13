[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 💰 Prompt Caching

Prompt caching là tính năng giảm cost đáng kể cho API calls có prefix lặp lại.

## Ý tưởng

Mỗi API call, Anthropic phải process toàn bộ prompt từ đầu. Với system prompt 5000 token + tool schemas 3000 token + CLAUDE.md 2000 token = 10000 token **bị process mỗi call**, dù content giống hệt lần trước.

Prompt caching: Anthropic **cache** phần prefix này ở server side. Lần sau gọi với same prefix → đọc từ cache thay vì reprocess.

- **Cached input tokens**: $0.1× original
- **Write cache**: $1.25× original (one-time)
- **Read cache**: $0.1× original

Tiết kiệm ~90% cho prefix tĩnh.

## Timeline

- **2024**: launched beta, 5-min TTL ephemeral cache
- **2025**: GA, nhiều cache breakpoint (max 4)
- **2025-Q3**: extended TTL options (1h beta)
- **2026-Q1**: stable extended TTL (1 hour), more granular control

## Cách dùng — API

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-6",
    system=[
        {
            "type": "text",
            "text": "Bạn là một coding assistant...(long)",
            "cache_control": {"type": "ephemeral"}
        }
    ],
    tools=[...],  # tools auto-cached với system
    messages=[
        {"role": "user", "content": "Fix bug trong file X"}
    ]
)

print(response.usage.cache_creation_input_tokens)  # tokens written to cache
print(response.usage.cache_read_input_tokens)      # tokens read from cache
```

## Cache breakpoints

Bạn có thể đặt cache_control ở nhiều điểm:

```python
messages=[
    {
        "role": "user", 
        "content": [
            {
                "type": "text",
                "text": "Long document here...",
                "cache_control": {"type": "ephemeral"}
            },
            {
                "type": "text",
                "text": "Current question"
            }
        ]
    }
]
```

Max 4 cache breakpoints per request. Các breakpoint trước (theo thứ tự trong request) có thể cache.

## TTL options

### Ephemeral (default)
- **5 phút** TTL
- Phù hợp: cùng conversation, multi-turn
- Không phù hợp: session riêng, cách nhau lâu

### Extended (1 hour)
- Phù hợp: batch processing, test run nhiều lần
- **Cost write** cao hơn (~2×) nhưng TTL dài
- Bật:
```python
"cache_control": {"type": "ephemeral", "ttl": "1h"}
```

## Cache invalidation

Cache invalidates khi:
- TTL hết
- Content prefix thay đổi (even 1 character)
- Model version đổi
- Tool schema đổi

## Claude Code tự bật

Trong Claude Code, caching **tự động** cho:
- System prompt
- Tool schemas
- CLAUDE.md
- Memory index (MEMORY.md)

User không cần config. Xem mức tiết kiệm qua `/cost`:
```
Session cost: $0.42
  - Input (cached): $0.05 (90% saved)
  - Input (fresh): $0.12
  - Output: $0.25
```

## Best practices

### 1. Cache stable prefix
Đặt thứ không đổi lên **đầu**:
```
[System prompt]        ← stable, cache
[Tool schemas]         ← stable, cache
[Long docs]            ← stable, cache
─── cache breakpoint ───
[Message history]      ← grows, not cached
[Current user input]   ← fresh
```

### 2. Đừng nhét dynamic vào cache zone
```
system: "Current time: 2026-04-12 10:35:42"  ← invalidates every call
```
Dynamic thông tin → để vào message, không system.

### 3. Cache tool schemas khi nhiều tool
Tools ăn token nhanh. Cache giảm rõ rệt.

### 4. Extended TTL cho batch
Nếu chạy 100 request trong 30 phút với same prefix:
- Ephemeral: cache miss sau 5 phút
- Extended 1h: hit toàn bộ → save more

### 5. Batch API + cache
Anthropic batch API giảm 50% cost. Kết hợp với cache → tiết kiệm khổng lồ cho workload lớn.

## Observability

```python
response.usage
# {
#   "input_tokens": 1500,               # không cache
#   "cache_creation_input_tokens": 0,   # cache write
#   "cache_read_input_tokens": 8000,    # cache hit
#   "output_tokens": 400
# }
```

Tính cost:
```
cost = (
    input_tokens * $3 +
    cache_creation * $3.75 +  # 1.25×
    cache_read * $0.3 +       # 0.1×
    output_tokens * $15
) / 1_000_000
```

## Khi cache không giúp

- **Prefix không lặp lại** (mỗi call khác nhau hoàn toàn)
- **Very short prefix** (<1024 token, min để cache)
- **Session chỉ 1-2 call**

## Minimum cache size

Để cache kích hoạt, prefix phải ≥ 1024 token (Sonnet/Opus) hoặc 2048 (Haiku).

## Multi-level cache

Đặt breakpoint nhiều tầng:

```python
system=[
    {"type": "text", "text": "...stable..."},  # level 1
    {"type": "text", "text": "...stable...", "cache_control": {"type": "ephemeral"}},
    {"type": "text", "text": "...stable..."},
    {"type": "text", "text": "...stable...", "cache_control": {"type": "ephemeral"}},
]
```

Nếu chỉ thay đổi part 3-4 → cache hit part 1-2.

## Implication cho harness design

Nếu bạn xây harness:
- **Đặt cache zone rõ ràng** — system + tool schemas + long docs ở đầu
- **Đừng rotate system prompt mỗi session** — cache miss
- **Đừng mix dynamic/static** trong cùng text block
- **Monitor cache hit rate** qua `usage`

## Pricing thực tế ảnh hưởng

Ví dụ: 1000 session/day, mỗi session 20 turn.

### Không cache
- 20k token input × 20 turn × $3 = $1.2/session
- 1000 sessions = **$1200/day**

### Với cache 90% hit
- First turn: 20k × $3 + 20k × $3.75 × 0.25 = ~$0.06
- Turn 2-20: 20k × $0.3 + 1k fresh × $3 = ~$0.009/turn × 19 = $0.17
- Total: $0.23/session
- 1000 sessions = **$230/day**

**Giảm 80%.** Prompt caching là feature tiết kiệm rõ nhất.

## Kết luận

Prompt caching không phải "nice-to-have" — với agent workload thực tế, nó là **yếu tố quyết định** viability về cost. Claude Code bật mặc định, SDK bật khuyến khích, mọi ứng dụng production nên dùng.

---

**Hoàn thành 07 Cập nhật mới!**  
**Hoàn thành toàn bộ bộ tài liệu.**

Quay về: [📚 Mục lục chính →](../README.md)
