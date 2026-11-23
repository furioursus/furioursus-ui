# Tokens

How the tokens are named and organized, and how each existing site's variables map onto them. The full list with values and contrast is generated into [reference.md](reference.md).

## Naming

Every CSS variable is `--<group>-<name>`, and the groups are Tailwind v4's theme namespaces wherever one exists. So the same name works as a plain variable (`var(--color-accent)`) and as a Tailwind utility (`text-accent`) with no mapping layer.

| Group | Example | Tailwind utility |
| --- | --- | --- |
| `color` | `--color-page` | `bg-page`, `text-ink`, `border-border` |
| `font` | `--font-display` | `font-display` (includes `"opsz" 60`) |
| `text` | `--text-title-lg` | `text-title-lg` (includes line height) |
| `tracking` | `--tracking-label` | `tracking-label` |
| `spacing` | `--spacing-tight-4` | `p-tight-4`, `gap-gutter` |
| `radius` | `--radius-md` | `rounded-md` |
| `container` | `--container-column` | `max-w-column` |
| `ease` | `--ease-bounce` | `ease-bounce` |
| `duration` | `--duration-theme` | none (plain variable) |
| `texture` | `--texture-paper` | none (plain variable) |

`container` uses `column` and `wide`, not `prose`, because Tailwind already has a built-in `max-w-prose`.

## Color roles

Each color has a `role` in `src/tokens.json`, and the tests use it:

- **ground**: something text sits on (`page`, `surface`).
- **text**: must reach 4.5:1 on the page in both themes. The build fails if one doesn't.
- **decor**: rules, borders and fills that never carry text (`border`, `tint`, `hairline`).
- **status**: the admonition colors. Contrast is reported but not enforced, because the light-mode values fail today (1.5–3.0:1). They're Tailwind palette colors carried over from furioursus.dev unchanged. Darken them for the light theme before using them for body-size text anywhere new.

`border` and `tint` are derived from `ink` with `color-mix()`, so they follow the theme automatically and never need their own dark value.

## Type and spacing scales

Two voices: `--font-read` (Bricolage Grotesque at weight 400, optical size automatic) for sentences, names and headings, and `--font-mono` for labels, numbers and data. `--font-display` stays the fixed optical-size-60 headline face.

| Token | Size / line height | Face |
| --- | --- | --- |
| `--text-label` | 11/16, uppercase with `--tracking-label` | mono |
| `--text-meta` | 12/16 | mono |
| `--text-data` | 13/20 | mono |
| `--text-note` | 16/24 | read |
| `--text-read` | 18px to 21px fluid, 1.45 | read |
| `--text-prose` | 18px to 23px fluid, 1.55 | read |
| `--text-section` | 28/32 | read or display, weight 700 |

- No size token is named `heading`: `text-heading` is already the heading color in Tailwind.
- Spacing is a 4px scale with Tailwind's own numbers (`--spacing-1` 4px, `-2` 8, `-3` 12, `-4` 16, `-6` 24, `-8` 32, `-12` 48, `-16` 64, `-24` 96), plus `--spacing-section` (64px to 96px between page sections) and `--spacing-gutter-fluid` (16px to 48px side padding for a `--container-page` layout; the fixed `--spacing-gutter` pair stays for the one-column pages).
- `--container-page` (90rem) is the widest a full page grows.
- `--tracking-label` is 0.08em (it was 0.04em).

## Adding a token

Add a one-off value only when two places need it; a value one component uses belongs in that component. The type and spacing scales below are the exception: they exist so every site draws from the same few steps, so use a step that is there before adding one. Give it a `description` that says where it's used, and for a color, a `role`. Then `npm run build` and `npm test`.

## Migrating from the old names

### furioursus.dev (`src/styles/global.css`, `tailwind.config.ts`)

| Old | New | Notes |
| --- | --- | --- |
| `--color-global-bg` / `bg-global-bg` | `--color-page` / `bg-page` | |
| `--color-global-text` / `text-global-text` | `--color-ink` / `text-ink` | |
| `--color-accent-2` / `text-accent-2` | `--color-heading` / `text-heading` | |
| `--color-nav-hover` / `text-nav-hover` | `--color-highlight` / `text-highlight` | Same values. |
| `--color-quote` / `text-quote` | `--color-link` / `text-link` | Was always the same value as link. |
| `--color-muted`, `--color-accent`, `--color-link` | unchanged | |
| literal `#666` in `tailwind.config.ts` | `--color-hairline` | |
| `--paper-image`, `--dots-image` | `--texture-paper`, `--texture-dots` | |
| `--dots-size: 24px 24px` | `--texture-dots-size: 24px` | One value now; `base.css` uses it for both axes. |
| `--color-mode-transition-duration` | `--duration-theme` | |
| `text-2xs`, `tracking-label`, `p-tight-*` | unchanged | Already the same names. |
| `ThemeProvider.astro` `themeColors` map | `dist/theme.js` | Generated from the page token, so it can't drift. |

### mtg-csv-sorter and mtg-library-value-tracker

Their hex values are exact conversions of the furioursus.dev colors, so switching changes nothing visually except where noted.

| Old | New | Notes |
| --- | --- | --- |
| `--page`, `--surface` | `--color-page`, `--color-surface` | |
| `--ink`, `--ink-2`, `--muted` | `--color-ink`, `--color-ink-2`, `--color-muted` | |
| `--accent`, `--link` | `--color-accent`, `--color-link` | |
| `--hl` | `--color-highlight` | |
| `--border` | `--color-border` | Same 22% / 18% of ink. |
| `--hover` | `--color-tint` | 5% of ink, not 6%: a barely visible change. |
| `--mono` | `--font-mono` | MonoLisa first now; falls back to the system mono when a site doesn't load it. |
| `--ui-t` | `var(--duration-ui) ease-out` | |
| `--paper`, `--dots` (tracker) | `--texture-paper`, `--texture-dots` | Drop the inlined copies. |

The tracker's chart colors (`--up`, `--down`, `--seq-*`, `--grid`, `--axis`) stay in the tracker until a second project needs them.
