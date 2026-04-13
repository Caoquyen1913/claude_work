[← Docs](../README.md) / [Tools](./README.md)

# 🤖 Agent Tool (Subagent Dispatcher)

Tool mạnh nhất để **scale** Claude Code: spawn một Claude con chạy task riêng, có context sạch, trả về summary.

## Tại sao cần subagent?

1. **Bảo vệ context chính** — task search mở có thể nuốt 50k token; đẩy sang subagent, chỉ nhận lại tóm tắt 2k.
2. **Parallelism** — chạy nhiều tác vụ độc lập cùng lúc.
3. **Specialization** — agent chuyên code review, plan, debug… với system prompt riêng.
4. **Isolation** — subagent có thể chạy trong **git worktree** riêng để không đụng working tree chính.

## Schema

```
Agent(
  description,       # 3-5 từ
  prompt,            # hướng dẫn đầy đủ (self-contained)
  subagent_type?,    # "general-purpose" | "Explore" | "Plan" | ...
  model?,            # "opus" | "sonnet" | "haiku"
  run_in_background?,
  isolation?         # "worktree"
)
```

## Các loại subagent

Claude Code 2026 có các subagent chuẩn (xem `/agents` để list đầy đủ):

| Agent | Mục đích |
|---|---|
| `general-purpose` | Mặc định, có toàn bộ tools |
| `Explore` | Nhanh, chuyên tìm file/code. Read-only. |
| `Plan` | Software architect, trả về implementation plan |
| `claude-code-guide` | Hỏi đáp về Claude Code docs, SDK, API |
| `statusline-setup` | Config status line |

Còn các subagent tùy biến từ skills như `gsd-*` (Get Shit Done), `code-reviewer`, v.v. định nghĩa trong `.claude/agents/`.

## Viết prompt cho subagent

Subagent **không nhìn thấy** conversation history của bạn. Prompt phải **self-contained**:

### ❌ Tệ
```python
Agent(
  description="Review",
  prompt="review the changes we discussed"  # subagent không biết "the changes"
)
```

### ✅ Tốt
```python
Agent(
  description="Review auth changes",
  prompt="""
Review migration 0042_user_schema.sql để đánh giá an toàn.

Context: thêm column NOT NULL vào bảng 50M rows. Row cũ backfill 
bằng default. Cần second opinion về backfill approach có safe 
dưới concurrent writes không.

Report: is this safe, if not what breaks. Under 200 words.
""",
  subagent_type="general-purpose"
)
```

### Nguyên tắc
1. **Nói rõ mục tiêu** và *tại sao* quan trọng.
2. **Cung cấp đủ context** về surrounding problem.
3. **Chỉ rõ độ dài output** bạn muốn ("dưới 200 từ", "bullet list").
4. **Cho path/line number cụ thể** nếu có.
5. **Đừng delegate hiểu vấn đề** — viết prompt chứng tỏ bạn đã hiểu.

## Ví dụ sử dụng

### 1. Khám phá codebase
```python
Agent(
  description="Find auth flow",
  subagent_type="Explore",
  prompt="Tìm entry point của luồng authentication. Trả về: file path, function name, và luồng data từ login đến session creation. Under 150 từ."
)
```

### 2. Parallel research
```python
# Trong 1 message — spawn song song
Agent(description="Research A", prompt="...")
Agent(description="Research B", prompt="...")
Agent(description="Research C", prompt="...")
```

### 3. Background long task
```python
Agent(
  description="Full test suite audit",
  prompt="Chạy toàn bộ test suite, liệt kê test flaky, trả về báo cáo",
  run_in_background=true
)
# Claude tiếp tục việc khác, nhận notification khi agent xong
```

### 4. Isolated worktree
```python
Agent(
  description="Experimental refactor",
  prompt="...",
  isolation="worktree"
)
# Subagent làm trong git worktree riêng → không đụng working tree chính
```

## Permission & subagent

**Subagent kế thừa permission hiện tại nhưng có thể bị hạn chế thêm**. Nếu trong session tương tác user đã approve Write, subagent vẫn cần approve lại (tùy config). Trong headless hoặc khi permission strict, subagent có thể **bị deny** các tool — đây là lý do nhiều subagent fail khi viết file. Giải pháp: grant `--allowedTools` cụ thể hoặc cho subagent các tool minimal.

## Khi nào KHÔNG dùng subagent

- Task 1 câu trả lời — tốn overhead
- Cần kết quả ngay trong flow (blocking)
- Tác vụ cần conversation history của parent
- Target đã biết chính xác file → Read/Edit trực tiếp

## Subagent vs Skill vs Agent Team

| Khái niệm | Vai trò |
|---|---|
| **Subagent** | Worker con, 1 lần, trả về summary |
| **Skill** | Bundle kiến thức + instruction, nạp vào context chính |
| **Agent Team** (02/2026) | Nhiều Claude session song song, message nhau |

Xem [03/subagents.md](../03-tinh-nang/subagents.md), [03/skills.md](../03-tinh-nang/skills.md), [07/agent-teams.md](../07-cap-nhat-moi/agent-teams.md).

---
**Tiếp theo:** [MCP tools →](./mcp-tools.md)
