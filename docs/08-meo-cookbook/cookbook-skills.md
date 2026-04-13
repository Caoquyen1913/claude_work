[← Docs](../README.md) / [Cookbook](./README.md)

# 🎓 Cookbook — Viết Skills hiệu quả

## Template cơ bản

```markdown
---
name: [tên-skill]
description: Use this skill when [situation]. TRIGGER when [concrete signals].
allowed-tools: Read, Write, Edit, Bash
---

# [Tên Skill]

## Purpose
[1-2 câu mô tả]

## Process
1. Step 1
2. Step 2
3. Step 3

## Examples
<example>
Input: [user says X]
Action: [what to do]
Output: [result format]
</example>

## References
@references/guide.md

## Gotchas
- [Warning 1]
- [Warning 2]
```

## Ví dụ 1: Next.js Helper

`.claude/skills/nextjs-helper/SKILL.md`:
```markdown
---
name: nextjs-helper
description: Use when user is working with Next.js 14+ App Router. 
  TRIGGER when:
  - code imports 'next/*'
  - file in app/ directory
  - user asks about server components, server actions, route handlers
allowed-tools: Read, Write, Edit, Grep, Glob, Bash(pnpm:*)
---

# Next.js 14 App Router Skill

## Rules
1. **Server Components by default** — chỉ dùng 'use client' khi cần interactive
2. **Data fetching**: async component, fetch() với cache revalidate
3. **Mutation**: Server Actions ('use server')
4. **Routes**: route.ts với GET/POST/... export
5. **Layouts**: không fetch lại, persist across navigation
6. **Loading states**: loading.tsx riêng cho mỗi segment

## Patterns

### Server Component fetching
```tsx
// app/users/page.tsx
export default async function Page() {
  const users = await fetch('...', { next: { revalidate: 60 } })
  return <UserList users={users} />
}
```

### Server Action
```tsx
// app/actions.ts
'use server'
export async function createUser(formData: FormData) {
  // mutation
  revalidatePath('/users')
}
```

### Route Handler
```ts
// app/api/users/route.ts
export async function GET(req: Request) {
  return Response.json({ users: [] })
}
```

## Anti-patterns
- ❌ `'use client'` ở page level
- ❌ useEffect để fetch — dùng async component
- ❌ getServerSideProps / getStaticProps — Pages Router style
- ❌ `router.refresh()` khi có thể dùng revalidatePath

## References
@references/data-fetching.md
@references/common-errors.md
```

## Ví dụ 2: API Design

`.claude/skills/api-design/SKILL.md`:
```markdown
---
name: api-design
description: Use when designing or reviewing REST/GraphQL API endpoints.
  TRIGGER when user asks to "add endpoint", "create API", "design schema",
  or when working with route files.
allowed-tools: Read, Write, Edit, Grep, WebFetch
---

# API Design Skill

## Checklist
Khi thêm endpoint, luôn:

- [ ] HTTP method đúng semantic (GET idempotent, POST create, PUT replace, PATCH update, DELETE)
- [ ] URL theo resource (danh từ, số nhiều) — `/users/:id` không phải `/getUser/:id`
- [ ] Status code phù hợp:
  - 200 success
  - 201 created (POST new resource)
  - 204 no content
  - 400 bad input
  - 401 unauthorized (chưa login)
  - 403 forbidden (login rồi nhưng không có quyền)
  - 404 not found
  - 409 conflict
  - 422 unprocessable entity
  - 429 rate limited
  - 500 server error
- [ ] Input validation (zod/joi/yup)
- [ ] Output shape consistent
- [ ] Error shape consistent: `{error: {code, message, details}}`
- [ ] Pagination cho list (limit/offset hoặc cursor)
- [ ] Rate limit
- [ ] Auth middleware
- [ ] Test cases: happy, validation fail, auth fail, not found

## Naming
- `GET /users` — list
- `GET /users/:id` — one
- `POST /users` — create
- `PATCH /users/:id` — partial update
- `PUT /users/:id` — full replace
- `DELETE /users/:id` — delete
- `POST /users/:id/avatar` — sub-resource action

Không dùng verb trong URL: `/createUser` ❌.

## Error shape

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      {"field": "email", "issue": "invalid format"}
    ]
  }
}
```
```

## Ví dụ 3: Commit Message

`.claude/skills/commit-msg/SKILL.md`:
```markdown
---
name: commit-msg
description: Use when user runs /commit or asks to create a git commit message.
  TRIGGER when user says "commit", "viết commit message", or invokes /commit command.
allowed-tools: Bash(git:*)
---

# Conventional Commit Skill

## Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

## Types
- `feat` — new feature
- `fix` — bug fix
- `docs` — docs only
- `style` — formatting
- `refactor` — no feature, no bug
- `perf` — performance
- `test` — add test
- `build` — build system
- `ci` — CI config
- `chore` — other

## Rules
1. Subject imperative: "add X" not "added X"
2. Subject ≤ 72 chars
3. No period at end of subject
4. Body explains **why**, not what
5. Breaking change → `BREAKING CHANGE:` in footer

## Process
1. `git diff --cached` để xem staged changes
2. Phân loại: type + scope
3. Viết subject ngắn
4. Body: 2-3 câu giải thích motivation
5. Footer: reference issue/PR

## Examples

```
feat(auth): add Google OAuth provider

Users can now sign in with Google. Uses next-auth v5 
with refresh token rotation.

Closes #234
```

```
fix(api): handle null user in /me endpoint

Previously crashed when session existed but user was 
deleted. Now returns 401 instead of 500.
```
```

## Ví dụ 4: Slash Command Simple

`.claude/skills/deploy/SKILL.md`:
```markdown
---
name: deploy
description: Deploy preview to Vercel and comment URL to PR.
  TRIGGER when /deploy is invoked or user asks to "deploy preview".
allowed-tools: Bash(vercel:*), Bash(gh pr:*)
---

# Deploy Preview

## Process
1. `vercel --prebuilt --token $VERCEL_TOKEN` → lấy URL
2. Nếu đang ở PR branch: `gh pr comment <PR> --body "Preview: $URL"`
3. Báo URL cho user

## Requirements
- `vercel` CLI installed
- `VERCEL_TOKEN` env set
- `gh` CLI authenticated
```

Gọi: `/deploy`.

## Best practices khi viết skills

### 1. Description là phần quan trọng nhất
Description quyết định auto-invoke. Format:
```
Use this skill when [situation]. TRIGGER when [signal].
```
Signal càng cụ thể, route càng đúng.

### 2. Minimal tools
Chỉ list tool thực sự cần. Ít quyền → ít surface attack.

### 3. Process rõ ràng
Numbered steps. Claude follow theo thứ tự.

### 4. Examples > prose
Ví dụ input/output cụ thể > giải thích trừu tượng.

### 5. References JIT
Long content → `@references/x.md`. Skill chính ngắn, reference load khi cần.

### 6. Version với git tag
Nếu share skill: dùng git tag semver.

### 7. Test auto-invoke
Sau khi viết, gõ prompt match trigger, xem Claude có tự nạp không. Nếu không → sửa description.

### 8. Namespace nếu multi-skill
```
.claude/skills/
  my-pkg:helper1/
  my-pkg:helper2/
```

### 9. Không hard-code path
Dùng `$CLAUDE_PROJECT_DIR` hoặc relative path.

### 10. Commit `.claude/skills/` 
Team cùng dùng.

---
**Tiếp theo:** [Cookbook Subagents →](./cookbook-subagents.md)
