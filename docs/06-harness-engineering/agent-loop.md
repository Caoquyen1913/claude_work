[← Docs](../README.md) / [Harness Eng](./README.md)

# 🔁 Agent Loop Architecture

## ReAct pattern (Reason + Act)

Kiến trúc agent phổ biến nhất:

```
while not done:
    thought = reason(context)    # LLM decide
    if thought.has_tool_call:
        result = execute(tool)   # side effect
        context += result
    else:
        return thought.text      # final answer
```

Simple trên lý thuyết, nhưng mỗi dòng hide nhiều edge case.

## Claude Code agent loop (simplified)

```python
def run_session(user_prompt, system_prompt, tools):
    history = [{"role": "user", "content": user_prompt}]
    
    while True:
        # 1. Build full context
        messages = assemble_context(system_prompt, history, memory)
        
        # 2. Call model (with streaming)
        response = claude.messages.create(
            model="claude-sonnet-4-6",
            system=system_prompt,
            tools=tools,
            messages=messages,
            stream=True,
        )
        
        # 3. Parse response
        for block in response.content:
            if block.type == "text":
                print_to_user(block.text)
            
            elif block.type == "tool_use":
                tool = block
                
                # 3a. PreToolUse hooks
                if hook_blocks(tool): continue
                
                # 3b. Permission check
                if not user_approves(tool): 
                    add_denial_to_history(tool)
                    continue
                
                # 3c. Execute
                try:
                    result = dispatch(tool)
                except Exception as e:
                    result = format_error(e)
                
                # 3d. PostToolUse hooks
                run_posttool_hooks(tool, result)
                
                # 3e. Append to history
                history.append({
                    "role": "tool_result",
                    "content": result
                })
        
        # 4. Stop condition
        if response.stop_reason in ("end_turn", "stop_sequence"):
            break
        if turns > max_turns:
            break
```

Thực tế nhiều chi tiết hơn (token tracking, compaction, subagent, error recovery…) nhưng đây là skeleton.

## Các stop conditions

| Condition | Nghĩa |
|---|---|
| `end_turn` | Claude output xong, không gọi tool → chờ user |
| `stop_sequence` | Match stop sequence |
| `max_tokens` | Output tokens hết budget |
| `tool_use` | Có tool call → loop lại |
| `max_turns` | Harness giới hạn số turn |
| `user_cancel` | User nhấn Esc |
| `error` | API fail, permission fail, hook fail |

Harness quyết định "done" khác nhau ở mỗi stop reason.

## Turn vs message

- **Message**: 1 assistant response (có thể chứa text + nhiều tool_use)
- **Turn**: 1 cặp user → assistant (multi-message nếu có tool use loop giữa)

Claude Code đếm turn cẩn thận cho rate limiting và max_turns.

## Error recovery

Khi tool fail:
1. Append error message như tool_result
2. Claude đọc, quyết định retry / debug / escalate
3. Đừng **raise lên user** — để Claude handle

Ví dụ:
```
Tool: Bash("npm test")
Result: Error: jest not found

Claude: "Thử npm install trước"
Tool: Bash("npm install")
Result: ok
Tool: Bash("npm test")
Result: pass
```

Nếu harness raise lỗi ngay lên user, Claude mất cơ hội self-correct.

## Streaming

Claude Code dùng **streaming** cho response:
- Text block → stream ra terminal ngay
- Tool_use block → stream xong mới execute
- User thấy feedback sớm → UX tốt hơn

Streaming cũng cần buffer logic để parse tool_use (JSON incremental).

## Context assembly

Mỗi turn, harness rebuild context:
```
context = (
    system_prompt +
    compact(old_history) +
    recent_history +
    memory_index +
    active_skills +
    tool_schemas
)
```

Không phải concat đơn giản — cần:
- Check token count
- Trigger compaction nếu quá
- Re-inject CLAUDE.md nếu update
- Load/unload skills theo trigger

## Cache-friendly ordering

Prompt caching rẻ hơn 10×. Để tận dụng, đặt phần **tĩnh** lên đầu:

```
[Cached section]           ← hit cache nếu không thay đổi
  system prompt
  tool schemas
  CLAUDE.md
  memory index

[Dynamic section]          ← invalidate cache
  message history
  current prompt
```

Đừng đặt thứ thay đổi thường xuyên (timestamp) vào cache prefix.

## Multi-agent loop

Khi có subagent:

```
main_loop
├── main agent turn 1 → tool_use(Agent, ...)
│   └── subagent_loop (isolated)
│       ├── sub turn 1 → tool_use
│       ├── sub turn 2 → tool_use
│       └── sub turn 3 → text (done)
├── main agent turn 2 (receive subagent summary)
```

Main agent bị **block** chờ subagent (trừ `run_in_background`).

## Background tasks

```python
task = spawn_background(agent_fn(prompt))
main_loop.continue()  # không chờ

# khi task xong → callback
main_loop.receive_notification(task.result)
```

Harness cần message queue / event system.

## Interactive vs headless loop

| | Interactive | Headless |
|---|---|---|
| User input | Từ terminal | Từ `--print` |
| Permission | Hỏi user | Check allowedTools |
| Stream | Realtime | Collect rồi output |
| Stop | User Esc / end_turn | end_turn / max_turns |

Cùng core loop, khác ở I/O layer.

## Observability hooks trong loop

Mỗi bước lớn nên có observability:
- Model call: log input tokens, output tokens, latency, model name
- Tool call: log name, input, output (sanitized), duration
- Error: stacktrace, retry count
- Turn boundary: total tokens, cost estimate

Xem [observability.md](./observability.md).

## Design principles

1. **Loop phải resumable** — session có thể tiếp tục sau crash
2. **Idempotent** khi có thể — retry không gây side effect
3. **Observable** — mọi state change log được
4. **Bounded** — có max turn, max token, max time
5. **Interruptible** — user cancel bất cứ lúc nào
6. **Fail-safe** — default deny với permission

---
**Tiếp theo:** [Tool design →](./tool-design.md)
