[← Docs](../README.md) / [Tools](./README.md)

# 🔍 Search Tools — Glob · Grep

Hai tool này là cách Claude "điều hướng" trong codebase lớn mà không phải Read tất cả.

## Glob

Tìm file theo **pattern đường dẫn**.

### Schema
```
Glob(pattern, path?)
```

### Cú pháp pattern
Giống ripgrep / bash glob:
- `*.ts` — mọi file TypeScript trong thư mục hiện tại
- `**/*.tsx` — đệ quy tất cả tsx
- `src/**/*.test.{ts,tsx}` — test file
- `**/{foo,bar}.js` — alternation

### Đặc điểm
- **Trả về path**, sắp xếp theo **thời gian sửa đổi mới nhất**.
- Nhanh hơn nhiều so với `Bash("find ...")`.
- `path` mặc định là working directory.

### Ví dụ
```python
Glob(pattern="**/*.test.ts")
Glob(pattern="src/components/**/*.tsx", path="/proj")
Glob(pattern="**/package.json")   # tìm tất cả workspace
```

### Dùng khi nào?
- Biết pattern file nhưng không biết vị trí chính xác
- Liệt kê file theo extension
- Tìm file mới sửa gần đây

---

## Grep

Tìm **nội dung** trong file — được xây trên **ripgrep** (rg).

### Schema
```
Grep(
  pattern,          # regex ripgrep
  path?,            # file hoặc folder
  glob?,            # lọc file theo pattern
  type?,            # "js", "py", "rust"...
  output_mode?,     # "files_with_matches" | "content" | "count"
  -i?,              # case insensitive
  -n?,              # show line numbers
  -A?, -B?, -C?,    # context after/before/both
  multiline?,       # cho pattern qua nhiều dòng
  head_limit?,
  offset?
)
```

### Output modes
| Mode | Trả về |
|---|---|
| `files_with_matches` (default) | Danh sách đường dẫn file khớp |
| `content` | Các dòng khớp (với line number) |
| `count` | Số match mỗi file |

### Ví dụ

```python
# Tìm file nào có TODO
Grep(pattern="TODO")

# Tìm dòng cụ thể với context ±3
Grep(
  pattern="function parseUser",
  output_mode="content",
  -C=3
)

# Tìm import React chỉ trong TS files
Grep(
  pattern="import .* from ['\"]react['\"]",
  type="ts"
)

# Case insensitive, đếm
Grep(pattern="warning", -i=true, output_mode="count")

# Multiline — match struct...field
Grep(
  pattern="type User = \\{[\\s\\S]*?email",
  multiline=true,
  output_mode="content"
)
```

### Regex lưu ý
- Ripgrep dùng **Rust regex**, không phải PCRE.
- Literal braces phải escape: `\\{`, `\\}`.
- Không hỗ trợ lookbehind. Lookahead `(?=...)` cần bật `--pcre2` (không bật được qua tool).
- Mặc định single-line; muốn match qua dòng phải `multiline=true`.

---

## Workflow điển hình: "tìm và sửa"

```
1. Grep(pattern="oldFunc", output_mode="files_with_matches")
   → ["a.ts", "b.ts", "c.ts"]

2. Grep(pattern="oldFunc", output_mode="content", -n=true)
   → a.ts:42: const r = oldFunc(x)
     b.ts:17: return oldFunc(y)
     ...

3. Read("a.ts", offset=35, limit=20)   # đọc đoạn quanh dòng 42

4. Edit("a.ts", old, new)
   ... lặp cho file khác
```

## Glob vs Grep vs Agent

| Tình huống | Dùng |
|---|---|
| Biết tên/pattern file | **Glob** |
| Biết string cần tìm trong nội dung | **Grep** |
| Cần tổng hợp/ra quyết định từ nhiều file | **Agent** (Explore subagent) |

Với search mở cần >3 round truy vấn, dùng **Explore subagent** để khỏi đầy context chính. Xem [agent-tool.md](./agent-tool.md).

---

## Best practices

1. **Dùng Grep thay vì `Bash("grep ...")`** — permission tốt hơn, output clean.
2. **Dùng Glob thay vì `Bash("find ...")`** — nhanh hơn, cross-platform.
3. **`files_with_matches` trước**, xong mới `content` đúng file cần — tiết kiệm context.
4. **`head_limit`** để giới hạn output khi nhiều match.
5. **`type` filter** nhanh hơn `glob` cho các ngôn ngữ phổ biến.

---
**Tiếp theo:** [Bash tool →](./bash-tool.md)
