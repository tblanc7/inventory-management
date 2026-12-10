# Sidebar template reference

Vue 3 `<script setup>` skeleton for the shell. Adapt names, routes, i18n function and icons to the target app. Pair with `tokens-and-css.md` for styles.

## Nav config

Drive the nav from one array so a new route is one line:

```js
// navItems.js
export const navItems = [
  { to: '/', labelKey: 'nav.dashboard', icon: 'grid', exact: true },
  { to: '/inventory', labelKey: 'nav.inventory', icon: 'box' },
  { to: '/orders', labelKey: 'nav.orders', icon: 'cart' },
  // ...one entry per route that belongs in the nav
]
```

## Icons (inline SVG, no dependency)

```vue
<!-- NavIcon.vue -->
<script setup>
defineProps({ name: { type: String, required: true } })

// 24px grid, stroked with currentColor so hover/active colors apply for free
const paths = {
  grid: 'M4 4h7v7H4zM13 4h7v7h-7zM4 13h7v7H4zM13 13h7v7h-7z',
  box: 'M21 8l-9-5-9 5v8l9 5 9-5zM3 8l9 5 9-5M12 13v8',
  cart: 'M3 4h2l2.4 10.2a1 1 0 001 .8h8.9a1 1 0 001-.8L20 8H6M10 20a1 1 0 100-2 1 1 0 000 2zM17 20a1 1 0 100-2 1 1 0 000 2z',
}
</script>

<template>
  <svg viewBox="0 0 24 24" width="20" height="20" fill="none"
       stroke="currentColor" stroke-width="1.75"
       stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    <path :d="paths[name]" />
  </svg>
</template>
```

Add one path per nav item. Keep them simple and consistent in stroke weight.

## Shell component

```vue
<script setup>
import { ref, watch, onMounted, onBeforeUnmount, nextTick } from 'vue'
import { useRoute } from 'vue-router'
import { navItems } from './navItems'
import NavIcon from './NavIcon.vue'

const route = useRoute()
const STORAGE_KEY = 'sidebar-collapsed'

// localStorage can throw (private windows, blocked storage), so the UI must
// work without it.
function readCollapsed() {
  try { return localStorage.getItem(STORAGE_KEY) === '1' } catch { return false }
}
const collapsed = ref(readCollapsed())
watch(collapsed, (v) => {
  try { localStorage.setItem(STORAGE_KEY, v ? '1' : '0') } catch { /* ignore */ }
})

const drawerOpen = ref(false)
const hamburger = ref(null)
const sidebarEl = ref(null)

async function openDrawer() {
  drawerOpen.value = true
  document.body.style.overflow = 'hidden' // lock background scroll
  await nextTick()
  sidebarEl.value?.querySelector('a, button')?.focus()
}
function closeDrawer() {
  if (!drawerOpen.value) return
  drawerOpen.value = false
  document.body.style.overflow = ''
  hamburger.value?.focus() // return focus to the opener
}

// Close after navigating so the drawer never covers the new page
watch(() => route.fullPath, closeDrawer)

function onKeydown(e) { if (e.key === 'Escape') closeDrawer() }
onMounted(() => window.addEventListener('keydown', onKeydown))
onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
  document.body.style.overflow = ''
})
</script>

<template>
  <div class="app-shell">
    <aside ref="sidebarEl" class="sidebar"
           :class="{ 'is-collapsed': collapsed, 'is-open': drawerOpen }">
      <div class="sidebar-brand"><!-- logo / app name --></div>

      <nav class="sidebar-nav" aria-label="Main">
        <router-link v-for="item in navItems" :key="item.to" :to="item.to"
                     class="nav-item" :title="collapsed ? $t(item.labelKey) : null"
                     :exact-active-class="item.exact ? 'router-link-exact-active' : ''">
          <NavIcon :name="item.icon" />
          <span class="nav-label">{{ $t(item.labelKey) }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <!-- ProfileMenu and LanguageSwitcher: dropdowns must open upward
             (expanded) or to the right (collapsed) -->
        <button class="collapse-toggle" type="button"
                :aria-expanded="!collapsed"
                aria-label="Toggle sidebar width"
                @click="collapsed = !collapsed">
          <!-- chevron icon -->
        </button>
      </div>
    </aside>

    <div class="sidebar-backdrop" :class="{ 'is-open': drawerOpen }"
         @click="closeDrawer" />

    <div class="app-content">
      <header class="mobile-topbar">
        <button ref="hamburger" type="button" aria-label="Open navigation"
                :aria-expanded="drawerOpen" @click="openDrawer">
          <!-- menu icon -->
        </button>
        <span><!-- app name --></span>
      </header>

      <!-- global filter bar, if the app has one -->
      <main class="main-content"><router-view /></main>
    </div>
  </div>
</template>
```

Notes:
- Replace `$t` with the app's i18n call if it differs (for example `t` from `useI18n`).
- If the app uses TypeScript, add types to props and refs.
- Existing modals stay at the root of the shell with a z-index above `--z-menu`.
- Dropdown placement: footer menus use `bottom: calc(100% + var(--space-2))` when expanded and `left: calc(100% + var(--space-2)); bottom: 0` when collapsed. If the sidebar clips them, render them with `<Teleport to="body">` and position from the trigger's bounding box.
