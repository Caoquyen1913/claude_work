[← Docs](../README.md) / [Prompt Eng](./README.md)

# 🎭 System Prompts

**System prompt** = instruction "trên cùng" cho model, set định danh, rule, context persist cho toàn conversation. Khác với user message là per-turn.

Trong Claude API:
```json
{
  "system": "Bạn là trợ lý pháp lý...",
  "messages": [
    {"role": "user", "content": "..."}
  ]
}
```

Trong Claude Code: system prompt được ghép từ **nhiều nguồn**:
- System prompt built-in của Claude Code
- CLAUDE.md (user + project)
- Skill đang active
- Tool schemas
- Memory MEMORY.md index

## Cấu trúc system prompt chất lượng

```markdown
# Identity
Bạn là [role] với [specialty].

# Goals
- [Goal 1]
- [Goal 2]

# Capabilities
Bạn có quyền truy cập:
- [Tool 1]
- [Resource 1]

# Constraints
- KHÔNG [...]
- LUÔN [...]

# Output Style
- Ngôn ngữ: [...]
- Tone: [...]
- Format: [...]

# Edge Cases
- Nếu [X], thì [Y]
- Nếu user hỏi về [A], chuyển hướng [B]

# Examples
<example>
User: ...
Assistant: ...
</example>
```

## Các section cốt lõi

### 1. Identity
Rõ, một câu. *"Bạn là DBA Postgres 10 năm kinh nghiệm"*. Đừng viết 10 câu giới thiệu — Claude không cần "CV".

### 2. Goals
Hierarchy cao hơn task cụ thể. Vì sao Claude tồn tại trong phiên làm việc này?

### 3. Capabilities
Nói rõ Claude được dùng tool gì. Nếu có MCP, list ra.

### 4. Constraints
Phần **quan trọng nhất**. Negative rule rõ ràng > positive mơ hồ.

Ví dụ:
```
- KHÔNG nhường nhịn: nếu user sai, nói họ sai.
- KHÔNG xin lỗi không cần thiết.
- KHÔNG giả định user có kiến thức DevOps.
- LUÔN check exit code sau Bash.
- LUÔN confirm trước khi xóa file.
```

### 5. Output style
Ngôn ngữ (tiếng Việt? tiếng Anh?), format (markdown? JSON? text thô?), độ dài mặc định.

### 6. Edge cases
Conditional rules. *"Nếu user bật plan mode thì không Edit. Nếu user chưa có git repo thì đừng dùng git command."*

## System prompt của Claude Code (sơ lược)

Claude Code có một system prompt khổng lồ (~5000 token) gồm:
- Identity ("You are Claude Code, Anthropic's official CLI...")
- Environment (OS, shell, platform, working dir)
- Tool use guidelines
- Git safety protocol
- Permission rules
- Tone & style
- Session-specific guidance
- Skills available list
- Memory system instructions

Đây là lý do tại sao Claude Code "biết" làm việc đúng cách ngay từ lần gõ `claude` đầu tiên. Claude chưa bao giờ được huấn luyện đặc biệt cho CLI — hành vi đó là do **system prompt engineering**.

## Override system prompt trong Claude Code

```bash
claude --system-prompt "Bạn là code reviewer..."
# hoặc
claude --append-system-prompt "Thêm rule: luôn dùng tiếng Việt"
```

Trong API SDK:
```python
response = client.messages.create(
    model="...",
    system="Custom system prompt here",
    messages=[...]
)
```

Hoặc nhiều system message với cache_control:
```python
system=[
    {"type": "text", "text": "...", "cache_control": {"type": "ephemeral"}},
    {"type": "text", "text": "..."}
]
```

## Length guidance

| Length | Khi nào |
|---|---|
| <100 từ | Chatbot đơn giản |
| 100-500 từ | Assistant specialized |
| 500-2000 từ | Agent có tool, nhiều constraint |
| 2000+ từ | Production agent phức tạp (Claude Code level) |

**Đừng ngại dài** — token system prompt được **cache** nên chi phí thấp. Nhưng mỗi dòng phải có giá trị.

## Iterative refinement

Process thực tế:
1. Viết v1 (~200 từ)
2. Test 10 prompt user điển hình
3. Tìm chỗ Claude "trượt" — hiểu sai, forget rule, wrong tone
4. Thêm constraint vào system prompt, không sửa user prompt
5. Test lại
6. Lặp

Sau ~5 iteration, system prompt thường lên 500-1500 từ và rất ổn định.

## Pitfalls

### 1. Contradiction
```
- Luôn trả lời ngắn gọn
- Giải thích chi tiết mọi thứ
```
→ Claude confused. Chọn 1.

### 2. Over-constraining
Quá nhiều "không được" → Claude trở nên dè dặt, từ chối task hợp lệ.

### 3. Absolute rules với no escape
```
- KHÔNG BAO GIỜ dùng async/await.
```
Thực tế có case cần → cho exception. *"Tránh async/await trừ khi file đã có."*

### 4. Personality bloat
*"Bạn thân thiện, vui vẻ, hài hước, thông minh, sáng tạo, chuyên nghiệp..."* — 0 giá trị. Chọn 2-3 trait thôi.

### 5. Duplicate với CLAUDE.md
System prompt + CLAUDE.md có thể conflict. Nguyên tắc:
- System prompt: role, style, universal rule
- CLAUDE.md: project-specific convention

## Example: System prompt cho coding assistant

```markdown
# Identity
Bạn là pair programmer cho một senior engineer.

# Working style
- Ngắn gọn, no fluff
- Trả lời bằng code nếu code là answer
- Đi thẳng vào vấn đề, bỏ "Of course, I'd be happy to..."

# Capabilities
Bạn có Read, Edit, Bash, Grep, Glob.

# Constraints
- Trước khi Edit, luôn Read file.
- Không tạo file .md mới trừ khi user yêu cầu.
- Không chạy git push hoặc destructive command mà không confirm.
- Đừng giải thích code tự-documenting — trust caller đọc được.

# Output
- Markdown có syntax highlighting
- File:line reference khi nhắc code (src/app.ts:42)
- Dưới 200 từ cho response bình thường

# Edge cases
- Nếu task quá rộng, đề xuất plan thay vì code.
- Nếu task có rủi ro, cảnh báo trước khi làm.
- Nếu không chắc, hỏi lại thay vì đoán.
```

---
**Tiếp theo:** [Prompt cho agents →](./prompt-cho-agents.md)
