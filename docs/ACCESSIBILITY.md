# Accessibility

## Standards

StellarSend targets WCAG 2.1 AA compliance.

## Implemented

- Keyboard navigation for all interactive elements
- `aria-label` and `role` attributes on custom controls
- Focus-visible styles on all focusable elements
- Skip-to-content link on page load
- Color contrast ratios meet AA thresholds in both light and dark modes
- Form fields have associated labels via `FormField` component

## Testing

- Use browser DevTools Accessibility panel
- Run Lighthouse accessibility audit: score target is 90+
- Test with keyboard only (Tab, Enter, Escape)
- Verify screen reader output with VoiceOver (macOS) or NVDA (Windows)

## Guidelines for Contributors

- Never use `outline: none` without a visible focus alternative
- Always provide `alt` text on images
- Use semantic HTML (`<button>`, `<nav>`, `<main>`) over generic `<div>`
- Test new components with keyboard before submitting PR
