[← Docs](../README.md) / [Harness Eng](./README.md)

# 🔄 Feedback Loops

Agent tự sửa được nếu có **feedback nhanh, rõ, actionable**. Không có feedback → agent output gì user nhận nấy, không có cơ hội self-correct.

Đây là concept trung tâm của harness engineering.

## Nguyên lý

```mermaid
flowchart LR
    A[🤖 Agent action] --> S[💾 System state]
    S --> SIG[📡 Signal<br/>linter/test/type]
    SIG --> A2[🤖 Agent next action]
    A2 -.loop.-> A
    
    style A fill:#c3f0ca
    style SIG fill:#ffe0a0
    style A2 fill:#c3f0ca
```

Nếu loop ngắt (agent không thấy signal), agent không học được nó vừa làm đúng/sai.

## Các loại feedback

### 1. Tool result (direct)
```
Edit(...) → "File updated successfully"
```
Direct, đã có. Cơ bản nhất.

### 2. Exit code
```
Bash("npm test") → exit 1, stderr: "2 tests failed"
```
Agent đọc exit code + stderr → biết fail → debug.

### 3. Linter / type checker
Không phải user chạy — **harness tự chạy** sau khi agent edit:
```
PostToolUse hook:
  Edit(src/app.ts) → run tsc → error → inject vào context
```
Agent thấy type error → fix ngay vòng sau.

### 4. Test suite
```
PostToolUse hook:
  Edit(src/**) → run jest only on affected files → output
```
Rất mạnh — agent biết liền code mới có phá gì không.

### 5. Runtime check
Start dev server, smoke test endpoint, capture log. Phù hợp cho UI changes.

### 6. Visual diff (UI)
Screenshot before/after, diff pixel, flag bất thường. Dùng cho design-sensitive change.

### 7. User correction
User correct agent → agent tăng memory "feedback" type → session sau không lặp lại.

## Implementation qua hooks

Claude Code's hooks chính là **hệ thống feedback loop**:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": ".claude/hooks/check-edit.sh"
      }
    ]
  }
}
```

`check-edit.sh`:
```bash
#!/bin/bash
file="$CLAUDE_FILE_PATH"
case "$file" in
  *.ts|*.tsx)
    # type check
    npx tsc --noEmit "$file" 2>&1 | head -20
    ;;
  *.py)
    ruff check "$file" 2>&1
    mypy "$file" 2>&1 | head -20
    ;;
esac
```

Output hook → inject vào conversation → Claude đọc → fix.

## Fast feedback = good feedback

Feedback càng nhanh, agent càng hiệu quả. Chuẩn:

| Type | Target latency |
|---|---|
| Syntax check | <100ms |
| Type check (incremental) | <2s |
| Unit test affected | <10s |
| Full test suite | <60s |
| E2E | khi cần |

Nếu feedback > 60s, agent sẽ accumulate nhiều change trước khi biết fail → khó debug. Tối ưu để feedback nhanh.

## Fail-first vs fail-fast

- **Fail-first** = hook block action ngay nếu tiên nghiệm sai (PreToolUse)
- **Fail-fast** = để action xảy ra, detect fast, rollback (PostToolUse + undo)

Claude Code dùng cả 2:
- Fail-first: deniedTools chặn dangerous command
- Fail-fast: hook post check, hoặc agent retry sau khi thấy test fail

## Feedback loop patterns

### 1. Red-green-refactor cho agent
```
1. Write test
2. Run test → red
3. Write code
4. Run test → green
5. Refactor
6. Run test → still green
```

Agent có thể follow pattern này nếu prompt đúng + test feedback nhanh.

### 2. Lint-then-test
```
Edit → lint → (fix) → tsc → (fix) → test → done
```
Staged feedback, mỗi stage nhanh.

### 3. Self-critique
```
After Edit:
  Read file back
  Check for:
    - TODO left
    - console.log
    - magic number
    - missing error handling
  Fix if found
```
Khuyến khích trong prompt.

### 4. Reviewer subagent
```
After commit:
  Spawn code-reviewer subagent
  Pass diff
  Get review
  Apply suggestions
```

## Negative feedback loops (avoid)

### 1. Infinite retry
Agent thấy lỗi → retry → vẫn fail → retry → ... (same action). Phải có **max retry** và **different strategy** rule.

### 2. Feedback flooding
Hook output 500 dòng lỗi → Claude context đầy → không focus. Giới hạn output.

### 3. Misleading signal
Test pass vì test bị bỏ qua → agent tin đã fix → thực ra chưa. Harness phải catch (ví dụ: fail if tests skipped).

### 4. Slow feedback
Test chạy 5 phút → agent làm nhiều việc trước khi biết fail → hard debug.

### 5. Noisy feedback
Warning không quan trọng lẫn error → Claude tốn chu kỳ phân loại. Normalize output.

## Metric-driven improvement

Harness có thể track:
- Success rate sau feedback iterations
- Average iterations to green test
- Common error categories

Dùng metric để cải thiện:
- Thêm linter detect error phổ biến
- Update system prompt dạy tránh error
- Thêm tool giúp debug

## Ví dụ thực tế: GSD nyquist validator

GSD (Get Shit Done) có subagent `gsd-nyquist-auditor` — sau mỗi phase, agent tự generate test để validate phase đạt target. Đây là **meta feedback loop**: agent tự tạo validator rồi self-check.

## Relationship với observability

Feedback loop = realtime signal cho agent tự sửa.  
Observability = offline signal cho human debug.

Cả 2 đều cần. Xem [observability.md](./observability.md).

## Best practices

1. **Hook PostToolUse là chỗ chính** để thêm feedback.
2. **Fast > comprehensive** — 1s feedback quan trọng hơn 60s comprehensive.
3. **Actionable errors** — "error at line 42: X, fix by Y".
4. **Bound output** — giới hạn 20-50 dòng.
5. **Max retry** — tránh loop.
6. **Self-critique** — dạy agent review chính nó.
7. **Staged** — lint → type → test, mỗi stage fail fast.

---
**Tiếp theo:** [Observability →](./observability.md)
