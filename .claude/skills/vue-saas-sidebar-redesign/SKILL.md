---
name: vue-saas-sidebar-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface, replacing the top navigation bar with a vertical left sidebar (collapsible icon rail, mobile drawer, footer user controls) and applying consistent spacing and a polished look. Use when asked to modernize the layout, move navigation to a sidebar, or standardize spacing and styling of a Vue 3 app shell.
---

# Vue 3 SaaS Sidebar Redesign

Turns a Vue 3 app with a horizontal top nav into a SaaS-style shell: left sidebar, content column, consistent spacing, polished states. The skill is generic. It discovers the app's structure first and never assumes file names.

## When to use

- The app is Vue 3 (Composition API or Options API) with `vue-router`.
- The request is to move navigation to a left sidebar, modernize the layout, or standardize spacing and visual polish of the shell.

**Do not use** for non-Vue apps or for redesigning individual page content (charts, tables, forms). If the app is not Vue 3, stop and ask the user.

## Ground rules

- **Delegate `.vue` work.** If the project defines a Vue specialist agent (for example `vue-expert`) or a rule requiring delegation, send every `.vue` creation or significant change to it, with the discovery findings and the relevant phase below as the brief.
- **Shell only.** Restyle the layout shell (root component, nav, sidebar, dependent offsets). Leave page views' internals alone unless something breaks.
- **No new dependencies.** Icons are inline SVG. No UI kit, no icon package.
- **No emojis in the UI.** Respect any project design-system rules (palette, chart style).
- **Comment non-obvious logic** (offset math, persistence, focus handling).
- **Do not commit** lockfiles, registry config, credentials or internal hostnames. Check the project's own warnings (for example in `CLAUDE.md`).

## Phase 1: Discover

Read before editing. Record the answers; they drive every later phase.

1. **Root layout component** (usually `App.vue`): where the header, filter bars, `<router-view />` and modals sit.
2. **Nav markup:** links, how the active state is computed (manual `$route.path` checks versus `router-link` classes), hardcoded labels.
3. **Router definition:** a router file or inline in `main.js`/`main.ts`. List all routes that belong in the nav.
4. **Styles:** global `<style>`, CSS files, any existing `:root` variables, fonts actually loaded.
5. **Anything keyed to the old header height:** `position: sticky; top: <n>px`, `calc(100vh - <n>px)`, `scroll-margin-top`, z-index stacks.
6. **Dropdowns anchored to the header** (profile menu, language switcher) and how they position themselves.
7. **i18n:** nav label keys in every locale file, and any labels that are hardcoded instead.
8. **Existing `@media` queries** and tests that reference nav class names.

## Phase 2: Design tokens (shell only)

Add a `:root` block for the shell. Reuse the app's existing palette; do not invent a new brand. Use `references/tokens-and-css.md` as the starting point.

- Colors: surface, sidebar background, border, text, muted text, accent, accent-soft, focus ring.
- Spacing scale on a 4px base (`--space-1` to `--space-8`).
- Radii, shadows, sidebar widths (about 240px expanded, 64px collapsed), z-index layers, transition timing.

Existing views keep their hardcoded values. Only the new shell uses the tokens.

## Phase 3: Layout shell

Structure (see `references/sidebar-template.md`):

```
.app-shell
├── aside.sidebar        (brand, nav, footer)
├── .app-content
│   ├── .mobile-topbar   (hamburger, only below breakpoint)
│   ├── global filter bar, if any
│   └── main > <router-view />
└── .sidebar-backdrop    (mobile only)
```

- Drive the nav from a single array (`path`, label key, icon) so adding a route is one line.
- Use `router-link` with `active-class` and `exact-active-class` (exact for `/`). Remove manual `$route.path` comparisons.
- Add `aria-current="page"` through router-link defaults and `aria-label` on the nav landmark.
- Icons: a small icon map or `NavIcon` component rendering inline SVG (24px grid, `currentColor`, stroke 1.75).
- Sidebar uses `position: sticky; top: 0; height: 100vh` (or fixed) with its own vertical scroll for the nav list only.

## Phase 4: Behaviors

### Collapsible icon rail
- Toggle button at the sidebar footer or header, with `aria-expanded` and `aria-label`.
- Collapsed state hides labels visually but keeps them accessible, and sets `title` on links.
- Persist in `localStorage`, wrapped in `try/catch`, and render correctly when storage is unavailable.

### Mobile drawer (below about 768px)
- Sidebar becomes an off-canvas drawer opened from a hamburger in a slim top bar.
- Backdrop closes it. It also closes on route change and on `Escape`.
- Move focus into the drawer on open and return it to the hamburger on close.
- Lock body scroll while open.
- The collapsed rail does not apply on mobile; the drawer is always full width.

### Footer user controls
- Move the profile menu and language switcher into the sidebar footer.
- Re-anchor their dropdowns to open upward (expanded) or to the right (collapsed). The sidebar must not clip them: avoid `overflow: hidden` on the footer or teleport the menu.
- In the collapsed rail, show only the avatar and a compact language control.

## Phase 5: Fix dependents

- Replace old header-height offsets (for example a sticky filter bar at `top: 70px`) with `top: 0` or a token. On mobile, account for the top bar height.
- Rework `.main-content` padding and max-width for the new content column.
- Resolve z-index conflicts between sidebar, drawer backdrop, sticky bars, dropdowns and modals.
- Add any missing i18n nav keys to **every** locale file, and replace hardcoded nav labels with them.
- Remove dead top-nav CSS once nothing references it.

## Phase 6: Polish checklist

- One spacing scale and one type scale across the shell.
- Visible `:focus-visible` rings on every interactive element.
- Distinct hover, active and current states in the nav.
- Text contrast of at least 4.5:1 (including muted text and the active item).
- `@media (prefers-reduced-motion: reduce)` disables the width and slide transitions.
- Consistent corner radii and a single shadow style.
- Load the declared font if the CSS names one that is never loaded (without adding a private or internal URL).

## Phase 7: Verify

1. Run the production build (`npm run build`). It must succeed.
2. Start the app and drive it with a browser tool (Playwright MCP if configured) at three widths: desktop (about 1440px), desktop collapsed, mobile (about 375px).
3. Check:
   - every route renders and the active nav item follows navigation;
   - collapse state survives a reload;
   - the drawer opens and closes via hamburger, backdrop, `Escape` and route change;
   - sticky bars stick at the right offset and dropdowns are not clipped;
   - no console errors or warnings.
4. Take before and after screenshots and report what changed and anything left undone.

## Key Reminders

- Discover first; never assume file names or class names.
- Shell only; do not rewrite page views.
- Delegate `.vue` edits to the project's Vue specialist when one exists.
- Inline SVG icons, no emojis, no new dependencies.
- Guard `localStorage` with `try/catch`.
- Fix every dependent of the old header height, not just the nav.
- Add i18n keys to all locale files.
- Verify at desktop, collapsed and mobile widths before reporting done.
