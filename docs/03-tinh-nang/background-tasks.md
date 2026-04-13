[← Docs](../README.md) / [Tính năng](./README.md)

# ⏱️ Background Tasks

Chạy việc dài ở nền mà không block agent loop.

## Cơ chế

Có 3 dạng "background" trong Claude Code:

1. **Background Bash** — `Bash(run_in_background=true)` — shell command chạy nền
2. **Background Agent** — `Agent(run_in_background=true)` — subagent chạy nền
3. **Scheduled tasks** — qua `ScheduleWakeup` hoặc `CronCreate`

## 1. Background Bash

```python
Bash(
  command="npm run dev",
  description="Dev server",
  run_in_background=true
)
# → trả về bash_id
```

Sau đó theo dõi qua **Monitor**:

```python
Monitor(bash_id="abc123")
```

Monitor stream từng dòng stdout — Claude nhận output gần như realtime.

### Use cases
- Dev server, watch mode
- Long build
- Network command chờ
- Long-running test

### Stop
```python
Bash(command="kill <pid>")
# hoặc
BashStop(bash_id="abc123")   # nếu tool này tồn tại
```

## 2. Background Agent

```python
Agent(
  description="Full test suite + analysis",
  prompt="Chạy npm test, phân tích flaky test, đưa ra fix plan",
  run_in_background=true
)
```

Claude parent tiếp tục việc khác. Khi subagent xong → parent nhận notification dạng:

```
<task-notification>
  <task-id>xxx</task-id>
  <status>completed</status>
  <result>...</result>
</task-notification>
```

Parent đọc kết quả, quyết định tiếp.

### Use cases
- Research dài (>1 phút)
- Task độc lập với main flow
- Nhiều task parallel

### Quản lý
```python
TaskList()               # list tất cả task
TaskGet(task_id="xxx")
TaskOutput(task_id="xxx")
TaskStop(task_id="xxx")
```

## 3. Scheduled tasks

### ScheduleWakeup — self-pace

Đặt hẹn giờ wake up để check lại sau (dùng trong /loop dynamic mode):

```python
ScheduleWakeup(
  delaySeconds=270,    # < 300 để giữ prompt cache ấm
  reason="Check long build progress",
  prompt="<<autonomous-loop-dynamic>>"
)
```

### CronCreate — recurring

Tạo cron job chạy prompt định kỳ:

```python
CronCreate(
  name="daily-review",
  schedule="0 9 * * *",
  prompt="Review commits mới nhất trong repo"
)
```

Xem thêm ở slash command `/schedule`.

## Tips cho background work

### 1. Cache awareness
Prompt cache Anthropic có TTL ~5 phút. Nếu `sleep`/wait >5 phút, cache miss → tốn tiền và chậm. Dùng:
- `<270s` để giữ cache
- `>1200s` nếu thật sự idle (1 cache miss đổi lấy wait dài)
- **Tránh 300-1200s** — worst of both.

### 2. Foreground vs background
- **Foreground** (default): bạn cần kết quả trước khi làm tiếp
- **Background**: có việc thật sự độc lập để làm song song

### 3. Đừng poll
Không sleep trong loop để check. Claude Code tự gửi notification khi task xong.

### 4. Monitor vs Bash tail
- **Monitor** stream stdout từng dòng → tốt cho watch/server
- **One-shot Bash** với timeout → tốt cho run-and-wait

## Ví dụ workflow

```python
# 1. Khởi 3 agent nghiên cứu song song
Agent(description="Research A", prompt="...", run_in_background=true)
Agent(description="Research B", prompt="...", run_in_background=true)
Agent(description="Research C", prompt="...", run_in_background=true)

# 2. Start dev server
Bash(command="npm run dev", run_in_background=true)

# 3. Claude parent tiếp tục:
#    - Chờ notification từng agent về
#    - Khi tất cả về → tổng hợp
#    - Đồng thời code trong lúc dev server chạy

# 4. Cuối session
Bash(command="kill %1")
```

## Best practices

1. **Chỉ chạy nền khi có việc khác để làm** — không thì just wait.
2. **Đặt tên/description cụ thể** — dễ track `TaskList`.
3. **Cleanup background process** khi end session.
4. **Monitor chỉ khi cần** — streaming tốn context.
5. **Đừng spawn quá nhiều** — tối đa ~5-10 parallel là hợp lý.

---
**Tiếp theo:** [IDE Integration →](./ide-integration.md)
