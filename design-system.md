# Celestia — Design System

This document reverse-engineers the design system that already exists inside
the codebase (`celestia-data.jsx` defines `PALETTE`, `SPACING`, `TYPE` — this
file documents them plus everything built on top). It is meant to be read
alongside `tokens.css`, which exports the same values as CSS custom
properties for reuse in other projects.

> **How the app is built:** Celestia is a single-page React app loaded via
> CDN (no build step, no CSS files). Every visual style is an inline
> `style={{ ... }}` object on the JSX elements themselves — there is no
> stylesheet defining reusable classes. That matters for sections 4 and 5
> below.

---

## 1. Color Palette

Source of truth: `PALETTE` in `celestia-data.jsx`, plus additional
data-driven colors used across `celestia-screens.jsx`.

### Backgrounds

| Token | Hex / Value | Used in |
|---|---|---|
| `bg` | `#0D0D2B` | Main app / device background, gradient overlays under illustrations |
| `bg-outer` | `#07071A` | `<html>/<body>` background behind the phone-frame mock |
| `bg-card` | `#1A1A4E` | Elevated card background (legacy `HomeScreen`) |
| `bg-card-alt` | `#13133A` | Secondary card surface (reserved, not yet used in a live screen) |

### Brand accents

| Token | Hex | Used in |
|---|---|---|
| `pink` (primary action) | `#F0A8C4` | CTA gradients, Love energy ring, active "Horoscope"/"Profile" nav labels, trait chips |
| `lavender` (secondary action) | `#9B85E0` | Compatibility ring, focus outlines, active "Compatibility" nav label, period-tab active pill |
| `purple` (hover/pressed) | `#6B4FA0` | Interactive pressed/hover state (semantic token; not yet wired into a component) |

### Text (WCAG AA verified against `bg`)

| Token | Value | Contrast | Used in |
|---|---|---|---|
| `text-primary` | `#F0EEF8` | ~14:1 | Headings, primary values (sign name, scores) |
| `text-secondary` | `rgba(240,238,248,0.75)` | ~9:1 | Body narrative paragraphs |
| `text-muted` | `rgba(240,238,248,0.65)` | ~7:1 | Secondary captions, date ranges |
| `text-subtle` | `rgba(240,238,248,0.50)` | ~4.9:1 | Inactive tab labels, section eyebrows — this is the **minimum** opacity used; several inline one-off values below this (0.30–0.45) exist on purely decorative text and are called out in Section 6 |

### Surfaces (glassmorphism)

| Token | Value | Used in |
|---|---|---|
| `glass-surface` | `rgba(255,255,255,0.07)` | Bottom nav background |
| `card-background` | `rgba(255,255,255,0.06)` | `GlassCard` component |
| `card-border` | `rgba(255,255,255,0.12)` | `GlassCard` component |
| `track-empty` | `rgba(255,255,255,0.10)` | `CircularProgress` unfilled ring track |
| `bg-overlay` | `rgba(10,10,35,0.65)` | Scrim behind text so the starfield doesn't reduce legibility |
| `modal-overlay` | `rgba(10,10,34,0.97)` | Full-screen modal / bottom-sheet backdrop |

### Energy ring colors (per metric, Dashboard screen)

| Token | Hex | Metric |
|---|---|---|
| `ring-love` | `#F0A8C4` | Love |
| `ring-emotions` | `#9B85E0` | Emotions |
| `ring-mentality` | `#7EC8E3` | Mind/Mentality |
| `ring-career` | `#A8D8A8` | Career |

### Compatibility score glow (threshold-based, not a fixed token)

| Range | Color | Meaning |
|---|---|---|
| `compat >= 75` | `#D4AF37` (gold) | High match |
| `compat >= 55` | `#9B85E0` (lavender) | Medium match |
| `compat < 55` | `#C06080` (rose) | Low match |

### Per-sign decorative colors (data, not core tokens)

Each of the 12 zodiac signs in `ZODIAC_SIGNS` carries its own
`cardBg` (a 2-stop gradient) and `accentColor` (a single hex), used for the
sign illustration bloom and legacy carousel card. These are **content data**,
not part of the reusable design system — don't promote them to global
tokens, but be aware they exist if a Figma "zodiac card" component needs
12 color variants.

---

## 2. Typography

Font: **Outfit** (Google Fonts, weights 300/400/500/600/700), loaded via
`<link>` in `index.html`. Falls back to `sans-serif`.

Source of truth: `TYPE` in `celestia-data.jsx`.

| Token | Size | Weight | Line-height | Letter-spacing | Used for |
|---|---|---|---|---|---|
| `label` | 11px | 500 | — | 1.5px, uppercase | Section eyebrows ("Sun sign", "Your traits") |
| `caption` | 12px | 400 | 1.5 | — | Small supporting text |
| `body` | 13.5px | 400 | 1.75 | — | Horoscope narrative paragraphs |
| `bodyLg` | 15px | 400 | 1.7 | — | Larger body copy |
| `subtitle` | 16px | 600 | — | -0.2px | Card headers (e.g. category title in energy detail) |
| `title` | 22px | 700 | — | -0.5px | Screen titles ("Birth Chart") |
| `hero` | 30px | 700 | — | -0.6px | Hero numbers/names (sign name on Horoscope hero card) |

**Note — ad-hoc sizes:** Beyond the `TYPE` scale, the screens also use
one-off inline sizes for specific moments: 9px (stat eyebrows), 10px
(nav labels, chip labels), 17–19px (stat values, empty-state title), 26–28px
(sign name heading), 58px (compatibility score hero number). These aren't
bugs — they're deliberate, but if you want a *stricter* system going
forward, consider folding them into 2–3 additional `TYPE` steps (e.g.
`micro: 9px`, `statValue: 17px`, `scoreHero: 58px`) rather than leaving them
inline. Not changed in this pass to avoid touching every screen.

---

## 3. Spacing Scale

4-point grid. Source of truth: `SPACING` in `celestia-data.jsx`.

| Token | Value |
|---|---|
| `xs` | 4px |
| `sm` | 8px |
| `md` | 12px |
| `lg` | 16px |
| `xl` | 20px |
| `xxl` | 24px |
| `3xl` | 32px |

A handful of call sites nudge these by ±2px (e.g. `SPACING.sm + 2`,
`SPACING.xs + 2`) for optical alignment — these are intentional micro-
adjustments documented at their call sites, not scale violations.

### Radius scale (not previously named — inferred from usage)

| Token | Value | Used for |
|---|---|---|
| `radius-sm` | 8px | Small controls (color swatches in dev tweaks panel) |
| `radius-md` | 12px | Inputs, small buttons |
| `radius-lg` | 16px | Cards, list items, sign-grid buttons |
| `radius-xl` | 20px | `GlassCard`, primary buttons, stat cards |
| `radius-2xl` | 28px | Bottom sheets, legacy carousel card |
| `radius-full` | pill/circle | Tabs, chips, dots, avatars |

---

## 4. Reusable Components

| Component | File | Variants / notes |
|---|---|---|
| `GlassCard` | celestia-components.jsx | Base translucent card. Used in Settings (Big Three), Compatibility (narrative) |
| `PrimaryButton` | celestia-components.jsx | Gradient CTA with hover-lift / press-scale micro-interactions |
| `BottomNav` | celestia-components.jsx | 3-tab bar (Horoscope / Compatibility / Profile), active-state color differs per tab |
| `CircularProgress` | celestia-components.jsx | Animated energy ring, used for Love/Emotions/Mind/Career everywhere |
| `SignGlyph` | celestia-components.jsx | 12 line-art zodiac icons (`currentColor` stroke) |
| `ZodiacArt` | celestia-components.jsx | Illustrated PNG per sign |
| `StarField` | celestia-components.jsx | Decorative animated background, respects `prefers-reduced-motion` |
| Status bar | index.html (`App`) | Custom iOS-style mock (clock, signal, battery) — prototype chrome, not a real component |
| Home indicator | index.html (`App`) | Bottom bar mock |
| Sign selector (glyph scroll) | DashboardScreen | Horizontal scrollable tab list of all 12 signs |
| Period tabs | DashboardScreen | Yesterday / Today / Tomorrow pill tabs |
| Narrative card | Dashboard + Compatibility | Frosted card wrapping body copy |
| Lucky stat card | DashboardScreen | Number/label card, used twice (Lucky Number, Lucky Color) |
| Trait chip | Dashboard + Settings | Small pill listing a personality trait |
| Orbital canvas | CompatibilityScreen | SVG two-body orbit animation with nebula glow |
| Category chip | CompatibilityScreen | Love/Friendship/Work selectable score chip |
| Bottom sheet | CompatibilityScreen (share) | Slide-up modal, backdrop-blurred |
| Sign picker modal | Compatibility + Settings | Full-screen 3-column sign grid picker |
| Sign selector pill | SettingsScreen | Row control that opens the sign picker |
| Big Three card | SettingsScreen | Sun/Moon/Rising sign summary |
| Date/time input | SettingsScreen | Styled native `<input type="date"|"time">` |

### Legacy / unused components (flagged, not removed)

`HomeScreen` and `HoroscopeScreen` (both in `celestia-screens.jsx`) implement
an earlier two-step "carousel → detail" flow. They are fully functional and
exported, but **`App()` in `index.html` no longer renders either of them** —
it renders `DashboardScreen` instead (see the comment at `index.html:121`).
They're dead code today. Left in place per your request; safe to delete
later if you confirm nothing else references them.

---

## 5. Class Names & CSS Cleanup (for html.to.design)

**What we found:** the app has almost no CSS classes. Styling is 100%
inline `style={{}}` objects — this is normal for a CDN-React prototype but
means there was nothing like `.div1` to rename; there simply weren't
semantic classes to begin with.

**What we changed** to make the html.to.design import produce readable,
well-named layers instead of generic `<div>`/`<button>` groups:

- Added semantic `className` attributes to every major structural element
  across `index.html`, `celestia-components.jsx`, and `celestia-screens.jsx`
  (app shell, status bar, screens, headers, cards, nav, modals, chip lists,
  etc. — e.g. `dashboard-screen`, `energy-rings`, `narrative-card`,
  `compatibility-empty-state`, `sign-picker-modal`, `bottom-nav__tab`).
  These classes carry **no CSS rules** — visuals are still fully driven by
  the existing inline styles — they exist purely so design-import tools
  (and future readers) can identify sections at a glance. This is
  non-breaking: unknown `className` values have zero effect on rendering.
- Removed genuinely dead CSS from `index.html`: the `.fade-in` class and
  its `@keyframes fadeIn`, and `@keyframes floatUp`, were defined but never
  referenced anywhere in the app.
- Left the legacy `HomeScreen`/`HoroscopeScreen` components untouched (see
  above) — since `App()` never renders them, they won't appear in an
  html.to.design capture of the live site regardless.

---

## 6. Importing into Figma via html.to.design

**Important — this is a single-page app, not a multi-page site.** There is
one HTML entry point; which "screen" you see is controlled by React state
(previously persisted only in `localStorage`). To make each screen
reachable by its own URL for html.to.design's URL importer, this pass added
a small, non-breaking `?tab=` query param to `index.html`:

```
https://celestia-henna.vercel.app/?tab=horoscope       (default — Dashboard/Horoscope)
https://celestia-henna.vercel.app/?tab=compatibility   (Compatibility / Cosmic Synergy)
https://celestia-henna.vercel.app/?tab=settings        (Profile / Birth Chart)
```

Import in that order (Horoscope → Compatibility → Settings) to match the
bottom-nav tab order users see. The `?tab=` param only takes effect once
this branch's `index.html` change is deployed — until then the live site
opens every URL on the Horoscope screen.

### What the URL importer won't capture

Each URL only shows that screen's **initial/empty state**:

- `?tab=compatibility` lands on the "Discover your cosmic connection" empty
  state — the populated result (score hero, category chips, orbit with two
  signs) only appears after picking a partner sign, which requires a click.
- `?tab=settings` lands with no sign chosen — the filled-in "Big Three" view
  needs a sign picked first.
- The Sign Picker modal, Edit Profile modal, and Share bottom sheet are all
  interaction-triggered overlays; no URL opens them directly.

For those states, use the **html.to.design browser extension** instead of
the URL importer: open the live site, click through to the state you want
(e.g. add a partner sign so the compatibility result is showing), then
trigger the extension to capture the page *as currently rendered*. Repeat
per state you want as a separate Figma frame. Recommended capture list:

1. `?tab=horoscope` — Dashboard (via URL)
2. `?tab=compatibility` — Compatibility empty state (via URL)
3. Compatibility → click "Connect with someone" → pick a sign — result state (via extension)
4. Compatibility → tap the share icon — Share bottom sheet (via extension)
5. `?tab=settings` — Settings empty state (via URL)
6. Settings → tap the sign pill → Sign Picker modal (via extension)
7. Settings → pick a sign — filled Big Three state (via extension)

Since there are no stray/dead CSS classes left and every major section now
has a descriptive `className`, the extension-based captures above should
also produce cleanly named layers, not just the URL-based ones.
