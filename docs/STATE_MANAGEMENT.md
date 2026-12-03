# State Management

## Overview

StellarSend uses React's built-in state tools plus a few targeted libraries.

## Layers

| Layer | Tool | Scope |
|:------|:-----|:------|
| Server state | React Query | API data, caching, refetching |
| Wallet state | React Context | Connected address, Freighter status |
| Form state | useState | Local component state |
| URL state | React Router | Current page, route params |
| Preferences | localStorage | Dark mode, currency display |

## React Query

All API calls go through custom hooks in `src/hooks/`. Queries are keyed by entity type and ID, and invalidated on mutations.

```tsx
const { data, isLoading } = usePayments(walletAddress)
```

## Wallet Context

`WalletProvider` wraps the app and exposes `address`, `connect()`, `disconnect()`, and `isConnected`. Components access it via `useWallet()`.

## Rules

- No global state stores (Redux, Zustand) — keep it simple
- Server state belongs in React Query, not local state
- Avoid prop drilling beyond 2 levels — use context or composition
