[← Docs](../README.md) / [Context Eng](./README.md)

# 💾 Memory & State (Cross-session)

## Context vs Memory

| | Context | Memory |
|---|---|---|
| Scope | In-session | Cross-session |
| Persistence | Mất khi đóng | Giữ lâu dài |
| Size | Hữu hạn (200k–1M) | Không giới hạn về nguyên tắc |
| Cost per use | Token API | Disk + Read cost |
| Update | Mỗi turn | Có chủ ý |

Context engineering giải quyết: *"trong 1 session model nhìn thấy gì"*.  
Memory engineering giải quyết: *"giữa các session, agent nhớ gì"*.

## Ba dạng memory trong Claude Code

### 1. CLAUDE.md — instruction memory
- Commit được
- Merge từ nhiều level (user + project + parent)
- Nội dung: rule, convention, architecture
- Auto-load mỗi session
- Xem [03/memory-system.md](../03-tinh-nang/memory-system.md)

### 2. Auto memory — file-based cross-session
- `~/.claude/memory/*.md` + `MEMORY.md` index
- Claude tự ghi khi user cung cấp fact/feedback/preference
- Types: user, feedback, project, reference
- Index load mỗi session (lightweight)
- Detail load on-demand

### 3. Session snapshots
- Mỗi session có ID, có thể resume
- `claude -r <id>`
- Giữ full history

## Nguyên tắc memory hiệu quả

### 1. Structure > text
Memory không phải scratchpad. Có format:

```markdown
---
name: testing-pref
description: Integration tests phải hit real DB
type: feedback
---

Rule.

**Why:** lý do/incident cụ thể.

**How to apply:** khi nào rule này kick in.
```

Structure giúp future-Claude hiểu *tại sao* memory tồn tại, từ đó judge edge case.

### 2. Ghi rule kèm lý do
Không chỉ "dùng async" — *"dùng async vì file X dùng async convention, mixed callback gây bug Q2 2025"*.

Lý do quyết định khi rule còn valid.

### 3. Absolute dates, không relative
❌ *"Deadline Thursday"*  
✅ *"Deadline 2026-03-05"*

Memory đọc sau 2 tuần sẽ confused nếu nói "Thursday".

### 4. Verify trước khi trust
Memory có thể stale. Rule:
> "Memory nói file X có function Y" không bằng "Y đang tồn tại bây giờ". Verify bằng Grep/Read trước khi act.

### 5. Không save thứ derive được
- Code pattern → đọc code
- Git history → `git log`
- Task hiện tại → todo
- Fix recipe → commit message

Save điều **không thể reconstruct** từ code/git.

## Memory tool (API-level)

Anthropic có tool experimental **Memory** (2026):

```
Memory(action="write", key="user_pref", value="..." )
Memory(action="read", key="user_pref")
Memory(action="list", prefix="user_")
```

Nó là abstraction trên file system. Vẫn evolve.

## State khác memory

**State** = trạng thái runtime (working dir, env var, process chạy, session token). State không phải memory:
- Memory = kiến thức persist
- State = điều kiện hiện tại

State không nên lưu vào memory — nó thay đổi nhanh.

## Pattern: memory-driven agent

```
Session N:
1. Load MEMORY.md index (auto)
2. User asks question
3. Claude: "Memory có nói user role là backend — answer technical"
4. If memory ref file detail → Read on demand
5. User correct Claude → Claude update memory file
```

Cross-session:
```
Session 1: user: "tôi prefer pnpm"
Session 1: Claude → write user_pref.md

Session 2 (ngày sau): user: "install library X"
Session 2: Claude → load memory → "dùng pnpm add X"
```

## Anti-patterns

1. **Spam memory** — save mọi thứ. Memory lớn → noise → confused future Claude.
2. **Memory thay note** — dùng note/plan tool cho task hiện tại.
3. **Never-update** — memory stale, sai → Claude hành động sai.
4. **Duplicate CLAUDE.md** — memory + CLAUDE.md nói cùng thứ.
5. **Secret trong memory** — không bao giờ.

## Memory hygiene

Định kỳ (tháng 1 lần):
```
/memory review
```

Claude list memory, user phê duyệt xóa/update. Hoặc manual:
```bash
ls ~/.claude/memory/
cat ~/.claude/memory/MEMORY.md
```

## Memory + subagent

Subagent có context fresh — **không** inherit conversation history. Memory index vẫn load (là phần của system prompt). Đây là cách subagent "nhớ" user role mà không cần parent pass.

## Tools for memory research

Ngành AI agent 2025-2026 có nhiều thử nghiệm memory nâng cao:
- **Letta** (trước: MemGPT) — memory như OS, có paging
- **mem0** — memory extraction tự động
- **LangGraph memory**
- **Zep** — temporal knowledge graph

Hầu hết là external. Claude Code chọn approach đơn giản: **file markdown**. Transparent, version controllable, không vendor lock-in.

## Best practices

1. **Structure memory** theo 4 type (user/feedback/project/reference).
2. **Why + How to apply** cho mỗi rule.
3. **Absolute dates**.
4. **Verify before act**.
5. **Review định kỳ**.
6. **Commit CLAUDE.md**, gitignore auto memory (`~/.claude/` là user scope).

---
**Tiếp theo:** [Sub-agent context →](./sub-agent-context.md)
