[← Docs](../README.md) / [Cookbook](./README.md)

# 🔄 Cookbook — End-to-End Workflows

Workflow hoàn chỉnh cho task phổ biến, mỗi cái gồm các bước với slash commands + prompts.

## 🚀 WF1: Onboard vào codebase mới

```bash
cd new-project
claude
```

```
> /init
> đây là repo gì? tóm tắt kiến trúc, stack, entry point
> @package.json @tsconfig.json @README.md  liệt kê convention chính
> # ghi vào CLAUDE.md các convention vừa tìm ra
> @src tìm entry point và follow luồng main
```

Sau ~5 phút có:
- CLAUDE.md auto-generated
- Hiểu tổng quan
- Biết entry point

## 🐛 WF2: Fix bug từ Sentry

```
> @[stack_trace_link] phân tích stack trace này
> @src/[suspected-file] đọc code quanh line [N]
> [Plan mode] đề xuất fix + test regression
> [approve plan]
> thực thi plan
> /commit
```

Commit message auto-generated theo convention.

## ✨ WF3: Thêm feature mới

### Phase 1: Plan
```
[Shift+Tab → plan mode]
> Thêm feature [X]. Yêu cầu: [...]
> [Claude write plan]
> [user edit plan nếu cần]
> [ExitPlanMode approval]
```

### Phase 2: Execute
```
> theo plan trên, implement phase 1: [...]
> chạy test, verify
> implement phase 2: [...]
> chạy test
> ...
```

### Phase 3: Review & ship
```
> /review
> [fix issue]
> /commit
> /pr
```

## 🔧 WF4: Refactor cô lập

```
> Agent(prompt="...refactor...", isolation="worktree")
> [chờ subagent]
> [nếu OK] merge worktree
> [nếu không] discard worktree
```

Không đụng working tree chính.

## 📦 WF5: Setup project mới với Claude Code

```bash
cd new-project
claude
```

```
> /init                                    # tạo CLAUDE.md template
> đề xuất cấu trúc .claude/ cho dự án [stack]
> tạo .claude/settings.json với allowedTools phù hợp
> tạo .claude/commands/commit.md theo convention [angular/conventional]
> tạo .claude/hooks/format.sh auto-format sau Edit
> tạo .claude/agents/code-reviewer.md
```

Sau ~10 phút: `.claude/` đầy đủ, commit được, team clone về là có.

## 🔍 WF6: Security audit

```
> Agent(
    subagent_type="general-purpose",
    prompt="""
    Security audit toàn bộ src/. Check:
    - Input validation
    - SQL injection
    - XSS
    - Auth bypass
    - Secret in log
    - Unsafe deserialization
    
    Return: table file + line + severity + fix suggestion.
    Under 500 words.
    """,
    run_in_background=true
  )
> [tiếp tục work khác]
> [notification về] -> review report
```

## 🧪 WF7: Test coverage improvement

```
> chạy `pnpm test -- --coverage` và report top 5 file coverage thấp nhất
> @[file1] viết test cho các function chưa cover
> chạy test, verify pass
> /commit
> [lặp cho file2-5]
```

## 🚢 WF8: Deploy preview

```
> /deploy-preview                          # custom command
  # gồm: build, test, deploy vercel, post URL to PR
```

Xem demo [`.claude/commands/deploy-preview.md`](../../demo/.claude/commands/deploy-preview.md).

## 📝 WF9: Generate changelog cho release

```bash
claude -p "
Đọc git log từ tag v1.0.0 đến HEAD.
Phân loại commit theo Keep a Changelog format:
- Added, Changed, Deprecated, Removed, Fixed, Security.
Output CHANGELOG.md section cho version [X].
" --allowedTools "Bash(git:*),Write" > CHANGELOG-new.md
```

Headless — không cần mở interactive.

## 🔄 WF10: Dependency update audit

```
> Agent(
    prompt="""
    Chạy `pnpm outdated`. Với mỗi package:
    - Major bump → check CHANGELOG/release notes via WebFetch
    - Minor/patch → auto suggest update
    - Security advisory → mark urgent
    
    Output table: package, current, latest, risk, action.
    """
  )
> [review]
> update các package an toàn
> /commit  
```

## 🎯 WF11: TDD cycle

```
> viết test cho behavior [X] — chưa implement logic
> chạy test → fail (red)
> implement minimum để pass
> chạy test → pass (green)
> refactor giữ test pass
> /commit "feat: [X]"
```

Lặp cho mỗi sub-feature.

## 🗂️ WF12: Repo migration (monorepo split)

```
[Shift+Tab → plan mode]
> Tách package [X] ra repo riêng.
>  - Giữ git history của X
>  - Update import trong remaining repo
>  - Setup CI mới cho repo X
> Plan chi tiết từng bước.
[approve]
> execute step 1
> test
> execute step 2
> ...
```

Dùng plan mode rất đáng vì task risky.

---
**Tiếp theo:** [Cookbook Hooks →](./cookbook-hooks.md)
