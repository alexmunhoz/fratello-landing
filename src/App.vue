<template>
  <div id="app" class="landing-page-root">
    <!-- Véu Editorial de Transição Premium entre Seções -->
    <div
      class="luxury-transition-veil"
      :class="{ 'is-entering': veilPhase === 'entering', 'is-leaving': veilPhase === 'leaving' }"
      aria-hidden="true"
    >
      <div class="luxury-veil-content">
        <span class="luxury-veil-brand">FRATELLO</span>
        <div class="luxury-veil-title">{{ veilTitle }}</div>
        <div class="luxury-veil-divider"></div>
      </div>
    </div>

    <!-- Header Fixo -->
    <HeaderNav 
      :gastroPhone="contacts.gastroPhone" 
      :espacoPhone="contacts.espacoPhone"
      :activeSection="activeSection"
      :scrollProgress="scrollProgress"
      @navigate="navigateToSectionLuxury"
    />

    <main>
      <!-- Hero de Alto Impacto -->
      <HeroSection />

      <!-- Os 2 Nichos (Gastronomia & Salão) -->
      <DualChannels 
        :gastroPhone="contacts.gastroPhone"
        :gastroInsta="contacts.gastroInsta"
        :espacoPhone="contacts.espacoPhone"
        :espacoInsta="contacts.espacoInsta"
      />

      <!-- Simulador Interativo Monte seu Evento -->
      <BudgetSimulator 
        :gastroPhone="contacts.gastroPhone"
        :espacoPhone="contacts.espacoPhone"
      />

      <!-- Galeria Refinada -->
      <Gallery />

      <!-- Estrutura da Casa Fratello em Cachoeirinha -->
      <VenueHighlights 
        :espacoPhone="contacts.espacoPhone"
      />

      <!-- Depoimentos e Avaliações -->
      <Testimonials />

      <!-- Dúvidas Frequentes -->
      <FaqSection />
    </main>

    <!-- Rodapé Completo -->
    <FooterSection 
      :gastroPhone="contacts.gastroPhone"
      :gastroDisplay="contacts.gastroDisplay"
      :gastroInsta="contacts.gastroInsta"
      :espacoPhone="contacts.espacoPhone"
      :espacoDisplay="contacts.espacoDisplay"
      :espacoInsta="contacts.espacoInsta"
    />

    <!-- Widget Flutuante WhatsApp -->
    <FloatingWhatsApp 
      :gastroPhone="contacts.gastroPhone"
      :espacoPhone="contacts.espacoPhone"
    />
  </div>
</template>

<script setup>
import { reactive, ref, onMounted, onUnmounted } from 'vue'
import './styles/main.css'

import HeaderNav from './components/HeaderNav.vue'
import HeroSection from './components/HeroSection.vue'
import DualChannels from './components/DualChannels.vue'
import BudgetSimulator from './components/BudgetSimulator.vue'
import Gallery from './components/Gallery.vue'
import VenueHighlights from './components/VenueHighlights.vue'
import Testimonials from './components/Testimonials.vue'
import FaqSection from './components/FaqSection.vue'
import FooterSection from './components/FooterSection.vue'
import FloatingWhatsApp from './components/FloatingWhatsApp.vue'

// Contatos Oficiais editáveis
const contacts = reactive({
  gastroPhone: '5551991314007',
  gastroDisplay: '(51) 99131-4007',
  gastroInsta: 'fratello.gastronomia',
  espacoPhone: '5551991658385',
  espacoDisplay: '(51) 99165-8385',
  espacoInsta: 'fratello.eventos'
})

// Navegação Premium entre Submenus
const sectionIds = ['inicio', 'nichos', 'simulador', 'galeria', 'estrutura', 'depoimentos', 'faq']
const sectionLabels = {
  inicio: 'A Fratello',
  nichos: 'Nossos Serviços',
  simulador: 'Monte seu Evento',
  galeria: 'Galeria de Experiências',
  estrutura: 'Casa Fratello',
  depoimentos: 'Depoimentos',
  faq: 'Dúvidas Frequentes'
}

const activeSection = ref('inicio')
const scrollProgress = ref(0)
const veilPhase = ref('idle') // 'idle' | 'entering' | 'leaving'
const veilTitle = ref('A Fratello')
let isTransitioning = false
let cinemaRafId = null
let cinemaSections = []

const staggerSelector = [
  '.section-badge',
  '.section-title',
  '.section-subtitle',
  '.channel-card',
  '.simulator-container',
  '.gallery-filters',
  '.gallery-carousel-wrapper',
  '.venue-feature-card',
  '.venue-feature-card-wide',
  '.testimonial-card',
  '.faq-item'
].join(', ')

function clamp(val, min, max) {
  return Math.min(max, Math.max(min, val))
}

function revealChapter(sectionEl) {
  if (!sectionEl || sectionEl.classList.contains('is-chapter-revealed')) return
  sectionEl.classList.add('is-chapter-revealed')
  setTimeout(() => {
    sectionEl.classList.add('is-chapter-settled')
  }, 1150)
}

function renderCinemaScroll() {
  cinemaRafId = null
  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (prefersReducedMotion || isTransitioning) return

  const vh = window.innerHeight || 800

  cinemaSections.forEach((sec) => {
    if (sec.classList.contains('section-nav-prepare') || sec.classList.contains('section-nav-arrived')) {
      return
    }

    const stage = sec.querySelector(':scope > .container, :scope > .hero-wrapper')
    if (!stage) return

    const rect = sec.getBoundingClientRect()

    if (sec.classList.contains('section-hero')) {
      const heroExitRaw = clamp((window.scrollY - 30) / Math.max(rect.height * 0.85, 360), 0, 1)
      const heroExit = heroExitRaw * heroExitRaw

      if (heroExit > 0.005) {
        const y = -heroExit * 38
        const scale = 1 - heroExit * 0.055
        const opacity = 1 - heroExit * 0.65
        const blur = heroExit * 2.4
        stage.style.transform = `translate3d(0, ${y.toFixed(1)}px, 0) scale(${scale.toFixed(4)})`
        stage.style.opacity = opacity.toFixed(3)
        stage.style.filter = blur > 0.15 ? `blur(${blur.toFixed(2)}px)` : 'none'
      } else {
        stage.style.transform = ''
        stage.style.opacity = ''
        stage.style.filter = ''
      }
      return
    }

    const rawEnter = clamp((vh * 0.98 - rect.top) / (vh * 0.64), 0, 1)
    const enter = 1 - Math.pow(1 - rawEnter, 3)

    const rawExit = clamp((vh * 0.56 - rect.bottom) / (vh * 0.64), 0, 1)
    const exit = rawExit * rawExit

    sec.style.setProperty('--horizon', enter.toFixed(3))
    sec.style.setProperty('--spotlight', (enter * (1 - exit * 0.7)).toFixed(3))

    if (rawEnter >= 0.14) {
      revealChapter(sec)
    }

    if (enter < 0.995) {
      const y = (1 - enter) * 52
      const scale = 0.94 + enter * 0.06
      const opacity = 0.18 + enter * 0.82
      const blur = (1 - enter) * 3.2
      stage.style.transform = `translate3d(0, ${y.toFixed(1)}px, 0) scale(${scale.toFixed(4)})`
      stage.style.opacity = opacity.toFixed(3)
      stage.style.filter = blur > 0.15 ? `blur(${blur.toFixed(2)}px)` : 'none'
    } else if (exit > 0.005) {
      const y = -exit * 24
      const scale = 1 - exit * 0.045
      const opacity = 1 - exit * 0.58
      const blur = exit * 1.8
      stage.style.transform = `translate3d(0, ${y.toFixed(1)}px, 0) scale(${scale.toFixed(4)})`
      stage.style.opacity = opacity.toFixed(3)
      stage.style.filter = blur > 0.15 ? `blur(${blur.toFixed(2)}px)` : 'none'
    } else {
      stage.style.transform = ''
      stage.style.opacity = ''
      stage.style.filter = ''
    }
  })
}

function scheduleCinemaFrame() {
  if (cinemaRafId === null) {
    cinemaRafId = requestAnimationFrame(renderCinemaScroll)
  }
}

function updateScrollState() {
  const docHeight = document.documentElement.scrollHeight - window.innerHeight
  scrollProgress.value = docHeight > 0 ? Math.min(100, Math.max(0, (window.scrollY / docHeight) * 100)) : 0

  if (isTransitioning) return
  const headerEl = document.querySelector('.site-header')
  const scrollMid = window.scrollY + (headerEl ? headerEl.offsetHeight : 80) + 140
  let detected = 'inicio'
  for (const id of sectionIds) {
    const el = document.getElementById(id)
    if (el && el.offsetTop <= scrollMid) {
      detected = id
    }
  }
  activeSection.value = detected
}

function handleScrollAll() {
  updateScrollState()
  scheduleCinemaFrame()
}

function navigateToSectionLuxury(targetId) {
  const targetEl = document.getElementById(targetId)
  if (!targetEl) return

  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const headerEl = document.querySelector('.site-header')
  const headerOffset = targetId === 'inicio' ? 0 : (headerEl ? Math.min(headerEl.offsetHeight, 74) : 72)
  const targetTop = Math.max(0, targetEl.getBoundingClientRect().top + window.scrollY - headerOffset)

  revealChapter(targetEl)
  targetEl.style.setProperty('--horizon', '1')
  targetEl.style.setProperty('--spotlight', '1')

  if (prefersReducedMotion || Math.abs(window.scrollY - targetTop) < 35) {
    window.scrollTo({ top: targetTop, behavior: prefersReducedMotion ? 'auto' : 'smooth' })
    activeSection.value = targetId
    return
  }

  if (isTransitioning) return
  isTransitioning = true
  veilTitle.value = sectionLabels[targetId] || 'Fratello'
  veilPhase.value = 'entering'

  setTimeout(() => {
    const prevBehavior = document.documentElement.style.scrollBehavior
    document.documentElement.style.scrollBehavior = 'auto'
    window.scrollTo(0, targetTop)
    document.documentElement.style.scrollBehavior = prevBehavior

    if (history.replaceState) {
      history.replaceState(null, '', `#${targetId}`)
    }
    activeSection.value = targetId

    const targetStage = targetEl.querySelector(':scope > .container, :scope > .hero-wrapper')
    if (targetStage) {
      targetStage.style.transform = ''
      targetStage.style.opacity = ''
      targetStage.style.filter = ''
    }

    targetEl.classList.remove('section-nav-arrived')
    targetEl.classList.add('section-nav-prepare')
    void targetEl.offsetWidth

    setTimeout(() => {
      veilPhase.value = 'leaving'
      targetEl.classList.remove('section-nav-prepare')
      targetEl.classList.add('section-nav-arrived')

      setTimeout(() => {
        veilPhase.value = 'idle'
        isTransitioning = false
        updateScrollState()
        setTimeout(() => {
          targetEl.classList.remove('section-nav-arrived')
          renderCinemaScroll()
        }, 260)
      }, 460)
    }, 85)
  }, 360)
}

function handleDocumentAnchorClick(e) {
  const anchor = e.target.closest('a[href^="#"]')
  if (!anchor || anchor.closest('.nav-menu') || anchor.closest('.mobile-drawer') || anchor.classList.contains('brand-link')) return
  const href = anchor.getAttribute('href')
  if (!href || href === '#') return
  const targetId = href.slice(1)
  if (!document.getElementById(targetId)) return
  e.preventDefault()
  navigateToSectionLuxury(targetId)
}

onMounted(() => {
  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  cinemaSections = Array.from(document.querySelectorAll('section.section-hero, section.section'))

  if (!prefersReducedMotion) {
    cinemaSections.forEach((sec) => {
      sec.classList.add('cinema-section')
      if (sec.classList.contains('section-hero')) {
        sec.classList.add('is-chapter-revealed', 'is-chapter-settled')
        return
      }
      const items = sec.querySelectorAll(staggerSelector)
      items.forEach((item, idx) => {
        item.classList.add('cinema-stagger')
        item.style.setProperty('--stagger-delay', `${Math.min(idx * 65, 420)}ms`)
      })
    })
  }

  window.addEventListener('scroll', handleScrollAll, { passive: true })
  window.addEventListener('resize', scheduleCinemaFrame)
  document.addEventListener('click', handleDocumentAnchorClick)
  updateScrollState()
  renderCinemaScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScrollAll)
  window.removeEventListener('resize', scheduleCinemaFrame)
  document.removeEventListener('click', handleDocumentAnchorClick)
  if (cinemaRafId !== null) cancelAnimationFrame(cinemaRafId)
})
</script>

<style>
/* Estilos globais gerenciados em src/styles/main.css */
</style>
