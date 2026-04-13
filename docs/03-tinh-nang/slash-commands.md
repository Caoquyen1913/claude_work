[← Docs](../README.md) / [Tính năng](./README.md)

# ⚡ Slash Commands

Slash command = phím tắt gõ `/tên` trong Claude Code để trigger một hành động.

## Built-in commands

| Command | Mô tả |
|---|---|
| `/help` | Hiển thị danh sách command |
| `/clear` | Clear conversation (reset context) |
| `/compact` | Tóm tắt history để tiết kiệm context |
| `/model <name>` | Đổi model (opus/sonnet/haiku) |
| `/fast` | Toggle fast mode (output nhanh hơn) |
| `/cost` | Xem tổng token & cost session |
| `/init` | Tạo `CLAUDE.md` template cho project |
| `/memory` | Quản lý memory file |
| `/hooks` | List hooks active |
| `/agents` | List subagents |
| `/mcp` | List MCP servers |
| `/permissions` | Quản lý permission |
| `/review` | Review diff hiện tại |
| `/commit` | Tạo git commit có cấu trúc |
| `/pr` | Tạo pull request |
| `/status` | Status workspace |
| `/update` | Update Claude Code |
| `/doctor` | Diagnose issue |
| `/bug` | Report bug |
| `/logout` | Logout |
| `/resume` | Resume session trước |

## Custom slash commands

Tạo file `.md` trong `.claude/commands/` hoặc `~/.claude/commands/` → tự động thành command.

### Cấu trúc file

```markdown
---
description: Tạo changelog từ git log
allowed-tools: Bash(git log:*), Read
model: claude-sonnet-4-6
---

Bạn là một release note writer. Hãy:

1. Chạy `git log --oneline` từ tag gần nhất
2. Phân loại commit (feat/fix/chore)
3. Viết CHANGELOG.md theo format Keep a Changelog

Version: $ARGUMENTS
```

File này → `/changelog 1.2.0`. `$ARGUMENTS` được thay bằng text phía sau command.

### Frontmatter fields

| Field | Ý nghĩa |
|---|---|
| `description` | Hiện trong `/help` |
| `allowed-tools` | Restrict tools |
| `model` | Model dùng cho command này |
| `max-turns` | Giới hạn số turn |
| `input-schema` | Schema validation cho argument |

### Ví dụ thực tế

#### `.claude/commands/test.md`
```markdown
---
description: Chạy test và fix nếu fail
allowed-tools: Bash(npm test), Read, Edit
---

Chạy `npm test`. Nếu có fail:
- Đọc file test và file source tương ứng
- Fix root cause
- Chạy lại
Dừng khi pass.
```

#### `.claude/commands/review.md`
```markdown
---
description: Review code của diff hiện tại
allowed-tools: Bash(git diff), Bash(git status), Read
---

Review diff hiện tại. Tìm:
1. Bug logic
2. Security issue
3. Test coverage thiếu
4. Performance vấn đề

Trả về bullet list, severity: 🔴 high / 🟡 medium / 🟢 low.
```

#### `.claude/commands/deploy.md`
```markdown
---
description: Deploy preview
allowed-tools: Bash(vercel:*)
---

Deploy preview lên Vercel.

1. `vercel --prebuilt`
2. Báo URL preview
```

## Argument syntax

- `$ARGUMENTS` — toàn bộ text sau command name
- `$1`, `$2`, … — positional (2026)
- `@file.md` — tag file để Claude đọc

## Namespace

Commands trong subfolder được namespace:
```
.claude/commands/
  test.md         → /test
  git/
    commit.md     → /git:commit
    sync.md       → /git:sync
```

## Project vs user commands

- `.claude/commands/*.md` — project, share qua git
- `~/.claude/commands/*.md` — cá nhân, áp dụng mọi project

Khi trùng tên, project thắng.

## Skills vs slash commands (2026)

Từ 2026, **skills và commands được thống nhất**:
- `.claude/commands/*.md` vẫn work
- Cách khuyến nghị: `.claude/skills/<name>/SKILL.md`
- Mỗi skill tự có slash interface
- Skill còn có `auto-invoke` — Claude tự quyết định khi nào dùng

Xem [skills.md](./skills.md).

## Best practices

1. **Tên ngắn, imperative**: `/commit` > `/create-git-commit`.
2. **Restrict tools** để command an toàn và predict được.
3. **Mô tả rõ** trong description — Claude hiểu nhanh context.
4. **Dùng `$ARGUMENTS`** cho input flexible.
5. **Commit `.claude/commands/`** — share workflow với team.

---
**Tiếp theo:** [Hooks →](./hooks.md)
