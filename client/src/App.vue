<template>
  <div class="app-shell">
    <aside
      ref="sidebarEl"
      class="sidebar"
      :class="{ 'is-collapsed': railCollapsed, 'is-open': drawerOpen }"
      :role="modalDrawer ? 'dialog' : null"
      :aria-modal="modalDrawer ? 'true' : null"
      :aria-label="modalDrawer ? t('nav.mainNavigation') : null"
    >
      <div class="sidebar-brand">
        <span class="brand-mark" aria-hidden="true">{{ brandInitial }}</span>
        <div class="brand-text">
          <span class="brand-name">{{ t('nav.companyName') }}</span>
          <span class="brand-subtitle">{{ t('nav.subtitle') }}</span>
        </div>
        <button
          v-if="isMobile"
          class="drawer-close"
          type="button"
          :aria-label="t('nav.closeMenu')"
          @click="closeDrawer()"
        >
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor"
               stroke-width="1.75" stroke-linecap="round" aria-hidden="true">
            <path d="M6 6l12 12M18 6L6 18" />
          </svg>
        </button>
      </div>

      <nav class="sidebar-nav" :aria-label="t('nav.mainNavigation')">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          :title="railCollapsed ? t(item.labelKey) : null"
          :exact-active-class="item.exact ? 'is-active' : ''"
          :active-class="item.exact ? '' : 'is-active'"
        >
          <svg class="nav-icon" viewBox="0 0 24 24" width="20" height="20" fill="none"
               stroke="currentColor" stroke-width="1.75" stroke-linecap="round"
               stroke-linejoin="round" aria-hidden="true">
            <path :d="item.icon" />
          </svg>
          <span class="nav-label">{{ t(item.labelKey) }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher :collapsed="railCollapsed" />
        <ProfileMenu
          :collapsed="railCollapsed"
          @show-profile-details="onShowProfileDetails"
          @show-tasks="onShowTasks"
        />
        <button
          v-if="!isMobile"
          class="collapse-toggle"
          type="button"
          :aria-expanded="!collapsed"
          :aria-label="t('nav.collapseSidebar')"
          :title="t('nav.collapseSidebar')"
          @click="toggleCollapsed"
        >
          <svg class="toggle-icon" viewBox="0 0 24 24" width="20" height="20" fill="none"
               stroke="currentColor" stroke-width="1.75" stroke-linecap="round"
               stroke-linejoin="round" aria-hidden="true">
            <path d="M15 6l-6 6 6 6" />
          </svg>
          <span class="nav-label">{{ t('nav.collapseSidebar') }}</span>
        </button>
      </div>
    </aside>

    <div class="sidebar-backdrop" :class="{ 'is-open': drawerOpen }" @click="closeDrawer()"></div>

    <!-- inert while the drawer is open makes it modal: no focus or clicks reach the page behind.
         '' (not true/false) because Vue would render inert="false", which still counts as inert. -->
    <div class="app-content" :inert="drawerOpen ? '' : null">
      <header class="mobile-topbar">
        <button
          ref="hamburger"
          class="hamburger"
          type="button"
          :aria-label="t('nav.openMenu')"
          :aria-expanded="drawerOpen"
          @click="openDrawer"
        >
          <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor"
               stroke-width="1.75" stroke-linecap="round" aria-hidden="true">
            <path d="M4 7h16M4 12h16M4 17h16" />
          </svg>
        </button>
        <span class="topbar-title">{{ t('nav.companyName') }}</span>
      </header>
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, computed, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

const STORAGE_KEY = 'sidebar-collapsed'
const MOBILE_QUERY = '(max-width: 767px)'
// Tablet / small desktop: icon rail by default. Overlaps MOBILE_QUERY on purpose (no gap for
// fractional widths); railCollapsed already ignores collapsed on mobile, so 768-1100 is the net range.
const COMPACT_QUERY = '(max-width: 1100px)'

// One entry per nav link; icons are 24px-grid stroke paths rendered inline.
const navItems = [
  { to: '/', labelKey: 'nav.overview', exact: true, icon: 'M4 4h7v7H4zM13 4h7v7h-7zM4 13h7v7H4zM13 13h7v7h-7z' },
  { to: '/inventory', labelKey: 'nav.inventory', icon: 'M21 8l-9-5-9 5v8l9 5 9-5zM3 8l9 5 9-5M12 13v8' },
  { to: '/orders', labelKey: 'nav.orders', icon: 'M3 4h2l2.4 10.2a1 1 0 001 .8h8.9a1 1 0 001-.8L20 8H6M10 20a1 1 0 100-2 1 1 0 000 2zM17 20a1 1 0 100-2 1 1 0 000 2z' },
  { to: '/spending', labelKey: 'nav.finance', icon: 'M12 3v18M16 7.5C16 6.1 14.2 5 12 5s-4 1.1-4 2.5S9.8 10 12 10s4 1.1 4 2.5-1.8 2.5-4 2.5-4-1.1-4-2.5' },
  { to: '/demand', labelKey: 'nav.demandForecast', icon: 'M3 17l6-6 4 4 8-8M15 7h6v6' },
  { to: '/reports', labelKey: 'nav.reports', icon: 'M7 3h8l4 4v14H7zM14 3v5h5M10 13h6M10 17h6' }
]

// localStorage can throw (blocked storage, private windows); the UI must work without it.
// Returns true/false for an explicit user choice ('1'/'0') and null when there is none.
// null must stay distinct from false: '0' means "user chose expanded" and overrides the
// automatic icon rail on tablet widths, while null lets the viewport decide.
const readStoredChoice = () => {
  try {
    const stored = localStorage.getItem(STORAGE_KEY)
    if (stored === '1') return true
    if (stored === '0') return false
    return null
  } catch (err) {
    return null
  }
}

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t, currentLocale } = useI18n()
    const route = useRoute()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    // ---- Sidebar state ----
    // Explicit user choice: true (rail), false (expanded) or null (never chosen).
    const userChoice = ref(readStoredChoice())

    // Below 768px the sidebar is an off-canvas drawer and the icon rail never applies,
    // so children (and CSS) receive the effective collapsed state, not the stored one.
    // Read synchronously so the very first render is already correct (no flash).
    const matches = (query) =>
      typeof window !== 'undefined' &&
      typeof window.matchMedia === 'function' &&
      window.matchMedia(query).matches
    const isMobile = ref(matches(MOBILE_QUERY))
    const isCompact = ref(matches(COMPACT_QUERY))

    // Effective collapsed state: an explicit choice wins at every width; otherwise the
    // sidebar defaults to the rail on tablet/small-desktop widths (<= 1100px).
    const collapsed = computed(() => (userChoice.value !== null ? userChoice.value : isCompact.value))
    const railCollapsed = computed(() => collapsed.value && !isMobile.value)

    // Only the toggle persists. Automatic viewport-driven changes are never written, otherwise
    // merely resizing the window would turn the default into a "choice" and pin it on later
    // visits at other widths.
    const toggleCollapsed = () => {
      const next = !collapsed.value
      userChoice.value = next
      try {
        localStorage.setItem(STORAGE_KEY, next ? '1' : '0')
      } catch (err) {
        // Ignore: persistence is best-effort
      }
    }
    // Only an open drawer on a small screen behaves as a modal dialog
    const modalDrawer = computed(() => isMobile.value && drawerOpen.value)
    const brandInitial = computed(() => (t('nav.companyName') || '').charAt(0).toUpperCase())

    const drawerOpen = ref(false)
    const hamburger = ref(null)
    const sidebarEl = ref(null)

    const openDrawer = async () => {
      drawerOpen.value = true
      // Lock background scroll while the drawer covers the page
      document.body.style.overflow = 'hidden'
      await nextTick()
      // Move focus into the drawer so keyboard users land in the navigation
      sidebarEl.value?.querySelector('a, button')?.focus()
    }

    const closeDrawer = async (restoreFocus = true) => {
      if (!drawerOpen.value) return
      drawerOpen.value = false
      document.body.style.overflow = ''
      if (!restoreFocus) return
      // Wait for the DOM update: .app-content (which holds the hamburger) is still inert
      // until then, and focus() on an inert element silently does nothing.
      await nextTick()
      // Return focus to the opener (the closed drawer is visibility:hidden and cannot hold focus)
      hamburger.value?.focus()
    }

    // Close after navigating so the drawer never covers the new page
    watch(() => route.fullPath, () => closeDrawer())

    // Menu actions open a modal that takes focus itself, so release the drawer and
    // scroll lock without moving focus back to the hamburger (it would fight the modal).
    const onShowProfileDetails = () => {
      closeDrawer(false)
      showProfileDetails.value = true
    }
    const onShowTasks = () => {
      closeDrawer(false)
      showTasks.value = true
    }

    // Keep <html lang> in sync with the active locale (screen reader pronunciation, hyphenation)
    watch(currentLocale, (locale) => {
      document.documentElement.lang = locale
    }, { immediate: true })

    const onKeydown = (event) => {
      if (event.key === 'Escape') closeDrawer()
    }

    let mediaQuery = null
    const onMediaChange = (event) => {
      isMobile.value = event.matches
      // Growing past the breakpoint with the drawer open would leave scroll locked
      if (!event.matches && drawerOpen.value) {
        drawerOpen.value = false
        document.body.style.overflow = ''
      }
    }

    let compactQuery = null
    const onCompactChange = (event) => {
      isCompact.value = event.matches
    }

    onMounted(() => {
      loadTasks()
      window.addEventListener('keydown', onKeydown)
      mediaQuery = window.matchMedia(MOBILE_QUERY)
      isMobile.value = mediaQuery.matches // re-sync in case it changed since setup
      mediaQuery.addEventListener('change', onMediaChange)
      compactQuery = window.matchMedia(COMPACT_QUERY)
      isCompact.value = compactQuery.matches
      compactQuery.addEventListener('change', onCompactChange)
    })

    onBeforeUnmount(() => {
      window.removeEventListener('keydown', onKeydown)
      mediaQuery?.removeEventListener('change', onMediaChange)
      compactQuery?.removeEventListener('change', onCompactChange)
      document.body.style.overflow = ''
    })

    return {
      t,
      navItems,
      collapsed,
      toggleCollapsed,
      railCollapsed,
      isMobile,
      brandInitial,
      drawerOpen,
      modalDrawer,
      hamburger,
      sidebarEl,
      openDrawer,
      closeDrawer,
      onShowProfileDetails,
      onShowTasks,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
/* Shell design tokens. Only the shell and shared classes use them. */
:root {
  --color-surface: #f8fafc;
  --color-sidebar-bg: #0f172a;
  --color-sidebar-text: #cbd5e1;
  --color-sidebar-text-muted: #94a3b8;
  --color-sidebar-hover: rgba(255, 255, 255, 0.06);
  --color-sidebar-active-bg: rgba(59, 130, 246, 0.16);
  --color-sidebar-active-text: #ffffff;
  --color-sidebar-border: rgba(255, 255, 255, 0.08);
  --color-border: #e2e8f0;
  --color-text: #1e293b;
  --color-text-muted: #64748b;
  --color-accent: #3b82f6;
  --color-focus-ring: #60a5fa;

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.5rem;
  --space-6: 2rem;
  --space-8: 3rem;

  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --shadow-card: 0 1px 2px rgba(15, 23, 42, 0.04), 0 1px 3px rgba(15, 23, 42, 0.06);
  --shadow-card-hover: 0 4px 12px rgba(15, 23, 42, 0.08);
  --shadow-menu: 0 8px 24px rgba(15, 23, 42, 0.18);

  --sidebar-width: 240px;
  --sidebar-width-collapsed: 64px;
  --topbar-height: 56px; /* mobile top bar only */

  /* Sidebar sits above sticky page bars; modals (1000/2000 in their components) sit above all */
  --z-sticky: 90;
  --z-sidebar: 100;
  --z-backdrop: 110;
  --z-drawer: 120;
  --z-menu: 130;

  --transition: 160ms ease;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: var(--color-surface);
  color: var(--color-text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* ---- App shell ---- */
.app-shell {
  display: flex;
  min-height: 100vh;
  background: var(--color-surface);
}

.app-content {
  flex: 1;
  min-width: 0; /* lets wide tables scroll instead of stretching the flex row */
  display: flex;
  flex-direction: column;
}

/* ---- Sidebar ---- */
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

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  min-height: 64px;
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--color-sidebar-border);
}

.brand-mark {
  flex: 0 0 32px;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-md);
  background: var(--color-accent);
  color: #ffffff;
  font-weight: 700;
  font-size: 1rem;
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.brand-name {
  color: #ffffff;
  font-size: 0.938rem;
  font-weight: 700;
  letter-spacing: -0.01em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-subtitle {
  color: var(--color-sidebar-text-muted);
  font-size: 0.75rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar.is-collapsed .sidebar-brand {
  justify-content: center;
  padding-left: 0;
  padding-right: 0;
}

.sidebar.is-collapsed .brand-text {
  display: none;
}

.sidebar-nav {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  overflow-y: auto; /* only the nav list scrolls; the footer stays visible */
  padding: var(--space-3);
}

.nav-item,
.collapse-toggle {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  width: 100%;
  height: 40px;
  padding: 0 var(--space-3);
  border: none;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-sidebar-text);
  font-family: inherit;
  font-size: 0.875rem;
  font-weight: 500;
  text-decoration: none;
  cursor: pointer;
  transition: background var(--transition), color var(--transition);
}

.nav-icon,
.toggle-icon {
  flex-shrink: 0;
}

.nav-label {
  white-space: nowrap;
}

.nav-item:hover,
.collapse-toggle:hover {
  background: var(--color-sidebar-hover);
  color: #ffffff;
}

.nav-item.is-active {
  background: var(--color-sidebar-active-bg);
  color: var(--color-sidebar-active-text);
}

.nav-item.is-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  bottom: 8px;
  width: 3px;
  border-radius: 2px;
  background: var(--color-accent);
}

.nav-item:focus-visible,
.collapse-toggle:focus-visible,
.drawer-close:focus-visible {
  outline: 2px solid var(--color-focus-ring);
  outline-offset: 2px;
}

/* The hamburger sits on a white bar: the light ring used on the dark sidebar fails 3:1 there */
.hamburger:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}

.drawer-close {
  flex: 0 0 auto;
  margin-left: auto;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border: none;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-sidebar-text);
  cursor: pointer;
}

.drawer-close:hover {
  background: var(--color-sidebar-hover);
  color: #ffffff;
}

.toggle-icon {
  transition: transform var(--transition);
}

.sidebar.is-collapsed .toggle-icon {
  transform: rotate(180deg);
}

/* Collapsed rail: labels hidden visually but still read by screen readers */
.sidebar.is-collapsed .nav-label {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
}

.sidebar.is-collapsed .nav-item,
.sidebar.is-collapsed .collapse-toggle {
  justify-content: center;
  padding: 0;
}

/* No overflow:hidden here: footer dropdowns open upward / to the right outside this box */
.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--color-sidebar-border);
}

/* ---- Mobile top bar and backdrop (hidden on desktop) ---- */
.mobile-topbar,
.sidebar-backdrop {
  display: none;
}

.hamburger {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border: none;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-text);
  cursor: pointer;
}

.hamburger:hover {
  background: #f1f5f9;
}

.topbar-title {
  font-weight: 700;
  font-size: 0.938rem;
  color: #0f172a;
}

@media (max-width: 767px) {
  .mobile-topbar {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    height: var(--topbar-height);
    padding: 0 var(--space-4);
    background: #ffffff;
    border-bottom: 1px solid var(--color-border);
    position: sticky;
    top: 0;
    z-index: var(--z-sticky);
  }

  /* Off-canvas drawer. visibility:hidden keeps the closed drawer out of the tab order. */
  .sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    flex: none;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    visibility: hidden;
    z-index: var(--z-drawer);
    /* Closing: keep the drawer visible until the slide-out ends (160ms = --transition duration),
       then hide it so it leaves the tab order. */
    transition: transform var(--transition), visibility 0s linear 160ms;
  }

  .sidebar.is-open {
    transform: translateX(0);
    visibility: visible;
    /* Opening: become visible immediately. With a visibility transition the drawer is still
       hidden on the first frame, and openDrawer()'s focus() call would silently fail. */
    transition: transform var(--transition), visibility 0s;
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
  .sidebar,
  .nav-item,
  .collapse-toggle,
  .toggle-icon {
    transition: none;
  }
}

.main-content {
  flex: 1;
  max-width: 1600px;
  width: 100%;
  margin: 0 auto;
  padding: var(--space-5) var(--space-6);
}

@media (max-width: 767px) {
  .main-content {
    padding: var(--space-4);
  }
}

.page-header {
  margin-bottom: var(--space-5);
}

.page-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.25rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: #64748b;
  font-size: 0.875rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-bottom: 1.5rem;
}

.stat-card {
  background: white;
  padding: 1.25rem;
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-card);
  transition: border-color var(--transition), box-shadow var(--transition);
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: var(--shadow-card-hover);
}

.stat-label {
  color: #64748b;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.625rem;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: #ea580c;
}

.stat-card.success .stat-value {
  color: #059669;
}

.stat-card.danger .stat-value {
  color: #dc2626;
}

.stat-card.info .stat-value {
  color: #2563eb;
}

.card {
  background: white;
  border-radius: var(--radius-lg);
  padding: 1.25rem;
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-card);
  margin-bottom: 1.25rem;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid #e2e8f0;
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
}

th {
  text-align: left;
  padding: 0.625rem 0.75rem;
  font-weight: 600;
  color: #475569;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: 0.625rem 0.75rem;
  border-top: 1px solid #f1f5f9;
  color: #334155;
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: #f8fafc;
}

.badge {
  display: inline-block;
  padding: 0.25rem 0.625rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: #d1fae5;
  color: #065f46;
}

.badge.warning {
  background: #fed7aa;
  color: #92400e;
}

.badge.danger {
  background: #fecaca;
  color: #991b1b;
}

.badge.info {
  background: #dbeafe;
  color: #1e40af;
}

.badge.increasing {
  background: #d1fae5;
  color: #065f46;
}

.badge.decreasing {
  background: #fecaca;
  color: #991b1b;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: #fecaca;
  color: #991b1b;
}

.badge.medium {
  background: #fed7aa;
  color: #92400e;
}

.badge.low {
  background: #dbeafe;
  color: #1e40af;
}

.loading {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}
</style>
