# Component Guide

## Directory Structure

```
src/components/
  common/           — Shared UI (ErrorBoundary, Skeleton, DarkModeToggle, FormField)
  BatchSend/        — Multi-recipient payment flow
  ContactBook/      — Address book with search
  Escrow/           — Escrow creation and management
  ExchangeRate/     — Live rate display badge
  PaymentRequests/  — QR code payment requests
  Subscriptions/    — Recurring payment management
  TransactionHistory/ — Paginated transaction list
```

## Conventions

- One component per file, named export matching filename
- Co-located test files: `ComponentName.test.tsx`
- Props interfaces defined above the component
- Tailwind for styling, no CSS modules
- Use `FormField` for all form inputs (handles labels, errors, accessibility)
- Use `Skeleton` for loading states
