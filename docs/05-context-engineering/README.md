[← Docs](../README.md)

# 🧭 05. Context Engineering

> *"Context engineering is the natural progression of prompt engineering. If prompt engineering is the art of finding the right words, context engineering is the art of configuring what the model sees."*  
> — Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), 2025

## Context engineering là gì?

Là khoa học **quản lý toàn bộ token mà LLM "nhìn thấy"** tại mỗi lần gọi: system prompt, tool schemas, message history, retrieved documents, memory, runtime state.

Tất cả những thứ đó cạnh tranh cùng 1 tài nguyên hữu hạn — **context window** (200k hoặc 1M token). Context engineering là nghệ thuật chọn lọc: đưa vào đúng thứ model cần, bỏ đi phần không cần, tổ chức lại để model "chú ý" đúng chỗ.

## Vì sao xuất hiện?

- **Agent chạy nhiều turn** → history tích tụ nhanh
- **Tool có schema dài** → ăn context trước cả khi bắt đầu
- **Context rot** — càng nhiều token, attention của model càng suy giảm (không tuyến tính)
- **RAG naive** — retrieve quá nhiều → noise ăn tín hiệu
- **Cost** — token càng nhiều, càng đắt

Prompt engineering giải quyết "viết gì trong prompt". Context engineering giải quyết "toàn bộ gói thông tin đến model nên trông thế nào".

## Các thành phần cạnh tranh context

```
┌──────────────────────────────────────────┐
│  Context Window (200k–1M token)          │
├──────────────────────────────────────────┤
│  ▓▓▓▓▓  System prompt                    │
│  ▓▓▓▓   Tool schemas                     │
│  ▓▓▓    CLAUDE.md / memory index         │
│  ▓▓     Skills loaded                    │
│  ▓▓▓▓▓▓▓▓▓ Message history (grows)       │
│  ▓▓▓▓   Tool results (can explode)       │
│  ▓▓     Retrieved docs (RAG)             │
│  ▓      Current user prompt              │
│  ░░░░░  Reserved for model output        │
└──────────────────────────────────────────┘
```

Mỗi "▓" ăn khả năng model attention vào phần khác.

## Nguyên tắc cốt lõi (Anthropic)

1. **Iterative curation** — context update mỗi turn, không static
2. **Just-in-time retrieval** — nạp khi cần, không preload
3. **Agentic search** > passive RAG — model chủ động tìm
4. **Compaction** — tóm tắt cũ, giữ mới
5. **Sub-agent isolation** — push việc nặng ra subagent, giữ context chính sạch
6. **File-based memory** — persistent ngoài context, load by reference

## Mục lục

| File | Mô tả |
|---|---|
| [context-window.md](./context-window.md) | Context window là gì, giới hạn, attention degradation |
| [quan-ly-context.md](./quan-ly-context.md) | Compaction, pruning, summarization |
| [retrieval-rag.md](./retrieval-rag.md) | RAG traditional, limitations |
| [just-in-time-context.md](./just-in-time-context.md) | Anthropic's approach |
| [memory-va-state.md](./memory-va-state.md) | Cross-session memory |
| [sub-agent-context.md](./sub-agent-context.md) | Subagent để isolate |

---
**Bắt đầu:** [Context window →](./context-window.md)
