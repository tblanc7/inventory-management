<template>
  <div
    ref="rootEl"
    class="language-switcher"
    :class="{ 'is-collapsed': collapsed }"
    @keydown.esc="closeAndFocusTrigger"
  >
    <button
      ref="triggerEl"
      class="language-button"
      type="button"
      :aria-label="`${t('nav.language')}: ${localeName}`"
      aria-haspopup="menu"
      :aria-expanded="isDropdownOpen"
      :title="collapsed ? localeName : null"
      @click="toggleDropdown"
    >
      <svg
        width="20"
        height="20"
        viewBox="0 0 20 20"
        fill="none"
        class="globe-icon"
      >
        <circle cx="10" cy="10" r="7.5" stroke="currentColor" stroke-width="1.5"/>
        <path d="M3 10H17" stroke="currentColor" stroke-width="1.5"/>
        <path d="M10 3C10 3 7.5 5.5 7.5 10C7.5 14.5 10 17 10 17" stroke="currentColor" stroke-width="1.5"/>
        <path d="M10 3C10 3 12.5 5.5 12.5 10C12.5 14.5 10 17 10 17" stroke="currentColor" stroke-width="1.5"/>
      </svg>
      <span class="language-label">{{ localeName }}</span>
      <span class="language-code" aria-hidden="true">{{ currentLocale.toUpperCase() }}</span>
      <svg
        class="chevron"
        :class="{ 'chevron-open': isDropdownOpen }"
        width="16"
        height="16"
        viewBox="0 0 16 16"
        fill="none"
      >
        <path d="M4 6L8 10L12 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
      </svg>
    </button>

    <div v-if="isDropdownOpen" class="dropdown-menu" role="menu">
      <button
        v-for="locale in availableLocales"
        :key="locale"
        class="dropdown-item"
        :class="{ active: currentLocale === locale }"
        type="button"
        role="menuitem"
        @click="selectLanguage(locale)"
      >
        <span class="language-name">{{ getLanguageName(locale) }}</span>
        <svg
          v-if="currentLocale === locale"
          width="18"
          height="18"
          viewBox="0 0 18 18"
          fill="none"
          class="check-icon"
        >
          <path d="M4 9L7.5 12.5L14 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { useI18n } from '../composables/useI18n'

const { t, currentLocale, setLocale, availableLocales, localeName } = useI18n()

// collapsed: sidebar is the icon rail, so show a short code and open the menu to the right
defineProps({
  collapsed: { type: Boolean, default: false }
})

const isDropdownOpen = ref(false)

const languageNames = {
  en: 'English',
  ja: '日本語'
}

const getLanguageName = (locale) => {
  return languageNames[locale] || locale
}

const toggleDropdown = () => {
  isDropdownOpen.value = !isDropdownOpen.value
}

const rootEl = ref(null)
const triggerEl = ref(null)

// Escape closes the menu and hands focus back to the trigger so keyboard users keep their place.
const closeAndFocusTrigger = (event) => {
  if (!isDropdownOpen.value) return
  // Keep the same Escape from also closing the mobile drawer that contains this menu
  event?.stopPropagation()
  isDropdownOpen.value = false
  triggerEl.value?.focus()
}

// Click-outside instead of blur: blur fires when focus tabs into the menu itself,
// which would close it before keyboard users can reach an item.
const onDocumentPointerDown = (event) => {
  if (isDropdownOpen.value && rootEl.value && !rootEl.value.contains(event.target)) {
    isDropdownOpen.value = false
  }
}

onMounted(() => document.addEventListener('pointerdown', onDocumentPointerDown))
onBeforeUnmount(() => document.removeEventListener('pointerdown', onDocumentPointerDown))

const selectLanguage = (locale) => {
  setLocale(locale)
  isDropdownOpen.value = false
}
</script>

<style scoped>
.language-switcher {
  position: relative;
}

.language-button {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  width: 100%;
  padding: 0.5rem 0.75rem;
  /* Sits on the dark sidebar footer */
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s ease, border-color 0.2s ease;
  font-family: inherit;
  font-size: 0.875rem;
  color: #e2e8f0;
}

.language-button:hover {
  background: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.2);
}

.language-button:focus-visible {
  outline: 2px solid #60a5fa;
  outline-offset: 2px;
}

.language-label {
  flex: 1;
  text-align: left;
}

.language-code {
  display: none;
  font-size: 0.688rem;
  font-weight: 700;
  letter-spacing: 0.04em;
}

/* Collapsed rail: globe icon plus short code, stacked */
.language-switcher.is-collapsed .language-button {
  flex-direction: column;
  gap: 0.125rem;
  padding: 0.375rem 0;
  justify-content: center;
}

.language-switcher.is-collapsed .language-label,
.language-switcher.is-collapsed .chevron {
  display: none;
}

.language-switcher.is-collapsed .language-code {
  display: block;
}

.globe-icon {
  color: #94a3b8;
  flex-shrink: 0;
}

.language-label {
  font-weight: 500;
}

.chevron {
  color: #94a3b8;
  transition: transform 0.2s ease;
  flex-shrink: 0;
}

.chevron-open {
  transform: rotate(180deg);
}

/* Anchoring: opens upward from the sidebar footer when expanded, and to the right
   of the rail when collapsed. The footer has no overflow:hidden, so it is not clipped. */
.dropdown-menu {
  position: absolute;
  bottom: calc(100% + 0.5rem);
  left: 0;
  min-width: 160px;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  z-index: var(--z-menu);
  overflow: hidden;
}

.language-switcher.is-collapsed .dropdown-menu {
  bottom: 0;
  left: calc(100% + 0.75rem);
}

.dropdown-item {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.75rem 1rem;
  background: none;
  border: none;
  text-align: left;
  cursor: pointer;
  transition: background 0.15s ease;
  font-family: inherit;
  font-size: 0.875rem;
  font-weight: 500;
  color: #334155;
}

.dropdown-item:hover {
  background: #f8fafc;
}

.dropdown-item.active {
  background: #eff6ff;
  color: #2563eb;
}

.language-name {
  flex: 1;
}

.check-icon {
  color: #2563eb;
  flex-shrink: 0;
}
</style>
