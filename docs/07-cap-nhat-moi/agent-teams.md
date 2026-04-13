[← Docs](../README.md) / [Cập nhật mới](./README.md)

# 👥 Agent Teams — Multi-agent Coordination (02/2026)

## Launch: 2026-02-05

Anthropic launched **Agent Teams** — cơ chế cho phép **nhiều Claude Code session độc lập collaborate, message nhau, và chia việc song song**. Đây là mở rộng lớn tiếp theo sau subagent.

## Khác biệt với subagent

| | Subagent | Agent Teams |
|---|---|---|
| Quan hệ | Hierarchy (boss → worker) | Peer (bình đẳng) |
| Context | Isolated 1 chiều | Shared messaging |
| Lifetime | Task 1 lần | Long-running |
| Communication | Parent → sub → parent | Any-to-any |
| Filesystem | Share hoặc worktree | Thường share nhưng có branch riêng |
| Decision | Parent quyết | Team quyết (consensus/lead) |

**Subagent** giống contractor: giao việc, nhận kết quả, xong.  
**Agent Team** giống một squad: nhiều thành viên, có role, communicate liên tục.

## Kiến trúc

```mermaid
flowchart TB
    USER[👤 User] --> ORCH[🎯 Team Orchestrator<br/>coordinator, không phải boss]
    ORCH --> A[🤖 Agent A<br/>Frontend]
    ORCH --> B[🤖 Agent B<br/>Backend]
    ORCH --> C[🤖 Agent C<br/>Tester]
    ORCH --> D[🤖 Agent D<br/>Reviewer]
    
    A <-.message.-> B
    B <-.message.-> C
    C <-.message.-> D
    A <-.message.-> D
    
    A --> BUS[(📬 Message bus<br/>Shared state<br/>Workspace)]
    B --> BUS
    C --> BUS
    D --> BUS
    
    style ORCH fill:#ffd8a8
    style BUS fill:#e0f2ff
    style A fill:#c3f0ca
    style B fill:#c3f0ca
    style C fill:#c3f0ca
    style D fill:#c3f0ca
```

Mỗi agent là một Claude Code session. Chúng share:
- Message bus (gửi message cho nhau)
- Workspace (filesystem)
- Task queue
- Optionally: memory/state

## Primitives

### Team
```bash
claude team create mobile-team
claude team list
claude team status mobile-team
claude team remove mobile-team
```

### Member
```bash
claude team add mobile-team --role frontend --model sonnet
claude team add mobile-team --role backend --model sonnet
claude team add mobile-team --role reviewer --model opus
```

### Task assignment
```bash
claude team assign mobile-team "Build login flow" --to frontend
claude team assign mobile-team "Build /auth API" --to backend
```

### Message
Agent trong team có tool `team_message`:
```python
team_message(to="reviewer", content="Can you check src/auth.ts for me?")
```

Recipient nhận message như prompt và respond.

### Channel / Broadcast
```python
team_broadcast(channel="general", content="Starting phase 2")
```

## Workflow ví dụ

User: *"Build a mobile app login với JWT, cả frontend và backend"*

Team setup:
- **Frontend agent** — React Native
- **Backend agent** — Node.js API
- **Reviewer** — Opus

```
1. Orchestrator decomposes task
2. Frontend + Backend nhận task của mình
3. Work in parallel
4. Frontend: team_message(backend, "API endpoint schema?")
   Backend: team_message(frontend, "POST /auth/login, body {email, password}, return {token, user}")
5. Each commit → Reviewer notified
   Reviewer: review, respond với feedback
6. All agents converge → orchestrator summary
```

## State sharing

### Option 1: File-based
- Shared working directory
- Git branch per agent
- Merge bởi orchestrator

### Option 2: Shared memory
- `~/.claude/teams/<team>/state.md`
- Key-value store
- Message log

### Option 3: External
- DB
- Redis
- S3

Claude Code 2026 support mặc định option 1 + 2.

## Coordination patterns

### 1. Leader-follower
Một agent lead, phân việc, aggregate. Giống subagent nhưng bình đẳng hơn.

### 2. Pipeline
Agent A → B → C → D tuần tự, mỗi agent 1 stage.

### 3. Reviewer-loop
Implementer + Reviewer ping-pong đến khi code OK.

### 4. Parallel divide-and-conquer
Tasks độc lập, assign round-robin, merge cuối.

### 5. Debate / Consensus
Hai agent argue về approach, agent thứ 3 arbiter.

## Configuration

```json
// .claude/teams/mobile.json
{
  "name": "mobile-team",
  "members": [
    {
      "name": "frontend",
      "model": "claude-sonnet-4-6",
      "skills": ["react-native"],
      "tools": ["Read", "Write", "Edit", "Bash(npm:*)"]
    },
    {
      "name": "backend",
      "model": "claude-sonnet-4-6",
      "skills": ["node-api"],
      "tools": ["Read", "Write", "Edit", "Bash"]
    },
    {
      "name": "reviewer",
      "model": "claude-opus-4-6",
      "skills": ["code-review"],
      "tools": ["Read", "Grep"]
    }
  ],
  "coordination": "reviewer-loop",
  "shared_workspace": true
}
```

## Invocation

```bash
claude team start mobile-team "Build login flow"
```

Hoặc qua UI: `/team start mobile-team`.

## Monitoring

```bash
claude team logs mobile-team
claude team tail mobile-team --member frontend
```

Dashboard hiển thị:
- Status mỗi agent (active/waiting/done)
- Message log
- Total cost
- Timeline

## Cost implications

- Multiple session = multiple token counts
- Message giữa agent = prompt mới cho recipient
- Easy to spend 3-5× so với 1 agent
- Recommend: budget + circuit breaker

## Khi nào dùng?

### ✅ Dùng khi
- Task có **phân mảnh rõ** (front/back, prod/test)
- Review-loop nặng (cần reviewer riêng)
- Exploration nhiều hướng song song
- Long-running project cần multiple expertise

### ❌ Không cần khi
- Task nhỏ (1 agent đủ)
- Linear work (pipeline đơn giản)
- Budget giới hạn

## Challenges

1. **Coordination overhead** — message ăn token
2. **State conflicts** — 2 agent edit cùng file
3. **Hallucinated communication** — agent "nhớ" message không có
4. **Debugging khó hơn** — multi-threaded agent loop
5. **Cost explosion** — dễ $100+ cho 1 task lớn

Best practice: start small, instrument kỹ, bound budget.

## Relationship với Subagent

Agent Team **không thay thế** subagent. Chúng bổ sung:
- Subagent: delegate task con, trả result
- Team: sustained multi-agent work

Một agent trong team có thể spawn subagent của chính nó. Lồng mạnh mẽ nhưng cần cẩn thận.

## Tài nguyên

- Anthropic blog Feb 2026: "Introducing Agent Teams"
- docs.claude.com/en/docs/claude-code/teams
- github.com/anthropics/claude-code/tree/main/examples/teams

## Outlook

Agent Teams là hướng đi lớn của 2026. Dự kiến:
- **Team marketplace** — share team configs
- **Cross-team communication** — team A call team B
- **Human-in-the-loop** — human là 1 member
- **Specialized team templates** — dev-team, research-team, ops-team

---
**Tiếp theo:** [Plugins →](./plugins.md)
