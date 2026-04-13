[← Docs](../README.md) / [Tính năng](./README.md)

# 🎓 Skills — Hệ thống kỹ năng (mới 2025-2026)

**Skills** là cách đóng gói **kiến thức + workflow + tài nguyên** thành một đơn vị tái sử dụng mà Claude có thể **tự động nạp vào khi cần**.

Đây là feature quan trọng nhất Anthropic thêm vào Claude Code trong 2025-2026. Nó thống nhất slash commands, instructions, và domain knowledge.

## Ý tưởng cốt lõi

Trước đây, nếu bạn muốn Claude giỏi một việc cụ thể (ví dụ: build Claude API app, tạo commit theo convention, deploy Vercel…), bạn phải:
- Viết slash command, HOẶC
- Nhét instruction vào CLAUDE.md, HOẶC
- Copy-paste prompt mỗi lần

**Skill giải quyết cả 3** bằng cách đóng gói trong 1 folder:
```
.claude/skills/
  my-skill/
    SKILL.md          # metadata + instructions
    references/       # docs, examples
    scripts/          # helper scripts
```

Claude Code đọc SKILL.md, thấy description, và **tự động discover** khi task liên quan. Không cần user gõ lệnh.

## Cấu trúc SKILL.md

```markdown
---
name: claude-api
description: Build, debug, và tối ưu Claude API/Anthropic SDK apps. TRIGGER khi code import anthropic/@anthropic-ai/sdk, user hỏi về Claude API, Anthropic SDK.
license: MIT
allowed-tools: Read, Write, Edit, Bash, WebFetch
---

# Claude API Skill

Khi user làm việc với Claude API, hãy:

1. Luôn dùng model ID mới nhất (claude-opus-4-6, claude-sonnet-4-6)
2. Bật prompt caching cho system prompt + tool schemas
3. Dùng streaming cho UX tốt hơn
4. Xử lý rate limit với exponential backoff

## Tham khảo
- [Anthropic docs](https://docs.anthropic.com/en/api/getting-started)
- @references/api-patterns.md — common patterns
- @scripts/test-api.py — script test API key

## Anti-patterns
- Đừng hard-code model ID cũ (claude-3-opus-20240229 deprecated)
- Đừng quên `cache_control` trên system prompt
```

## Frontmatter fields

| Field | Ý nghĩa |
|---|---|
| `name` | ID unique |
| `description` | **QUAN TRỌNG** — dùng để Claude quyết định có auto-load không |
| `allowed-tools` | Restrict tools khi skill active |
| `trigger` | Pattern cụ thể (file ext, keyword) để auto-activate |
| `model` | Force model cụ thể |
| `license` | Info license (skill có thể share public) |

## Description — Trigger-based discovery

Anthropic khuyên viết description theo dạng:
> "Use this skill when [situation]. TRIGGER when [concrete signals]."

Ví dụ:
```
description: Use when configuring Claude Code harness via settings.json.
Automated behaviors ("from now on when X", "each time X") require hooks.
TRIGGER when user asks about settings, hooks, permission modes.
```

Khi user gõ prompt có chứa "settings" hoặc "hook", Claude sẽ tự invoke skill này.

## Các loại skill

### 1. Invocable (slash command)
Mọi skill tự động có slash interface: `/my-skill [args]`.

### 2. Auto-invoke
Claude tự nạp khi task match trigger — không cần gõ.

### 3. Reference
Skill không có instruction, chỉ là bundle tài liệu — dùng qua `@skills/my-skill/ref.md`.

## Ví dụ skill có thật (từ GSD ecosystem)

GSD (Get Shit Done) là bộ skill phổ biến trong cộng đồng Claude Code 2026:

```
.claude/skills/
  gsd:plan-phase/       → /gsd:plan-phase
  gsd:execute-phase/    → /gsd:execute-phase
  gsd:debug/            → /gsd:debug
  gsd:new-project/      → /gsd:new-project
  ...
```

Mỗi skill có SKILL.md dài, reference scripts, và spawn các gsd-* subagent chuyên dụng. Đây là ví dụ điển hình của skill + subagent kết hợp.

## Helper scripts trong skill

Skill có thể chứa Python/bash script:

```
my-skill/
  SKILL.md
  scripts/
    validate.py
    deploy.sh
```

Trong SKILL.md:
```markdown
Để validate config, chạy:
`python scripts/validate.py $ARGS`
```

Claude sẽ gọi Bash tool chạy script.

## References

```
my-skill/
  SKILL.md
  references/
    api-reference.md
    examples.md
    troubleshooting.md
```

SKILL.md có thể `@references/api-reference.md` — Claude đọc file khi cần (just-in-time).

## Skills vs Slash Commands (2026 unified)

Trước 2026:
- `.claude/commands/x.md` → `/x`
- Chỉ 1 file, không folder con
- Không auto-invoke

Từ 2026:
- **Unified**: commands file vẫn work (backward compat)
- **Recommended**: `.claude/skills/x/SKILL.md`
- Skill có folder → reference/scripts
- Auto-invoke qua description
- Mọi skill có slash interface

## Skills vs MCP

| | Skill | MCP |
|---|---|---|
| Dạng | File markdown + script | Process/service |
| Nạp | Vào context Claude | Expose tool qua protocol |
| Cập nhật | Sửa file | Restart server |
| Share | Git, marketplace | Marketplace |

Skills tốt cho: workflow, knowledge, prompts.  
MCP tốt cho: connect service bên ngoài (DB, API).

## Permission & tools

```markdown
---
allowed-tools: Read, Grep, Bash(pnpm:*), WebFetch
---
```

Khi skill active, Claude chỉ được dùng tool trong list.

## Skill marketplace (2026)

```bash
claude skill install anthropic/claude-api
claude skill install awesome/gsd
claude skill list
claude skill remove gsd
```

Skill được publish trên marketplace công khai hoặc private registry.

## Best practices

1. **Description phải chứa TRIGGER rõ ràng** — quyết định auto-invoke.
2. **Skill nhỏ hơn CLAUDE.md** — chỉ liên quan khi cần.
3. **Compose skill thay vì monolithic** — mỗi skill 1 domain.
4. **Dùng `allowed-tools`** để an toàn.
5. **Include reference docs** — Claude đọc just-in-time.
6. **Commit `.claude/skills/`** để team share.

## Đọc thêm

- [07/skills-system.md](../07-cap-nhat-moi/skills-system.md) — Lịch sử & update
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Danh sách skill cộng đồng

---
**Tiếp theo:** [Memory system →](./memory-system.md)
