# Mobile-First Responsive Guide

StellarSend uses Tailwind CSS (`tailwind.config.js`) with a mobile-first layout strategy: unprefixed utility classes target narrow/mobile viewports, and breakpoint prefixes progressively enhance layouts for larger screens.

The viewport meta tag is configured in `index.html`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

## Breakpoints

StellarSend uses Tailwind's default responsive breakpoints (no custom `screens` override in `tailwind.config.js`):

| Prefix | Min width | Typical target | Primary usage in StellarSend |
|:-------|:----------|:---------------|:-----------------------------|
| *(none)* | `0px` | Mobile phones | Single-column forms/cards, collapsed nav menu, 2-column compact stat grids |
| `sm:` | `640px` | Large phones | Horizontal action rows and QR/details layout (`NotFound`, `PaymentRequests`) |
| `md:` | `768px` | Tablets | Wider horizontal page padding (`px-4 md:px-6`), hero typography scaling, 2–4 column marketing grids (`Home`) |
| `lg:` | `1024px` | Laptops / desktops | Desktop shell switch: shows `Sidebar`, switches `Navbar` to compact wallet controls, expands 3-column page layouts (`lg:grid-cols-3`) and 4-column stat grids (`lg:grid-cols-4`) |
| `xl:` | `1280px` | Wide desktops | Reserved for future wide layouts (container widths currently cap at `max-w-5xl` for page content and `max-w-7xl` for the navbar) |

For imperative media query checks in React, use `useMediaQuery` from `src/hooks/useMediaQuery.ts`:

```ts
import { useMediaQuery } from '@/hooks/useMediaQuery'

const isDesktop = useMediaQuery('(min-width: 1024px)')
```

> Note: `useMediaQuery` reads `window.matchMedia(query)` during initial render and subscribes to `change` events. Keep breakpoint-driven layout changes in Tailwind CSS classes where possible.

## Touch Targets

Aim for at least **44x44px** (`min-h-[44px] min-w-[44px]` or equivalent padding) for primary interactive elements on touch devices (WCAG 2.5.5 / mobile platform guidelines).

Current component sizing in `src/components/ui/`:

- **`Button` (`src/components/ui/Button.tsx`)**:
  - `xs`: `h-7` (28px) — dense desktop-only icon actions (e.g., modal close button); avoid as a primary mobile action.
  - `sm`: `h-8` (32px) — compact secondary actions on desktop.
  - `md`: `h-10` (40px) — default button height; add `min-h-[44px]` or use `lg` on mobile-primary CTAs when extra tap area is needed.
  - `lg`: `h-11` (44px) — meets the 44px touch-target guideline out of the box (used in `ConnectWalletScreen`).
  - `xl`: `h-13` (52px, custom utility in `src/index.css`) — hero/high-emphasis CTAs.
- **`Input` and `Select` (`src/components/ui/Input.tsx`)**: use `py-2.5` with `text-sm` (~40px height). When adding icon-only adornments inside `rightElement`, provide adequate padding (`p-2` or larger) and an `aria-label`.
- **Navigation links (`Navbar` mobile drawer & `Sidebar`)**: use `px-3 py-2.5` full-row hit areas spanning the container width.
- **Icon-only toggle (`Navbar` menu button)**: currently `p-2` around a `20px` icon (36x36px); prefer `min-w-[44px] min-h-[44px] flex items-center justify-center` for new mobile icon buttons.
- Keep at least `gap-2`–`gap-3` between adjacent tap targets to reduce accidental taps.

## Layout & Mobile-Specific UI Patterns

### Navigation Shell (`Layout`, `Navbar`, `Sidebar`)

- **`Layout` (`src/components/layout/Layout.tsx`)**: wraps content in a `min-h-screen flex flex-col` shell with a centered `max-w-5xl mx-auto px-4 md:px-6 py-6` main content container.
- **`Sidebar` (`src/components/layout/Sidebar.tsx`)**: rendered only at `lg` and above (`hidden lg:flex w-60 shrink-0`). It owns desktop navigation so links are not duplicated in the top bar.
- **`Navbar` (`src/components/layout/Navbar.tsx`)**:
  - Below `lg`: shows the logo and a hamburger menu toggle (`lg:hidden`) that reveals a full-width vertical dropdown drawer containing the primary route links plus `<WalletInfo />` or `<ConnectWallet fullWidth />`. Selecting any link closes the drawer.
  - At `lg` and above: hides the toggle/drawer and shows `NetworkBadge` and wallet controls in the header (`hidden lg:flex`).

### Grids & Page Layouts

- **Primary workspace pages** (`Dashboard`, `Send`, `BatchSend`, `Subscriptions`, `PaymentRequests`, `Escrow`): stack into a single column on mobile and switch to a 2:1 asymmetric layout at `lg`:
  ```tsx
  <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
    <div className="lg:col-span-2 space-y-5">{/* Primary form or list */}</div>
    <div>{/* Summary / network info sidebar */}</div>
  </div>
  ```
- **KPI / stat strips** (`QuickStats`, `History`): use `grid grid-cols-2 lg:grid-cols-4 gap-4` so metrics remain readable in pairs on small screens without horizontal overflow.
- **Action groups & cards**: stack vertically on mobile and switch to rows at `sm:` (`flex flex-col sm:flex-row gap-3`).

### Lists, Tables, and Long Strings

- **`TransactionTable` (`src/components/history/TransactionTable.tsx`)**: uses stacked `TransactionRow` items separated by `divide-y` inside a `Card` rather than a wide multi-column HTML `<table>`, avoiding awkward horizontal scrolling on mobile.
- **Addresses & hashes**: use `truncate`, `min-w-0` on flex children, and `truncateAddress()` from `src/lib/stellar.ts` so 56-character Stellar public keys never force horizontal overflow.
- **Numeric values**: use `tabular-nums` (as in `WalletInfo`) so balances align cleanly across narrow widths.

### Modals, Overlays, and Menus

- **`Modal` (`src/components/ui/Modal.tsx`)**: renders via `createPortal` into `document.body` with `fixed inset-0 p-4` outer padding and `w-full max-w-{sm|md|lg|xl}`, keeping dialogs inset from mobile viewport edges. It also locks `document.body.style.overflow = 'hidden'` while open and supports closing on `Escape` or backdrop tap.
- **`WalletInfo` dropdown (`src/components/wallet/WalletInfo.tsx`)**: uses a `fixed inset-0 z-30` click-outside backdrop and a `w-72` panel anchored to `right-0`. Ensure any new dropdown fits comfortably within a `320px`–`360px` viewport without clipping off the left edge.

## Verification Checklist

When building or updating UI components:

1. Check narrow mobile (`375px`), tablet (`768px`), and desktop (`1024px+`) widths in browser DevTools for horizontal overflow (`scrollWidth <= clientWidth`).
2. Confirm navigation works via the `Navbar` mobile drawer below `1024px` and via `Sidebar` at `1024px` and above.
3. Verify primary mobile buttons/links have comfortable touch spacing and clear labels (use `size="lg"` or `min-h-[44px]` for mobile-primary CTAs).
4. Ensure Stellar addresses, memos, and amounts truncate or wrap cleanly inside flex/grid items (`min-w-0`, `truncate`).
5. Confirm modals and dropdowns remain fully visible and dismissible on short/narrow screens.
