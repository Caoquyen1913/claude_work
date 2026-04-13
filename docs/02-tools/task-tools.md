[← Docs](../README.md) / [Tools](./README.md)

# ✅ Task Tools — Todo system

Hệ thống todo nội tại của Claude Code. Giúp Claude:
- Chia task phức tạp thành bước nhỏ
- Track tiến độ
- Hiển thị cho user biết đang làm gì

## Tool list

| Tool | Chức năng |
|---|---|
| `TaskCreate` | Tạo task mới |
| `TaskList` | List toàn bộ task |
| `TaskUpdate` | Cập nhật status (pending → in_progress → completed) |
| `TaskGet` | Lấy chi tiết 1 task |
| `TaskOutput` | Lấy output của task (khi task là agent chạy nền) |
| `TaskStop` | Hủy task |

## TaskCreate

```
TaskCreate(
  subject,           # tên ngắn, imperative ("Fix auth bug")
  description,       # mô tả chi tiết
  activeForm?,       # present-continuous cho spinner ("Fixing auth bug")
  metadata?          # object tùy ý
)
```

Tạo task sẽ luôn ở status `pending`.

### Ví dụ

```python
TaskCreate(
  subject="Refactor auth middleware",
  description="Chuyển callback sang async/await, giữ behavior",
  activeForm="Refactoring auth middleware"
)

TaskCreate(
  subject="Add avatar upload endpoint",
  description="POST /api/users/:id/avatar, multer + S3",
  activeForm="Adding avatar upload"
)

TaskCreate(
  subject="Write tests",
  description="Jest tests cho validator.ts, cover all branch"
)
```

## TaskUpdate

```
TaskUpdate(task_id, status, ...)
```

Status hợp lệ: `pending`, `in_progress`, `completed`, `cancelled`.

### Quy tắc
- **Đánh dấu `in_progress` NGAY trước khi bắt đầu làm** task đó.
- **Đánh dấu `completed` ngay sau khi xong** — đừng gom batch.
- Nếu phát hiện follow-up work → tạo task mới, không gộp.

## Khi nào dùng todo system

**DÙNG khi:**
- Task có ≥3 bước khác nhau
- Task không đơn giản, cần plan
- User yêu cầu "hãy làm X, Y, Z"
- Đang ở plan mode
- Mid-work phát hiện thêm task cần làm

**KHÔNG dùng khi:**
- Task đơn lẻ, trực tiếp ("đọc file X")
- Câu hỏi thuần thông tin
- Task trivial

## Ví dụ đầy đủ

User: *"Thêm feature export CSV cho bảng users"*

Claude sẽ:

```
1. TaskCreate("Inspect current users table component", ...)
2. TaskCreate("Design export CSV button UX", ...)
3. TaskCreate("Implement backend /api/users/export", ...)
4. TaskCreate("Implement frontend download handler", ...)
5. TaskCreate("Write tests for new endpoint", ...)

→ TaskUpdate(1, in_progress)
  [làm việc]
→ TaskUpdate(1, completed) & TaskUpdate(2, in_progress)
  ...
```

User thấy progress rõ ràng trong UI.

## Khác với Plan mode

| | Plan mode | Todo system |
|---|---|---|
| Cơ chế | Mode off edit | Tool gọi |
| Output | 1 plan document | Danh sách task mutable |
| Khi nào | Trước khi làm việc lớn | Trong khi làm việc |
| Approval | Cần user approve để thoát | Không |

Chúng **kết hợp được**: plan mode sinh plan → thoát plan → tạo todo cho từng bước → execute.

## TaskOutput & background agents

Khi gọi `Agent(run_in_background=true)`, agent đó được tạo dưới dạng task nền. Bạn có thể:

```python
TaskOutput(task_id="abc")   # xem output
TaskStop(task_id="abc")     # hủy
```

## Best practices

1. **Đừng tạo 1 task duy nhất** "Do everything" — chia nhỏ.
2. **Check `TaskList` trước khi tạo mới** — tránh duplicate.
3. **Cleanup task cũ** khi chuyển focus sang việc khác.
4. **Metadata** để ghi info phụ (PR number, phase name…).
5. **Đừng nhầm** với TODO comment trong code — đó là thứ khác.

---
**Tiếp theo:** [Agent tool →](./agent-tool.md)
