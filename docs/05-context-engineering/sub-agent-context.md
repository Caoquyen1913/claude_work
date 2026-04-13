[← Docs](../README.md) / [Context Eng](./README.md)

# 👥 Sub-agent Context Isolation

## Lý do tồn tại

Context chính của bạn (parent agent) là tài nguyên quý. Một số task "tốn" context rất nhanh:

- Research mở rộng (đọc 50 file, 100k token)
- Long-running exploration
- Task có nhiều tool output lớn
- Task off-topic với mạch chính

Nếu làm trực tiếp → context chính phình → compact → mất detail quan trọng.

**Giải pháp**: spawn **subagent** làm việc đó trong context riêng, trả về **summary ngắn**. Parent chỉ tốn ~2k token cho summary thay vì 50k token raw.

```mermaid
sequenceDiagram
    participant P as Parent agent<br/>(context 20k)
    participant S as Subagent<br/>(context fresh)
    
    P->>S: Agent(prompt="find X")
    Note over S: Grep → 10k
    Note over S: Read → 30k
    Note over S: Grep → 40k
    Note over S: Read → 80k
    Note over S: Analyze → 100k
    S-->>P: "Found X at src/a.ts:42.<br/>Used by 3 callers..."
    Note over P: Context: 22k<br/>(+2k, not +100k)
```

## Khi nào dùng subagent vs direct

### Dùng subagent khi
- Task có khả năng tốn >10k token context
- Task độc lập với conversation chính
- Có thể cô đọng thành summary
- Cần parallel (nhiều task)
- Task có risk side effect (dùng `isolation: worktree`)

### Không dùng subagent khi
- Task nhỏ, 1-2 tool call
- Cần conversation history để tiếp tục
- Cần real-time feedback từ parent mid-task
- Overhead (spawn cost) > saving

## Self-contained prompt

**Subagent KHÔNG thấy** conversation history của parent. Prompt phải self-contained:

### Bad
```python
Agent(
  prompt="review the changes we discussed"  # "we discussed" ??
)
```

### Good
```python
Agent(
  prompt="""
Review diff ở @.git/FETCH_HEAD, focus module auth/.

Context: đang migrate từ JWT sang session-based auth. 
File mới: src/session.ts. File cũ refactor: src/jwt.ts.
Concern: backward compat với old token trong production 7 ngày.

Output:
- Bug tiềm ẩn (priority)
- Missing test
- Compat issue
Under 300 từ.
"""
)
```

## Output format contract

Luôn rõ:
- **Độ dài** maximum
- **Structure** (bullet, JSON, markdown)
- **Scope** (chỉ report, không fix)

```python
Agent(
  prompt="""
Tìm tất cả function gọi API bên ngoài (fetch, axios, http).

Output JSON:
{
  "calls": [
    {"file": "...", "line": ..., "url_pattern": "..."}
  ]
}

Không bao gồm test file.
Max 50 entries. Nếu nhiều hơn, limit 50 + note "truncated".
"""
)
```

## Subagent types phổ biến

Xem [03/subagents.md](../03-tinh-nang/subagents.md). Những cái hay dùng cho context isolation:

| Type | Khi nào |
|---|---|
| `Explore` | Search/research, read-only |
| `Plan` | Architect 1 feature, trả plan |
| `code-reviewer` | Review diff |
| `debugger` | Reproduce + diagnose bug |
| `research-writer` | Tổng hợp thành report |

## Parallelism

Nhiều subagent độc lập chạy song song — 1 message gọi nhiều Agent:

```python
Agent(description="Research A", ...)
Agent(description="Research B", ...)
Agent(description="Research C", ...)
```

Ba con chạy đồng thời, parent chờ tất cả về. Total wall time ≈ max(A, B, C) thay vì sum.

## Sub-sub agent

Subagent có thể gọi subagent khác:

```
Parent
├── Planner (subagent)
│   ├── Explore (sub-subagent) — scan auth module
│   └── Explore (sub-subagent) — scan DB module
└── Implementer (subagent, later)
```

Lưu ý overhead tăng — không nên lồng >3 tầng.

## Worktree isolation + context isolation

Kết hợp:
```python
Agent(
  prompt="Experimental refactor...",
  isolation="worktree"
)
```

Giờ subagent có **cả** context riêng **và** filesystem riêng. Nếu fail → worktree discard, parent không bị ảnh hưởng.

Xem [03/worktree-isolation.md](../03-tinh-nang/worktree-isolation.md).

## Monitoring & debugging subagent

```python
TaskList()                 # list subagent active
TaskGet(task_id="xxx")     # detail
TaskOutput(task_id="xxx")  # streaming output
TaskStop(task_id="xxx")    # cancel
```

Parent có thể kiểm tra tiến độ subagent mà không block.

## Anti-patterns

### 1. Over-delegation
Task nhỏ mà subagent hoá mọi thứ → overhead lớn hơn saving.

### 2. Under-spec prompt
Subagent không biết làm gì, trả lung tung → phải re-call.

### 3. Parent bypass
Parent tự làm heavy research thay vì delegate → context phình.

### 4. Prompt-pass instead of context-pass
```python
Agent(prompt=f"... trong file {huge_file}")  # huge_file ăn token parent
```
Thay vào đó bảo subagent tự Read:
```python
Agent(prompt="Read src/big.ts và phân tích...")
```

### 5. Parent expecting full detail
Subagent trả summary. Parent đọc summary và tự quyết — **không nên** yêu cầu subagent dump raw.

## Best practices

1. **Default delegate research** — rule of thumb: research > 3 round → subagent.
2. **Prompt self-contained** — include all context, file paths, expected output.
3. **Độ dài output** — luôn giới hạn.
4. **Parallel** khi có thể.
5. **Worktree** cho experiment/destructive task.
6. **Monitor background** — đừng spawn xong quên.
7. **Return structured** (bullet/JSON) để parent parse dễ.

## Tóm tắt

Sub-agent là tool mạnh nhất trong bộ kit **context engineering**. Nó giúp:
- **Giữ context chính sạch**
- **Parallel**
- **Isolate risk**
- **Specialize** (model/role khác nhau)

Thành thạo dùng subagent = một trong những kỹ năng phân biệt junior/senior khi build với Claude Code.

---
**Hoàn thành 05.** Tiếp:
- [06. Harness Engineering →](../06-harness-engineering/README.md)
