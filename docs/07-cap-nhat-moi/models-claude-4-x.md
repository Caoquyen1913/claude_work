[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 🧠 Models — Claude 4.x

## Family tree

```
Claude 3 (2024)
  ├── Haiku 3
  ├── Sonnet 3 / 3.5 / 3.5 v2 / 3.7
  └── Opus 3 / 3.5

Claude 4 (2025-06)
  ├── Haiku 4
  ├── Sonnet 4
  └── Opus 4

Claude 4.5 (2025-11)
  ├── Haiku 4.5
  ├── Sonnet 4.5
  └── Opus 4.5

Claude 4.6 (2026-03)  ← hiện tại
  ├── Haiku 4.5 (unchanged)
  ├── Sonnet 4.6
  └── Opus 4.6  +  [1m] variant
```

## Model IDs (2026-04)

| Family | ID | Claude Code alias |
|---|---|---|
| Haiku 4.5 | `claude-haiku-4-5-20251001` | `haiku` |
| Sonnet 4.6 | `claude-sonnet-4-6` | `sonnet` (default) |
| Opus 4.6 | `claude-opus-4-6` | `opus` |
| Opus 4.6 1M | `claude-opus-4-6[1m]` | — |

## Đặc tính từng model

### Haiku 4.5
- **Siêu nhanh** — p95 latency <1s
- **Rẻ nhất**
- **200k context**
- Ideal cho: classification, simple Q&A, quick completion, watchers
- Claude Code use: fast mode, lightweight tool use

### Sonnet 4.6
- **Cân bằng** — nhanh, chất lượng cao, giá vừa
- **200k context**
- Ideal cho: coding agent hàng ngày, tool use phức tạp
- **Default của Claude Code**
- Hầu hết user không cần rời khỏi Sonnet

### Opus 4.6
- **Mạnh nhất** — reasoning + tool use + creative
- **200k context** (default) hoặc **1M** với tier `[1m]`
- Chậm và đắt hơn Sonnet ~3-5×
- Ideal cho: task phức tạp, planning, architectural decision, bug khó, creative write
- Trong Claude Code: `/model opus` hoặc cho plan-phase

### Opus 4.6 [1M]
- Tier riêng với 1 triệu token context
- Pricing cao hơn 2-3× Opus thường
- Dùng khi: analyze massive codebase, long multi-PDF session, context không compact được

## Performance benchmarks (official)

Theo Anthropic public results (2026-03):

| Benchmark | Haiku 4.5 | Sonnet 4.6 | Opus 4.6 |
|---|---|---|---|
| SWE-bench Verified | 52% | 67% | 73% |
| MMLU Pro | 79% | 86% | 90% |
| HumanEval | 88% | 94% | 96% |
| GPQA Diamond | 52% | 65% | 72% |
| MATH | 81% | 90% | 94% |

(Số liệu minh họa; check official page cho bản mới nhất)

## Pricing (2026-04)

| Model | Input (per 1M tok) | Output | Cached input |
|---|---|---|---|
| Haiku 4.5 | $0.8 | $4 | $0.08 |
| Sonnet 4.6 | $3 | $15 | $0.30 |
| Opus 4.6 | $15 | $75 | $1.50 |
| Opus 4.6 1M | $30 | $150 | $3 |

Cache ephemeral (5 phút TTL) giảm 90% input cost.

## Features mới theo version

### Claude 4 (06/2025)
- **Extended thinking** — internal scratchpad trước khi output
- Improved tool use accuracy
- Better instruction following

### Claude 4.5 (11/2025)
- **Lower hallucination** cho tool arguments
- Better structured output
- Improved agentic multi-turn

### Claude 4.6 (03/2026)
- **Multi-agent coordination** (underpinning Agent Teams)
- Improved long-context coherence
- Better skill selection
- Faster streaming

## Extended thinking

Feature xuất hiện từ Claude 4. Model có "thinking budget" — nghĩ nội bộ trước khi output.

```python
response = client.messages.create(
    model="claude-opus-4-6",
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[...]
)
```

Trong Claude Code, tự động bật cho task khó. Có thể force bằng keyword "think hard" trong prompt.

## Chọn model nào?

### Decision tree

```
Task type?
├── Simple (Q&A, completion, watcher) → Haiku 4.5
├── Coding, tool use thường → Sonnet 4.6 (default)
├── Complex reasoning, architect, hard bug → Opus 4.6
└── Analyze huge codebase/docs → Opus 4.6 [1m]
```

### Cost conscious
```
Use Haiku cho subagent Explore
Use Sonnet cho main work
Use Opus cho Plan subagent
```

### Claude Code shortcut
```bash
/model haiku      # fast mode
/model sonnet     # default
/model opus       # heavy
/model opus-1m    # huge context
```

## So sánh với OpenAI/Google

(So với o1/o3, GPT-4.5, Gemini 2.5 — thời điểm 2026-04)

Claude 4.6 thường win ở:
- Multi-turn tool use
- Instruction following rigorous
- Code editing không phá code xung quanh
- Extended context

Ngang hoặc thua ở:
- Pure math benchmark (o3 vẫn mạnh)
- Vision (Gemini 2.5 tốt hơn ở vài task)
- Video understanding (Gemini)

Claude Code đặc biệt benefit từ "tool use accuracy" — điểm Claude dẫn đầu.

## Fast mode

`/fast` trong Claude Code → output streaming tốc độ cao hơn. KHÔNG đổi model — vẫn cùng model, nhưng ưu tiên latency.

## Khi nào upgrade?

Anthropic thường release model mới mỗi ~4 tháng. Claude Code auto prompt update khi có bản mới. Feature mới đôi khi chỉ work với version mới nhất.

---
**Tiếp theo:** [1M context →](./1m-context.md)
