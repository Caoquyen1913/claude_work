[← Docs](../README.md) / [Tính năng](./README.md)

# 📋 Plan Mode

**Plan mode** là chế độ Claude **read-only** để research và lên kế hoạch, không được phép chỉnh sửa. Sau khi kế hoạch OK, user approve → Claude mới bắt đầu thực thi.

## Bật/tắt

- **Shift+Tab** trong interactive mode → toggle
- Hoặc `--permission-mode plan` qua CLI
- Trong session có status indicator "PLAN MODE"

## Claude có thể / không thể làm gì

| | Plan mode |
|---|---|
| Read file | ✅ |
| Grep/Glob | ✅ |
| Bash (read-only) | ✅ (ls, cat, git log) |
| Web tools | ✅ |
| Agent/Subagent | ✅ (chỉ read tools) |
| **Write** | ❌ |
| **Edit** | ❌ |
| **Bash ghi file** | ❌ |
| **Git commit/push** | ❌ |

Nếu Claude cần làm thao tác viết, nó sẽ **ghi vào plan** thay vì thực hiện.

## Khi nào dùng?

### ✅ Dùng khi
- Task phức tạp, nhiều bước
- Codebase lạ, chưa hiểu
- Không chắc Claude hiểu đúng ý
- Refactor lớn
- Cần user approve trước khi sửa
- Làm việc với code production

### ❌ Không cần khi
- Task đơn giản, 1-2 bước
- Đã biết rõ file nào cần sửa
- Experiment trong sandbox

## Workflow điển hình

```
1. Shift+Tab            # vào plan mode
2. > hãy plan việc thêm OAuth login với Google
3. [Claude research codebase, đọc auth module, viết plan]
4. User đọc plan, edit nếu cần
5. User approve (hoặc Shift+Tab để out, hoặc tool ExitPlanMode)
6. Claude bắt đầu execute plan
```

Claude sẽ dùng tool `ExitPlanMode` để đề xuất thoát plan mode — tool này **cần approval** nên user thấy rõ.

## Format của plan

Claude thường output plan theo cấu trúc:

```markdown
## Plan: Thêm Google OAuth

### Context
- Hiện tại auth dùng email/password, bcrypt, JWT
- Session lưu trong Redis
- Frontend là Next.js App Router

### Files to change
1. `src/lib/auth/providers/google.ts` (new) — Google OAuth config
2. `src/app/api/auth/google/route.ts` (new) — callback route
3. `src/app/login/page.tsx` — thêm button "Sign in with Google"
4. `prisma/schema.prisma` — thêm `provider` field
5. `.env.example` — thêm `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`

### Steps
1. Cài `@auth/google` (~5 min)
2. Thêm provider config (~10 min)
3. Tạo callback handler (~15 min)
4. DB migration cho `provider` field (~5 min)
5. Update UI (~10 min)
6. Test local với ngrok (~15 min)

### Risks
- Redirect URI phải match đúng console → dễ sai
- Account linking (user đã có email/password rồi) — cần quyết định UX

### Questions before exec
1. Account linking: merge hay force pick 1 provider?
2. Có cần scope extra (calendar, drive) không?
```

## Plan mode + subagent

Plan mode thường kết hợp với **Plan subagent** — agent chuyên architect:

```python
Agent(
  subagent_type="Plan",
  description="Plan OAuth feature",
  prompt="..."
)
```

Plan subagent có thể gọi Explore subagent để research, rồi trả về plan chi tiết.

## Plan mode vs Todo

| | Plan mode | Todo |
|---|---|---|
| Thời điểm | Trước khi code | Trong lúc code |
| Granularity | Tổng thể | Từng bước |
| Có thể sửa | User edit plan | Claude update status |
| Block edit | ✅ | ❌ |

Workflow: **Plan mode → approve → todo list → execute**.

## Best practices

1. **Dùng plan mode cho task >30 phút** — tiết kiệm thời gian sửa sai.
2. **Đọc kỹ plan trước khi approve** — đây là cơ hội catch hiểu nhầm.
3. **Edit plan nếu cần** — copy plan ra, sửa, paste lại.
4. **Approve từng phần** — không cần làm hết 1 lần.
5. **Kết hợp Plan subagent + main agent execute** — plan bởi Opus, execute bởi Sonnet.

---
**Tiếp theo:** [Worktree isolation →](./worktree-isolation.md)
