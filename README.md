# Murmur Demo

Interactive demo of the Murmur app. UI is a verbatim copy of the production app
at github.com/slgz1115-wjw/murmur. All network calls are intercepted client-side
and replaced with mock data — no backend, no real notes exposed.

## Deploy

This is a static site. Open `index.html` locally, or deploy to:

**Vercel**: vercel.com/new → import this repo → all defaults → deploy

**Cloudflare Pages**: pages.cloudflare.com → create project → connect GitHub → all defaults

Both free, no credit card required.

## What's faked

- 12 episode entries across 4 fake podcasts (十字路口 / 最佳拍档 / 商业就是这样 / 无人知晓)
- 6 notes (2 glimpse / 2 lark / 2 manual)
- 3 Floating cards
- Ask box returns a hardcoded demo answer to "长期主义到底意味着什么?"
- Admin tab shows one fake user (the demo user)
- All write operations are no-ops with "演示版 — 改动不会保存" toast

## What's real

The actual UI code, fonts, colors, layouts, animations — all identical to production.

## How the mock layer works

A single IIFE at the top of `<body>` (before any other JS):

1. Pre-populates `localStorage` with a fake auth token + user, so the app skips the auth gate
2. Overrides `window.fetch` to intercept all `/api/*` calls and return canned responses
3. The override runs **before** the auth IIFE captures `origFetch`, so even the bootstrap auth check (`/api/auth/me`) is mocked

No changes to the rest of the 2900-line app code — every UI element, animation, and code path is unmodified.
