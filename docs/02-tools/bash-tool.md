[← Docs](../README.md) / [Tools](./README.md)

# 💻 Bash Tool

Chạy **shell command** bất kỳ. Đây là tool mạnh nhất và nguy hiểm nhất.

## Schema

```
Bash(
  command,
  description,
  timeout?,                   # ms, max 600000
  run_in_background?,         # true = chạy nền
  dangerouslyDisableSandbox?  # bỏ sandbox
)
```

## Đặc điểm

- Working directory **persist** giữa các lệnh (trong cùng session).
- **Shell state KHÔNG persist** — biến, alias, function đặt trong 1 call sẽ mất ở call sau.
- Mặc định timeout 2 phút, max 10 phút.
- Trên Windows, shell là **Git Bash** (Unix-like) — không phải cmd/PowerShell. Dùng forward slash và `/dev/null`.
- Có thể chạy nhiều lệnh song song (tối đa 10 đồng thời) nếu chúng độc lập.

## Ví dụ cơ bản

```bash
Bash(
  command="npm test",
  description="Run jest test suite"
)
```

```bash
Bash(
  command="git status && git diff --stat",
  description="Show git status and stat"
)
```

## Background mode

Cho lệnh chạy lâu (dev server, build watch, long migration):

```bash
Bash(
  command="npm run dev",
  description="Start dev server",
  run_in_background=true
)
# → trả về bash_id, xem output bằng Monitor tool
```

Xem output stream với **Monitor**:
```
Monitor(bash_id="abc123")
```

## Parallel calls

Khi nhiều lệnh **độc lập**, gửi song song trong 1 message:

```python
# GOOD: parallel
Bash(command="git status", ...)
Bash(command="git diff", ...)
Bash(command="git log -5", ...)
```

Khi **phụ thuộc** nhau thì tuần tự:

```bash
Bash(command="npm install && npm test", ...)
```

Hoặc cần kết quả lệnh trước cho lệnh sau → chia 2 turn.

## Các lệnh nên TRÁNH dùng Bash

Claude Code ưu tiên **tool chuyên dụng** hơn shell command:

| ❌ Bash | ✅ Dùng tool |
|---|---|
| `find . -name "*.ts"` | [Glob](./search-tools.md) |
| `grep -r "foo"` | [Grep](./search-tools.md) |
| `cat file.ts` | [Read](./file-tools.md) |
| `sed -i 's/a/b/' f` | [Edit](./file-tools.md) |
| `echo "..." > f` | [Write](./file-tools.md) |
| `ls` | [Glob](./search-tools.md) hoặc `Bash ls` (OK) |

Lý do: các tool chuyên dụng có permission rõ ràng, output sạch hơn, và track state tốt hơn.

## Git safety protocol

Claude Code có quy tắc nghiêm ngặt với git:

1. **Không bao giờ** chạy `git config` để đổi config.
2. **Không bao giờ** `push --force` to main/master mà không xác nhận.
3. **Không bao giờ** `reset --hard`, `clean -fd` trừ khi user yêu cầu.
4. **Không bao giờ** `--no-verify` hay `--no-gpg-sign` trừ khi user yêu cầu.
5. **Luôn tạo commit mới**, không `--amend` (trừ khi user yêu cầu).
6. **Stage file cụ thể**, tránh `git add -A` / `git add .` để không lộ secrets.
7. **Không bao giờ** `git rebase -i` hay `git add -i` (cần interactive input).

## Sandbox

Claude Code có **sandbox mode** — giới hạn các lệnh phá hoại. Mặc định bật. Có thể tắt với `dangerouslyDisableSandbox=true` nhưng cần approve.

## Timeout và long-running

```python
# Build lớn cần 5 phút
Bash(
  command="cargo build --release",
  timeout=600000,  # 10 phút
  description="Release build"
)
```

Hoặc tốt hơn: background + Monitor.

## Env variables

```bash
Bash(
  command="NODE_ENV=production npm run build",
  description="Production build"
)
```

Hoặc set qua `settings.json > env`.

## Output xử lý

- Stdout + stderr được merge về 1 stream.
- Exit code ≠ 0 không tự dừng agent loop — Claude nhìn thấy error và tự quyết định xử lý.
- Output quá dài được truncate; dùng `| head` hoặc redirect để giới hạn.

## Best practices

1. **Quote path có space**: `cd "My Folder"`.
2. **Dùng `&&` cho sequence, không `;`** (trừ khi OK với partial fail).
3. **Tránh `cd`**, dùng absolute path — Claude Code cố giữ working dir ổn định.
4. **Description phải cụ thể**: "Run tests" tốt hơn "run command".
5. **Đừng `sleep` vô nghĩa** — nếu đợi process, dùng background + Monitor.

---
**Tiếp theo:** [Web tools →](./web-tools.md)
