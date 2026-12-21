# Performance Optimization Guide

This guide documents code splitting, lazy loading, asset/image optimization, and bundle analysis practices for the StellarSend frontend.

## Code Splitting & Manual Chunks

Configured in [`vite.config.ts`](../vite.config.ts) under `build.rollupOptions.output.manualChunks`:

- **`vendor`:** `react`, `react-dom`, `react-router-dom`
- **`stellar`:** `@stellar/stellar-sdk`, `@stellar/freighter-api`
- **`charts`:** `recharts`
- **`query`:** `@tanstack/react-query`

Splitting heavy third-party libraries into dedicated chunks keeps the main application bundle small and improves long-term browser cache hit rates across app releases.

In development, `optimizeDeps.include` pre-bundles `@stellar/stellar-sdk` and `@stellar/freighter-api` targeting `es2020` for faster cold starts.

## Route-Level Lazy Loading

For pages that are not needed on initial load (such as `BatchSend`, `Escrow`, `Subscriptions`, or `Settings`), use `React.lazy()` with a `<Suspense>` fallback:

```tsx
import { lazy, Suspense } from 'react'

const BatchSend = lazy(() => import('@/pages/BatchSend'))

<Suspense fallback={<Spinner />}>
  <BatchSend />
</Suspense>
```

Keep critical-path routes (`Home`, `Dashboard`, `Send`) eagerly loaded or prefetched when appropriate.

## Image & Asset Optimization

- Prefer inline SVG icons (`lucide-react`) over raster icon sets.
- Compress any static raster images in `public/` (WebP/AVIF where supported) and specify explicit `width`/`height` attributes to prevent layout shifts (CLS).
- Avoid importing large binary assets directly into JS modules unless they are small enough for Vite's inline asset threshold.

## Bundle Analysis

1. Run a production build (`tsc && vite build`):
   ```bash
   npm run build
   ```
   Vite prints per-chunk raw and gzipped sizes in `dist/assets/`.
2. Inspect Rollup chunk composition with `rollup-plugin-visualizer` (or `npx vite-bundle-visualizer`) when adding new dependencies to ensure heavy libraries stay isolated in `manualChunks`.
