---
name: nextjs-react-engineering
description: >-
  Use when building, optimizing, or reviewing Next.js App Router, React, or
  TypeScript frontend applications—covering Server/Client component boundaries,
  data fetching, caching, state management, forms, uploads, and performance.
---

# Next.js & React Engineering Standards

Pair this skill with `frontend-design` (which governs visual craft): this skill governs React/Next.js architecture, correctness, and runtime performance.

## 1. Server vs. Client Boundary Discipline
- Keep components as **Server Components** by default; push `'use client'` down to the smallest interactive leaf components.
- Never import secrets, database clients, or server-only SDKs into client components; guard server modules explicitly (`server-only`) where helpful.
- Pass only minimal, serializable props across the Server → Client boundary—never serialize whole ORM records or sensitive fields.

## 2. Eliminate Data-Fetching Waterfalls
- Parallelize independent fetches with `Promise.all` / `Promise.allSettled` instead of sequential `await` chains.
- Wrap slow independent server subtrees in granular `<Suspense>` boundaries so fast UI shells stream immediately.
- On the client, centralize server-state fetching and caching (e.g., TanStack Query) with structured query key factories and targeted invalidation on mutation—avoid ad-hoc `fetch` calls inside `useEffect`.

## 3. React State & Rendering Hygiene
- Derive computed values directly during render instead of duplicating state or syncing via `useEffect`.
- Keep URL search params as the single source of truth for shareable UI state (filters, sorting, pagination, active tabs).
- Prevent SSR/client hydration mismatches: never branch initial render output on browser-only APIs (`window`, `localStorage`, `Date.now()`, locale-dependent formatting) without guarding or deferring properly.
- Keep component props and dependency arrays stable; optimize with memoization only when profiling or reference stability requires it.

## 4. Mutations, Auth & Direct Uploads
- Treat every **Server Action** and **Route Handler** as a public API endpoint: authenticate the session, check object/tenant authorization, and validate input with a schema validator (e.g., Zod) before mutating state.
- For file uploads (S3/R2), generate short-lived presigned URLs on the server scoped by allowlisted MIME type, max file size, and tenant/user key prefix; never expose cloud credentials to the browser.

## 5. Verification
- Run `tsc --noEmit`, linter (`eslint`), and a full production build (`next build` / `vite build`) after edits.
- Check for zero hydration warnings, console errors, or accidental server-module leakage into client bundles.
