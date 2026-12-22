---
id: RSM-7
title: Scaffold the Vite + React frontend shell with i18n and mobile layout
status: todo
created: 2026-12-23
---

`frontend/` per `frontend/CLAUDE.md`: Vite + React 19 + TS, Tailwind CSS 4, React Router with lazy routes, `QueryClientProvider`, i18next with `en.json` / `hi.json` (same keys, a test that fails when they differ), a language switch, mobile shell with bottom navigation (Bill, Stock, Khata, Reports, More) and a sidebar at ≥ 1024 px, placeholder pages, `lib/api` fetch client that parses the error envelope and maps codes to translated messages, Vite dev proxy to the API. A home page shows API health.

**Acceptance criteria:**
- [ ] `npm run dev -w frontend` serves the shell; at 360×640 the bottom nav shows with touch targets ≥ 44 px
- [ ] Switching to Hindi changes every visible string; a test fails if `en.json` and `hi.json` keys differ
- [ ] The home page shows the API health status through a TanStack Query hook
- [ ] Production build initial JS is under 200 KB gzip

**Depends on:** RSM-2, RSM-3

**Notes from discovery:** P8 in the topic. Root rule 10/11: Hindi translation for every string; mobile-first.

Discovery: foundation
