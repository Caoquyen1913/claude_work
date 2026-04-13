[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 📦 Plugins & Marketplace

## Khái niệm

**Plugin** = một bundle đóng gói gồm nhiều thành phần Claude Code vào 1 đơn vị cài đặt:

```
my-plugin/
├── plugin.json           # metadata
├── skills/               # SKILL.md files
├── agents/               # subagent definitions
├── commands/             # slash commands
├── hooks/                # hook scripts
├── mcp/                  # MCP server config
└── references/           # shared docs
```

Cài 1 plugin = setup sẵn toàn bộ workflow.

## Tại sao cần plugin?

Trước plugin, bạn phải:
1. Copy skills từ repo A
2. Copy hooks từ repo B
3. Cài MCP từ repo C
4. Copy commands từ gist
5. Merge settings.json thủ công
6. Hoping mọi thứ tương thích

Plugin: `claude plugin install <name>` → xong.

## plugin.json

```json
{
  "name": "webdev-kit",
  "version": "1.2.0",
  "description": "Full-stack web dev toolkit: React, Next.js, API",
  "author": "awesome-dev",
  "license": "MIT",
  "claudeCode": {
    "minVersion": "2.0.0"
  },
  "skills": [
    "skills/nextjs",
    "skills/react",
    "skills/api-design"
  ],
  "agents": [
    "agents/frontend-dev.md",
    "agents/api-designer.md"
  ],
  "commands": [
    "commands/scaffold.md",
    "commands/deploy.md"
  ],
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit", "command": "hooks/format.sh" }
    ]
  },
  "mcp": {
    "servers": {
      "context7": {
        "command": "npx",
        "args": ["-y", "@upstash/context7-mcp"]
      }
    }
  }
}
```

## CLI

```bash
# Search
claude plugin search react

# Install
claude plugin install awesome-dev/webdev-kit
claude plugin install ./local-plugin/
claude plugin install https://github.com/user/plugin

# List
claude plugin list
claude plugin list --installed

# Update
claude plugin update webdev-kit
claude plugin update --all

# Remove
claude plugin remove webdev-kit

# Info
claude plugin info webdev-kit
```

## Namespace

Khi install, content của plugin được namespace để tránh conflict:

- Skills: `/webdev:scaffold`, `/webdev:deploy` (plugin prefix)
- Commands: cùng prefix
- Agents: `webdev:frontend-dev`
- Hooks: apply riêng cho plugin, không trộn với user hooks

## Scopes

```bash
claude plugin install x --scope user    # ~/.claude/plugins/x
claude plugin install x --scope project # .claude/plugins/x (commit được)
claude plugin install x --scope local   # .claude/plugins/x (gitignore)
```

## Marketplace

Anthropic host registry công khai. Plus third-party registry.

### Registry
```json
// ~/.claude/config.json
{
  "registries": [
    "https://plugins.claude.com",
    "https://my-company.com/claude-plugins"
  ]
}
```

### Discovery
- `claude plugin search <keyword>` — tìm theo tên, description
- Web: [plugins.claude.com](https://plugins.claude.com) (hypothetical)
- GitHub topic: `claude-code-plugin`

## Plugin nổi tiếng (2026-04)

### Developer productivity
- **webdev-kit** — React/Next.js/Vue toolkit
- **python-ds** — Data science (pandas, numpy, notebook)
- **devops-kit** — Docker, K8s, Terraform
- **mobile-kit** — React Native, iOS, Android

### Workflow
- **gsd** — Get Shit Done (planning, execution, verification)
- **spec-driven** — spec-first development
- **tdd-kit** — TDD workflow với red-green-refactor

### Domain
- **security-audit** — security review, SAST, secret scan
- **accessibility** — a11y check
- **i18n** — internationalization

### SaaS integration
- **atlassian-suite** — Jira + Confluence
- **github-workflow** — PR, issue, actions
- **linear-suite** — Linear tracking

## Tạo plugin

### 1. Scaffold
```bash
claude plugin init my-plugin
cd my-plugin
```

Tạo structure:
```
my-plugin/
├── plugin.json
├── skills/
├── agents/
├── commands/
├── hooks/
├── README.md
└── LICENSE
```

### 2. Thêm content
- Viết SKILL.md trong `skills/`
- Viết agent định nghĩa trong `agents/`
- Viết hook script trong `hooks/`

### 3. Test local
```bash
claude plugin install ./my-plugin --scope local
claude plugin info my-plugin
```

### 4. Publish
```bash
claude plugin publish
# hoặc push lên GitHub với topic claude-code-plugin
```

## Best practices cho plugin author

1. **Single responsibility** — plugin 1 mục đích rõ
2. **Minimal permission** — chỉ tool cần thiết
3. **Version semver**
4. **README tốt** — use case, install, config
5. **Không hardcode secret**
6. **Test với Claude Code version mới nhất**
7. **License rõ ràng**
8. **Changelog**

## Security

Plugin = code thực thi. Cài plugin không verified = risk.

- **Review source** trước khi install
- **Prefer official / well-known authors**
- **Check permission request** của plugin
- **Sandbox**: plugin bị limit quyền giống user (Claude Code enforce)
- **Update định kỳ** — security patch

Anthropic registry có verification level:
- 🟢 Verified — Anthropic reviewed
- 🟡 Community — community votes
- 🔴 Unverified — raw

## Plugin vs individual component

| | Plugin | Individual |
|---|---|---|
| Install | 1 lệnh | Nhiều bước |
| Updatable | `plugin update` | Manual |
| Portable | Very | Phân mảnh |
| Curate | Author curates | Bạn pick |
| Flexibility | Less (bundle) | More |

Dùng plugin khi bạn muốn "opinionated setup". Dùng individual khi muốn control chi tiết.

## Tương lai

- **Team templates** — plugin bundle cả [Agent Teams](./agent-teams.md) config
- **Private marketplace** — enterprise internal
- **Plugin orchestration** — plugin phụ thuộc plugin khác
- **Auto-suggest** — Claude tự recommend plugin theo project type

---
**Tiếp theo:** [Prompt caching →](./prompt-caching.md)
