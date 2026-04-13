[← Docs](../README.md) / [Prompt Eng](./README.md)

# 🤖 Prompt cho Agentic Workflow

Khi LLM có **tool** và chạy **multi-turn**, cách viết prompt khác với chat thường. File này tập trung vào prompt cho **agent** — Claude gọi tool tự chủ để hoàn thành task.

## Đặc điểm của agent prompt

1. **Không chỉ trả lời** — model phải *quyết định hành động*
2. **Context evolves** — tool result sẽ quay lại conversation
3. **Loop nhiều turn** — prompt ban đầu phải "xa" (lookahead)
4. **Tool description = instruction** — cách bạn viết tool description quyết định Claude gọi đúng tool không

## Nguyên tắc 1: Mô tả mục tiêu, không mô tả bước

❌ *"Đọc file package.json, parse JSON, lấy field version, print ra"*

✅ *"Trả về version hiện tại của dự án"*

Claude tự biết cách. Micro-manage = bạn đang code bằng prompt, không phải dùng LLM.

## Nguyên tắc 2: Nói rõ **definition of done**

```
Task: Thêm endpoint POST /api/users/:id/avatar.

Done khi:
- File route tồn tại
- Test pass
- Run được local
- Không break endpoint khác
```

Không có DoD → agent không biết khi nào dừng loop.

## Nguyên tắc 3: Cung cấp **tool inventory**

```
Bạn có các tool sau:
- Read, Edit, Write (file ops)
- Bash (shell)
- Grep, Glob (search)
- mcp__github__create_pull_request

Không có WebFetch trong session này.
```

Claude Code tự làm phần này qua system prompt, nhưng khi custom agent thì cần rõ.

## Nguyên tắc 4: Tool description là prompt

Tool description mà Claude thấy trông như:

```json
{
  "name": "search_db",
  "description": "Search internal database. Use when user asks about user/order/product. Do NOT use for config lookups — use read_config instead. Input: query string. Returns: top 10 matches as JSON."
}
```

Description tốt có:
- **When to use** (+ when NOT to use)
- **Input semantics** (không chỉ type)
- **Output shape**
- **Gotchas**

Xem [06/tool-design.md](../06-harness-engineering/tool-design.md).

## Nguyên tắc 5: Few-shot tool use

Cho ví dụ về tool call sequence cho task tương tự:

```
<example>
User: "Fix failing test trong src/auth.test.ts"
Actions:
1. Read("src/auth.test.ts")
2. Bash("npx jest src/auth.test.ts")  → see failure
3. Read("src/auth.ts") → file being tested
4. Edit(...) để fix
5. Bash("npx jest src/auth.test.ts") → verify
6. Return: "Fixed. Root cause: ..."
</example>
```

Claude sẽ imitate pattern.

## Nguyên tắc 6: Tránh "think one-shot"

Khi prompt như *"hãy giải task X"* không có structure, agent thường:
- Gọi 1 tool
- Trả kết quả luôn
- Không verify

Tốt hơn:
```
Task: X

Workflow:
1. Research: dùng Grep/Glob để tìm relevant file
2. Plan: xác định file cần sửa
3. Implement: Edit
4. Verify: chạy test
5. Report: tóm tắt change + test result
```

Explicit workflow → Claude follow từng bước.

## Nguyên tắc 7: Error handling trong prompt

```
Nếu tool trả về error:
- Read error message
- Diagnose (đừng retry blind)
- Nếu root cause không rõ, ask user
- Không bao giờ --force để bypass
```

Agent mà không có rule sẽ retry 3-5 lần rồi đầu hàng. Cho rule rõ.

## Nguyên tắc 8: Nói rõ budget

```
Giới hạn:
- Max 10 tool call
- Max 5 phút wall time
- Không touch file ngoài src/auth/

Nếu budget sắp hết, dừng lại và báo cáo.
```

Agent không có budget → có thể loop vô hạn.

## Nguyên tắc 9: Output format cho final answer

```
Khi xong, trả về:

## Summary
<1-2 câu mô tả>

## Files changed
- file1.ts: <what>
- file2.ts: <what>

## Tests
<pass/fail, số lượng>

## Next steps (nếu có)
- ...
```

Structured final giúp orchestrator/user parse nhanh.

## Nguyên tắc 10: Self-critique

```
Sau khi implement, review lại code của chính mình:
- Có edge case nào miss?
- Có test nào cần thêm?
- Có magic number nào nên extract?

Fix những issue bạn tự thấy trước khi report done.
```

Agent self-critique cải thiện chất lượng rõ rệt.

## Prompt pattern cho các tình huống

### Tình huống 1: Bug fix
```
Bug: <mô tả>
Stack trace / reproduce: <...>

Hãy:
1. Reproduce trước
2. Đặt hypothesis về root cause
3. Verify hypothesis bằng cách đọc code
4. Fix root cause (không patch symptom)
5. Verify test pass + thêm regression test
```

### Tình huống 2: Feature
```
Feature: <user story>

1. Đọc code liên quan, hiểu context
2. Đưa ra plan (file nào, thứ tự)
3. Implement theo plan
4. Viết/update test
5. Run full test suite
6. Report change
```

### Tình huống 3: Refactor
```
Refactor: <mục tiêu>

Ràng buộc:
- KHÔNG thay đổi behavior (test must pass unchanged)
- KHÔNG thay đổi public API
- KHÔNG scope creep

1. Xác định scope chính xác
2. Incremental changes (1 commit = 1 idea)
3. Chạy test sau mỗi commit
```

### Tình huống 4: Research
```
Research: <câu hỏi>

Tool: Grep, Glob, Read, WebFetch

1. Scan codebase trước
2. Nếu không đủ, web search
3. Tổng hợp finding
4. Output: answer + sources

Không modify file. Không chạy Bash write.
```

## Anti-patterns

1. **"Hãy làm task X"** (không context) → agent đoán sai
2. **"Làm y như tôi nói từng bước"** → lãng phí, dùng script
3. **"Nếu có lỗi, ignore"** → agent hide bug
4. **"Retry until success"** → infinite loop
5. **Prompt không có stop condition** → agent không biết dừng

---
**Tiếp theo:** [Anti-patterns →](./anti-patterns.md)
