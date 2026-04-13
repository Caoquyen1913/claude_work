[← Docs](../README.md) / [Prompt Eng](./README.md)

# 🏷️ XML Tags — Phong cách Anthropic

Claude được train để **rất thích XML-like tags** trong prompt. Anthropic dùng style này nội bộ và recommend trong official docs. Markdown cũng OK nhưng XML rõ ranh giới hơn.

## Tại sao XML?

1. **Ranh giới rõ** — `<code>...</code>` không lẫn với nội dung xung quanh
2. **Nested** — lồng section trong section dễ dàng
3. **Parseable** — bạn có thể extract output Claude bằng regex
4. **Model "quen"** — Claude được fine-tune với style này

## Các tag phổ biến

### Cấu trúc
| Tag | Dùng để |
|---|---|
| `<instructions>` | Hướng dẫn chính |
| `<context>` | Background info |
| `<task>` | Việc cụ thể cần làm |
| `<constraints>` | Ràng buộc, rule |
| `<examples>` | Few-shot examples |
| `<example>` | Một ví dụ |
| `<input>` / `<output>` | Trong ví dụ |
| `<format>` | Format output |

### Nội dung
| Tag | Dùng để |
|---|---|
| `<document>` | File/document user share |
| `<code>` | Code snippet |
| `<data>` | Data blob |
| `<quote>` | Trích dẫn |
| `<thinking>` | Scratchpad cho Claude |
| `<answer>` | Phần final output |

### Meta
| Tag | Dùng để |
|---|---|
| `<role>` | Persona |
| `<persona>` | Alt cho role |
| `<goal>` | Mục tiêu high-level |

## Template chuẩn

```xml
<role>
Bạn là senior code reviewer.
</role>

<context>
Dự án: Next.js e-commerce
Stack: TypeScript, Prisma, Postgres
Phần đang review: authentication module
</context>

<task>
Review file dưới đây, tìm bug và security issue.
</task>

<document name="auth.ts">
```typescript
export async function login(email, password) {
  const user = await db.user.findFirst({ where: { email } });
  if (user.password === password) {
    return { token: generateToken(user.id) };
  }
}
```
</document>

<examples>
<example>
<input>
if (user.token == req.token) { ... }
</input>
<output>
🔴 Security: timing attack — dùng crypto.timingSafeEqual
</output>
</example>
</examples>

<constraints>
- Chỉ focus security và bug
- Không suggest cosmetic (naming, style)
- Output bullet list với severity
</constraints>

<format>
🔴 Critical: ...
🟡 Warning: ...
🟢 Info: ...
</format>
```

## Nested tags — task phức tạp

```xml
<analysis>
  <security>
    <issue severity="high">Plaintext password comparison</issue>
    <issue severity="medium">No rate limiting</issue>
  </security>
  <bugs>
    <issue>Missing null check on user</issue>
  </bugs>
</analysis>
```

Claude parse và respect hierarchy.

## `<thinking>` tag

Claude sẽ nghĩ trong `<thinking>` mà không hiện cho user nếu bạn hướng dẫn:

```
Dùng <thinking>...</thinking> để suy nghĩ. 
Sau đó <answer>...</answer> cho câu trả lời cuối cùng.

User chỉ thấy phần trong <answer>.
```

Trong Claude Code, Anthropic cũng dùng pattern này cho extended thinking feature.

## Multi-document

Khi share nhiều file:

```xml
<documents>
<document index="1">
<source>src/auth.ts</source>
<content>
...
</content>
</document>

<document index="2">
<source>src/db.ts</source>
<content>
...
</content>
</document>
</documents>

Với 2 file trên, hãy...
```

Rõ ràng hơn paste file lộn xộn.

## Quy tắc

1. **Tag tên rõ** — `<user-input>` > `<u>`
2. **Case sensitivity** không quan trọng nhưng giữ nhất quán
3. **Không cần đóng với self-closing** — mô hình không strict XML
4. **Đừng sợ tag tự chế** — `<my-special-section>` OK
5. **Nhưng đừng lạm dụng** — task đơn giản không cần tag

## Khi nào KHÔNG cần XML

- Prompt 1-2 câu ngắn
- Conversational chat (không có task structured)
- Khi markdown headers đủ rõ

## XML vs Markdown

```xml
<!-- XML -->
<task>
Review code dưới đây.
</task>

<code>
function foo() {}
</code>
```

```markdown
<!-- Markdown -->
## Task
Review code dưới đây.

## Code
```js
function foo() {}
```
```

Cả 2 đều OK. XML tốt hơn khi:
- Có nhiều section cùng cấp
- Section nested phức tạp
- Muốn parse output bằng regex

Markdown tốt hơn khi:
- Đọc dễ như người
- Có nhiều code block

## Extract output bằng regex

Nếu bảo Claude output `<answer>...</answer>`:

```python
import re
match = re.search(r'<answer>(.*?)</answer>', response, re.DOTALL)
answer = match.group(1).strip()
```

Hoặc dùng thư viện XML nếu hierarchy phức tạp. (Lưu ý: output có thể không valid XML strict — dùng regex an toàn hơn.)

---
**Tiếp theo:** [System prompts →](./system-prompts.md)
