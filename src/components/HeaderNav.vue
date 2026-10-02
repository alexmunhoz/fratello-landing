<template>
  <header class="site-header" :class="{ scrolled: isScrolled }">
    <div class="container header-inner">
      <!-- Marca / Logo -->
      <a href="#inicio" class="brand-link">
        <span class="brand-name">FRATELLO<span>.</span></span>
        <span class="brand-subtext">Gastronomia & Casa de Eventos</span>
      </a>

      <!-- Menu Desktop -->
      <nav>
        <ul class="nav-menu">
          <li><a href="#inicio" class="nav-link">A Fratello</a></li>
          <li><a href="#nichos" class="nav-link">Serviços</a></li>
          <li><a href="#simulador" class="nav-link">Monte seu Evento</a></li>
          <li><a href="#galeria" class="nav-link">Galeria</a></li>
          <li><a href="#estrutura" class="nav-link">Casa Fratello</a></li>
          <li><a href="#depoimentos" class="nav-link">Depoimentos</a></li>
          <li><a href="#faq" class="nav-link">Dúvidas</a></li>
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

    <!-- Mobile Drawer -->
    <div class="mobile-drawer-backdrop" :class="{ active: isDrawerOpen }" @click="isDrawerOpen = false"></div>
    <aside class="mobile-drawer" :class="{ active: isDrawerOpen }">
      <div>
        <div class="mobile-drawer-header">
          <a href="#inicio" class="brand-link" @click="isDrawerOpen = false">
            <span class="brand-name">FRATELLO<span>.</span></span>
            <span class="brand-subtext">Gastronomia & Casa de Festas</span>
          </a>
          <button @click="isDrawerOpen = false" style="color: var(--texto); font-size: 1.5rem; line-height: 1;">&times;</button>
        </div>
        <ul class="mobile-drawer-links">
          <li><a href="#inicio" @click="isDrawerOpen = false">A Fratello</a></li>
          <li><a href="#nichos" @click="isDrawerOpen = false">Serviços</a></li>
          <li><a href="#simulador" @click="isDrawerOpen = false">Monte seu Evento</a></li>
          <li><a href="#galeria" @click="isDrawerOpen = false">Galeria de Fotos</a></li>
          <li><a href="#estrutura" @click="isDrawerOpen = false">Casa Fratello</a></li>
          <li><a href="#depoimentos" @click="isDrawerOpen = false">Depoimentos</a></li>
          <li><a href="#faq" @click="isDrawerOpen = false">Perguntas Frequentes</a></li>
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
import { ref, onMounted, onUnmounted } from 'vue'

defineProps({
  gastroPhone: { type: String, default: '5551991314007' },
  espacoPhone: { type: String, default: '5551991658385' }
})

const isScrolled = ref(false)
const isDropdownOpen = ref(false)
const isDrawerOpen = ref(false)
const isLight = ref(false)
const dropdownRef = ref(null)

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

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  document.addEventListener('click', handleClickOutside)
  const saved = localStorage.getItem('fratello_theme_v2') || 'dark'
  isLight.value = saved === 'light'
  document.documentElement.setAttribute('data-theme', saved)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  document.removeEventListener('click', handleClickOutside)
})
</script>
