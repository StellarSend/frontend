# Frontend Testing

## Unit / Component Tests

```bash
npm test
```

Uses Vitest + React Testing Library. Test files live next to components (`*.test.tsx`).

## Writing Tests

```tsx
import { render, screen } from '@testing-library/react'
import { describe, it, expect } from 'vitest'
import { MyComponent } from './MyComponent'

describe('MyComponent', () => {
  it('renders correctly', () => {
    render(<MyComponent />)
    expect(screen.getByText('Expected Text')).toBeInTheDocument()
  })
})
```

## E2E Tests

Playwright tests run against the dev server:

```bash
npx playwright test
```

## CI

GitHub Actions runs lint, typecheck, unit tests, and build on every PR.
