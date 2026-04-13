[← Docs](../README.md)

# 🍳 08. Mẹo & Cookbook

Công thức thực tế (recipe) cho các tình huống hàng ngày. Mỗi công thức gồm: **vấn đề**, **giải pháp**, **ví dụ**, **gotchas**.

## Mục lục

| File | Nội dung |
|---|---|
| [meo-hang-ngay.md](./meo-hang-ngay.md) | 30 mẹo dùng Claude Code hàng ngày |
| [cookbook-prompts.md](./cookbook-prompts.md) | 20 prompt template copy-paste |
| [cookbook-workflows.md](./cookbook-workflows.md) | Workflow end-to-end cho task phổ biến |
| [cookbook-hooks.md](./cookbook-hooks.md) | 15 hook script có sẵn |
| [cookbook-skills.md](./cookbook-skills.md) | Cách viết skills hiệu quả |
| [cookbook-subagents.md](./cookbook-subagents.md) | Công thức delegate subagent |
| [troubleshooting.md](./troubleshooting.md) | Fix lỗi phổ biến |
| [demo-project.md](./demo-project.md) | Giải thích demo architecture |

## 🎯 Demo kiến trúc

Xem thư mục [`demo/`](../../demo/) — một project Next.js giả lập với **`.claude/` setup hoàn chỉnh**:
- `CLAUDE.md` — instruction memory
- `.claude/settings.json` — permission + hooks config
- `.claude/commands/` — 5 custom slash commands
- `.claude/agents/` — 3 subagent definitions
- `.claude/skills/` — 2 skill examples
- `.claude/hooks/` — 4 hook scripts

Copy toàn bộ về project của bạn, sửa lại theo stack.

---
**Bắt đầu:** [Mẹo hàng ngày →](./meo-hang-ngay.md)
