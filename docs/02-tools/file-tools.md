[← Docs](../README.md) / [Tools](./README.md)

# 📄 File Tools — Read · Write · Edit · NotebookEdit

## Read

Đọc bất kỳ file nào trên hệ thống.

### Schema
```
Read(file_path, offset?, limit?, pages?)
```

### Đặc điểm
- **Absolute path bắt buộc** (không dùng relative).
- Mặc định đọc 2000 dòng đầu. Với file lớn, dùng `offset` + `limit`.
- Hỗ trợ **image** (PNG/JPG…) — Claude thấy được trực tiếp.
- Hỗ trợ **PDF** — với PDF >10 trang phải có `pages: "1-5"`.
- Hỗ trợ **Jupyter notebook** — trả về cả cell code + markdown + output.
- Không đọc được directory (dùng `Glob` hoặc `Bash ls`).
- Output có **line number prefix** kiểu `cat -n`.

### Ví dụ
```python
Read(file_path="C:/proj/src/app.ts")
Read(file_path="/var/log/huge.log", offset=10000, limit=200)
Read(file_path="/docs/report.pdf", pages="1-5")
Read(file_path="/data/chart.png")  # image
```

### Best practice
- Đừng Read lại file mình vừa Edit (Edit tool tự track state).
- Với file lớn, Read đúng đoạn cần thay vì toàn bộ.
- Kết hợp Grep để tìm line number trước, rồi Read quanh line đó.

---

## Write

Tạo mới hoặc **ghi đè hoàn toàn** một file.

### Schema
```
Write(file_path, content)
```

### Quy tắc
- **Phải Read file trước nếu file đã tồn tại** — an toàn tránh ghi đè vô ý.
- Ghi đè toàn bộ nội dung (không patch).
- Parent directory phải tồn tại sẵn.
- Tránh dùng Write khi chỉ cần sửa vài dòng — dùng **Edit** thay vì Write toàn file.
- Không tạo file markdown `.md` trừ khi user yêu cầu rõ (theo system prompt của Claude Code).

### Ví dụ
```python
Write(
  file_path="C:/proj/src/new.ts",
  content="export const x = 1;\n"
)
```

---

## Edit

Thay thế **chính xác một đoạn string** trong file.

### Schema
```
Edit(file_path, old_string, new_string, replace_all?)
```

### Quy tắc cốt lõi
1. **Phải Read file ít nhất 1 lần** trước khi Edit.
2. `old_string` phải **unique** trong file — nếu xuất hiện nhiều lần → báo lỗi (trừ khi set `replace_all=true`).
3. Phải giữ **chính xác whitespace/tab/indent** — copy đúng từ output Read (bỏ prefix line number).
4. `new_string` phải khác `old_string`.

### Ví dụ

```python
# Sửa 1 chỗ
Edit(
  file_path="/src/app.ts",
  old_string="const PORT = 3000;",
  new_string="const PORT = 8080;"
)

# Khi old_string không unique → thêm context xung quanh
Edit(
  file_path="/src/app.ts",
  old_string="  const x = 1;\n  return x;",
  new_string="  const x = 2;\n  return x;"
)

# Rename biến khắp file
Edit(
  file_path="/src/app.ts",
  old_string="userData",
  new_string="userInfo",
  replace_all=true
)
```

### Khi nào chọn Edit vs Write?

| Tình huống | Tool |
|---|---|
| Sửa vài dòng trong file lớn | Edit |
| Viết lại toàn bộ file | Write |
| Tạo file mới | Write |
| Rename biến | Edit với `replace_all` |
| File quá nhiều thay đổi rải rác | Nhiều Edit (hoặc Write) |

Edit chỉ gửi **diff** qua API → tiết kiệm token hơn Write với file dài.

---

## NotebookEdit

Chỉnh sửa cell trong Jupyter notebook `.ipynb`.

### Schema
```
NotebookEdit(notebook_path, new_source, cell_id?, cell_type?, edit_mode?)
```

### Các edit mode
- `replace` (mặc định) — thay nội dung cell
- `insert` — chèn cell mới
- `delete` — xóa cell

### Ví dụ

```python
# Sửa cell
NotebookEdit(
  notebook_path="/nb/analysis.ipynb",
  cell_id="abc123",
  new_source="import pandas as pd\ndf = pd.read_csv('data.csv')"
)

# Chèn cell markdown mới
NotebookEdit(
  notebook_path="/nb/analysis.ipynb",
  cell_type="markdown",
  edit_mode="insert",
  new_source="## Phân tích tháng 4"
)
```

---

## Best practices chung

1. **Ưu tiên Edit** hơn Write cho file có sẵn.
2. **Đừng chỉnh sửa file bạn chưa đọc** — tránh ghi đè config quan trọng.
3. **Validate sau khi edit** — chạy linter/test qua [Bash tool](./bash-tool.md).
4. **Với thay đổi lớn**, hỏi user (hoặc vào plan mode) trước khi edit hàng loạt.
5. **Không bao giờ Write file `.env`, `.git/config`, hoặc secrets** — cài `deniedTools` để chặn.

---
**Tiếp theo:** [Search tools →](./search-tools.md)
