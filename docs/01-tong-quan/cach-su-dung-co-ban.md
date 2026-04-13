[← Docs](../README.md) / [Tổng quan](./README.md)

# ⚡ Cách sử dụng Claude Code cơ bản

## Khởi chạy

```bash
cd your-project
claude                       # mở REPL interactive
claude "fix bug trong auth"  # gửi prompt trực tiếp
claude -p "list all TODO"    # headless mode (in kết quả xong thoát)
claude -c                    # continue session trước
claude -r <session-id>       # resume session cụ thể
```

## Interactive mode

Khi Claude Code đang chạy, bạn có các phím tắt:

| Phím | Tác dụng |
|---|---|
| `Enter` | Gửi prompt |
| `Shift+Enter` | Xuống dòng trong prompt |
| `Esc` | Cắt ngang Claude đang chạy |
| `Esc` 2 lần | Quay lại turn trước (edit prompt trước) |
| `Shift+Tab` | Chuyển giữa **normal mode** và **plan mode** |
| `Ctrl+C` | Thoát |
| `!<cmd>` | Chạy shell command trực tiếp trong session |
| `#<note>` | Ghi nhanh vào CLAUDE.md |
| `@<path>` | Tag file/folder vào prompt (Claude sẽ Read) |
| `/` | Mở menu slash commands |

## Slash commands cơ bản

| Lệnh | Mô tả |
|---|---|
| `/help` | Hiện danh sách lệnh |
| `/clear` | Xóa conversation (reset context) |
| `/compact` | Ép Claude tóm tắt history để tiết kiệm context |
| `/model <name>` | Đổi model (opus, sonnet, haiku) |
| `/fast` | Bật/tắt fast mode (output streaming nhanh hơn) |
| `/cost` | Xem tổng token và chi phí session |
| `/clear` | Clear context |
| `/init` | Tạo CLAUDE.md template cho project |
| `/memory` | Quản lý memory files |
| `/hooks` | Xem hook đang active |
| `/agents` | List subagents có sẵn |
| `/mcp` | List MCP servers |
| `/permissions` | Xem/sửa permission |
| `/review` | Review code diff hiện tại |
| `/commit` | Tạo git commit có cấu trúc |
| `/pr` | Tạo pull request |
| `/status` | Trạng thái workspace |

Xem đầy đủ: [03/slash-commands.md](../03-tinh-nang/slash-commands.md).

## Plan mode

Nhấn **Shift+Tab** để vào plan mode. Ở đây Claude **không được phép chỉnh sửa** — chỉ research và vẽ ra kế hoạch. Bạn duyệt kế hoạch xong, nhấn approve → Claude bắt đầu thực thi.

Dùng khi:
- Task phức tạp, muốn review chiến lược trước
- Không chắc chắn Claude hiểu đúng yêu cầu
- Làm việc với codebase lạ

## Các workflow phổ biến

### 1. Khám phá codebase mới
```
> đây là repo gì, kiến trúc ra sao, entry point ở đâu?
```

### 2. Fix bug
```
> có lỗi "TypeError: cannot read property 'id' of undefined" ở route /api/users,
> hãy tìm nguyên nhân và fix
```

### 3. Thêm feature
```
> [plan mode] thêm endpoint /api/users/:id/avatar upload ảnh, 
> dùng multer, lưu S3. Liệt kê file cần sửa trước.
```

### 4. Refactor
```
> chuyển toàn bộ callback sang async/await trong src/db/
```

### 5. Viết test
```
> viết test jest cho file src/utils/validator.ts, phủ tất cả branch
```

### 6. Review PR
```
> @.git/FETCH_HEAD review các thay đổi và tìm bug tiềm ẩn
```

### 7. Git workflow
```
> /commit
> /pr
```

## Headless mode (scripting/CI)

```bash
# Chạy 1 shot, in markdown
claude -p "generate CHANGELOG from git log since last tag"

# JSON output (parse được)
claude -p "list all files containing TODO" --output-format json

# Chỉ định allowed tools (giới hạn quyền)
claude -p "xxx" --allowedTools "Read,Grep,Glob"

# Dùng trong script
RESULT=$(claude -p "what's the version in package.json?" --output-format text)
echo "Version: $RESULT"
```

Xem chi tiết: [03/headless-mode.md](../03-tinh-nang/headless-mode.md).

## Tag file với @

```
> @src/auth.ts @tests/auth.test.ts viết thêm test cho edge case token expired
```

Claude sẽ tự Read những file bạn tag, thay vì bạn phải bảo "đọc file abc".

## Lệnh shell nhanh với !

```
> !npm test
```

Shell output hiện ra trong conversation, Claude có thể nhìn thấy và phân tích.

## Ghi memory nhanh với #

```
> # dự án này dùng yarn v4 berry, không dùng npm
```

Ghi trực tiếp vào `CLAUDE.md` mà không cần mở editor.

## Tips

1. **Nói rõ "không sửa" hay "sửa"** — Claude mặc định chủ động, nếu chỉ muốn hỏi thì nói "đừng sửa gì, chỉ trả lời".
2. **Dùng plan mode cho task >1h** — tiết kiệm thời gian sửa sai.
3. **Tag file bằng `@`** — rẻ hơn là mô tả.
4. **`/compact` khi session dài** — tóm tắt, giữ ý chính.
5. **`/clear` khi đổi task** — context cũ có thể gây nhiễu.
6. **Viết CLAUDE.md** — ghi convention dự án 1 lần, dùng mãi.

---
**Tiếp theo:** [Cấu hình & settings.json →](./cau-hinh-settings.md)
