[← Docs](../README.md) / [Tính năng](./README.md)

# 🧠 Memory System

Claude Code có **3 lớp memory** khác nhau, phục vụ 3 mục đích khác nhau:

| Lớp | File/Cơ chế | Mục đích | Scope |
|---|---|---|---|
| **1. Instruction memory** | `CLAUDE.md` | Convention, rule, context | Session |
| **2. Auto memory** | `~/.claude/memory/*.md` + `MEMORY.md` | Profile user, feedback, project | Cross-session |
| **3. Session memory** | History trong context window | Conversation | Session |

## 1. CLAUDE.md

File markdown được Claude **auto-load** vào system prompt mỗi session.

### Tầng
Claude đọc từ trên xuống, merge:
- `~/.claude/CLAUDE.md` (user global)
- `/path/to/project/CLAUDE.md`
- Parent directories nếu có
- Sub-directory nếu bạn cd vào

Content sau ghi đè/bổ sung content trước.

### Nội dung nên có

```markdown
# Project Name

## Stack
- Framework, language, version
- Package manager

## Convention
- Code style
- File naming
- Commit format

## Commands
- `pnpm dev`
- `pnpm test`
- `pnpm db:migrate`

## Architecture
- Entry point: src/main.ts
- DB schema: prisma/schema.prisma
- Routes: src/routes/

## Gotchas
- File A và B có circular dep
- Test yêu cầu DB chạy local
```

### Nội dung KHÔNG nên có

- Secret, API key
- Task cụ thể đang làm (dùng todo)
- Log dài
- Nội dung có thể derive từ code (ví dụ: "file X có 200 dòng")

### Tạo CLAUDE.md nhanh
```
/init
```
Claude sẽ phân tích project và generate template.

### Ghi nhanh với `#`
Trong session:
```
> # prefer async/await over .then() in this project
```
Ghi vào CLAUDE.md ngay mà không mở editor.

## 2. Auto memory (file-based memory)

Từ 2025-2026, Claude Code có thêm **hệ thống memory tự động** cross-session.

### Cấu trúc
```
~/.claude/memory/
├── MEMORY.md                # index (luôn load vào context)
├── user_role.md
├── feedback_testing.md
├── project_deadlines.md
└── reference_grafana.md
```

### MEMORY.md là index
```markdown
- [User role](user_role.md) — senior backend engineer, Go expertise
- [Testing feedback](feedback_testing.md) — luôn dùng real DB, không mock
- [Project deadline](project_deadlines.md) — mobile release 2026-03-05
- [Grafana reference](reference_grafana.md) — oncall dashboard URL
```

### 4 loại memory

Theo system prompt Claude Code 2026:

| Loại | Ghi khi nào |
|---|---|
| **user** | Info về role, preference, expertise của user |
| **feedback** | Rule/correction từ user ("don't do X", "keep doing Y") |
| **project** | Fact về project đang làm, deadline, decision |
| **reference** | Pointer tới external system (Linear, Grafana…) |

### Format 1 memory file
```markdown
---
name: testing-preference
description: Integration tests phải hit real DB, không mock
type: feedback
---

Integration tests phải chạy với real PostgreSQL, không mock.

**Why:** Q1/2026 có incident khi mocked test pass nhưng migration prod fail.

**How to apply:** Mọi test trong tests/integration/ đều dùng testcontainers.
```

### Cơ chế
- Claude **tự quyết định** khi nào save (không cần user bảo)
- User có thể ra lệnh "nhớ X" hoặc "quên Y"
- MEMORY.md luôn load vào context (~200 dòng đầu)
- Memory detail load on-demand

### Không save vào memory
- Code pattern (đọc code được)
- Git history (có git log)
- Fix recipe (có trong commit)
- Task đang làm (dùng todo)

## 3. Session memory

= conversation history trong context window.

- Max 200k hoặc 1M token
- **Compaction**: khi gần đầy, Claude tóm tắt turn cũ
- `/compact` để trigger thủ công
- `/clear` để reset hoàn toàn

Khi compact:
- Giữ message gần nhất
- Giữ user-flagged content (qua `#`)
- Tóm tắt phần giữa

## Memory tool (experimental 2026)

Từ cuối 2025, Anthropic thêm **Memory tool** — cho phép Claude trực tiếp:
```
Memory(action="write", key="...", value="...")
Memory(action="read", key="...")
Memory(action="list")
```

Đây là abstraction phía trên file-based. Vẫn đang evolve.

## Best practices

### CLAUDE.md
1. **Ngắn gọn** — mỗi section <10 dòng.
2. **Action-oriented** — "dùng X", "tránh Y" rõ ràng.
3. **Không duplicate** README.
4. **Commit** — team dùng chung.

### Auto memory
1. Để Claude tự quản lý — ít khi sửa tay.
2. Định kỳ review `~/.claude/memory/` — xóa memory cũ/sai.
3. Tin vào "verify before recommend" — nếu memory nói file X có, check lại.

### Session
1. `/compact` khi session dài >100 turn.
2. `/clear` khi đổi task hoàn toàn.
3. `@file` thay vì paste file — tiết kiệm token.

## Sự khác biệt với "memory" của ChatGPT

ChatGPT memory = background, user không thấy content.  
Claude Code memory = **file bạn có thể đọc/sửa/commit**. Transparent, version-controlled, portable.

Xem thêm: [05/memory-va-state.md](../05-context-engineering/memory-va-state.md).

---
**Tiếp theo:** [Plan mode →](./plan-mode.md)
