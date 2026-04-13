[← Docs](../README.md)

# 🔧 02. Built-in Tools

Claude Code cung cấp một bộ tool tích hợp sẵn để Claude có thể **đọc file, sửa file, tìm kiếm, chạy lệnh, truy cập web, quản lý task, và điều phối subagent**. Mỗi tool có schema JSON mà Claude "nhìn thấy", quyết định khi nào gọi và truyền tham số gì.

## Bảng tổng quan

| Tool | Nhóm | Mục đích | Read-only? | Cần permission |
|---|---|---|---|---|
| **Read** | File | Đọc file (text, image, PDF, notebook) | ✅ | Thường auto |
| **Write** | File | Tạo/ghi đè file | ❌ | Có |
| **Edit** | File | Sửa chính xác 1 đoạn | ❌ | Có |
| **NotebookEdit** | File | Sửa cell Jupyter | ❌ | Có |
| **Glob** | Search | Tìm file theo pattern | ✅ | Auto |
| **Grep** | Search | Tìm nội dung (ripgrep) | ✅ | Auto |
| **Bash** | Exec | Chạy shell command | ⚠️ | Có |
| **WebFetch** | Web | Fetch URL và tóm tắt | ✅ | Thường hỏi domain |
| **WebSearch** | Web | Search web | ✅ | Có |
| **TaskCreate/Update/List** | Todo | Quản lý todo list | ✅ | Auto |
| **Agent** | Orch | Gọi subagent | ⚠️ | Auto nhưng subagent có permission riêng |
| **ToolSearch** | Meta | Load deferred tool schemas | ✅ | Auto |
| **Monitor** | Proc | Theo dõi process background | ✅ | Auto |
| **EnterPlanMode** | Mode | Vào plan mode | ✅ | Auto |
| **ExitPlanMode** | Mode | Thoát plan mode (cần approval) | ✅ | Có |
| **AskUserQuestion** | UX | Hỏi user giữa chừng | ✅ | Auto |
| **Skill** | Mod | Invoke skill | ⚠️ | Theo skill |
| **ScheduleWakeup** | Loop | Đặt hẹn giờ wake up | ✅ | Auto |
| **MCP tools** (`mcp__*`) | Ext | Tool từ MCP server | Tùy | Tùy |

## Cách Claude "thấy" tool

Mỗi tool được khai báo dưới dạng JSON schema:

```json
{
  "name": "Read",
  "description": "Reads a file from the local filesystem...",
  "parameters": {
    "type": "object",
    "properties": {
      "file_path": { "type": "string", "description": "..." },
      "offset": { "type": "integer" },
      "limit": { "type": "integer" }
    },
    "required": ["file_path"]
  }
}
```

Description của tool là **lời dạy Claude** cách dùng — nó ảnh hưởng rất lớn đến hành vi. Xem [06/tool-design.md](../06-harness-engineering/tool-design.md).

## Deferred tools (lazy-loaded)

Để tiết kiệm context, Claude Code 2026 **không nạp tất cả tool cùng lúc**. Chỉ ~15 tool "cốt lõi" luôn có sẵn; phần còn lại (đặc biệt là MCP tools) được **defer** — tên xuất hiện trong `<system-reminder>`, Claude phải gọi **`ToolSearch`** để nạp schema trước khi dùng.

```
ToolSearch(query="select:WebFetch,WebSearch", max_results=2)
→ trả về schema JSON → các tool đó callable
```

Đây là một trường hợp cụ thể của [just-in-time context](../05-context-engineering/just-in-time-context.md).

## Chương con

| File | Nội dung |
|---|---|
| [file-tools.md](./file-tools.md) | Read, Write, Edit, NotebookEdit |
| [search-tools.md](./search-tools.md) | Glob, Grep |
| [bash-tool.md](./bash-tool.md) | Bash |
| [web-tools.md](./web-tools.md) | WebFetch, WebSearch |
| [task-tools.md](./task-tools.md) | TaskCreate/Update/List/Get/Output/Stop |
| [agent-tool.md](./agent-tool.md) | Agent (subagent dispatcher) |
| [mcp-tools.md](./mcp-tools.md) | MCP protocol & tools |

---
**Tiếp theo:** [File tools →](./file-tools.md)
