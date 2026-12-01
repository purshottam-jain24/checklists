# DESIGN.md — Visual Design System & UI Rules

> **Status:** Generic template. Applies to any UI: web, mobile, desktop, game UI, dashboards, emails.
> **Not applicable** if the project has no user interface (e.g. backend, CLI, library). Then write `N/A` in Section 1 and skip this file.
> Architecture / system design belongs in `PROJECT.md`, not here.

Every screen, page and component **MUST** follow this file, so the product looks and behaves like **one product** on every platform.

---

## 0. Bootstrap: Fill the Tokens (agent does this once)

1. **Extract first.** Look for existing design values in the codebase, e.g. CSS variables, Tailwind / UI-library config, theme files, style dictionaries, color/typography constants, resource files. Record what you find in Section 1 as ✅ `verified (path)`.
2. **Then ask only what's missing:** brand personality, colors, fonts, light/dark support, corner style, reference products, logo/assets.
3. **Inconsistent values** (e.g. 5 different blues)? List them and ask the user which one is the official value. Don't pick one yourself.
4. Show a short summary → get confirmation → mark the values 👤 `confirmed` → commit.

---

## 1. Design Tokens (single source of truth)

**Tokens file / theme location:** `{{path}}`

You **MUST NOT** hardcode colors, font sizes, font families, spacing, radius, shadows or durations in components. Always reference tokens through the project's theming mechanism.

### Colors
| Token | Light | Dark | Use |
|---|---|---|---|
| `primary` | `{{#}}` | `{{#}}` | Main actions, links, focus |
| `on-primary` | `{{#}}` | `{{#}}` | Content on primary |
| `secondary` | `{{#}}` | `{{#}}` | Secondary accents |
| `background` | `{{#}}` | `{{#}}` | App/page background |
| `surface` | `{{#}}` | `{{#}}` | Cards, sheets, inputs |
| `text-primary` | `{{#}}` | `{{#}}` | Main text |
| `text-secondary` | `{{#}}` | `{{#}}` | Captions, hints |
| `border` | `{{#}}` | `{{#}}` | Dividers, outlines |
| `success` | `{{#}}` | `{{#}}` | Success |
| `warning` | `{{#}}` | `{{#}}` | Warning |
| `error` | `{{#}}` | `{{#}}` | Errors, destructive actions |

### Typography
| Token | Size | Weight | Line height | Use |
|---|---|---|---|---|
| `display` | `{{…}}` | `{{…}}` | `{{…}}` | Hero |
| `h1` | `{{…}}` | `{{…}}` | `{{…}}` | Page title |
| `h2` | `{{…}}` | `{{…}}` | `{{…}}` | Section title |
| `h3` | `{{…}}` | `{{…}}` | `{{…}}` | Card title |
| `body` | `{{…}}` | `{{…}}` | `{{…}}` | Main text |
| `body-sm` | `{{…}}` | `{{…}}` | `{{…}}` | Secondary text |
| `caption` | `{{…}}` | `{{…}}` | `{{…}}` | Labels |
| `button` | `{{…}}` | `{{…}}` | `{{…}}` | Buttons |

Fonts: heading `{{…}}` · body `{{…}}` · mono `{{…}}`. Max 2 families (+ mono). Body text not smaller than 14px/sp/pt.

### Spacing
Default scale (4-based): `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64`. Use only scale values. Project scale: `{{confirm or replace}}`

### Radius
| Element | Value |
|---|---|
| Buttons | `{{…}}` |
| Inputs | `{{…}}` |
| Cards | `{{…}}` |
| Dialogs / sheets | `{{…}}` |
| Chips / avatars | `{{…}}` |

### Elevation
`{{none / sm / md / lg values}}`. Use sparingly; prefer surface color changes in dark mode.

### Icons
Set: `{{one icon library only}}` · style: `{{outlined / filled / rounded}}` · sizes: `{{e.g. 16 / 20 / 24}}`. Don't mix sets or styles.

### Motion
Durations: fast `{{~150ms}}` · normal `{{~250ms}}` · slow `{{~400ms}}` · easing `{{…}}`. Respect the system "reduce motion" setting.

---

## 2. Core Rules

1. **Tokens only.** No hardcoded visual values.
2. **Reuse components.** Check the existing components first. Never create a second version of an existing component; extend it instead (ask if unsure).
3. **Same component = same look and behavior** everywhere.
4. **Consistency over novelty.** Match existing screens before inventing new patterns.
5. **One primary action per screen/view.**
6. **Clear hierarchy:** size → weight → color → spacing. Max ~3 text sizes per view.
7. **Every view has all states:** loading (skeletons preferred), empty (message + action), error (message + retry), success, disabled, offline where relevant.
8. **Themes:** if dark mode is supported, check every view in both modes.
9. **No silent system changes.** New tokens, variants or components need the user's approval, then get added here.

---

## 3. Cross-Platform Consistency

Shared across all platforms: **tokens, brand, icons, component styles, wording.**
Allowed to adapt per platform: **layout and navigation patterns.**

| Element | Large screens (web/desktop) | Small screens (mobile) |
|---|---|---|
| Navigation | Top bar / sidebar / menu bar | Bottom nav (≤ 5) / drawer |
| Dialogs | Centered modal | Bottom sheet or full-screen |
| Hover | Yes | No (use pressed states) |
| Tables | Tables | Cards / lists |
| Shortcuts | Keyboard shortcuts | Gestures |

Follow each platform's conventions where they matter (e.g. Material on Android, Human Interface Guidelines on Apple platforms, native window controls on desktop).

---

## 4. Layout & Responsiveness

- Responsive layouts for every screen size the project supports (record the breakpoints here: `{{…}}`).
- Max content width on large screens: `{{…}}`.
- No horizontal scrolling of main content.
- Respect safe areas (notches, system bars) on mobile.
- Layouts survive large system font sizes and long translated text.

---

## 5. Accessibility (required)

- Contrast ≥ **4.5:1** for text (≥ 3:1 for large text and UI elements).
- Touch targets ≥ **44–48px/pt/dp**.
- Every icon-only control and every meaningful image has an accessible label.
- Never use color alone to convey meaning.
- Full keyboard navigation and visible focus (web/desktop).
- Forms: visible labels (not placeholder-only), errors shown next to the field.
- Respect "reduce motion"; no content that flashes more than 3 times per second.
- Web: semantic HTML first (real `<button>`, `<a>`, headings in order, `lang` set); ARIA only when no native element fits.
- Target: **WCAG 2.1 AA**. Full audit: `checklists/accessibility.md`.

---

## 6. Content & Copy

- Tone: `{{…}}`
- Action-based labels ("Save changes", not "Submit").
- Errors explain what happened **and** what to do.
- Same term for the same thing everywhere (record it in the `PROJECT.md` glossary).
- Capitalization style: `{{sentence case / title case}}`

---

## 7. Assets

- Vector formats for icons and logos; modern compressed formats for photos.
- Provide the resolutions/densities each platform requires.
- Optimize before committing; remove replaced assets **only after asking** (`REPO.md`).
- App icons, favicons and splash screens follow the brand tokens.

---

## 8. New Screen / Page Process

1. Look for existing screens and components to reuse.
2. Confirm the layout with the user if there's no reference.
3. Build with tokens and existing components.
4. Add all states.
5. Check both themes (if any), all supported sizes, and accessibility.
6. Compare side by side with an existing screen for consistency.

## 9. Design Review Checklist

- [ ] Tokens only
- [ ] Existing components reused
- [ ] Spacing on scale
- [ ] All states present
- [ ] Themes OK
- [ ] Responsive / all sizes OK
- [ ] Accessible
- [ ] Consistent with other screens and platforms

---

## 10. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
