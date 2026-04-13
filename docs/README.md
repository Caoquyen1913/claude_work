# 📚 Claude Code — Bộ tài liệu nghiên cứu toàn diện

> Tài liệu tiếng Việt chi tiết về Claude Code, hệ sinh thái công cụ, và 3 lĩnh vực engineering cốt lõi cho LLM agents: **Prompt / Context / Harness Engineering**.
>
> Cập nhật: **Tháng 4/2026** — bao phủ Claude 4.6, Skills system, Agent Teams, 1M context window.

## 🗺️ Bản đồ tổng quan

```mermaid
mindmap
  root((Claude Code))
    Tổng quan
      Cài đặt
      Agent loop
      settings.json
      CLAUDE.md
    Tools
      Read/Write/Edit
      Grep/Glob
      Bash
      Web
      Task
      Agent
      MCP
    Tính năng
      Slash commands
      Hooks
      Subagents
      Skills
      Memory
      Plan mode
    Prompt Eng
      XML tags
      Few-shot
      System prompt
      Agent prompt
    Context Eng
      Window 200k/1M
      Compaction
      Just-in-time
      Sub-agent isolation
    Harness Eng
      Tool design
      Permission
      Feedback loops
      Observability
    Cập nhật 2025-2026
      Claude 4.6
      Skills
      Agent Teams
      Plugins
      1M context
```

---

## 🗺️ Mục lục

### [01. Tổng quan Claude Code](./01-tong-quan/README.md)
Claude Code là gì, kiến trúc, cài đặt, cấu hình cơ bản.
- [Claude Code là gì?](./01-tong-quan/README.md)
- [Cài đặt & Môi trường](./01-tong-quan/cai-dat.md)
- [Kiến trúc agent loop](./01-tong-quan/kien-truc.md)
- [Cách sử dụng cơ bản](./01-tong-quan/cach-su-dung-co-ban.md)
- [Cấu hình & settings.json](./01-tong-quan/cau-hinh-settings.md)

### [02. Built-in Tools](./02-tools/README.md)
Toàn bộ công cụ tích hợp sẵn của Claude Code.
- [Tổng quan tools](./02-tools/README.md)
- [File tools — Read, Write, Edit](./02-tools/file-tools.md)
- [Search tools — Glob, Grep](./02-tools/search-tools.md)
- [Bash tool](./02-tools/bash-tool.md)
- [Web tools — WebFetch, WebSearch](./02-tools/web-tools.md)
- [Task tools — Todo system](./02-tools/task-tools.md)
- [Agent/Subagent tool](./02-tools/agent-tool.md)
- [MCP tools](./02-tools/mcp-tools.md)

### [03. Tính năng nâng cao](./03-tinh-nang/README.md)
Hooks, Skills, Subagents, MCP, Plan mode, Memory…
- [Slash Commands](./03-tinh-nang/slash-commands.md)
- [Hooks system](./03-tinh-nang/hooks.md)
- [Subagents](./03-tinh-nang/subagents.md)
- [MCP Servers](./03-tinh-nang/mcp-servers.md)
- [Skills (mới 2025-2026)](./03-tinh-nang/skills.md)
- [Memory system & CLAUDE.md](./03-tinh-nang/memory-system.md)
- [Plan Mode](./03-tinh-nang/plan-mode.md)
- [Worktree isolation](./03-tinh-nang/worktree-isolation.md)
- [Background tasks](./03-tinh-nang/background-tasks.md)
- [IDE Integration](./03-tinh-nang/ide-integration.md)
- [Headless mode & CI/CD](./03-tinh-nang/headless-mode.md)
- [Keybindings](./03-tinh-nang/keybindings.md)

### [04. Prompt Engineering](./04-prompt-engineering/README.md)
Nghệ thuật viết prompt cho Claude.
- [Tổng quan](./04-prompt-engineering/README.md)
- [Nguyên tắc cơ bản](./04-prompt-engineering/nguyen-tac-co-ban.md)
- [Kỹ thuật nâng cao](./04-prompt-engineering/ky-thuat-nang-cao.md)
- [XML tags — phong cách Anthropic](./04-prompt-engineering/xml-tags-anthropic.md)
- [System prompts](./04-prompt-engineering/system-prompts.md)
- [Prompt cho agent](./04-prompt-engineering/prompt-cho-agents.md)
- [Anti-patterns](./04-prompt-engineering/anti-patterns.md)

### [05. Context Engineering](./05-context-engineering/README.md)
Khoa học quản lý context window (theo Anthropic 2025).
- [Context engineering là gì?](./05-context-engineering/README.md)
- [Context window](./05-context-engineering/context-window.md)
- [Quản lý context (compaction, pruning)](./05-context-engineering/quan-ly-context.md)
- [Retrieval & RAG](./05-context-engineering/retrieval-rag.md)
- [Just-in-time context](./05-context-engineering/just-in-time-context.md)
- [Memory & state](./05-context-engineering/memory-va-state.md)
- [Sub-agent context](./05-context-engineering/sub-agent-context.md)

### [06. Harness Engineering](./06-harness-engineering/README.md)
Thiết kế hệ thống runtime xung quanh LLM — khái niệm mới.
- [Harness engineering là gì?](./06-harness-engineering/README.md)
- [Agent loop architecture](./06-harness-engineering/agent-loop.md)
- [Tool design](./06-harness-engineering/tool-design.md)
- [Permission & safety](./06-harness-engineering/permission-safety.md)
- [Feedback loops](./06-harness-engineering/feedback-loops.md)
- [Observability](./06-harness-engineering/observability.md)
- [🧑‍⚖️ Advisor Pattern](./06-harness-engineering/advisor-pattern.md)
- [🕳️ Deep Agents](./06-harness-engineering/deep-agents.md)
- [Case study: Claude Code](./06-harness-engineering/case-study-claude-code.md)

### [08. 🍳 Mẹo & Cookbook](./08-meo-cookbook/README.md)
Công thức thực tế, template prompt, workflow, hook scripts, troubleshooting.
- [30 mẹo hàng ngày](./08-meo-cookbook/meo-hang-ngay.md)
- [Cookbook Prompts](./08-meo-cookbook/cookbook-prompts.md)
- [Cookbook Workflows](./08-meo-cookbook/cookbook-workflows.md)
- [Cookbook Hooks](./08-meo-cookbook/cookbook-hooks.md)
- [Cookbook Skills](./08-meo-cookbook/cookbook-skills.md)
- [Cookbook Subagents](./08-meo-cookbook/cookbook-subagents.md)
- [Troubleshooting](./08-meo-cookbook/troubleshooting.md)
- [Demo project](./08-meo-cookbook/demo-project.md)

### 🏗️ [Demo Architecture](../demo/)
Project Next.js giả lập với `.claude/` setup hoàn chỉnh — copy về dùng ngay.

### [07. Cập nhật mới nhất 2025-2026](./07-cap-nhat-moi/README.md)
Timeline release, Claude 4.6, Skills, Agent Teams, 1M context.
- [Timeline 2025-2026](./07-cap-nhat-moi/timeline-2025-2026.md)
- [Models Claude 4.x](./07-cap-nhat-moi/models-claude-4-x.md)
- [Skills system](./07-cap-nhat-moi/skills-system.md)
- [Claude Agent SDK](./07-cap-nhat-moi/agent-sdk.md)
- [☁️ Claude Managed Agents](./07-cap-nhat-moi/managed-agents.md)
- [MCP updates](./07-cap-nhat-moi/mcp-moi.md)
- [1M context window](./07-cap-nhat-moi/1m-context.md)
- [Agent Teams (mới 02/2026)](./07-cap-nhat-moi/agent-teams.md)
- [Plugins & Marketplace](./07-cap-nhat-moi/plugins.md)
- [Prompt caching](./07-cap-nhat-moi/prompt-caching.md)

---

## 🎯 Đối tượng tài liệu

- **Developer** mới dùng Claude Code → bắt đầu từ [01-tong-quan](./01-tong-quan/README.md)
- **Power user** muốn tùy biến sâu → đọc [03-tinh-nang](./03-tinh-nang/README.md)
- **Agent builder / AI engineer** → đọc [04](./04-prompt-engineering/README.md), [05](./05-context-engineering/README.md), [06](./06-harness-engineering/README.md)
- **Người theo dõi công nghệ** → xem [07-cap-nhat-moi](./07-cap-nhat-moi/README.md)

## 📖 Nguồn tham khảo chính

- [docs.claude.com/claude-code](https://docs.claude.com/en/docs/claude-code) — Tài liệu chính thức
- [anthropic.com/engineering](https://www.anthropic.com/engineering) — Blog kỹ thuật Anthropic
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) — Release notes
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Cộng đồng

## 📝 Quy ước

- Thuật ngữ tiếng Anh (tool, hook, prompt, agent, context...) được giữ nguyên
- Mỗi file có breadcrumb ở đầu
- Liên kết giữa các file dùng relative path
- Code block luôn có syntax highlighting
