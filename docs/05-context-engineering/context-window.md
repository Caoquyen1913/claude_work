[← Docs](../README.md) / [Context Eng](./README.md)

# 🪟 Context Window

## Định nghĩa

**Context window** = số token tối đa model có thể nhận **đầu vào + đầu ra** trong một lần gọi.

Đối với Claude:
- **Claude 3 Opus/Sonnet/Haiku**: 200k token
- **Claude 4.x (Opus/Sonnet/Haiku)**: 200k token mặc định
- **Claude Opus 4.6 [1m]**: **1 triệu token** (extended context, tính phí cao hơn)

1 token ≈ 0.75 từ tiếng Anh ≈ 0.5-1 ký tự tiếng Việt (tokenizer của Claude). 200k token ≈ 150k từ ≈ quyển sách 500 trang.

## 1M context — khi nào thực sự cần?

1M token nghe to, nhưng hầu như luôn **quá mức** cho task thực tế. Dùng khi:
- Phải feed nhiều PDF dài
- Analyze toàn bộ codebase hàng ngàn file
- Long-running session không tiện compact

Nhược điểm:
- **Đắt hơn đáng kể** (pricing tier khác)
- **Context rot mạnh hơn** — attention giảm rõ với context dài
- **Latency cao hơn** — TTFT chậm hơn

Anthropic recommend: dùng 200k làm default, switch 1M khi cần thật sự.

## Context rot (Attention degradation)

Không phải cứ nhét 200k token là model "nhớ" hết. Thực nghiệm cho thấy attention của model giảm theo độ dài context:

```mermaid
xychart-beta
    title "Accuracy theo context length (minh hoạ)"
    x-axis "Context tokens" [1k, 10k, 50k, 100k, 150k, 200k, 400k, 800k, 1M]
    y-axis "Accuracy %" 0 --> 100
    line [99, 98, 95, 92, 87, 82, 72, 62, 55]
```

(Đồ thị minh hoạ — không phải số liệu thực; Claude 4.x cải thiện nhiều so với Claude 3)

- **Lost in the middle** — model ít attention vào phần giữa
- **Recency bias** — cuối prompt được nhớ rõ nhất
- **Needle in haystack** test cho thấy accuracy giảm khi context dài

Claude 4.x cải thiện nhiều so với Claude 3, nhưng vẫn có xu hướng này.

## Thực tế: context effective

Số token "effective" (model thực sự attention tốt) thường < tổng context window:

| Model | Window | Effective (empirically) |
|---|---|---|
| Claude 3 Opus | 200k | ~80-100k |
| Claude 4.6 Sonnet | 200k | ~150k |
| Claude 4.6 Opus [1m] | 1M | ~300-500k |

Implication: nếu bạn đang nhét 180k token vào context, **không phải mọi thứ đều quan trọng như nhau**. Ưu tiên ngắn đầu và cuối.

## Prompt structure cho long context

Anthropic recommend:

```
[System prompt — quan trọng, cache]

[Long documents — paste ở đầu]

[Tool schemas]

[Message history]

[Retrieved docs — just-in-time]

[Current user prompt — cuối cùng]
```

Lý do: model attention mạnh vào cuối. Đặt câu hỏi thực sự ở cuối.

## Token counting

```python
from anthropic import Anthropic
client = Anthropic()

count = client.messages.count_tokens(
    model="claude-opus-4-6",
    messages=[{"role": "user", "content": "..."}]
)
print(count.input_tokens)
```

Trong Claude Code: `/cost` hiển thị token đã dùng.

## Budget

Phân bổ context cho task phức tạp:

```
Total budget: 180k (leave 20k buffer + output)

- System prompt + tools:  ~15k  (cached)
- CLAUDE.md + memory:     ~5k
- Initial context/docs:   ~30k
- Working history:        ~100k
- Buffer for growth:      ~30k
```

## Khi context đầy

Claude Code auto-handle:
1. Compact older turns (auto at ~85% full)
2. Warning cho user
3. `/compact` thủ công
4. `/clear` để reset hoàn toàn

Nếu không handle → API error "context length exceeded".

## Pricing impact

```
Input token:  $X / 1M
Output token: $3X / 1M (thường đắt hơn)
Cached input: $0.1X / 1M (rẻ hơn 10 lần)
```

1M context model: input tier đắt hơn ~2x.

**Cache là bạn của bạn**. System prompt + CLAUDE.md nếu cache → tiết kiệm khổng lồ.

## Key takeaways

1. Context window ≠ effective context
2. Đừng nhét max — quality > quantity
3. Đặt thông tin quan trọng **đầu và cuối**
4. Dùng prompt caching cho phần tĩnh
5. Monitor token với `/cost`
6. 1M chỉ dùng khi thật cần

---
**Tiếp theo:** [Quản lý context →](./quan-ly-context.md)
