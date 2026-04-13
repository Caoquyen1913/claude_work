[← Docs](../README.md) / [Harness Eng](./README.md)

# 🔧 Tool Design

Tool design là **lớp API giữa LLM và hệ thống của bạn**. Tool bad → Claude gọi sai, quên dùng, hoặc dùng wrong context. Tool tốt → Claude dùng đúng lúc, đúng cách, tự recover khi có lỗi.

## Nguyên tắc 1: Tool description là prompt

Claude chỉ thấy:
- `name`
- `description`
- `parameters` (schema JSON)

Không thấy code, không thấy comment. Description là **toàn bộ** cái Claude dựa vào để quyết định:
- Có dùng tool này không
- Khi nào dùng
- Truyền gì

Viết description như viết prompt cho một đồng nghiệp mới.

### Bad
```json
{
  "name": "search",
  "description": "Searches"
}
```

### Good
```json
{
  "name": "search_db",
  "description": "Full-text search the internal customer database. Use when user asks about customer/account/order data. Do NOT use for product catalog (use search_products). Returns top 10 matches with id, name, email. For ID lookup, use get_by_id instead."
}
```

Bao gồm:
- **What** (full-text search customer DB)
- **When to use** (customer/account/order)
- **When NOT to use** (product → different tool)
- **Returns** (shape)
- **Alternative** (get_by_id)

## Nguyên tắc 2: Schema chặt chẽ, có mô tả từng field

```json
{
  "type": "object",
  "properties": {
    "query": {
      "type": "string",
      "description": "Search keywords. Use quotation marks for exact phrase. Max 100 chars."
    },
    "limit": {
      "type": "integer",
      "minimum": 1,
      "maximum": 50,
      "default": 10,
      "description": "Number of results. Default 10. Use higher only when user asks explicitly."
    },
    "department": {
      "type": "string",
      "enum": ["sales", "support", "billing"],
      "description": "Filter by department. Omit to search all."
    }
  },
  "required": ["query"]
}
```

Enum, min/max, default, description per field. Claude dùng tất cả để build arg đúng.

## Nguyên tắc 3: Tên tool có ý nghĩa

- ✅ `search_db`, `create_ticket`, `read_file`
- ❌ `query`, `process`, `handle`, `do`

Tên nói rõ **động từ** (action) + **đối tượng** (subject).

## Nguyên tắc 4: Granularity vừa phải

### Quá to
```
tool: "manage_user"
args: {action: "create"|"read"|"update"|"delete", ...}
```
Claude phải đoán union type → dễ sai.

### Quá nhỏ
```
tool: create_user_v1, create_user_admin, create_user_guest, ...
```
Explosion. Claude overwhelmed.

### Vừa
```
tool: create_user     (1 shape)
tool: delete_user     (1 shape)
tool: get_user_by_id
```

Rule of thumb: 1 tool = 1 action = 1 subject.

## Nguyên tắc 5: Error messages là teaching moments

Khi tool fail, error message là cách **dạy** Claude dùng đúng:

### Bad
```
Error: invalid input
```

### Good
```
Error: query parameter must not be empty. 
Example: search_db(query="acme corp")
```

Claude đọc lỗi → fix call → retry. Error = prompt.

## Nguyên tắc 6: Output dễ parse & compact

Tool output nhét vào context. Output quá dài → ăn context.

- Trả về JSON structured > prose
- Giới hạn số record (pagination)
- Tóm tắt nếu verbose (ví dụ log full → last 50 line)

```
// Bad
"Found 1247 records. Record 1: {...huge...}, Record 2: ..."

// Good  
{"total": 1247, "shown": 10, "results": [...]}
```

## Nguyên tắc 7: Idempotency khi có thể

Nếu tool có thể gọi nhiều lần cùng arg mà không gây side effect lặp, Claude dùng mạnh dạn. Ví dụ:
- `read_file` idempotent ✅
- `create_ticket` không idempotent — dễ tạo duplicate
  - Solution: thêm `idempotency_key` param

## Nguyên tắc 8: Dry-run / preview

Tool destructive nên có mode preview:
```
delete_records(query="...", dry_run=true) → return count + preview
delete_records(query="...", dry_run=false) → actually delete
```

Claude dùng dry_run trước → user approve → dry_run=false.

## Nguyên tắc 9: Tách read & write

- `get_user`, `list_users` — read
- `create_user`, `update_user`, `delete_user` — write

Permission khác nhau cho read/write. Hiếm có lý do gộp.

## Nguyên tắc 10: Namespace khi có nhiều

```
db_get, db_insert, db_update, db_delete
github_create_pr, github_list_issues
slack_send, slack_read
```

Prefix giúp Claude group mental model.

## Anti-patterns

### 1. "Magic arg"
```
tool: run
arg: command_string  # "create user John"
```
Tool parse command string → quay về NLP xử lý tay, vô nghĩa khi dùng với LLM.

### 2. Nested schema quá sâu
```
args.user.profile.settings.notifications.email.opt_in
```
Claude tốn token và dễ sai. Flatten.

### 3. Hidden side effect
Tool `get_X` mà thật ra write log/create audit → Claude không biết "read-only" có side effect. Nói rõ trong description.

### 4. Async tool không có polling
Tool trả "job_id" nhưng không có cách check status → Claude stuck.

### 5. Silent success
Tool success nhưng không confirm → Claude không biết đã thực sự làm. Luôn return gì đó.

## Tool design cho MCP

MCP server bạn viết → viết tool theo những nguyên tắc trên. Bonus:
- **Resources** (URI) cho read-only data
- **Prompts** — bundle instruction để Claude dùng tool đúng cách

## Testing tool với Claude

Phương pháp tốt:
1. Viết 10 scenario (user prompt)
2. Cho Claude dùng tool với description v1
3. Đếm: Claude gọi đúng tool bao nhiêu lần? Arg đúng không?
4. Tìm failure → update description
5. Lặp

Gần giống **prompt engineering** cho tool description.

## Tools inspire nhau

Claude học pattern từ các tool xung quanh. Nếu bạn có `get_user(id)` và `get_order(id)`, Claude kỳ vọng `get_product(id)` với cùng shape. Giữ consistency.

## Best practices summary

1. Description = when/what/when-not/returns
2. Schema chặt, có description per field
3. Tên verb_noun
4. 1 tool = 1 action
5. Error teaching
6. Compact output
7. Idempotent khi được
8. Dry-run cho destructive
9. Separate read/write
10. Consistent style

---
**Tiếp theo:** [Permission & safety →](./permission-safety.md)
