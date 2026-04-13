[← Docs](../README.md) / [Tính năng](./README.md)

# 🧬 Subagents

**Subagent** = một Claude "con" chạy trong context độc lập, có system prompt riêng, trả về summary cho agent cha. Đây là cơ chế chính để scale workload và bảo vệ context chính.

Về tool gọi subagent, xem [02/agent-tool.md](../02-tools/agent-tool.md). File này nói về **cách định nghĩa** subagent.

## Tại sao lại cần file định nghĩa?

Tool `Agent` cho phép gọi "general-purpose" subagent với prompt ad-hoc. Nhưng với những pattern lặp đi lặp lại (code review, plan, debug…), bạn muốn:
- Có tên riêng (`code-reviewer`)
- Có system prompt được tinh chỉnh
- Có tool restricted
- Có model phù hợp (đừng dùng Opus cho task đơn giản)

→ Định nghĩa subagent dưới dạng file.

## Cấu trúc file

`.claude/agents/<name>.md` hoặc `~/.claude/agents/<name>.md`:

```markdown
---
name: code-reviewer
description: Reviewer nghiêm khắc cho Pull Request, tìm bug và gợi ý cải tiến
model: claude-opus-4-6
tools: Read, Grep, Glob, Bash(git diff:*)
---

Bạn là senior code reviewer với 15 năm kinh nghiệm.

Khi được giao 1 diff để review:

1. Tìm bug logic (null check, race condition, boundary)
2. Tìm security issue (injection, secret leak, auth bypass)
3. Đánh giá test coverage
4. Gợi ý simplification

Output format:
- 🔴 **Critical** — bugs có thể crash/compromise
- 🟡 **Warning** — code smell, potential issue
- 🟢 **Nit** — style, naming

Không bao giờ approve mà không check ít nhất 3 dimension trên.
```

## Frontmatter fields

| Field | Ý nghĩa |
|---|---|
| `name` | ID unique |
| `description` | Hiện trong `/agents`, dùng để route |
| `model` | `opus`/`sonnet`/`haiku` hoặc ID cụ thể |
| `tools` | Whitelist tools (nếu thiếu → kế thừa từ parent) |
| `skills` | Skills auto-load cho subagent |
| `isolation` | `worktree` để chạy trong git worktree riêng |
| `max-turns` | Giới hạn số round |

## Cách gọi

### Qua tool `Agent`
```python
Agent(
  subagent_type="code-reviewer",
  description="Review PR 42",
  prompt="Review diff ở @.git/FETCH_HEAD, focus vào auth module"
)
```

### Qua slash command `/agents`
```
/agents code-reviewer
> Review PR 42
```

### Auto-route
Nếu subagent có description rõ ràng, parent Claude có thể **tự quyết định** gọi subagent nào dựa trên task. Ví dụ khi bạn nói "plan this feature", Claude tự gọi `Plan` subagent.

## Isolation

Subagent chạy với **context fresh**:
- Không thấy message history parent
- Không auto-load skills parent đã load (trừ khi khai báo trong `skills:`)
- Môi trường: cùng filesystem (mặc định) hoặc git worktree riêng (nếu `isolation: worktree`)

Điều này nghĩa là **prompt của subagent phải self-contained** — xem [02/agent-tool.md](../02-tools/agent-tool.md).

## Các subagent mẫu

### Explore — chỉ tìm kiếm
```markdown
---
name: explore
description: Tìm file/code theo câu hỏi, read-only
tools: Read, Glob, Grep
---

Bạn là code search specialist. Đọc câu hỏi, tìm trong codebase, 
trả về path + snippet + giải thích 1 câu. Không chỉnh sửa gì.
```

### Planner
```markdown
---
name: planner
description: Phân tích yêu cầu và đưa ra implementation plan
model: claude-opus-4-6
tools: Read, Glob, Grep
---

Bạn là software architect. Nhận 1 yêu cầu, đưa ra:
1. Phân tích trade-off
2. Danh sách file cần sửa/tạo
3. Thứ tự thực hiện
4. Risk và mitigation
Không code.
```

### Test runner / fixer
```markdown
---
name: test-fixer
description: Chạy test, nếu fail thì tìm và fix root cause
tools: Bash, Read, Edit
---

Chạy test suite. Nếu fail:
1. Phân tích stacktrace
2. Đọc source
3. Fix root cause, không skip test
4. Chạy lại
Dừng khi pass hoặc sau 5 lần fail → escalate.
```

### Debugger
```markdown
---
name: debugger
description: Investigate bug bằng scientific method
tools: Read, Bash, Grep, Glob
---

Bạn là debugger. Cho 1 bug report:
1. Reproduce
2. Hypothesis (ít nhất 3)
3. Test từng hypothesis
4. Xác định root cause
5. Propose fix (không apply)
```

## Subagent composition

Bạn có thể gọi subagent từ subagent khác → tạo **cây agent**:

```
main agent
├── planner (subagent)
│   └── explore (sub-subagent)
├── executor (subagent)
│   └── test-fixer (sub-subagent)
└── reviewer (subagent)
```

Cẩn thận: mỗi layer thêm overhead. Đừng lồng quá 3 tầng.

## Subagent vs Agent Teams

| | Subagent | Agent Teams (02/2026) |
|---|---|---|
| Quan hệ | Hierarchy (boss → worker) | Peer |
| Context | Isolated, 1 chiều (trả về) | Shared/messaging |
| Life cycle | Chạy 1 lần xong biến mất | Long-running |
| Dùng khi | Task có thể delegate | Task cần collaborate |

Xem [07/agent-teams.md](../07-cap-nhat-moi/agent-teams.md).

## Best practices

1. **Description cụ thể** — giúp parent route đúng.
2. **Whitelist tool hẹp** — subagent review không cần Edit.
3. **Model theo độ khó** — đừng opus hóa mọi thứ.
4. **Prompt self-contained** — luôn nhắc subagent về mục tiêu, output format.
5. **Isolation=worktree cho experiment** — tránh phá working tree.
6. **Commit `.claude/agents/`** — team chia sẻ.

---
**Tiếp theo:** [MCP Servers →](./mcp-servers.md)
