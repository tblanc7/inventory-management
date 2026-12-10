# Tokens and CSS reference

Starting point for the shell. Swap the color values for the target app's existing palette. The values below match this repo's slate palette (`#0f172a`, `#64748b`, `#e2e8f0`).

## Tokens

```css
:root {
  /* Color */
  --color-surface: #f8fafc;
  --color-sidebar-bg: #0f172a;
  --color-sidebar-text: #cbd5e1;
  --color-sidebar-text-muted: #94a3b8;
  --color-sidebar-hover: rgba(255, 255, 255, 0.06);
  --color-sidebar-active-bg: rgba(59, 130, 246, 0.16);
  --color-sidebar-active-text: #ffffff;
  --color-border: #e2e8f0;
  --color-text: #1e293b;
  --color-text-muted: #64748b;
  --color-accent: #3b82f6;
  --color-focus-ring: #60a5fa;

  /* Spacing (4px base) */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.5rem;
  --space-6: 2rem;
  --space-8: 3rem;

  /* Shape and depth */
  --radius-sm: 6px;
  --radius-md: 8px;
  --shadow-menu: 0 8px 24px rgba(15, 23, 42, 0.18);

  /* Layout */
  --sidebar-width: 240px;
  --sidebar-width-collapsed: 64px;
  --topbar-height: 56px; /* mobile top bar only */

  /* Layers: keep sidebar below modals, above sticky page bars */
  --z-sticky: 90;
  --z-sidebar: 100;
  --z-backdrop: 110;
  --z-drawer: 120;
  --z-menu: 130;
  --z-modal: 1000;

  --transition: 160ms ease;
}
```

## Shell layout

```css
.app-shell {
  display: flex;
  min-height: 100vh;
  background: var(--color-surface);
}

.sidebar {
  position: sticky;
  top: 0;
  flex: 0 0 var(--sidebar-width);
  width: var(--sidebar-width);
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-sidebar-bg);
  color: var(--color-sidebar-text);
  z-index: var(--z-sidebar);
  transition: width var(--transition), flex-basis var(--transition);
}

.sidebar.is-collapsed {
  flex-basis: var(--sidebar-width-collapsed);
  width: var(--sidebar-width-collapsed);
}

.sidebar-nav {
  flex: 1;
  overflow-y: auto; /* only the nav list scrolls; the footer stays visible */
  padding: var(--space-3);
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: 40px;
  padding: 0 var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-sidebar-text);
  text-decoration: none;
  transition: background var(--transition), color var(--transition);
}
.nav-item:hover { background: var(--color-sidebar-hover); }
.nav-item.router-link-exact-active,
.nav-item[aria-current="page"] {
  background: var(--color-sidebar-active-bg);
  color: var(--color-sidebar-active-text);
}
.nav-item:focus-visible {
  outline: 2px solid var(--color-focus-ring);
  outline-offset: 2px;
}

.sidebar.is-collapsed .nav-label {
  /* visually hidden but still read by screen readers */
  position: absolute;
  width: 1px; height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.sidebar-footer {
  padding: var(--space-3);
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  /* no overflow:hidden here, or footer dropdowns get clipped */
}

.app-content {
  flex: 1;
  min-width: 0; /* lets wide tables scroll instead of stretching the flex row */
}
```

## Mobile drawer

```css
.mobile-topbar,
.sidebar-backdrop { display: none; }

@media (max-width: 767px) {
  .mobile-topbar {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    height: var(--topbar-height);
    padding: 0 var(--space-4);
    background: #fff;
    border-bottom: 1px solid var(--color-border);
    position: sticky;
    top: 0;
    z-index: var(--z-sticky);
  }

  .sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    z-index: var(--z-drawer);
    transition: transform var(--transition);
  }
  .sidebar.is-open { transform: translateX(0); }

  /* The collapsed rail never applies to the drawer */
  .sidebar.is-collapsed { width: var(--sidebar-width); }
  .sidebar.is-collapsed .nav-label {
    position: static; width: auto; height: auto;
    clip-path: none; overflow: visible;
  }

  .sidebar-backdrop.is-open {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.5);
    z-index: var(--z-backdrop);
  }
}

@media (prefers-reduced-motion: reduce) {
  .sidebar, .nav-item { transition: none; }
}
```

## Dependent offsets

A sticky bar that used the old header height should now sit at the top of the content column:

```css
.filter-bar {
  position: sticky;
  top: 0; /* was the old header height; on mobile use var(--topbar-height) */
  z-index: var(--z-sticky);
}
@media (max-width: 767px) {
  .filter-bar { top: var(--topbar-height); }
}
```
