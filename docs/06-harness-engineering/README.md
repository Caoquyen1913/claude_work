[← Docs](../README.md)

# 🛠️ 06. Harness Engineering

## Harness engineering là gì?

**Harness** = bộ khung (framework runtime) xung quanh LLM. Nó KHÔNG phải model, KHÔNG phải prompt, mà là **mọi thứ khác** chạy xung quanh để biến LLM thành một ứng dụng hữu dụng: agent loop, tool dispatch, permission, sandboxing, hooks, memory, state, observability, error handling.

```mermaid
flowchart TB
    subgraph L1 ["🎯 Prompt Engineering — viết câu hỏi"]
    end
    subgraph L2 ["🧭 Context Engineering — chọn gì model thấy"]
    end
    subgraph L3 ["🛠️ HARNESS ENGINEERING — làm sao model 'sống'"]
        direction LR
        AL[Agent loop] --- TD[Tool dispatch] --- PM[Permission] --- SB[Sandbox]
        HK[Hooks] --- MM[Memory] --- OB[Observability] --- EH[Error handling]
    end
    subgraph L4 ["🧠 LLM Model — Claude 4.6"]
    end
    L1 --> L2 --> L3 --> L4
    
    style L1 fill:#e0f2ff
    style L2 fill:#fff4e0
    style L3 fill:#ffe0e0,stroke:#c00,stroke-width:3px
    style L4 fill:#e0ffe0
```

Ba tầng trên. Harness engineering là tầng **kỹ thuật phần mềm** nhiều nhất, ít "magic" nhất, nhưng quyết định liệu agent bạn build có **production-ready** hay không.

## Tại sao thành "engineering discipline" riêng?

Trước 2024, xây "agent" = viết vài vòng while, call API, ghép tool. Sai lầm phổ biến:
- Không permission → agent xóa nhầm file
- Không observability → không biết agent làm gì
- Không feedback loop → agent lặp lỗi
- Không state management → session mất context
- Không sandboxing → hijack

Tới 2025, mọi người nhận ra: xây agent đúng nghĩa **ít về model, nhiều về plumbing**. Plumbing đó = harness engineering. Claude Code là **case study** rõ nhất về một harness thiết kế tốt.

## Các thành phần của một harness

| Thành phần | Câu hỏi trả lời |
|---|---|
| **Agent loop** | Khi nào stop, khi nào retry, khi nào escalate? |
| **Tool registry** | Tool nào available, schema, khi dùng |
| **Permission model** | Ai/cái gì được phép làm gì, với điều kiện nào |
| **Sandbox** | Isolate tác động — file, net, process |
| **Hooks** | Interception point cho customize |
| **Memory** | Persistent state cross-session |
| **Observability** | Log, trace, debug |
| **Error handling** | Tool fail → sao? Rate limit → sao? |
| **Cost control** | Budget, rate limit, timeout |
| **Feedback loops** | Linter/test tự động cho agent self-correct |

## Claude Code như case study

Claude Code có **tất cả các thành phần trên** được thiết kế kỹ. Xem [case-study-claude-code.md](./case-study-claude-code.md).

## Mục lục

| File | Mô tả |
|---|---|
| [agent-loop.md](./agent-loop.md) | Kiến trúc agent loop chi tiết |
| [tool-design.md](./tool-design.md) | Thiết kế tool cho LLM |
| [permission-safety.md](./permission-safety.md) | Permission model, sandboxing |
| [feedback-loops.md](./feedback-loops.md) | Linter/test/hook làm agent tự sửa |
| [observability.md](./observability.md) | Logging, tracing, debugging |
| [advisor-pattern.md](./advisor-pattern.md) | 🧑‍⚖️ Advisor — tư vấn quyết định gray area |
| [deep-agents.md](./deep-agents.md) | 🕳️ Deep Agents — planning + subagent + file memory |
| [case-study-claude-code.md](./case-study-claude-code.md) | Phân tích Claude Code harness |

---
**Bắt đầu:** [Agent loop →](./agent-loop.md)
