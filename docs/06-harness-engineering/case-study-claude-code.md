[← Docs](../README.md) / [Harness Eng](./README.md)

# 🔬 Case Study: Claude Code như một harness mẫu

Claude Code là một trong những harness LLM được thiết kế kỹ lưỡng nhất hiện có (2026). Đọc qua để thấy **mọi concept** trong các chương trước được ứng dụng thực tế.

## Overview

```
Claude Code = Claude model + harness
  ├── Agent loop (ReAct + streaming)
  ├── Tool registry (built-in + MCP deferred)
  ├── Permission model (mode + whitelist + hook)
  ├── Sandbox (Bash restricted)
  ├── Hook system (10+ events)
  ├── Memory (CLAUDE.md + auto memory + session)
  ├── Subagent framework (types + isolation)
  ├── Skills system (discoverable, unified với commands)
  ├── Observability (logs + /cost + /stats)
  └── Feedback loops (hooks → linter/test)
```

## Agent loop — cụ thể

Claude Code dùng ReAct loop với nhiều guard:
- **Streaming response** — UX tốt
- **Stop reason handling** — 6 loại khác nhau
- **Turn tracking** — max turn, user cancel
- **Context assembly per turn** — dynamic
- **Compaction auto** — ~85% threshold
- **Background task** — spawn + wait pattern
- **Subagent recursion** — bounded depth

## Tool design lessons

Các built-in tool của Claude Code là **sách giáo khoa** tool design:

### Read
- Description dài, rõ "when to use"
- Params rõ (offset/limit cho file lớn)
- Handle multiple format (text, image, PDF, notebook)
- Output với cat -n prefix → cho Claude biết line number

### Edit
- **Enforces Read before Edit** — rule harness, không phải trust LLM
- String must be unique → giảm ambiguity
- replace_all flag — optional
- Error messages hướng dẫn fix

### Bash
- Timeout default 2 phút, max 10 phút
- Background mode với bash_id
- Description khuyến khích tool chuyên dụng thay vì grep/find
- Git safety protocol embedded in description

### Grep
- Built on ripgrep — fast
- Multiple output modes
- Context lines (-A/-B/-C)
- Type filter for common languages
- Head limit để tránh flood

Tất cả đều theo [tool-design.md](./tool-design.md).

## Permission model

Layered:
1. **System prompt rules** (git safety, destructive confirm)
2. **Permission mode** (default/acceptEdits/bypass/plan)
3. **allowedTools/deniedTools** (fine-grained)
4. **Hook PreToolUse** (custom logic)
5. **Interactive approval** (user y/n)

Each layer có thể block. Default deny với L2+.

## Memory: 3 tầng

1. **CLAUDE.md** — instruction persistent, commit được
2. **Auto memory** — file-based, cross-session, 4 type (user/feedback/project/reference), MEMORY.md index
3. **Session** — in-context, compact-able

Filosofia: **file > blob storage**. Transparent, version control, portable.

## Subagent framework

- Types: general-purpose, Explore, Plan, claude-code-guide, statusline-setup, 20+ gsd-*
- Definition: `.claude/agents/*.md` với frontmatter
- Isolation: fresh context + optional git worktree
- Parallelism: multiple Agent calls per message
- Background: `run_in_background=true`
- Permission: subagent thường ít quyền hơn parent

## Skills system (2026)

- Unified với slash commands
- SKILL.md với frontmatter trigger
- Auto-discovery via description
- Reference files + helper scripts
- Marketplace + plugin bundle

Xem [03/skills.md](../03-tinh-nang/skills.md).

## Hooks — 10+ events

| Event | Example use |
|---|---|
| UserPromptSubmit | Inject project context |
| PreToolUse | Block dangerous bash |
| PostToolUse | Run linter, auto-format |
| Stop | Desktop notification |
| SessionStart | Load project state |
| SessionEnd | Archive log |
| PreCompact | Snapshot history |
| Notification | Slack alert |
| PermissionRequest | Auto-approve rule |
| SubagentStop | Aggregate results |

Hooks là cách Claude Code enforce rule **không dựa trên model follow**.

## Observability

- `~/.claude/logs/sessions/<id>.jsonl` — full transcript
- `/cost` — token + USD
- `/stats` — aggregate
- Background task notification system
- Debug mode: `--log-level debug`

## Feedback loops thực tế

GSD ecosystem (một bộ skill phổ biến 2026) dùng feedback loops rộng rãi:
- `gsd-plan-checker` — verify plan trước execute
- `gsd-verifier` — verify phase achieve goal
- `gsd-nyquist-auditor` — generate tests validate phase
- `gsd-integration-checker` — E2E flow validation

Mỗi subagent ở trên là một feedback loop: "agent làm, agent khác check, inject result, original agent fix".

## Context engineering techniques

Claude Code thể hiện **mọi technique** trong [05-context-engineering](../05-context-engineering/README.md):

- **Deferred tools** — MCP tool schemas load via ToolSearch
- **Agentic retrieval** — Grep/Read thay vì preload
- **Compaction** — auto + /compact
- **Subagent isolation** — research đẩy ra subagent
- **Memory index** — MEMORY.md ~2k token, detail load on demand
- **Skills trigger-based** — skill không load trừ khi task match
- **Prompt caching** — system prompt + tool schemas + CLAUDE.md cached
- **@file tag** — user-directed JIT

## Prompt engineering trong system prompt

System prompt của Claude Code (~5000 token) là ví dụ điển hình:
- Identity: "You are Claude Code..."
- Environment info: OS, shell, cwd
- Tool use guidelines
- Git safety protocol
- Tone & style section
- Destructive action rules
- Output formatting
- Session-specific guidance
- Meta về skills/memory

Tất cả XML/markdown tags, constraints rõ ràng, few-shot examples cho task phức tạp.

## Evolution timeline (2025-2026)

| Date | Milestone |
|---|---|
| 2025-02 | Claude Code launch |
| 2025-Q2 | Skills beta, MCP ổn định |
| 2025-Q3 | Subagents framework |
| 2025-Q4 | Memory auto system |
| 2025-12 | Claude 4.5 release, Desktop app |
| 2026-01 | Plugin marketplace |
| 2026-02 | **Agent Teams** — multi-session collab |
| 2026-03 | Claude Opus 4.6 |
| 2026-04 | Latest (thời điểm tài liệu này) |

## Take-aways cho người xây harness của mình

1. **Đừng tin model** cho safety-critical action → hook/permission enforce
2. **Tool description = prompt** → viết kỹ như system prompt
3. **Memory file-based** hơn DB cho agent dev tooling
4. **Subagent là super power** cho context management
5. **Skills với trigger** thay vì monolithic CLAUDE.md
6. **Feedback loops nhanh** qua PostToolUse hook
7. **Observability từ ngày 1** — không gán sau
8. **Permission layer rõ ràng** — default deny, whitelist allow
9. **Let user augment** (CLAUDE.md, commands, hooks, skills)
10. **Version control mọi config** — `.claude/` trong git

## Kết

Claude Code không "magic" vì model. Nó là tổ hợp của:
- Prompt engineering kỹ lưỡng (system prompt)
- Context engineering (JIT, deferred, subagent)
- Harness engineering (permission, hook, memory, observability)

Đó là lý do nó khó "clone" đơn thuần. Không phải vì thiếu model tương đương, mà vì thiếu công sức design harness. Đây cũng là cơ hội: học từ Claude Code rồi build harness cho use case riêng của bạn.

---
**Hoàn thành 06.** Tiếp:
- [07. Cập nhật mới nhất →](../07-cap-nhat-moi/README.md)
