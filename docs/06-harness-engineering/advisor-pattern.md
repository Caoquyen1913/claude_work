[← Docs](../README.md) / [Harness Eng](./README.md)

# 🧑‍⚖️ Advisor Pattern

## Vấn đề

Nhiều task có **"vùng xám"** (gray area) — nhiều approach đều hợp lý, trade-off khác nhau, phụ thuộc context mà Claude không biết. Ví dụ:

- *"Dùng REST hay GraphQL?"*
- *"Có nên tách module này ra package riêng?"*
- *"Single table inheritance hay separate tables?"*
- *"Server state management: Zustand, Jotai, hay TanStack Query?"*
- *"Fail fast hay retry với backoff?"*

Nếu Claude cứ chọn một cách → có thể đi sai hướng. Nếu hỏi user → user không đủ info để quyết. Cần một bước trung gian: **research và so sánh có cấu trúc, trả về options + recommendation**, để user approve trước khi implement.

Đó là **advisor pattern**.

## Triết lý

> Implementer có tay và chân. Planner có não. **Advisor có thính giác** — nó nghe nhiều nguồn, so sánh, rồi tư vấn, nhưng không quyết.

Advisor khác planner ở chỗ:
- **Planner**: *"Đây là cách làm X."* (một kế hoạch)
- **Advisor**: *"Có 3 cách làm X. So sánh đây. Tôi khuyên B vì... nhưng bạn quyết."*

Advisor tạo ra **decision artifact** để user review, không phải execution plan.

## Use cases

### 1. Technology choice
*"Cho feature real-time notification, nên dùng WebSocket, SSE, hay polling?"*

Advisor research 3 option, so sánh latency/complexity/infra cost, recommend dựa trên context project.

### 2. Architectural decision
*"Monolith này đã >100k LOC, có nên split microservice?"*

Advisor phân tích code seam, estimated effort, risk, recommend strategy (extract, strangler, rewrite).

### 3. Library selection
*"Thêm date library: date-fns, dayjs, luxon, hay temporal polyfill?"*

So sánh bundle size, API, maintenance, TypeScript support.

### 4. Refactor strategy
*"Migrate Redux sang Zustand: big bang hay incremental?"*

Phân tích số component affected, blast radius, testing strategy.

### 5. Config decision
*"Cache TTL nên 5 phút hay 1 giờ?"*

Dựa trên traffic pattern, data staleness tolerance, cost → recommend.

### 6. API design
*"Pagination offset hay cursor cho endpoint /orders?"*

Dựa trên data size, write patterns, client needs.

## Cấu trúc output

Advisor trả về **decision document** với format chuẩn:

```markdown
# Advisory: <Question>

## Context
<Tóm tắt tình huống + constraint hiện tại>

## Options

### Option A: <name>
**Summary**: 1 câu
**Pros**:
- ...
**Cons**:
- ...
**Effort**: <time estimate>
**Risk**: low/med/high
**Fit for our context**: ⭐⭐⭐ (1-5)

### Option B: <name>
...

### Option C: <name>
...

## Comparison table

| Dimension     | A        | B        | C        |
|---------------|----------|----------|----------|
| Performance   | ...      | ...      | ...      |
| Complexity    | ...      | ...      | ...      |
| Maintenance   | ...      | ...      | ...      |
| Cost          | ...      | ...      | ...      |
| Team familiar | ...      | ...      | ...      |

## Recommendation

**B** vì <2-3 lý do cụ thể referencing project context>.

## Caveats
- Nếu <X thay đổi>, option A sẽ tốt hơn
- Không chọn C vì <red flag>

## Questions for you

1. <Câu hỏi cần user trả trước khi quyết>?
2. <Câu hỏi>?

## Sources consulted
- <file trong repo đã read>
- <URL docs đã fetch>
- <git log pattern đã check>
```

User đọc xong → có đủ thông tin quyết định, không phải research lại từ đầu.

## Advisor subagent definition

`.claude/agents/advisor.md`:
```markdown
---
name: advisor
description: Gray-area decision advisor. Use when facing multiple reasonable approaches and need structured comparison before committing. Returns options + recommendation, not a plan.
model: claude-opus-4-6
tools: Read, Grep, Glob, WebSearch, WebFetch, Bash(git log:*)
---

Bạn là technical advisor chuyên cho các quyết định "vùng xám".

## Process

1. **Clarify question** — restate decision cần làm, 1 câu
2. **Gather context** — research:
   - Relevant files trong repo (Grep/Read)
   - Git history pattern gần đây (git log)
   - External docs/benchmark (WebSearch/WebFetch)
   - Existing project convention
3. **Brainstorm 3-5 options** — không giới hạn ở "obvious" choice
4. **Compare** theo dimensions phù hợp task
5. **Recommend** với reasoning cụ thể
6. **Surface questions** user cần trả

## Rules

- **KHÔNG implement** — advisor-only
- **KHÔNG quyết hộ user** — recommend với caveat
- **TÍNH đến project context** — không recommend chung chung
- **Dẫn sources** — mỗi claim cần evidence
- **Structured output** — follow template ở advisor-pattern.md docs
- **Minimum 3 options** — tránh false dichotomy
- **Brutally honest về trade-offs** — không sugar-coat

## Output

Follow template trong docs/06-harness-engineering/advisor-pattern.md.
Max 800 từ tổng.
```

## Khi nào spawn advisor?

### ✅ Dùng
- Quyết định có tác động kiến trúc dài hạn
- Nhiều approach đều có thực tế được dùng
- User chưa có opinion mạnh
- Reversibility thấp (khó đổi sau này)
- Risk cao nếu chọn sai

### ❌ Không cần
- Chỉ có 1 approach hợp lý
- Reversible trivially (config file)
- Đã có convention rõ trong CLAUDE.md
- Task implementation thẳng thắn

## Advisor vs các pattern khác

| Pattern | Output | Next step |
|---|---|---|
| **Explore** (subagent) | Facts, findings | Main agent decide + act |
| **Planner** (subagent) | 1 plan, executable | Main agent execute |
| **Advisor** (subagent) | Options + recommend | **User decides** |
| **Reviewer** (subagent) | Issues found | Main agent fix |
| **Debugger** (subagent) | Root cause + fix proposal | Main agent apply |

Advisor là pattern duy nhất **human-in-the-loop** bằng thiết kế. Nó cố tình trả quyết định lại cho user.

## Workflow ví dụ

```
User: "Cần thêm background job processing. Tôi không biết nên dùng gì."

Main agent: Spawn Advisor
  ↓
Advisor:
  - Grep codebase tìm sẵn có gì (BullMQ? nothing?)
  - Read package.json
  - Check Redis có chưa
  - WebSearch "node.js background job 2026 comparison"
  - WebFetch vercel docs về cron
  - Compare: BullMQ, Inngest, Trigger.dev, pg-boss, Vercel Cron
  - Return advisory doc

Main agent: trả doc cho user
  ↓
User: đọc, chọn Inngest, lý do: serverless-friendly
  ↓
Main agent: Spawn Planner("Implement Inngest integration")
  ↓
Planner: plan chi tiết
  ↓
Main agent: execute
```

3 subagent khác nhau, mỗi cái 1 vai trò, không chồng chéo.

## Multi-advisor debate

Pattern nâng cao: spawn **2-3 advisor parallel với role khác nhau**, rồi 1 advisor thứ 4 tổng hợp:

```python
# Architect's view
Agent(subagent_type="advisor", 
      prompt="From architect perspective, recommend X. Focus: maintainability, scalability.")

# Pragmatic's view
Agent(subagent_type="advisor",
      prompt="From pragmatic shipping perspective, recommend X. Focus: time-to-market, risk.")

# Cost-conscious view
Agent(subagent_type="advisor",
      prompt="From cost/infra perspective, recommend X. Focus: monthly bill, ops burden.")

# Synthesize
Agent(subagent_type="advisor",
      prompt="Here are 3 opinions: [paste]. Synthesize into a final recommendation.")
```

Giống panel of experts. Cost cao nhưng quyết định quan trọng xứng đáng.

## Gray areas vs clear choices

Advisor pattern chỉ đáng dùng cho **thật sự gray**. Đừng spawn advisor cho câu hỏi có answer rõ:

- ❌ *"Nên hash password bằng MD5 hay bcrypt?"* (bcrypt, không debate)
- ❌ *"Dùng `==` hay `===`?"* (`===`)
- ✅ *"Dùng React Query hay SWR?"* (gray — cả 2 đều OK)

## Advisor trong GSD ecosystem

GSD skill có `gsd-advisor-researcher` — spawned bởi `gsd:discuss-phase --mode advisor` khi gặp gray area trong planning phase. Nó nghiên cứu 1 quyết định cụ thể và trả về structured comparison table. Đây là ví dụ áp dụng pattern vào workflow thực tế.

## Best practices

1. **1 advisor = 1 decision** — không gộp nhiều câu hỏi
2. **Đủ context** — advisor cần project info để recommend relevant
3. **Force 3+ options** — tránh false dichotomy
4. **Structured format** — user compare dễ
5. **Recommend with caveats** — không tuyệt đối
6. **Surface unknowns** — câu hỏi user cần trả
7. **Budget reasonable** — advisor tốn token (Opus + research)
8. **Save output** — advisory doc là artifact, commit như ADR (Architecture Decision Record)

## Pattern ADR (Architecture Decision Record)

Output advisor có thể lưu thành ADR:

```
docs/adr/
  0001-use-inngest-for-background-jobs.md
  0002-pagination-strategy.md
  0003-state-management.md
```

ADR giữ lịch sử quyết định + lý do, valuable cho onboarding + future review.

---
**Tiếp theo:** [Deep Agents →](./deep-agents.md)
