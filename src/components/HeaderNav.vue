<template>
  <header class="site-header" :class="{ scrolled: isScrolled }">
    <div class="container header-inner">
      <!-- Marca / Logo -->
      <a href="#inicio" class="brand-link" @click.prevent="emitNavigate('inicio')">
        <span class="brand-name">FRATELLO<span>.</span></span>
        <span class="brand-subtext">Gastronomia & Casa de Eventos</span>
      </a>

      <!-- Menu Desktop -->
      <nav>
        <ul class="nav-menu" :class="{ 'has-indicator': indicatorVisible }" ref="navMenuRef" @mouseleave="resetIndicator">
          <li v-for="item in navItems" :key="item.id">
            <a
              :href="`#${item.id}`"
              class="nav-link"
              :class="{ active: activeSection === item.id }"
              @mouseenter="moveIndicator($event.currentTarget)"
              @click.prevent="emitNavigate(item.id)"
            >
              {{ item.label }}
            </a>
          </li>
          <li class="nav-sliding-indicator" :style="indicatorStyle" aria-hidden="true"></li>
        </ul>
      </nav>

      <!-- Ações no Header -->
      <div class="header-actions">
        <!-- Dropdown de Atendimento Dual -->
        <div class="contact-dropdown" ref="dropdownRef">
          <button class="contact-dropdown-btn" @click="isDropdownOpen = !isDropdownOpen" aria-label="Abrir canais de contato">
            <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
            </svg>
            <span>Falar no WhatsApp</span>
            <svg width="12" height="12" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"></path>
            </svg>
          </button>

          <div class="dropdown-menu" :class="{ active: isDropdownOpen }">
            <a :href="`https://wa.me/${gastroPhone}?text=Ol%C3%A1!%20Gostaria%20de%20um%20or%C3%A7amento%20para%20Fratello%20Gastronomia.`" target="_blank" rel="noopener noreferrer" class="dropdown-item">
              <div class="dropdown-item-icon">
                <img src="/assets/img/instagram-gastronomia.jpg" alt="@fratello.gastronomia" class="dropdown-item-img">
              </div>
              <div>
                <div class="dropdown-item-title">Fratello Gastronomia</div>
                <div class="dropdown-item-desc">Buffet externo, jantares e eventos sociais/corporativos.</div>
              </div>
            </a>
            <a :href="`https://wa.me/${espacoPhone}?text=Ol%C3%A1!%20Gostaria%20de%20consultar%20datas%20e%20valores%20para%20o%20sal%C3%A3o%20Casa%20Fratello%20em%20Cachoeirinha.`" target="_blank" rel="noopener noreferrer" class="dropdown-item">
              <div class="dropdown-item-icon">
                <img src="/assets/img/instagram-eventos.jpg" alt="@fratello.eventos" class="dropdown-item-img">
              </div>
              <div>
                <div class="dropdown-item-title">Casa Fratello (Espaço + Buffet)</div>
                <div class="dropdown-item-desc">Eventos completos com gastronomia própria em Cachoeirinha.</div>
              </div>
            </a>
          </div>
        </div>

        <!-- Alternador de Tema -->
        <button class="theme-toggle-btn" @click="toggleTheme" :title="isLight ? 'Modo Escuro' : 'Modo Claro'" aria-label="Alternar tema">
          <svg v-if="isLight" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>
          </svg>
          <svg v-else width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path>
          </svg>
        </button>

        <!-- Toggle Mobile -->
        <button class="mobile-nav-toggle" @click="isDrawerOpen = true" aria-label="Abrir menu mobile">
          <span></span><span></span><span></span>
        </button>
      </div>
    </div>

    <!-- Barra de Progresso Dourada / Terracota -->
    <div class="header-progress-track" aria-hidden="true">
      <div class="header-progress-bar" :style="{ width: `${scrollProgress}%` }"></div>
    </div>

    <!-- Mobile Drawer -->
    <div class="mobile-drawer-backdrop" :class="{ active: isDrawerOpen }" @click="isDrawerOpen = false"></div>
    <aside class="mobile-drawer" :class="{ active: isDrawerOpen }">
      <div>
        <div class="mobile-drawer-header">
          <a href="#inicio" class="brand-link" @click.prevent="handleDrawerNavigate('inicio')">
            <span class="brand-name">FRATELLO<span>.</span></span>
            <span class="brand-subtext">Gastronomia & Casa de Festas</span>
          </a>
          <button @click="isDrawerOpen = false" style="color: var(--texto); font-size: 1.5rem; line-height: 1;">&times;</button>
        </div>
        <ul class="mobile-drawer-links">
          <li v-for="item in drawerItems" :key="item.id">
            <a
              :href="`#${item.id}`"
              :class="{ active: activeSection === item.id }"
              @click.prevent="handleDrawerNavigate(item.id)"
            >
              {{ item.label }}
            </a>
          </li>
        </ul>
      </div>
      <div style="display: flex; flex-direction: column; gap: 10px; margin-top: 24px;">
        <a :href="`https://wa.me/${gastroPhone}`" target="_blank" class="btn btn-whatsapp btn-sm" style="width: 100%;">
          WhatsApp Fratello Gastronomia
        </a>
        <a :href="`https://wa.me/${espacoPhone}`" target="_blank" class="btn btn-primary btn-sm" style="width: 100%;">
          WhatsApp Casa Fratello (Espaço + Buffet)
        </a>
      </div>
    </aside>
  </header>
</template>

<script setup>
import { ref, watch, nextTick, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  gastroPhone: { type: String, default: '5551991314007' },
  espacoPhone: { type: String, default: '5551991658385' },
  activeSection: { type: String, default: 'inicio' },
  scrollProgress: { type: Number, default: 0 }
})

const emit = defineEmits(['navigate'])

const navItems = [
  { id: 'inicio', label: 'A Fratello' },
  { id: 'nichos', label: 'Serviços' },
  { id: 'simulador', label: 'Monte seu Evento' },
  { id: 'galeria', label: 'Galeria' },
  { id: 'estrutura', label: 'Casa Fratello' },
  { id: 'depoimentos', label: 'Depoimentos' },
  { id: 'faq', label: 'Dúvidas' }
]

const drawerItems = [
  { id: 'inicio', label: 'A Fratello' },
  { id: 'nichos', label: 'Serviços' },
  { id: 'simulador', label: 'Monte seu Evento' },
  { id: 'galeria', label: 'Galeria de Fotos' },
  { id: 'estrutura', label: 'Casa Fratello' },
  { id: 'depoimentos', label: 'Depoimentos' },
  { id: 'faq', label: 'Perguntas Frequentes' }
]

const isScrolled = ref(false)
const isDropdownOpen = ref(false)
const isDrawerOpen = ref(false)
const isLight = ref(false)
const dropdownRef = ref(null)
const navMenuRef = ref(null)
const indicatorVisible = ref(false)
const indicatorStyle = ref({ width: '0px', transform: 'translateX(0px)' })

function moveIndicator(linkEl) {
  if (!navMenuRef.value || !linkEl) return
  const menuRect = navMenuRef.value.getBoundingClientRect()
  const linkRect = linkEl.getBoundingClientRect()
  if (linkRect.width === 0) return
  indicatorVisible.value = true
  indicatorStyle.value = {
    width: `${linkRect.width}px`,
    transform: `translateX(${linkRect.left - menuRect.left}px)`
  }
}

function resetIndicator() {
  if (!navMenuRef.value) return
  const activeLink = navMenuRef.value.querySelector('.nav-link.active')
  if (activeLink) moveIndicator(activeLink)
}

function emitNavigate(sectionId) {
  isDropdownOpen.value = false
  emit('navigate', sectionId)
}

function handleDrawerNavigate(sectionId) {
  isDrawerOpen.value = false
  emit('navigate', sectionId)
}

function handleScroll() {
  isScrolled.value = window.scrollY > 40
}

function handleClickOutside(e) {
  if (dropdownRef.value && !dropdownRef.value.contains(e.target)) {
    isDropdownOpen.value = false
  }
}

function toggleTheme() {
  isLight.value = !isLight.value
  const theme = isLight.value ? 'light' : 'dark'
  document.documentElement.setAttribute('data-theme', theme)
  localStorage.setItem('fratello_theme_v2', theme)
}

watch(() => props.activeSection, () => {
  nextTick(resetIndicator)
})

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
  window.addEventListener('resize', resetIndicator)
  document.addEventListener('click', handleClickOutside)
  const saved = localStorage.getItem('fratello_theme_v2') || 'dark'
  isLight.value = saved === 'light'
  document.documentElement.setAttribute('data-theme', saved)
  nextTick(() => setTimeout(resetIndicator, 120))
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('resize', resetIndicator)
  document.removeEventListener('click', handleClickOutside)
})
</script>
