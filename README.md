# @furioursus/ui

The shared look for furioursus sites: xerox paper, hot pink, acid green, gothic black. One set of design tokens, one theme switcher and a set of Vue components, used by furioursus.dev, the MTG tools, and whatever comes next.

`src/tokens.json` is the source of truth for the tokens, generated into `dist/`; the components in `src/vue/` build into `dist/vue/`.

## What's in it

| File | What it does |
| --- | --- |
| `dist/tokens.css` | Every token as a CSS variable, light by default, dark from the system setting or `data-theme="dark"`. No build step needed. |
| `dist/base.css` | Optional page ground: paper and dot texture on `<html>`, ink, font, and the light/dark cross-fade. |
| `dist/tailwind.css` | For Tailwind v4: imports `tokens.css` and registers the names, so `bg-page`, `text-accent` and `font-display` work. Also defines the `dark:` variant. |
| `dist/theme.js` | The light/dark switcher. Sets `data-theme` before first paint and remembers an override. |
| `dist/tokens.json` | Resolved values (with hex) for code that can't read CSS variables, like OG images and charts. |
| `assets/` | The paper and dot-grid textures. |
| `dist/vue/` | Vue 3 components (`ThemeToggle`, `PeriodTabs`, `SegmentedControl`, `RankedList`, `Pager`) and their `style.css`. See [docs/components.md](docs/components.md). |

The full token list, with contrast ratios, is in [docs/reference.md](docs/reference.md).

## Use it

### Install

From GitHub, like the collection packages:

```bash
npm install github:furioursus/furioursus-ui
```

### A static page, no build

Link the files directly. A pinned jsDelivr URL works from a page opened straight from disk:

```html
<meta name="theme-color" content="#e8e3e2">
<script src="https://cdn.jsdelivr.net/gh/furioursus/furioursus-ui@v0.5.1/dist/theme.js"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/furioursus/furioursus-ui@v0.5.1/dist/tokens.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/furioursus/furioursus-ui@v0.5.1/dist/base.css">
```

### Astro or Vite, with Tailwind v4

```css
@import "tailwindcss";
@import "@furioursus/ui/tailwind.css";
@import "@furioursus/ui/base.css"; /* optional */
```

### Astro or Vite, without Tailwind

```js
import "@furioursus/ui/tokens.css";
import "@furioursus/ui/base.css"; // optional
```

In every case `theme.js` has to load as a blocking script in `<head>`; see [docs/theming.md](docs/theming.md).

### Vue components

```js
import "@furioursus/ui/vue/style.css";
import { PeriodTabs, RankedList, ThemeToggle } from "@furioursus/ui/vue";
```

They need the tokens and `theme.js` too, and a site installs `vue` itself. Astro needs `@astrojs/vue` and a `client:` directive on anything interactive. Details, props and footguns: [docs/components.md](docs/components.md). `demo/components.html` shows them all.

### Fonts

Fonts aren't included. Each site loads its own:

- **MonoLisa** (`--font-mono`) is licensed. Self-host it per site. Without it, the stack falls back to the system mono.
- **Bricolage Grotesque** (`--font-display`) is OFL. Self-host it, from Fontsource (`@fontsource-variable/bricolage-grotesque`) or local files, never from Google's CDN, and use the variable version so `"opsz" 60` applies. The same font is `--font-read`, the reading face: load weights 400 to 800 and leave the optical size automatic.

## Change a token

1. Edit `src/tokens.json`.
2. `npm run build` (tokens, then the Vue components)
3. `npm test`. It fails if a text color drops below 4.5:1 on the page, if the generated token files are stale, or if a component's behavior breaks.
4. Commit `src/` and the regenerated files together, then tag a release (the next one is `v0.6.0` or `v0.5.2`) so sites can pin it.

See [docs/tokens.md](docs/tokens.md) for naming, roles, and the map from each site's old variable names.
