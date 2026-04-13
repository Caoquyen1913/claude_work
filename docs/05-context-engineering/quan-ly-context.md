[← Docs](../README.md) / [Context Eng](./README.md)

# 🧹 Quản lý Context — Compaction, Pruning, Summarization

## Vấn đề

Agent chạy multi-turn → history tích tụ. Sau 50 turn với tool use dày đặc, context có thể tăng từ 10k → 150k token chỉ vì **tool output**. Câu hỏi: giữ gì, bỏ gì, tóm tắt gì?

## 3 chiến lược

### 1. Compaction (Summarization)
Thay thế n turn cũ bằng 1 bản tóm tắt ngắn.

```
[System]                                    (giữ nguyên)
[Summary: turn 1-30]   ← tóm tắt           (thay thế 30 turn)
[Turn 31]                                   (giữ nguyên)
[Turn 32]                                   (giữ nguyên)
...
[Turn 50]                                   (gần nhất)
```

Cách Claude Code làm:
- Auto trigger khi context ~85% đầy
- `/compact` thủ công
- Tóm tắt được tạo bởi chính Claude (gọi self với system prompt summarizer)
- Preserve: turn gần nhất, decision quan trọng, error
- Bỏ: intermediate tool output dài

Trade-off:
- ✅ Giữ context fit
- ❌ Mất detail — có thể Claude quên path file, tên hàm
- ❌ Tốn 1 lần gọi model để summarize

### 2. Pruning (Deletion)
Xóa hẳn các turn không còn liên quan.

```
[System]
[Turn 1: explore codebase] → kept
[Turn 2: read file X]      → delete (giờ đã biết)
[Turn 3: read file Y]      → delete
[Turn 4: edit file X]      → kept
[Turn 5: test pass]        → kept
...
```

Khó hơn compaction vì cần decision logic: turn nào "không còn liên quan"?

Claude Code chưa có auto-pruning built-in (2026). Cần thực hiện bằng:
- `/clear` rồi gõ lại summary
- Subagent: đẩy research sang subagent → subagent chết → context chính sạch

### 3. Hierarchical summarization
Tóm tắt nhiều tầng:

```
Level 0: turn cuối (raw)
Level 1: summary 10 turn gần
Level 2: summary 50 turn
Level 3: summary session
```

Model attention vào level 0, nhưng nếu cần detail có thể "zoom" vào level 1-2.

Anthropic dùng approach này cho long-running agent.

## `/compact` trong Claude Code

Gõ:
```
/compact
```

Claude sẽ:
1. Tự self-call với meta-prompt: *"Tóm tắt conversation này, giữ decision quan trọng, file paths, trạng thái hiện tại"*
2. Thay thế history bằng summary
3. Giữ turn cuối (nếu đang mid-task)

Argument optional:
```
/compact giữ chi tiết về auth module
```
Hint cho summarizer bỏ gì giữ gì.

## `/clear` — hard reset

```
/clear
```

Xóa toàn bộ history. System prompt + CLAUDE.md vẫn giữ (reload). Dùng khi:
- Đổi task hoàn toàn
- Context rối, Claude lặp lỗi
- Muốn bắt đầu sạch

Lưu ý: mất history, không undo được.

## Compaction bằng hook

Hook `PreCompact`:
```json
{
  "hooks": {
    "PreCompact": [
      { "command": ".claude/hooks/archive-history.sh" }
    ]
  }
}
```

Script archive full history vào file trước khi compact → audit trail.

## Auto-compaction tuning

Claude Code có settings:
```json
{
  "autoCompact": {
    "enabled": true,
    "threshold": 0.85,
    "preserveLast": 10
  }
}
```

- `threshold`: trigger ở % context đầy
- `preserveLast`: số turn cuối luôn giữ nguyên

## Pruning manual

Với Claude Code 2026, có workflow:

```
/prune from 5 to 15
```
Xóa turn 5-15. (Experimental trong một số version.)

Hoặc gián tiếp: `/clear`, rồi user paste lại summary ngắn → "context mới" giả.

## Cost của compaction

Compact tốn 1 model call với input ~full context hiện tại. Ví dụ:
- Context 150k → compact call tốn 150k input + ~3k output
- Sau compact: context còn ~20k

Sau compact, prompt caching bị **invalidate** phần history → cache ấm lại từ đầu. Cân nhắc khi session ngắn.

## Best practices

1. **Trong CLAUDE.md nói gì** → không phải summary, mà là rule + fact.
2. **Đừng để context đầy xong mới compact** — compact sớm hơn (~70%) chất lượng cao hơn.
3. **`/clear` thay vì compact** khi đổi task — cleaner.
4. **Subagent cho research** — đẩy context nặng ra ngoài.
5. **Monitor `/cost`** để biết khi nào cần action.
6. **Just-in-time load** thay vì preload — tránh compact từ đầu.

## Relationship với [memory](./memory-va-state.md)

- **Context** là in-session, ephemeral
- **Memory** là cross-session, persistent
- Compaction giúp context; memory giúp session mới bắt đầu có "background"

---
**Tiếp theo:** [Retrieval & RAG →](./retrieval-rag.md)
