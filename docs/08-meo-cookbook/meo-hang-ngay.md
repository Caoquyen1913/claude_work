[← Docs](../README.md) / [Cookbook](./README.md)

# 💡 30 Mẹo dùng Claude Code hàng ngày

## 🎯 Prompt & giao tiếp

### 1. Tag file với `@` thay vì paste
❌ *"Đọc file src/auth.ts, nội dung là: ..."*  
✅ `@src/auth.ts hãy review bug tiềm ẩn`

Tiết kiệm token, Claude tự Read đúng file.

### 2. Chạy shell lệnh với `!`
```
> !npm test
```
Output xuất hiện trong conversation, Claude thấy được và tự phân tích.

### 3. Ghi memory nhanh với `#`
```
> # dự án này dùng pnpm, không npm
```
Append vào CLAUDE.md ngay, không cần mở editor.

### 4. Plan mode cho task >30 phút
Shift+Tab → vào plan mode → bảo Claude "plan X" → review plan → approve → execute.

Cứu bạn khỏi việc Claude đi sai hướng cả giờ.

### 5. Esc Esc để back turn
Lỡ gõ prompt sai? Nhấn `Esc` 2 lần → quay lại turn trước, sửa prompt, gửi lại.

### 6. `/clear` khi đổi task
Context cũ có thể gây nhiễu. Đổi task hoàn toàn → `/clear` cho sạch.

### 7. `/compact giữ X` có hint
```
/compact giữ chi tiết về auth module, bỏ phần debug console
```
Compact có chỉ đạo tốt hơn compact default.

### 8. Dùng XML tags cho prompt phức tạp
```
<context>...</context>
<task>...</task>
<constraints>
- KHÔNG dùng any
- LUÔN test sau khi edit
</constraints>
```
Claude follow rõ hơn markdown.

## ⚙️ Workflow

### 9. Luôn dùng subagent cho research
Task kiểu "tìm tất cả X trong codebase và phân tích" → `Agent(Explore)`. Parent context không bị phình.

### 10. Nhiều agent parallel trong 1 message
```
Agent(desc="Research A", ...)
Agent(desc="Research B", ...)
Agent(desc="Research C", ...)
```
Chạy đồng thời, chờ tất cả về.

### 11. `run_in_background=true` cho task dài
```
Agent(prompt="Analyze full codebase security", run_in_background=true)
```
Parent tiếp tục việc khác, nhận notification khi xong.

### 12. Plan subagent cho architect
```
Agent(subagent_type="Plan", prompt="...")
```
Sinh plan chất lượng cao hơn main agent tự plan.

### 13. Worktree cho experimental refactor
```
Agent(prompt="Refactor X", isolation="worktree")
```
Không đụng working tree chính, fail → discard an toàn.

### 14. `/fast` cho streaming nhanh
Task đơn giản cần phản hồi nhanh → `/fast` toggle on.

### 15. `/model opus` khi stuck
Sonnet loay hoay với bug khó → switch opus, thường crack được.

## 🧠 Context management

### 16. Đặt thông tin quan trọng đầu/cuối prompt
Model attention bias 2 đầu. Giữ thông tin cần nhớ ở đầu hoặc cuối.

### 17. Long doc dùng `@` thay vì paste
```
@docs/schema.sql @docs/api.md viết endpoint X
```
File được Read just-in-time, cache được.

### 18. `/cost` xem budget
Session dài → check để biết có cần compact không.

### 19. Memory index ngắn thôi
`MEMORY.md` > 200 dòng → bị truncate. Giữ nó làm index, detail ở file riêng.

### 20. `/clear` tiết kiệm hơn compact với session ngắn
Nếu task mới không cần context cũ → clear hẳn (cache ấm lại sạch sẽ).

## 🛡️ Safety

### 21. Plan mode với code production
Đừng để Claude edit thẳng file production lần đầu. Plan → review → execute.

### 22. `deniedTools` rộng tay
```json
"deniedTools": [
  "Bash(rm -rf:*)",
  "Bash(sudo:*)",
  "Write(.env*)",
  "Write(.git/config)"
]
```

### 23. Subagent ít quyền
Subagent review chỉ cần `Read, Grep, Glob`. Đừng cho Edit.

### 24. Git safety: không bao giờ `--no-verify`
Hook fail có lý do. Fix lý do, đừng bypass.

### 25. Test trước push
Hook `PostToolUse` chạy test sau mỗi Edit → catch ngay, không phải đợi CI.

## 🐛 Debug

### 26. "Tại sao Claude làm X?"
Check:
1. System prompt có contradict không?
2. Tool description có ambiguous?
3. CLAUDE.md có rule conflict?
4. Tool result trả về gì?

95% vấn đề là context/prompt, không phải model.

### 27. `--log-level debug` khi kỳ quặc
```bash
claude --log-level debug
```
Xem full tool call, hook fire, permission check.

### 28. Đọc `~/.claude/logs/sessions/<id>.jsonl`
Full transcript JSON — search lỗi cụ thể, replay.

### 29. Hook không fire? Check `/hooks`
```
/hooks
```
List hooks đang active. Nếu không thấy → matcher regex sai hoặc file permission.

### 30. Tool schema load chưa?
```
ToolSearch(query="select:WebFetch", max_results=1)
```
MCP tool đôi khi bị defer — phải trigger load.

---
**Tiếp theo:** [Cookbook Prompts →](./cookbook-prompts.md)
