# Styling Guide

## Tailwind CSS

All styling uses Tailwind utility classes. Configuration is in `tailwind.config.js`.

## Color Tokens

| Token | Usage |
|:------|:------|
| `primary` | Main brand blue — buttons, links, active states |
| `secondary` | Supporting purple — gradients, accents |
| `success` | Green — confirmed transactions, positive amounts |
| `warning` | Yellow — pending states, rate alerts |
| `danger` | Red — errors, failed transactions, destructive actions |

## Dark Mode

Dark mode is toggled via the `DarkModeToggle` component. It adds/removes a `dark` class on `<html>` and stores the preference in localStorage.

Use Tailwind's `dark:` prefix for dark mode overrides:

```html
<div class="bg-white dark:bg-gray-900">
```

## Responsive Breakpoints

- Mobile first: base styles are mobile
- `sm:` — 640px
- `md:` — 768px
- `lg:` — 1024px
- `xl:` — 1280px
