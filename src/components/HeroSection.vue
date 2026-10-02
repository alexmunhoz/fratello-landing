<template>
  <section class="section-hero" id="inicio">
    <div class="hero-background-effects"></div>
    <div class="container hero-wrapper">
      <div class="hero-content">
        <!-- Seletor de Foco do Hero -->
        <div class="hero-pillar-tabs">
          <button 
            class="pillar-tab-btn" 
            :class="{ active: currentFocus === 'gastro' }"
            @click="currentFocus = 'gastro'"
          >
            Fratello Gastronomia
          </button>
          <button 
            class="pillar-tab-btn" 
            :class="{ active: currentFocus === 'combo' }"
            @click="currentFocus = 'combo'"
          >
            Casa Fratello
          </button>
        </div>

        <!-- Título Dinâmico -->
        <h1 class="hero-title">
          <template v-if="currentFocus === 'combo'">
            Celebrações que encantam o olhar e <span class="title-accent">eternizam no paladar.</span>
          </template>
          <template v-else>
            A Alta Gastronomia de Eventos <span class="title-accent">Onde Você Estiver.</span>
          </template>
        </h1>

        <!-- Subtítulo Dinâmico -->
        <p class="hero-description">
          <template v-if="currentFocus === 'combo'">
            <strong>Casa Fratello:</strong> realizamos eventos completos, reunindo espaço, decoração, gastronomia autoral, bebidas, atendimento e estrutura em um único lugar.
          </template>
          <template v-else>
            <strong>Fratello Gastronomia:</strong> levamos nosso catering ao local da sua preferência, com gastronomia e bebidas personalizadas para eventos sociais e corporativos, feiras, congressos, formaturas, aniversários, casamentos e ativações de marca.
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
          <a href="#nichos" class="btn btn-secondary">
            <span>Conhecer Nossos Serviços</span>
          </a>
        </div>


      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const currentFocus = ref('gastro')
</script>
