[← Docs](../README.md) / [Harness Eng](./README.md)

# 🕳️ Deep Agents

## Thế nào là "shallow" vs "deep"?

**Shallow agent** = agent chạy vài turn, gọi 1-2 tool, trả answer. Phần lớn LLM chatbot thuộc dạng này. Giới hạn:
- Không plan trước
- Không nhớ giữa các bước dài
- Không tổ chức subtask
- Không tự điều phối
- Cố giải task 1 shot, fail thì... fail

**Deep agent** = agent có **4 năng lực cốt lõi** mà shallow agent thiếu:

1. **Planning tool** — TodoWrite hoặc equivalent, để chia task lớn thành todo list
2. **Sub-agents** — delegate subtask để isolate context
3. **File-system / memory** — "virtual scratchpad" persist trong task
4. **Detailed system prompt** — dạy agent cách dùng 3 thứ trên

Deep agents có thể giải task **kéo dài hàng giờ** với **hàng trăm tool call** mà không lạc.

## Nguồn gốc

Khái niệm "deep agent" phổ biến từ giữa 2025, sau khi:
- **Anthropic Claude 4** ra mắt với extended thinking
- **OpenAI Deep Research** (GPT-4o-based) demo task chạy 5-30 phút
- **LangChain deepagents** package — implement pattern này một cách modular
- **Claude Code** tự nó là một "deep agent" production

Từ đó, nhiều team nhận ra: với model 2025+, **cách organize loop quan trọng hơn model**. Cùng Claude 4.6, một harness shallow giải được task 5 phút, deep harness giải task 5 giờ.

## 4 trụ cột của deep agent

### 1. Planning tool

Không phải "nghĩ trước khi làm". Là **todo list explicit**, model tự add/update/complete item.

```
TodoWrite([
  { id: 1, content: "Grep codebase for auth module", status: "in_progress" },
  { id: 2, content: "Read auth.ts, session.ts", status: "pending" },
  { id: 3, content: "Design migration plan", status: "pending" },
  { id: 4, content: "Implement phase 1: new session store", status: "pending" },
  ...
])
```

Lý do quan trọng:
- **Model tự discipline** — thấy list dài dang dở → biết chưa xong
- **Progress visible** — user thấy tiến độ
- **Restart-safe** — đóng session → mở lại, list còn đó
- **Forces decomposition** — tránh "do everything"

Claude Code có built-in `TaskCreate`/`TaskUpdate`/`TaskList`. Xem [02/task-tools.md](../02-tools/task-tools.md).

### 2. Sub-agents

Spawn Claude con cho subtask. Đã bàn kỹ ở [03/subagents.md](../03-tinh-nang/subagents.md) và [05/sub-agent-context.md](../05-context-engineering/sub-agent-context.md).

Trong deep agent pattern, subagent đóng vai **"quarantine cho context"**: task nào có thể nuốt 50k token → đẩy ra, nhận lại 2k summary.

Ví dụ cụ thể trong deep agent:
```
Main agent thấy todo #1: "Research A, B, C"
  ↓
Spawn 3 research subagents parallel
  ↓
Mỗi subagent chạy 20 tool call độc lập, context riêng
  ↓
Main agent nhận 3 summary, compile, main context chỉ +6k
```

Không có subagent, main agent sẽ blow context ở todo #3, chưa kịp tới #10.

### 3. File-system memory

Đây là điểm **nhiều người bỏ qua**. Deep agent dùng **file** làm "extended memory":

- Scratchpad thinking → `.claude/scratch/<task>/thought.md`
- Research findings → `.claude/scratch/<task>/research.md`
- Draft code → `.claude/scratch/<task>/draft-v1.ts`
- State giữa turn → `.claude/scratch/<task>/state.json`

Tại sao file thay vì context?
- **Persist qua restart**
- **Reference bằng @file, không tốn context khi không cần**
- **Viewable bởi human** — debug dễ
- **Checkpointable** — commit snapshot
- **Multi-agent share** — nhiều agent đọc cùng 1 file

LangChain deepagents implement **virtual filesystem** — in-memory fake FS tool (`write_file`, `read_file`, `ls`, `edit_file`). Claude Code dùng **filesystem thật** — đơn giản hơn, mạnh hơn.

### 4. Detailed system prompt

Deep agent KHÔNG work nếu system prompt chỉ "you are a helpful assistant". Cần hướng dẫn cụ thể:
- Khi nào dùng todo
- Khi nào spawn subagent
- Khi nào ghi file scratch
- Khi nào checkpoint
- Khi nào dừng
- Format output final

Claude Code có system prompt ~5000 token chỉ dạy những thứ này. Đây là **prompt engineering ở cấp harness**, không phải user-level.

## So sánh shallow vs deep

| Capability | Shallow | Deep |
|---|---|---|
| Task duration | Seconds-minutes | Minutes-hours |
| Tool calls | 1-10 | 10-1000 |
| Context growth | Linear with turns | Managed via subagent + file |
| Recovery from error | Retry or fail | Update plan, reroute |
| Multi-step task | Often fail mid | Complete via todo |
| User visibility | "Thinking..." | Explicit todo progress |
| Budget predictability | Low | Higher (bounded via plan) |

## Claude Code như deep agent

Claude Code đã triển khai tất cả 4 trụ cột:

1. **Planning**: `TaskCreate/Update/List`
2. **Sub-agents**: `Agent` tool với isolation
3. **File memory**: CLAUDE.md + `.claude/memory/` + scratch files
4. **System prompt**: ~5000 token dạy pattern

Điều này làm Claude Code **thực sự deep**, không phải "chatbot with tools".

## Pattern cho task deep

### Pattern A: Research-heavy deep task

```
1. TodoWrite([research items])
2. For each research item → spawn explorer subagent (parallel)
3. Collect summaries → write to scratch/research.md
4. Read scratch/research.md + todo → synthesize
5. TodoWrite(update, add implement items)
6. Execute implement todo one by one
7. Periodic checkpoint: commit + update todo status
```

### Pattern B: Long refactor

```
1. Advisor → decision on approach
2. Planner → detailed plan (multi-phase)
3. TodoWrite with all phases
4. Per phase:
   a. TaskUpdate(phase, in_progress)
   b. Implement
   c. Run test
   d. If fail → debugger subagent
   e. Commit
   f. TaskUpdate(phase, completed)
5. Final review → code-reviewer subagent
```

Có thể kéo dài nhiều giờ, nhiều session, nhưng bounded và trackable.

### Pattern C: Autonomous task

```
1. User: "Research X and write a report"
2. Agent:
   a. TodoWrite([research, outline, write, review])
   b. Explorer subagents (parallel)
   c. Scratch research summary
   d. Outline → write scratch
   e. Draft section by section → scratch files
   f. Reviewer subagent → feedback
   g. Revise → scratch
   h. Final compile → report.md
3. User thấy full artifact, kiểm tra scratch files nếu muốn audit
```

## Key enablers

### Extended thinking
Claude 4.x có thinking budget — trước khi act, nghĩ nội bộ vài nghìn token. Deep agents dùng nó để plan mid-task.

### Prompt caching
Deep agent có system prompt dài + nhiều tool schema. Nếu không cache, cost bùng nổ. Cache 90% prefix → economical.

### Streaming
User xem progress realtime → trust agent tiếp tục chạy lâu.

### Checkpoint / resume
Deep task >30 phút nên có checkpoint (git commit, scratch save). Crash → resume từ checkpoint, không mất hết.

## Pitfalls của deep agent

### 1. Planning over-head
Todo quá chi tiết → tốn time plan, chưa kịp làm.  
Rule: todo cho milestone level, không micro-step.

### 2. Context explosion qua subagent return
Subagent summary vẫn dài → main context phình.  
Rule: enforce max-word cho subagent output.

### 3. File sprawl
Scratch files không cleanup → messy repo.  
Rule: gitignore `.claude/scratch/`, cleanup sau task.

### 4. Infinite loop
Todo không có stop condition, agent cứ add todo.  
Rule: max todo count, max total runtime.

### 5. Wrong decomposition
Todo chia sai → agent loop giữa các item.  
Rule: review plan trước khi execute (plan mode).

### 6. Hallucinate progress
Agent đánh dấu todo "done" mà chưa thực sự.  
Rule: hook verify (chạy test) trước khi mark done.

## Benchmark: deep vs shallow

Với task **"Implement full OAuth flow with Google + GitHub"**:

| | Shallow Claude 4 | Deep Claude Code |
|---|---|---|
| Success rate | ~40% | ~85% |
| Avg duration | 3 min (fail) / 15 min (success) | 45 min |
| Tool calls | ~15 | ~80 |
| Context peak | 50k | 25k (due subagent) |
| Cost | $0.40 (even when fail) | $1.20 |
| User interventions needed | 3-5 | 0-1 |

Deep cost hơn 3×, nhưng success 2× → net ROI positive cho task thực tế.

## Khi KHÔNG cần deep

- Task <5 tool call
- Task <5 phút
- Single-shot Q&A
- Code completion
- Đã biết chính xác cần làm gì

Deep agent là overkill cho task nhỏ — overhead của planning/subagent/scratch ăn hết.

## Implementing deep agent của riêng bạn

Nếu dùng Claude Agent SDK thay vì CLI:

```python
from claude_agent import Agent, tool

# 1. Planning tool
@tool
def write_todo(items: list[str]) -> str:
    todos.update(items)
    return f"Saved {len(items)} todos"

# 2. Virtual filesystem
@tool  
def write_file(path: str, content: str) -> str:
    files[path] = content
    return "ok"

@tool
def read_file(path: str) -> str:
    return files.get(path, "not found")

# 3. Sub-agent spawn
@tool
def spawn_subagent(task: str, prompt: str) -> str:
    sub = Agent(model="claude-sonnet-4-6", system_prompt="...")
    return sub.run(prompt).final_text

# 4. Detailed system prompt
DEEP_SYSTEM = """
Bạn là deep agent. Với task dài:
1. Đầu tiên: write_todo(items) chia task
2. Với research: spawn_subagent để isolate context
3. Với kết quả trung gian: write_file scratch
4. Update todo status mỗi khi xong 1 item
5. Dừng khi tất cả todo completed
...
"""

agent = Agent(
    model="claude-opus-4-6",
    system_prompt=DEEP_SYSTEM,
    tools=[write_todo, write_file, read_file, spawn_subagent, ...]
)
```

Đây là essence. Claude Code built-in nhiều hơn, nhưng concept giống nhau.

## Tham khảo

- LangChain `deepagents` package — ref implementation
- Anthropic blog: "Building effective agents" (2024)
- Claude Code itself — best-in-class deep agent hiện tại (2026)
- OpenAI Deep Research — cùng concept, khác vendor

## Takeaways

1. Deep agent = **planning + subagent + file memory + detailed prompt**
2. Không phải model vấn đề — là **harness pattern**
3. Claude Code sẵn có tất cả — dùng đúng là deep agent
4. Deep đắt hơn shallow 2-3× nhưng thành công hơn nhiều ở task phức tạp
5. Build deep agent của riêng bạn với Agent SDK nếu ngoài CLI

---
**Tiếp theo:** [Case study: Claude Code →](./case-study-claude-code.md)
