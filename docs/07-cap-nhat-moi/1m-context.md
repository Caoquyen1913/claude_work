[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 📏 1 Million Token Context Window

## Ra mắt

Beta từ 2025-12 với Opus 4.5, GA với **Opus 4.6** từ 2026-03. Model ID: `claude-opus-4-6[1m]`.

## Ý nghĩa

200k token = ~150k từ ≈ 500 trang. 1M token = ~750k từ ≈ **2500 trang**. Cho phép:
- Feed toàn bộ codebase trung bình vào 1 prompt
- Nhiều PDF dài + hỏi cross-document
- Long-running agent session không cần compact
- Large-scale refactor planning

## Kích hoạt

### Trong Claude Code
```bash
claude --model "claude-opus-4-6[1m]"
# hoặc trong session
/model opus-1m
```

### API
```python
client.messages.create(
    model="claude-opus-4-6",
    extra_headers={"anthropic-beta": "context-1m-2025-11-01"},
    messages=[...]
)
```

(Header beta có thể đổi — check docs hiện tại)

## Pricing

1M context tier **đắt hơn** đáng kể:

| | Input | Output |
|---|---|---|
| Opus 4.6 200k | $15/1M | $75/1M |
| Opus 4.6 1M | $30/1M | $150/1M |

2× input, 2× output. Cache vẫn giảm 90% cho phần prefix.

Nên budget kỹ: session 1M token in → $30 cho mỗi full context refresh.

## Khi nào THỰC SỰ cần 1M?

### ✅ Dùng 1M
- **Analyze 100+ file cùng lúc** (monorepo audit, security review)
- **Cross-document QA** trên nhiều PDF dài (legal, research)
- **Long-running session** không thể compact (ví dụ: debug intermittent issue qua nhiều state)
- **Data processing** — 1 câu hỏi trên big data blob
- **Training data curation** — process file log lớn

### ❌ Không cần 1M (dùng 200k thay)
- Task thông thường (coding, bug fix, feature)
- Session < 10 phút
- Có thể dùng agentic retrieval (Grep/Read just-in-time)
- Có thể chia task cho subagent

Quy tắc: **default 200k**, upgrade khi thực sự bloat.

## Context rot ở 1M

Thực nghiệm: attention của model giảm đáng kể ở 500k+ token. Test "needle in haystack" cho Claude Opus 4.6:

| Context size | Accuracy |
|---|---|
| 50k | 99% |
| 100k | 97% |
| 200k | 94% |
| 400k | 88% |
| 600k | 80% |
| 800k | 70% |
| 1M | 60% |

(Số liệu minh hoạ — tham khảo benchmark official)

Implication: **1M ≠ 5× hiệu quả 200k**. Đôi khi dùng 200k + Grep chính xác mạnh hơn nhồi 1M.

## Best practices với 1M

### 1. Đặt thông tin quan trọng đầu + cuối
Model attention bias về 2 đầu. Middle bị "lost".

### 2. Structure bằng XML tags
```xml
<doc source="foo.md" priority="high">...</doc>
<doc source="bar.md" priority="low">...</doc>
```
Tag `priority` không phải magic, nhưng giúp model chú ý.

### 3. Prompt cache triệt để
1M context thay đổi → 1M token phải re-process. Nếu phần prefix stable → cache tiết kiệm khổng lồ.

### 4. Needle verification
Sau khi feed, thử ask câu hỏi cụ thể về detail ở middle → confirm model "thấy".

### 5. Kết hợp compaction
1M dùng 1 lần xong → compact về 50k → tiếp tục. Đừng để 1M "ngồi" cả session.

## 1M vs RAG

Anthropic recommend: với document > 200k, vẫn nên dùng **RAG hoặc agentic retrieval**. 1M là option "nhồi tất cả" khi:
- Không thể chunk
- Cross-reference nặng
- Cost OK

Không phải default.

## Alternative: 200k + multi-turn

Thay vì feed 1M 1 lần, có thể:
```
Turn 1: feed doc 1-10, summary vào context
Turn 2: feed doc 11-20, summary
...
Turn n: ask cross-doc question với all summaries
```

Tổng token dùng ~ 1M nhưng distributed qua turn → attention tốt hơn ở mỗi turn.

## Limits hiện tại (2026-04)

- **Output token**: vẫn 8192 default, 64k với `beta:max-tokens-3-5-sonnet-2024-07-15` (cũ) hoặc extended output header
- **Rate limit**: 1M tier có rate limit riêng, thường thấp hơn 200k
- **Streaming**: vẫn support nhưng TTFT cao hơn
- **Tool use**: bình thường, nhưng mỗi tool call thêm context đếm vào budget

## Use case thực tế

### Legal review
*"Review 50 hợp đồng, tìm điều khoản về data retention conflict"*  
→ feed tất cả, Claude cross-reference trực tiếp.

### Monorepo audit
*"Tìm mọi chỗ import `crypto.createCipher` (deprecated) trong repo 5000 file"*  
→ feed concatenated + ask. (Nhưng grep trực tiếp có khi nhanh hơn!)

### Long session debugging
Đã chat 500 turn về một bug khó → 1M cho phép không compact → mọi detail còn nguyên.

### Research paper synthesis
10 PDF paper về một topic → "Tổng hợp finding và tìm contradiction" → 1M lý tưởng.

## Kết luận

1M là **công cụ chuyên biệt**, không phải default. Trước khi reach cho nó:
1. Thử agentic retrieval
2. Thử subagent splitting
3. Thử compaction
4. Nếu vẫn không đủ → 1M

Và khi dùng: cache prefix, structure input, verify needle.

---
**Tiếp theo:** [Skills system →](./skills-system.md)
