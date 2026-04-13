[← Docs](../README.md) / [Cookbook](./README.md)

# 📝 Cookbook — Prompt Templates

20 prompt copy-paste cho task phổ biến. Thay `[X]` bằng nội dung của bạn.

## 🔍 Khám phá

### 1. Tóm tắt codebase mới
```
Đây là repo gì? Trả lời:
1. Mục đích dự án (1 câu)
2. Stack chính (ngôn ngữ, framework, DB)
3. Entry point (file nào chạy đầu tiên)
4. Cấu trúc thư mục chính (top 2 level)
5. Convention/style nổi bật
Không đọc file test. Dưới 200 từ.
```

### 2. Tìm luồng code
```
Tìm luồng xử lý khi user gọi [endpoint/action]. 
Trả về chain các function theo thứ tự gọi, 
với file:line cho mỗi function.
```

### 3. Giải thích 1 file
```
@[file] giải thích file này cho dev mới join. 
Focus: mục đích, public API, dependency, gotchas.
Không copy code, chỉ explain.
```

## 🐛 Debug

### 4. Bug report
```
Bug: [mô tả hành vi sai]
Kỳ vọng: [hành vi đúng]
Reproduce: [các bước]
Error log: 
[paste log]

Hãy:
1. Reproduce trong đầu, xác nhận hiểu bug
2. Liệt kê 3 hypothesis về root cause
3. Verify từng hypothesis bằng đọc code
4. Fix root cause (không patch symptom)
5. Thêm test regression
```

### 5. Flaky test
```
Test @[file:name] fail intermittent. 
Tìm nguồn non-determinism: race condition, shared state, 
time-dependent, order-dependent... và fix.
```

### 6. Performance
```
Endpoint [X] chậm (p95 ~2s). Target 200ms.
Profile bằng cách:
1. Tìm các DB query trong route handler
2. Check N+1, missing index
3. Check sync operation block event loop
4. Đề xuất tối ưu + ước lượng impact
Chưa sửa code, chỉ phân tích.
```

## ✨ Feature

### 7. Thêm endpoint
```
[Plan mode] thêm endpoint [METHOD /path]:
- Input: [schema]
- Output: [schema]  
- Auth: [requirement]
- Validation: [rules]

Trả về plan: file cần sửa/tạo, thứ tự thực hiện, risk.
```

### 8. Thêm UI component
```
Thêm component [Name] trong [path]:
- Props: [list]
- Behavior: [mô tả]
- Style: match convention hiện có
- Test: thêm *.test.tsx với RTL

Check existing components tương tự trước để giữ consistency.
```

### 9. Migration database
```
[Plan mode] thêm field [name] kiểu [type] vào bảng [table]:
- Default value: [value]
- Nullable: [yes/no]
- Index: [yes/no]
- Backfill strategy cho rows cũ
- Update code dùng field mới

Analyze impact: có break query hiện tại không?
```

## 🔧 Refactor

### 10. Extract function
```
Trong @[file], function [name] quá dài.
Extract thành các function nhỏ, mỗi cái 1 trách nhiệm.
Giữ public API giữ nguyên. Test phải pass unchanged.
```

### 11. Đổi naming
```
Rename [oldName] → [newName] trong toàn codebase.
Áp dụng:
- Function name
- Biến cục bộ liên quan
- Import path
- Comment
Không đổi trong string literal trừ khi rõ là reference.
```

### 12. Migrate pattern
```
Migrate từ [old pattern] sang [new pattern] trong [scope].
Ví dụ old: callback. New: async/await.

Incremental:
- 1 file 1 commit
- Chạy test sau mỗi commit
- Không scope creep
```

## 🧪 Test

### 13. Viết test cho file
```
@[file] viết unit test với [framework]:
- Cover tất cả branch
- Cover edge cases: null, empty, boundary, concurrent
- Mock external dep (fs, network, DB)
- Setup/teardown rõ ràng
- Test name mô tả what + when
```

### 14. Fix test fail
```
Chạy `npm test`. Với mỗi test fail:
1. Đọc test + source
2. Xác định: bug trong source hay bug trong test?
3. Fix root cause
4. Chạy lại
Dừng khi tất cả pass hoặc sau 5 lần retry.
```

### 15. Test coverage gap
```
Chạy coverage cho [module]. Tìm:
- Function 0% coverage
- Branch chưa test (if/else)
- Error path chưa test

Priority: critical path > edge case > error handling.
Viết test cho top 3 gap.
```

## 🎨 Code review

### 16. Review diff hiện tại
```
Review @.git/FETCH_HEAD (hoặc git diff --staged).
Tìm:
🔴 Critical: bug, security, data loss
🟡 Warning: maintainability, edge case  
🟢 Nit: style, naming

Không suggest cosmetic rewrite.
```

### 17. Security audit
```
Review [file/module] cho security issue:
- Injection (SQL, command, template)
- XSS, CSRF
- Auth bypass
- Secret leak (log, error message)
- Unsafe deserialization
- Path traversal
- Race condition

Priority: exploitable > theoretical.
```

### 18. Accessibility
```
Review [component/page] cho a11y:
- Semantic HTML
- ARIA labels
- Keyboard navigation
- Focus management
- Color contrast
- Screen reader friendly

Theo WCAG AA minimum.
```

## 📚 Documentation

### 19. Viết README
```
Viết README.md cho dự án:
- Badge (CI, license, version nếu applicable)
- 1 câu mô tả
- Quick start (3-5 bước)
- Features
- Install
- Usage (examples)
- Configuration
- Contributing
- License

Ngắn gọn, action-oriented.
```

### 20. API docs
```
Generate docs cho module @[file]:
- Mỗi public function: signature, params, return, throws, example
- Format: markdown với heading
- Example code phải runnable
- Link cross-reference giữa function

Output vào docs/api/[name].md.
```

---
**Tiếp theo:** [Cookbook Workflows →](./cookbook-workflows.md)
