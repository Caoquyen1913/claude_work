[← Docs](../README.md) / [Prompt Eng](./README.md)

# 🎯 Kỹ thuật nâng cao Prompt Engineering

## 1. Chain of Thought (CoT)

Bảo model "nghĩ trước khi nói". Cải thiện reasoning rõ rệt.

### Cơ bản
```
Hãy suy nghĩ từng bước (think step by step) trước khi trả lời.
```

### CoT có cấu trúc
```
Trước khi đưa ra answer:
1. Xác định các đại lượng đã biết
2. Chọn công thức phù hợp
3. Tính toán từng bước
4. Kiểm tra kết quả
5. Đưa answer cuối
```

### Extended Thinking (Claude 4.x)

Claude 4+ hỗ trợ **extended thinking** — model có một "scratchpad" dài để nghĩ trước khi output cho user. Qua API:

```python
response = client.messages.create(
    model="claude-opus-4-6",
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[...]
)
```

Trong Claude Code: tự động bật cho task khó, có thể force qua flag hoặc prompt ("think hard").

## 2. Few-shot learning

Cho ví dụ input/output để "dạy" model pattern.

```
Convert tiếng Anh sang SQL:

English: "all users created today"
SQL: SELECT * FROM users WHERE created_at >= CURRENT_DATE;

English: "top 5 products by revenue"
SQL: SELECT product_id, SUM(price*quantity) AS revenue
     FROM orders GROUP BY product_id
     ORDER BY revenue DESC LIMIT 5;

English: "active customers in Hanoi"
SQL:
```

Model sẽ hoàn thành query cuối theo pattern 2 ví dụ trước.

### Lưu ý
- Ví dụ phải **đa dạng** nếu muốn model generalize
- **Đúng thứ tự**: ví dụ đặt trước task
- **Consistent format** — output format 2 ví dụ phải giống nhau

## 3. Prefill (Assistant prefix)

Trong API, bạn có thể "mồi" output của assistant bằng cách thêm 1 message `role: assistant` cuối cùng:

```json
[
  {"role": "user", "content": "Tạo object JSON cho user name=John, age=30"},
  {"role": "assistant", "content": "{\n  \"name\":"}
]
```

Claude sẽ tiếp tục từ `{\n  "name":`, buộc output thành JSON ngay.

Use cases:
- **Force JSON**: prefill `{`
- **Force markdown**: prefill `##`
- **Force ngôn ngữ**: prefill `"Vâng, `
- **Bypass preamble**: bỏ qua câu "Sure, here is..."

Claude Code dùng kỹ thuật này internal cho tool use.

## 4. Structured output

### Dùng XML tags
```
Output format:
<analysis>
<bugs>
...
</bugs>
<severity>...</severity>
</analysis>
```

### Dùng JSON mode (prefill)
```
Output chỉ JSON, không markdown, không giải thích.

{
```

### Dùng tool_use schema
Khi có tool, bắt model gọi tool thay vì trả text → schema tự động validate.

## 5. Meta-prompting

Dùng Claude để **viết prompt cho Claude**:

```
Tôi cần một system prompt cho chatbot chăm sóc khách hàng ngân hàng. 
Yêu cầu:
- Tiếng Việt
- Không đưa lời khuyên đầu tư cụ thể
- Escalate đến human khi user giận
- Format thân thiện

Hãy viết system prompt hoàn chỉnh.
```

Rồi test, iterate, refine.

## 6. Role chains

Nhiều role trong 1 prompt:

```
<planner>
Phân tích yêu cầu, liệt kê bước.
</planner>

<implementer>
Viết code theo plan của planner.
</implementer>

<reviewer>
Review code của implementer, tìm bug.
</reviewer>

Chạy qua 3 role trên, mỗi role xong rồi mới đến role kế.
```

Giống multi-agent nhưng trong 1 response.

## 7. Self-consistency

Chạy cùng prompt nhiều lần với `temperature > 0`, lấy majority vote. Cải thiện accuracy cho task có answer rõ (toán, code).

```python
answers = [claude.run(prompt, temperature=0.7) for _ in range(5)]
final = most_common(answers)
```

Tốn token gấp N lần — dùng có chọn lọc.

## 8. Decomposition

Chia task lớn thành chuỗi task nhỏ, mỗi task 1 prompt:

```
Task: Viết blog post 2000 từ về Prompt Engineering.

Decompose:
1. Research topic → list 10 điểm chính
2. Outline → 5 section headers
3. Write section 1
4. Write section 2
...
8. Intro + conclusion
9. Edit pass
```

Hiệu quả hơn "hãy viết blog 2000 từ".

## 9. Constitutional AI prompts

Thêm constraint đạo đức/an toàn rõ ràng:

```
Trước khi trả lời, check:
- Có gây hại không?
- Có vi phạm privacy không?
- Có là advice chuyên môn cần professional không?
Nếu yes → từ chối lịch sự.
```

Anthropic Claude sẵn có "Constitutional AI" training, nhưng bạn có thể thêm rule riêng.

## 10. Tool use prompting

Khi có tool:
- **Mô tả tool rõ** — Claude đọc description để quyết định gọi
- **Nói "dùng tool X khi Y"** — gợi ý routing
- **Không paraphrase kết quả** nếu muốn raw output

Xem [prompt-cho-agents.md](./prompt-cho-agents.md).

## 11. Prompt caching

Với API Claude, phần đầu prompt (system prompt, tool schemas, long docs) có thể được cache:

```python
messages.create(
  system=[
    {"type": "text", "text": "...", "cache_control": {"type": "ephemeral"}}
  ],
  ...
)
```

5 phút TTL, giảm 90% cost cho prefix. Claude Code bật default.

Xem [07/prompt-caching.md](../07-cap-nhat-moi/prompt-caching.md).

## 12. Temperature & sampling

- **temperature=0**: deterministic, dùng cho factual, code
- **temperature=0.7-1.0**: creative, brainstorm
- **top_p=0.9**: nucleus sampling
- Claude Code default ~0.5

---
**Tiếp theo:** [XML tags Anthropic →](./xml-tags-anthropic.md)
