# 🏗️ Demo — Claude Code Architecture Reference

Project giả lập Next.js với **setup `.claude/` hoàn chỉnh**, production-ready. Copy về project của bạn làm điểm khởi đầu.

## 📁 Cấu trúc

```
demo/
├── README.md                        # file này
├── CLAUDE.md                        # memory/instruction
├── package.json                     # minimal, chỉ để demo
├── .gitignore
└── .claude/
    ├── settings.json                # permission + hooks + MCP
    ├── commands/                    # slash commands custom
    │   ├── commit.md                # /commit
    │   ├── review.md                # /review
    │   ├── test.md                  # /test
    │   ├── deploy-preview.md        # /deploy-preview
    │   └── scaffold.md              # /scaffold <name>
    ├── agents/                      # subagent definitions
    │   ├── code-reviewer.md
    │   ├── planner.md
    │   ├── advisor.md               # 🆕 gray-area decision advisor
    │   └── test-fixer.md
    ├── skills/                      # skills
    │   ├── nextjs-helper/
    │   │   └── SKILL.md
    │   └── api-design/
    │       └── SKILL.md
    └── hooks/                       # hook scripts
        ├── format.sh
        ├── block-danger.sh
        ├── block-secrets.sh
        └── notify.sh
```

## 🎯 Mục đích

Chứng minh **cách tổ chức** một Claude Code project đàng hoàng. Tất cả file đều có comment giải thích. Không có code thật (không `src/`) — chỉ focus vào `.claude/`.

## 🚀 Dùng ngay

### 1. Copy
```bash
cp -r demo/.claude your-project/
cp demo/CLAUDE.md your-project/
```

### 2. Customize `CLAUDE.md`
Sửa theo stack thật của bạn (framework, commands, convention).

### 3. Customize `.claude/settings.json`
Điều chỉnh `allowedTools`, hooks, MCP server theo nhu cầu.

### 4. Chmod hooks
```bash
chmod +x .claude/hooks/*.sh
```

### 5. Test
```bash
cd your-project
claude
> /help
> /agents
> /hooks
```

## 📖 Tham khảo docs

- [Cấu hình settings.json](../docs/01-tong-quan/cau-hinh-settings.md)
- [Slash commands](../docs/03-tinh-nang/slash-commands.md)
- [Hooks](../docs/03-tinh-nang/hooks.md)
- [Subagents](../docs/03-tinh-nang/subagents.md)
- [Skills](../docs/03-tinh-nang/skills.md)
- [Memory system](../docs/03-tinh-nang/memory-system.md)
- [Cookbook](../docs/08-meo-cookbook/README.md)

## 🎨 Mermaid kiến trúc

```mermaid
flowchart TB
    DEV[👤 Developer] -->|claude| CLI
    
    subgraph CLI["📦 Claude Code Session"]
        CLAUDE_MD[📄 CLAUDE.md<br/>convention, stack]
        SETTINGS[⚙️ settings.json<br/>permission + hooks + MCP]
        
        subgraph EXT[".claude/ extensions"]
            CMDS[⚡ commands/]
            AGT[🤖 agents/]
            SK[🎓 skills/]
            HK[🪝 hooks/]
        end
    end
    
    CLI --> TOOLS[🔧 Tools:<br/>Read, Write, Edit, Bash, Grep...]
    TOOLS --> PROJ[💾 Your project files]
    
    HK -.fire on event.-> TOOLS
    SETTINGS -.config.-> TOOLS
    
    style CLI fill:#fff4e0
    style EXT fill:#e0f2ff
    style PROJ fill:#c3f0ca
```
