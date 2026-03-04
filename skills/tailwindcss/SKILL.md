---
name: tailwindcss
description: "Tailwind CSS v4 utility-first styling. Activates when adding styles, restyling components, working with gradients, spacing, layout, flex, grid, responsive design, dark mode, colors, typography, borders, or any visual/UI work."
---

# Tailwind CSS v4 — Utility-First CSS

Tailwind CSS v4 uses CSS-first configuration with the `@theme` directive. No JavaScript config file needed.

## Setup

```css
/* app.css */
@import "tailwindcss";

@theme {
  --color-brand: oklch(0.72 0.11 178);
  --color-brand-light: oklch(0.85 0.08 178);
  --font-display: "Inter", sans-serif;
  --breakpoint-3xl: 120rem;
}
```

```html
<!-- Import in HTML -->
<link rel="stylesheet" href="/app.css">
```

## CSS-First Configuration

### Custom Colors

```css
@theme {
  --color-primary: oklch(0.55 0.22 265);
  --color-primary-50: oklch(0.97 0.02 265);
  --color-primary-100: oklch(0.93 0.04 265);
  --color-primary-500: oklch(0.55 0.22 265);
  --color-primary-900: oklch(0.25 0.12 265);

  --color-success: oklch(0.72 0.19 155);
  --color-warning: oklch(0.80 0.15 80);
  --color-danger: oklch(0.63 0.24 25);
}
```

### Custom Spacing / Sizing

```css
@theme {
  --spacing-18: 4.5rem;
  --spacing-128: 32rem;
  --width-content: 72rem;
  --width-sidebar: 16rem;
}
```

### Custom Fonts

```css
@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;
}
```

## Layout Patterns

### Flexbox

```html
<!-- Center content -->
<div class="flex items-center justify-center min-h-screen">

<!-- Space between -->
<div class="flex items-center justify-between gap-4">

<!-- Stack vertically -->
<div class="flex flex-col gap-6">

<!-- Wrap items -->
<div class="flex flex-wrap gap-4">
```

### Grid

```html
<!-- Responsive grid -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">

<!-- Sidebar layout -->
<div class="grid grid-cols-[16rem_1fr] min-h-screen">

<!-- Auto-fill responsive -->
<div class="grid grid-cols-[repeat(auto-fill,minmax(18rem,1fr))] gap-4">
```

### Container

```html
<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
```

## Component Patterns

### Card

```html
<div class="rounded-2xl border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-800 dark:bg-gray-900">
  <h3 class="text-lg font-semibold text-gray-900 dark:text-white">Title</h3>
  <p class="mt-2 text-sm text-gray-600 dark:text-gray-400">Description</p>
</div>
```

### Button Variants

```html
<!-- Primary -->
<button class="rounded-lg bg-primary-500 px-4 py-2.5 text-sm font-semibold text-white shadow-sm hover:bg-primary-600 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-500 disabled:opacity-50">
  Save
</button>

<!-- Secondary -->
<button class="rounded-lg border border-gray-300 bg-white px-4 py-2.5 text-sm font-semibold text-gray-700 shadow-sm hover:bg-gray-50 dark:border-gray-600 dark:bg-gray-800 dark:text-gray-200 dark:hover:bg-gray-700">
  Cancel
</button>

<!-- Ghost -->
<button class="rounded-lg px-4 py-2.5 text-sm font-semibold text-gray-600 hover:bg-gray-100 dark:text-gray-400 dark:hover:bg-gray-800">
  Skip
</button>
```

### Input

```html
<input
  type="text"
  class="block w-full rounded-lg border border-gray-300 bg-white px-3.5 py-2.5 text-sm text-gray-900 shadow-sm placeholder:text-gray-400 focus:border-primary-500 focus:ring-1 focus:ring-primary-500 dark:border-gray-600 dark:bg-gray-800 dark:text-white"
  placeholder="Enter name"
/>
```

### Badge

```html
<span class="inline-flex items-center rounded-full bg-green-50 px-2.5 py-1 text-xs font-semibold text-green-700 ring-1 ring-green-600/20 ring-inset dark:bg-green-500/10 dark:text-green-400 dark:ring-green-500/20">
  Active
</span>
```

## Responsive Design

```html
<!-- Mobile-first breakpoints -->
<div class="text-sm sm:text-base md:text-lg lg:text-xl">

<!-- Show/hide at breakpoints -->
<div class="hidden md:block">Desktop only</div>
<div class="md:hidden">Mobile only</div>

<!-- Responsive padding -->
<div class="p-4 sm:p-6 md:p-8 lg:p-12">

<!-- Responsive grid -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
```

### Breakpoints (v4)

| Prefix | Min-width |
|--------|-----------|
| `sm:` | 640px |
| `md:` | 768px |
| `lg:` | 1024px |
| `xl:` | 1280px |
| `2xl:` | 1536px |

## Dark Mode

```html
<!-- Automatic dark mode variants -->
<div class="bg-white text-gray-900 dark:bg-gray-900 dark:text-white">
  <p class="text-gray-600 dark:text-gray-400">Content</p>
  <div class="border-gray-200 dark:border-gray-700">
</div>
```

```css
/* Force dark mode via CSS */
@custom-variant dark (&:where(.dark, .dark *));
```

## Animations & Transitions

```html
<!-- Hover transition -->
<div class="transition-colors duration-200 hover:bg-gray-100">

<!-- Transform on hover -->
<div class="transition-transform duration-300 hover:-translate-y-1 hover:scale-105">

<!-- Animate in -->
<div class="animate-fade-in">
<div class="animate-slide-up">
```

```css
@theme {
  --animate-fade-in: fade-in 0.3s ease-out;
  --animate-slide-up: slide-up 0.4s ease-out;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-up {
  from { opacity: 0; transform: translateY(1rem); }
  to { opacity: 1; transform: translateY(0); }
}
```

## Best Practices

1. **Use `@theme`** for all custom values — never hardcode colors/spacing
2. **Mobile-first** — write base styles for mobile, add `sm:`, `md:` for larger
3. **Dark mode** — always provide `dark:` variants for bg, text, border
4. **Consistent spacing** — use the spacing scale (4, 6, 8, 12, 16, 24)
5. **Group related utilities** — layout first, then spacing, then colors, then text
6. **Extract components** — if you repeat 5+ utilities on the same element pattern, make a component
7. **Use `oklch()` colors** — better perceptual uniformity than hex/hsl
8. **Focus states** — always add `focus-visible:` for keyboard accessibility
9. **No `@apply`** in v4 — prefer component extraction over utility composition
10. **Use container queries** — `@container` for component-scoped responsive logic
