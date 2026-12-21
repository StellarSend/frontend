# Design System Documentation

This guide documents the color tokens, typography, gradients, shadows, and animations configured in [`tailwind.config.js`](../tailwind.config.js) and used across `src/components/ui/`.

## Color Palette

### Brand & Surface Colors
- **`navy`:** Dark surface hierarchy from `navy-950` (`#060b1a`) through `navy-600` (`#1e2e5c`).
- **`stellar`:** Primary brand blue scale (`stellar-50` `#eef5ff` to `stellar-950` `#111e5a`, primary accent `stellar-500` `#2d6aff` / `stellar-600` `#1a4fff`).
- **`indigo-950`:** `#1e1b4b` for deep accent surfaces.

### Semantic Status Colors
- **`success`:** `400` (`#34d399`), `500` (`#10b981`), `600` (`#059669`)
- **`warning`:** `400` (`#fbbf24`), `500` (`#f59e0b`)
- **`danger`:** `400` (`#f87171`), `500` (`#ef4444`), `600` (`#dc2626`)

## Typography

- **Sans (`font-sans`):** `['Inter', 'system-ui', 'sans-serif']`
- **Monospace (`font-mono`):** `['JetBrains Mono', 'Fira Code', 'monospace']` — used for Stellar public keys, transaction hashes, and numeric amounts.

## Gradients & Elevation

### Background Gradients (`backgroundImage`)
- `bg-hero-gradient`: `#060b1a → #0e1a3a → #162247 → #1441e0`
- `bg-card-gradient`: Translucent dark navy card surface (`rgba(30,46,92,0.8)` to `rgba(14,26,58,0.9)`)
- `bg-stellar-gradient`: Horizontal blue CTA gradient (`#2d6aff → #5491ff → #1a4fff`)
- `bg-glass`: Subtle translucent glass overlay

### Shadows (`boxShadow`)
- `shadow-stellar`: Blue glow (`rgba(45,106,255,0.3)`) + drop shadow
- `shadow-card`: Standard card elevation
- `shadow-glow` / `shadow-inner-glow`: Focus and highlight states

## Motion & Animations

- `animate-pulse-slow`: 3s subtle pulse
- `animate-slide-up`: `slideUp` 0.3s ease-out (`translateY(16px) → 0`)
- `animate-fade-in`: `fadeIn` 0.2s ease-out
- `animate-spin-slow`: 3s linear rotation
- `animate-shimmer`: 2s linear loading shimmer

## Core UI Primitives (`src/components/ui/`)

Reusable primitives (`Button`, `Card`, `Badge`, `Input`, `Modal`, `Spinner`) consume these tokens directly. See [`docs/COMPONENT_GUIDE.md`](./COMPONENT_GUIDE.md) and [`docs/ACCESSIBILITY.md`](./ACCESSIBILITY.md) for component props and contrast/ARIA standards.
