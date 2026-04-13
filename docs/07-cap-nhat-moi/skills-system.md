[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 🎓 Skills System — Feature chính 2025-2026

## Lịch sử

- **Trước 08/2025**: chỉ có slash commands (file .md trong `.claude/commands/`)
- **08/2025**: Skills beta — `.claude/skills/x/SKILL.md`
- **Cuối 2025**: Skills ổn định, auto-invoke
- **02/2026**: Unified với slash commands — "every skill gets a /slash interface"
- **2026-Q1**: Plugin marketplace bundle skills

Skills là feature quan trọng nhất Anthropic thêm vào Claude Code trong chu kỳ 2025-2026.

## Cái gì thay đổi so với slash commands?

| | Slash command (2025-Q1) | Skills (2026) |
|---|---|---|
| Location | `.claude/commands/x.md` | `.claude/skills/x/SKILL.md` |
| Structure | 1 file | Folder (có refs, scripts) |
| Invocation | Manual (`/x`) | Manual + **auto** (trigger) |
| Helper files | Không | `references/`, `scripts/` |
| Distribution | Copy file | Marketplace |
| Discovery | `/help` | Auto theo task |
| Namespacing | Subfolder | Plugin-prefix |

Slash commands vẫn work (backward compatible), nhưng skill là way forward.

## Cấu trúc folder skill

```
.claude/skills/
  my-skill/
    SKILL.md                 # required
    references/
      api-docs.md
      examples.md
      troubleshoot.md
    scripts/
      validate.py
      deploy.sh
    templates/
      config.json
```

Chỉ `SKILL.md` là bắt buộc.

## SKILL.md format

```markdown
---
name: claude-api
description: Build, debug, và tối ưu Claude API/Anthropic SDK apps.
  Apps nên include prompt caching.
  TRIGGER khi code import `anthropic` / `@anthropic-ai/sdk`,
  user hỏi về Claude API, Anthropic SDK, hoặc Managed Agents.
license: MIT
allowed-tools: Read, Write, Edit, Bash, WebFetch, mcp__context7__*
model: claude-sonnet-4-6
---

# Claude API Skill

Khi làm việc với Claude API:

## Core guidelines
1. Luôn dùng model ID mới nhất
2. Bật prompt caching cho system prompt và tool schemas
3. Dùng streaming cho UX tốt
4. Handle rate limit với exponential backoff

## Examples
@references/examples.md

## Troubleshoot
@references/troubleshoot.md

## Validate script
Để test API key: `python scripts/validate.py`
```

## Frontmatter fields

| Field | Required | Ý nghĩa |
|---|---|---|
| `name` | ✅ | ID unique trong scope |
| `description` | ✅ | Dùng để auto-invoke + hiện `/help` |
| `allowed-tools` | ❌ | Restrict tools khi skill active |
| `model` | ❌ | Force model cụ thể |
| `trigger` | ❌ | Pattern cụ thể (file ext, regex) |
| `license` | ❌ | Khi share public |
| `dependencies` | ❌ | Skills khác skill này cần |
| `version` | ❌ | Semver |

## Auto-invoke via description

Description là **quan trọng nhất** — đây là cách Claude quyết định skill có relevant không.

Phong cách description hiệu quả:

```
Use this skill when [situation]. 
TRIGGER when [concrete signals].
```

Concrete signals ví dụ:
- "user mentions React 19"
- "files changed include migration"
- "asking about deployment"
- "code imports specific library"

Claude parse description rồi route: nếu prompt current + state match trigger → nạp skill.

## Triggering mechanics

Cơ chế:
1. User gửi prompt
2. Claude Code list skills available với description
3. Hidden planner call: "Prompt này nên invoke skill nào?"
4. Skills match → nạp SKILL.md vào context + restrict tools
5. Model thấy skill instruction → follow

Claude Code 2026 thêm: hook-style **PreSkillInvoke** cho custom routing.

## Manual invoke

Mọi skill có slash interface:
```
/my-skill [args]
```

Args được truyền như `$ARGUMENTS` trong SKILL.md.

Namespace với plugin: `/plugin-name:skill-name`.

## Skills ecosystem ví dụ

### GSD (Get Shit Done) — nổi tiếng nhất 2026

```
.claude/skills/
  gsd:new-project/
  gsd:new-milestone/
  gsd:plan-phase/
  gsd:execute-phase/
  gsd:debug/
  gsd:verify-work/
  gsd:ship/
  ...
```

Mỗi skill trigger workflow cụ thể, spawn `gsd-*` subagent.

### claude-api
Build Claude API app với best practice.

### update-config
Config Claude Code harness qua settings.json.

### keybindings-help
Tùy biến keybindings.

### simplify
Review changed code, simplify repetition.

### loop
Chạy prompt/command định kỳ.

### schedule
Tạo scheduled remote agent.

## Skill và tools restriction

```markdown
---
allowed-tools: Read, Grep, Glob, Bash(git:*)
---
```

Khi skill active, tool ngoài list bị deny. User prompt gọi tool khác → error.

Điều này giúp skill **focused** và **safe**.

## Scripts trong skill

```markdown
Để chạy type check: `python scripts/check.py $FILE`
```

Claude gọi Bash tool với script trong skill. Script có thể là helper complex không muốn inline SKILL.md.

## References — just-in-time loading

```markdown
## Docs reference
@references/api-reference.md
@references/error-codes.md
```

Claude **không** preload references — chỉ Read khi cần (agentic). Tiết kiệm context khổng lồ.

## Composition

Skills có thể depend nhau:
```markdown
---
dependencies: [gsd:plan-phase, gsd:execute-phase]
---
```

Claude nạp dependency khi skill chính invoke.

## Distribution

### Manual (copy file)
```bash
cp -r friend/.claude/skills/awesome ./.claude/skills/
```

### Marketplace (2026)
```bash
claude skill install anthropic/claude-api
claude skill install awesome/gsd
claude skill list --installed
claude skill update gsd
claude skill remove gsd
```

### Plugin bundle
Skills đi kèm trong plugin cùng MCP, hooks, subagents:
```bash
claude plugin install mega-dev-kit
```

## Building your own skill

1. Tạo folder `.claude/skills/my-thing/`
2. Viết `SKILL.md` với description rõ trigger
3. Test: gõ prompt match trigger, xem có auto-invoke không
4. Tinh chỉnh description cho đến khi route đúng
5. Thêm `references/`, `scripts/` nếu cần
6. Share qua git hoặc marketplace

### Template

```markdown
---
name: skill-name
description: Use when [X]. TRIGGER when [Y].
allowed-tools: Read, Write, Edit
---

# Skill Title

## Purpose
<1-2 câu>

## Process
1. Step 1
2. Step 2
3. Step 3

## References
@references/docs.md

## Gotchas
- ...
```

## Anti-patterns

1. **Description mơ hồ** → auto-invoke không trúng
2. **Skill quá rộng** → "đa năng" = không chuyên
3. **Tool hẹp quá** → skill không làm được việc
4. **Không có examples** → Claude hiểu sai instruction
5. **Hardcode path** → không portable

## Best practices

1. **1 skill = 1 concern**
2. **Description: Use when X. TRIGGER when Y.**
3. **Restrict tools hẹp** nhưng đủ
4. **References cho long content** (JIT load)
5. **Scripts cho logic phức tạp**
6. **Version bằng git tag** nếu share
7. **Test auto-invoke** với prompt thực

---
**Tiếp theo:** [Claude Agent SDK →](./agent-sdk.md)
