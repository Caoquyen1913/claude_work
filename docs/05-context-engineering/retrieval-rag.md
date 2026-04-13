[← Docs](../README.md) / [Context Eng](./README.md)

# 🔎 Retrieval & RAG

## RAG là gì?

**Retrieval-Augmented Generation**: khi gặp câu hỏi, hệ thống **retrieve** document liên quan từ một store (vector DB, search engine), chèn chúng vào context, rồi cho model **generate** answer.

```
User question
    │
    ▼
┌─────────────────────┐
│ Embed question      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Vector DB search    │ → top-k docs
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Build prompt:       │
│  system + docs +    │
│  question           │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ LLM generate        │
└──────────┬──────────┘
           │
           ▼
        Answer
```

## RAG stack truyền thống

| Layer | Tech phổ biến |
|---|---|
| Embedding | OpenAI ada, Cohere, BGE, Voyage |
| Vector DB | Pinecone, Weaviate, Qdrant, pgvector |
| Chunking | LangChain, LlamaIndex, tự viết |
| Reranker | Cohere rerank, BGE reranker |
| Orchestrator | LangChain, LlamaIndex, custom |

## Vấn đề của RAG naive

Anthropic's 2025 blog nêu nhiều vấn đề:

### 1. Chunking mất cấu trúc
Chia file theo 500 token → split câu, mất reference.

### 2. Embedding hiểu ngữ nghĩa không hoàn hảo
Câu hỏi "lỗi auth" và doc "xử lý xác thực" embedding khác xa → miss.

### 3. Top-k cố định
k=5 có khi thừa, có khi thiếu.

### 4. Irrelevant docs = noise
Retrieve dở đưa doc sai vào context → model confused.

### 5. Stale index
Code update nhưng vector index chưa reindex → retrieve outdated.

### 6. Context waste
Preload 5 docs × 2000 token = 10k token cho mọi câu hỏi, dù 4 trong 5 doc không cần.

## Anthropic's take: Agentic retrieval

Thay vì retrieve-then-generate, để **agent tự retrieve khi cần**:

```
User question
    │
    ▼
┌─────────────────────┐
│ Claude decides:     │
│ "need info X?"      │
└──────────┬──────────┘
           │ yes
           ▼
┌─────────────────────┐
│ Call Grep/Read/     │
│ search tool         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Digest result       │
│ → decide next       │
└──────────┬──────────┘
           │ enough?
           ▼
        Answer
```

**Ưu điểm:**
- Chỉ load khi cần → tiết kiệm context
- Follow-up tự nhiên (Claude tự search sâu hơn)
- Không phụ thuộc embedding quality
- Transparent: thấy rõ Claude xem file nào

**Nhược điểm:**
- Chậm hơn (nhiều round trip)
- Tốn tool call
- Cần tool set tốt (Grep, Read…) — Claude Code có sẵn

## Agentic retrieval trong Claude Code

Claude Code **không có vector DB built-in**. Nó dùng:
- **Grep** (ripgrep) — full-text search codebase
- **Glob** — tìm file theo pattern
- **Read** — load nội dung khi cần
- **Subagent (Explore)** — tách research ra task con

Với codebase, agentic search thường **đánh bại** RAG vector:
- Code có syntax → regex/grep match tốt
- Cấu trúc thư mục đã là một "index" ngữ nghĩa
- Tên biến/hàm gần như tự-index

## Khi nào RAG vẫn tốt?

- **Document corpus lớn, không phải code**: 100k PDF tài liệu pháp lý → vector search vẫn giúp
- **Câu hỏi semantic thật sự**: "tìm case về hợp đồng thương mại tranh chấp liên quan import" — keyword search khó, embedding tốt
- **Long-tail search** mà grep không với được

## Hybrid approach

Claude Code 2026 + MCP **Exa** / **Context7**:
- Exa: semantic web search
- Context7: docs thư viện theo version

Dùng cho phần "kiến thức ngoài codebase":
```
> tìm cách tối ưu prisma query cho relation count, theo docs mới nhất
```
→ Claude gọi `mcp__context7__get_docs(library="prisma", topic="relation-count")`.

Phần trong codebase → vẫn agentic Grep/Read.

## Patterns đáng dùng

### 1. Retrieve → summarize → store
```
1. Agent Grep → N files
2. Subagent summarize → 500 word summary
3. Main agent dùng summary, không raw file
```
Giảm context 20×.

### 2. Retrieve on-demand
Không preload. Claude gọi khi nghĩ cần:
```
Nếu thiếu info, gọi tool search_docs trước khi answer.
```

### 3. Reranking trong model
Cho 10 kết quả, bảo Claude pick 3 liên quan nhất:
```
<results>
[1] doc...
[2] doc...
...
</results>

Chọn 3 kết quả liên quan nhất đến câu hỏi, ignore phần khác.
```

### 4. Caching retrieval
Nếu nhiều query hit cùng doc → cache result ở harness level, không gọi lại.

## MCP servers cho retrieval

- **Context7** — package docs
- **Exa** — semantic web
- **Firecrawl** — crawl + convert
- **Pinecone/Weaviate MCP** — nếu có vector DB thực
- **Postgres MCP** — query metadata

## So sánh

| Approach | Tốc độ | Chất lượng | Context efficient | Code-friendly |
|---|---|---|---|---|
| RAG naive | Nhanh | Trung | ❌ (preload) | Trung |
| Agentic search | Chậm hơn | Cao | ✅ | ✅ |
| Hybrid | Trung | Cao | ✅ | ✅ |

Với Claude Code: agentic là default, hybrid khi cần knowledge ngoài code.

---
**Tiếp theo:** [Just-in-time context →](./just-in-time-context.md)
