[← Docs](../README.md) / [Prompt Eng](./README.md)

# 📐 10 Nguyên tắc cơ bản Prompt Engineering cho Claude

## 1. Rõ ràng và cụ thể (Clarity)

Mơ hồ → output mơ hồ.

❌ *"Làm cho code đẹp hơn"*  
✅ *"Refactor function `parseUser` để tách validation và parsing thành 2 function riêng, giữ backward compatible với caller"*

Hỏi bản thân: có ai đọc prompt của tôi mà hiểu nhầm không?

## 2. Nói ra **role** mà bạn muốn Claude đóng

Claude được train để adapt theo persona. Role đầu prompt định hình tone và độ sâu.

```
Bạn là một security auditor 10 năm kinh nghiệm.
Review file auth.ts sau và tìm vulnerability.
```

vs

```
Bạn là một hướng dẫn viên cho người mới học code.
Giải thích file auth.ts sau cho junior dev.
```

Cùng file, output hoàn toàn khác.

## 3. Cho **ví dụ** (Few-shot)

LLM học rất nhanh từ ví dụ. Thay vì mô tả format, **show format**.

```
Convert các câu sau thành JSON theo schema { action, subject }:

Ví dụ:
Input: "Tôi muốn xoá user id 42"
Output: {"action": "delete", "subject": "user:42"}

Input: "Cho tôi xem order mới nhất"
Output: {"action": "read", "subject": "order:latest"}

Bây giờ convert: "Cập nhật giá của sản phẩm 'SKU-001' thành 99.9"
```

3 ví dụ thường đủ. 5 là tối đa thực tế.

## 4. Ràng buộc **format output**

```
Trả về output theo format:
- **Bug**: <1 câu mô tả>
- **Nguyên nhân**: <1 câu>
- **Fix**: <đoạn code>
Không giải thích thêm.
```

Claude follow rất chặt nếu format rõ.

## 5. Chỉ rõ **độ dài**

- *"Dưới 200 từ"*
- *"3 bullet points"*
- *"1 câu"*
- *"Tóm tắt trong 5 dòng"*

Không nói gì → Claude sẽ trả dài (để "an toàn"). Luôn nói giới hạn.

## 6. Dùng **XML tags** để cấu trúc

```
<context>
User đang build Next.js App Router app với Prisma.
</context>

<task>
Viết API route lấy user theo id.
</task>

<constraints>
- Dùng zod validate param
- Trả về 404 nếu không tìm thấy
- Không dùng try/catch ngoài cùng
</constraints>
```

Xem [xml-tags-anthropic.md](./xml-tags-anthropic.md).

## 7. Nói rõ **đừng làm gì**

Đôi khi nói negative dễ hơn positive.

```
- KHÔNG dùng any type
- KHÔNG sửa file test
- KHÔNG cài thêm dependency
- KHÔNG giải thích nếu không được hỏi
```

## 8. Chain of thought khi task phức tạp

Bảo Claude **nghĩ trước khi trả lời**:

```
Trước khi viết code, hãy:
1. Liệt kê các edge case
2. Chọn cấu trúc dữ liệu
3. Phân tích độ phức tạp

Sau đó mới implement.
```

Hoặc ngắn gọn: *"Think step by step"*.

Xem [ky-thuat-nang-cao.md](./ky-thuat-nang-cao.md) cho CoT + Extended Thinking.

## 9. Provide **context**, đừng bắt Claude đoán

❌ *"Fix bug trong login"*  
✅ *"Fix bug: khi user nhập email có ký tự `+` (kiểu `me+test@gmail.com`), login fail với 'invalid email'. Regex hiện ở `src/validators.ts:42`. Cần allow `+` trong local-part theo RFC 5322."*

## 10. Iterate

Prompt engineering là **iterative**. Hiếm khi prompt đầu tiên hoàn hảo.

1. Viết prompt v1
2. Xem output
3. Tìm chỗ nào "sai hướng"
4. Thêm instruction/ví dụ/constraint ngay phần đó
5. Lặp lại

Đừng ngại prompt dài — Anthropic khuyên rõ ràng là **prompt dài có cấu trúc đánh bại prompt ngắn mơ hồ**.

## Template prompt chất lượng cao

```markdown
<role>
Bạn là [X] với [kinh nghiệm/specialty].
</role>

<context>
[Tình huống, stack, constraint, lịch sử]
</context>

<task>
[Việc cần làm, cụ thể]
</task>

<examples>
[1-3 ví dụ input/output]
</examples>

<constraints>
- [DO]
- [DON'T]
</constraints>

<output-format>
[Cấu trúc, độ dài, ngôn ngữ]
</output-format>

Bắt đầu bằng cách [liệt kê step / phân tích / ...]
```

Đây là template Anthropic dùng nội bộ cho nhiều sản phẩm.

---
**Tiếp theo:** [Kỹ thuật nâng cao →](./ky-thuat-nang-cao.md)
