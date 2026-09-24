<template>
  <section class="section-hero" id="inicio">
    <div class="hero-background-effects"></div>
    <div class="container hero-wrapper">
      <div class="hero-content">
        <!-- Badge Superior -->
        <div class="section-badge">
          <span>✨</span> Gastronomia de Autor • Casa Fratello em Cachoeirinha • Coffee Break
        </div>

        <!-- Seletor de Foco do Hero -->
        <div class="hero-pillar-tabs">
          <button 
            class="pillar-tab-btn" 
            :class="{ active: currentFocus === 'combo' }"
            @click="currentFocus = 'combo'"
          >
            Casa Fratello (Espaço + Buffet)
          </button>
          <button 
            class="pillar-tab-btn" 
            :class="{ active: currentFocus === 'gastro' }"
            @click="currentFocus = 'gastro'"
          >
            Gastronomia Externa
          </button>
          <button 
            class="pillar-tab-btn" 
            :class="{ active: currentFocus === 'coffeebreak' }"
            @click="currentFocus = 'coffeebreak'"
          >
            Coffee Break Corporativo
          </button>
        </div>

        <!-- Título Dinâmico -->
        <h1 class="hero-title">
          <template v-if="currentFocus === 'combo'">
            Celebrações que encantam o olhar e <span class="title-accent">eternizam no paladar.</span>
          </template>
          <template v-else-if="currentFocus === 'gastro'">
            A Alta Gastronomia de Eventos <span class="title-accent">Onde Você Estiver.</span>
          </template>
          <template v-else>
            Coffee Break Corporativo com <span class="title-accent">Sabor e Sofisticação.</span>
          </template>
        </h1>

        <!-- Subtítulo Dinâmico -->
        <p class="hero-description">
          <template v-if="currentFocus === 'combo'">
            A união perfeita entre a gastronomia refinada da Fratello e a estrutura sofisticada da <strong>Casa Fratello</strong> em Cachoeirinha. Eventos completos com buffet próprio incluso e comodidade total para seu casamento, formatura ou 15 anos.
          </template>
          <template v-else-if="currentFocus === 'gastro'">
            Cardápios autorais, ilhas gastronômicas exuberantes e jantares empratados preparados sob medida pelo nosso Chef para celebrações em sítios, vinícolas, residências e empresas em todo o RS.
          </template>
          <template v-else>
            Cafés especiais moídos na hora, croissants folhados artesanais, mini quiches finas e pâtisserie selecionada para elevar o nível de reuniões executivas, treinamentos, congressos e feiras corporativas.
          </template>
        </p>

        <!-- Chamadas de Ação -->
        <div class="hero-ctas">
          <a href="#simulador" class="btn btn-primary">
            <span>Simular Meu Evento</span>
            <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"></path>
            </svg>
          </a>
          <a href="#coffeebreak" class="btn btn-secondary">
            <span>Ver Coffee Break</span>
          </a>
        </div>

        <!-- Régua de Métricas -->
        <div class="hero-metrics">
          <div class="metric-item">
            <div class="metric-number">+500</div>
            <div class="metric-label">Momentos Celebrados</div>
          </div>
          <div class="metric-item">
            <div class="metric-number">250</div>
            <div class="metric-label">Capacidade no Salão</div>
          </div>
          <div class="metric-item">
            <div class="metric-number">100%</div>
            <div class="metric-label">Gastronomia Própria & Autoral</div>
          </div>
          <div class="metric-item">
            <div class="metric-number">RS</div>
            <div class="metric-label">Localização Nobre em Cachoeirinha</div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const currentFocus = ref('combo')
</script>
