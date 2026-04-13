[← Docs](../README.md) / [Tính năng](./README.md)

# 🌳 Worktree Isolation

**Git worktree** là feature của git cho phép **nhiều working tree cùng 1 repo**, mỗi cái ở branch khác nhau. Claude Code tận dụng feature này để chạy subagent trong **working tree riêng biệt**, không đụng vào file đang mở của bạn.

## Tại sao cần?

Khi subagent làm refactor lớn hoặc experiment, bạn không muốn nó:
- Đụng file bạn đang edit
- Làm mất uncommitted changes
- Chạy test với state code đang dở

Worktree giải quyết: subagent được cấp 1 bản copy riêng của repo, làm gì tùy ý, xong merge lại (hoặc discard).

## Cách dùng

### Qua Agent tool
```python
Agent(
  description="Experimental refactor",
  prompt="...",
  isolation="worktree"
)
```

Claude Code sẽ:
1. `git worktree add /tmp/claude-xxx <branch>`
2. Spawn subagent ở thư mục đó
3. Subagent làm việc độc lập
4. Xong:
   - Nếu có change → báo path + branch
   - Nếu không có change → tự xóa worktree

### Qua slash command
```
/worktree create feature-x
/worktree list
/worktree remove feature-x
```

### Qua tool EnterWorktree / ExitWorktree
Claude có thể tự tạo worktree inline để thử nghiệm:
```
EnterWorktree(branch="experiment-refactor")
... làm việc ...
ExitWorktree()  # apply hoặc discard
```

## Cấu trúc worktree

```
/your-project              ← main working tree (bạn)
/tmp/claude-agents/
  ├── refactor-abc/        ← worktree của agent 1, branch "wt-agent-1"
  ├── debug-xyz/           ← worktree của agent 2, branch "wt-agent-2"
  └── ...
```

Mỗi worktree có:
- Full checkout của file (nhưng share `.git/`)
- Branch riêng
- HEAD riêng
- Có thể checkout, commit độc lập

## Merge lại

Khi subagent xong và có change:

```bash
cd /your-project
git merge wt-agent-1                 # merge branch vào main
# hoặc
git cherry-pick <commit>             # chọn commit
# hoặc  
git worktree remove /tmp/claude-...  # discard
```

Claude Code có helper:
```
/worktree merge <name>
/worktree discard <name>
```

## Use cases

### 1. Experimental refactor
```python
Agent(
  prompt="Refactor auth module sang dependency injection",
  isolation="worktree"
)
```
Nếu fail → discard. Nếu OK → merge.

### 2. Parallel feature work
3 agent làm 3 feature độc lập:
```python
Agent(description="Feature A", isolation="worktree", run_in_background=true)
Agent(description="Feature B", isolation="worktree", run_in_background=true)
Agent(description="Feature C", isolation="worktree", run_in_background=true)
```
Mỗi agent ở worktree riêng → không conflict.

### 3. A/B implementation
```python
Agent(prompt="Implement feature với approach REST", isolation="worktree")
Agent(prompt="Implement feature với approach GraphQL", isolation="worktree")
```
Compare 2 branch, pick cái tốt hơn.

### 4. Safe testing
```python
Agent(
  prompt="Chạy migration trên full DB copy và verify",
  isolation="worktree"
)
```

## Workspace (gsd:new-workspace)

Một khái niệm cao cấp hơn worktree là **workspace** — do GSD skill cung cấp: copy cả repo + `.planning/` riêng, cho phép nhiều track song song.

```
/gsd:new-workspace feature-x
/gsd:list-workspaces
/gsd:remove-workspace feature-x
```

Workspace nặng hơn worktree (full copy) nhưng cô lập triệt để hơn.

## Lưu ý

- **Dung lượng**: mỗi worktree tốn disk (tuy share `.git/`, file checkout vẫn copy).
- **Lock file**: `pnpm-lock.yaml` có thể xung đột giữa worktree — coordinate qua branch policy.
- **IDE**: mở worktree trong cửa sổ IDE riêng để tránh nhầm.
- **Cleanup**: định kỳ `git worktree prune` để xóa worktree mồ côi.

## Best practices

1. **Dùng worktree cho refactor/experiment**, không phải cho bug fix nhỏ.
2. **Đặt tên branch có prefix** (`wt-agent-*`) để dễ cleanup.
3. **Không quên cleanup** — `git worktree list` định kỳ.
4. **Worktree ở `/tmp/` hoặc ngoài project dir** — không bị index bởi IDE chính.
5. **Commit liên tục trong worktree** — tránh mất khi discard nhầm.

---
**Tiếp theo:** [Background tasks →](./background-tasks.md)
