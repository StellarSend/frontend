# Deployment & CI/CD Guide

This guide covers building, verifying, and deploying the StellarSend frontend, as well as the GitHub Actions CI/CD workflows.

## Build & Verification Commands

Defined in [`package.json`](../package.json):

```bash
# Install dependencies
npm ci

# Type-check TypeScript
npm run type-check

# Lint (zero warnings allowed)
npm run lint

# Run unit tests (Vitest)
npm test

# Production build (runs tsc && vite build -> dist/)
npm run build

# Preview production bundle locally
npm run preview
```

## Environment Variables

Configure build-time `VITE_*` variables before running `npm run build`. See [`docs/ENV_VARS.md`](./ENV_VARS.md) for the full variable reference (including `VITE_API_URL` and Stellar network settings).

## CI/CD Workflows

The repository includes four workflows under [`.github/workflows/`](../.github/workflows/):

- **`ci.yml`:** Main CI pipeline running install, build, and test checks on push/PR.
- **`lint.yml`:** Runs `npm run lint` (`eslint . --ext ts,tsx --max-warnings 0`).
- **`typecheck.yml`:** Runs `npm run type-check` (`tsc --noEmit`).
- **`preview.yml`:** Generates preview builds/deployments for pull requests.

## Static Hosting Deployment

Because `npm run build` outputs a static SPA bundle to `dist/`:

1. Set the required `VITE_*` environment variables in your hosting provider (Vercel, Netlify, Cloudflare Pages, or Nginx).
2. Set the build command to `npm run build` and output directory to `dist`.
3. Configure SPA fallback routing so all non-file routes serve `index.html` (required for `react-router-dom` client-side routes).
