[← Docs](../README.md) / [Cookbook](./README.md)

# 🏗️ Demo Project — Kiến trúc tham khảo

Thư mục [`demo/`](../../demo/) chứa một project Next.js **giả lập** với cấu hình `.claude/` **đầy đủ, production-ready**. Copy về và sửa theo stack của bạn.

## Cấu trúc

```
demo/
├── README.md                        # giải thích demo
├── CLAUDE.md                        # instruction memory
├── package.json                     # stack info
├── .gitignore
└── .claude/
    ├── settings.json                # permission + hooks
    ├── commands/
    │   ├── commit.md                # /commit
    │   ├── review.md                # /review
    │   ├── test.md                  # /test
    │   ├── deploy-preview.md        # /deploy-preview
    │   └── scaffold.md              # /scaffold
    ├── agents/
    │   ├── code-reviewer.md         # reviewer subagent
    │   ├── planner.md               # planner subagent
    │   └── test-fixer.md            # test auto-fix
    ├── skills/
    │   ├── nextjs-helper/
    │   │   └── SKILL.md             # Next.js conventions
    │   └── api-design/
    │       └── SKILL.md             # API design checklist
    └── hooks/
        ├── format.sh                # auto-format
        ├── block-danger.sh          # block rm -rf etc
        ├── block-secrets.sh         # block .env write
        └── notify.sh                # desktop notification
```

## Mermaid diagram — kiến trúc demo

```mermaid
flowchart TB
    USER[👤 Developer] --> CLI[claude CLI]
    CLI --> CLAUDEMD[📄 CLAUDE.md]
    CLI --> SETTINGS[⚙️ settings.json]
    
    SETTINGS --> PERM[🔒 Permission<br/>allowedTools<br/>deniedTools]
    SETTINGS --> HOOKS[🪝 Hooks]
    
    HOOKS --> H1[format.sh]
    HOOKS --> H2[block-danger.sh]
    HOOKS --> H3[block-secrets.sh]
    HOOKS --> H4[notify.sh]
    
    CLI --> CMDS[⚡ Commands]
    CMDS --> C1[/commit/]
    CMDS --> C2[/review/]
    CMDS --> C3[/test/]
    CMDS --> C4[/deploy-preview/]
    CMDS --> C5[/scaffold/]
    
    CLI --> AGENTS[🤖 Subagents]
    AGENTS --> A1[code-reviewer]
    AGENTS --> A2[planner]
    AGENTS --> A3[test-fixer]
    
    CLI --> SKILLS[🎓 Skills]
    SKILLS --> S1[nextjs-helper]
    SKILLS --> S2[api-design]
    
    CLI -->|edit/bash/git| PROJ[💾 Project files]
    
    style CLI fill:#ffd8a8
    style CLAUDEMD fill:#ffe0e0
    style SETTINGS fill:#c3f0ca
    style PROJ fill:#e0f2ff
```

## Cách dùng

### 1. Copy vào project của bạn
```bash
cp -r demo/.claude your-project/
cp demo/CLAUDE.md your-project/
```

### 2. Sửa `CLAUDE.md` theo stack của bạn
- Thay "Next.js" bằng framework của bạn
- Thay commands (`pnpm dev` → `yarn dev`)
- Thêm gotchas của project bạn

### 3. Sửa `settings.json` theo nhu cầu
- Điều chỉnh `allowedTools` cho tool bạn dùng
- Bật/tắt hooks

### 4. chmod hooks
```bash
chmod +x .claude/hooks/*.sh
```

### 5. Test
```bash
cd your-project
claude
> /help                   # xem commands đã nạp
> /agents                 # xem subagents
> /hooks                  # xem hooks active
```

## Mapping demo → docs

| Thành phần demo | Docs giải thích |
|---|---|
| `CLAUDE.md` | [memory-system.md](../03-tinh-nang/memory-system.md) |
| `settings.json` | [cau-hinh-settings.md](../01-tong-quan/cau-hinh-settings.md) |
| `.claude/commands/` | [slash-commands.md](../03-tinh-nang/slash-commands.md) |
| `.claude/agents/` | [subagents.md](../03-tinh-nang/subagents.md) |
| `.claude/skills/` | [skills.md](../03-tinh-nang/skills.md) |
| `.claude/hooks/` | [hooks.md](../03-tinh-nang/hooks.md) |

## Learning path

1. Đọc `demo/CLAUDE.md` — thấy mẫu instruction memory tốt
2. Đọc `demo/.claude/settings.json` — permission + hooks config
3. Đọc 1-2 slash command — thấy frontmatter + body
4. Đọc 1 subagent definition
5. Đọc 1 skill
6. Đọc hooks
7. Customize cho project của bạn

## Kiểm tra setup bạn đã đúng

```bash
cd your-project
claude
```

```
> /help | head -20        # thấy commands custom chưa
> /agents                 # thấy subagents chưa
> /hooks                  # thấy hooks chưa
> /mcp                    # nếu có MCP
> /permissions            # xem allowed/denied tools
```

Nếu command nào không xuất hiện → check:
- File đúng path
- Frontmatter YAML valid
- `chmod +x` cho hooks

---

**Tất cả đã sẵn sàng!** Xem folder [`demo/`](../../demo/) để explore.
