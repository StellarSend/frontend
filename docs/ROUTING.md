# Routing Architecture Guide

This guide documents the client-side routing structure configured in [`src/App.tsx`](../src/App.tsx) using `react-router-dom` (`BrowserRouter`, `Routes`, `Route`, `Navigate`).

## Route Table

| Path | Component | Layout | Notes |
|---|---|---|---|
| `/` | `Home` | Standalone | Public landing page |
| `/dashboard` | `Dashboard` | `Layout` | Account overview & stats |
| `/send` | `Send` | `Layout` | Single payment send flow |
| `/history` | `History` | `Layout` | Paginated transaction history |
| `/settings` | `Settings` | `Layout` | App & wallet settings |
| `/subscriptions` | `Subscriptions` | `Layout` | Recurring payment management |
| `/batch` | `BatchSend` | `Layout` | Multi-recipient batch payments |
| `/requests` | `PaymentRequests` | `Layout` | Payment request management |
| `/pay/:id` | `PayRequest` | `Layout` | Dynamic payment request checkout |
| `/escrow` | `EscrowPage` | `Layout` | Escrow creation & settlement |
| `/app` | `Navigate` | — | Redirects (`replace`) to `/dashboard` |
| `*` | `NotFound` | Standalone | 404 fallback route |

## Layout & Navigation Guards

- All authenticated/app workspace routes share the `<Layout />` shell via a parent `<Route element={<Layout />}>` wrapper.
- Legacy or shorthand entry `/app` redirects cleanly to `/dashboard` with `replace`.
- Any unmatched path falls through to `<NotFound />`.
- When deploying as a static SPA (`dist/`), configure the web server to rewrite non-asset paths to `index.html` so deep links such as `/pay/:id` and `/dashboard` resolve on hard refresh.
