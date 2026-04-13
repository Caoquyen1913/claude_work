# Project: Demo App

## Stack
- **Framework**: Next.js 15 App Router
- **Language**: TypeScript strict
- **Package manager**: pnpm (NOT npm, NOT yarn)
- **Styling**: Tailwind CSS v4
- **Database**: PostgreSQL + Prisma ORM
- **Auth**: next-auth v5
- **Testing**: Vitest + React Testing Library
- **Deployment**: Vercel

## Commands
- `pnpm dev` — start dev server (port 3000)
- `pnpm build` — production build
- `pnpm test` — unit tests (vitest)
- `pnpm test:e2e` — playwright e2e
- `pnpm lint` — eslint
- `pnpm typecheck` — tsc --noEmit
- `pnpm db:migrate` — prisma migrate dev
- `pnpm db:studio` — prisma studio

## Conventions

### Code style
- Component: `PascalCase`, one per file
- File: `kebab-case.tsx` for components, `camelCase.ts` for utils
- **Named exports only** in `src/` (no default export)
- Props interface named `<Component>Props`
- Use `zod` for all runtime validation
- Prefer `type` over `interface` for props
- Use async Server Components by default; only `'use client'` when needed

### File organization
```
src/
├── app/               # Next.js App Router
├── components/        # Shared UI components
├── lib/               # Shared utilities
├── server/            # Server-only code
│   ├── db/            # Prisma client + queries
│   └── actions/       # Server Actions
└── types/             # Shared TypeScript types
```

### Testing
- Unit tests co-located: `foo.ts` + `foo.test.ts`
- Integration tests dùng **real Postgres** qua testcontainers, NOT mocks
- E2E tests trong `e2e/`

## Architecture

- **Entry point**: `src/app/layout.tsx`
- **DB schema**: `prisma/schema.prisma`
- **Auth config**: `src/server/auth.ts`
- **Env schema**: `src/lib/env.ts` (zod-validated)

## Gotchas

- `src/server/db.ts` và `src/server/auth.ts` có **circular dependency risk** — không import `db` trực tiếp trong auth callbacks
- `next.config.ts` có transpilePackages cho `@repo/ui` — khi thêm dep cùng monorepo phải update
- Prisma client singleton trong dev mode (HMR) — dùng `src/server/db/client.ts` pattern
- Tailwind v4 dùng CSS-first config, không có `tailwind.config.ts`

## Do's and Don'ts

### ✅ DO
- Dùng Server Actions cho mutation
- Validate mọi input bằng zod
- Dùng `revalidatePath` sau mutation
- Commit sau mỗi feature/bug nhỏ (atomic)
- Chạy test trước khi commit

### ❌ DON'T
- Dùng `npm` hoặc `yarn` — chỉ `pnpm`
- Default export trong `src/`
- `useEffect` để fetch — dùng async Server Component
- `any` type — dùng `unknown` rồi narrow
- Commit trực tiếp lên `main` — luôn qua PR
- `git push --force` lên shared branch
