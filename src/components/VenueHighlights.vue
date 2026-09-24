<template>
  <section class="section" id="estrutura">
    <div class="container">
      <div style="text-align: center;">
        <div class="section-badge">Estrutura & Conforto</div>
        <h2 class="section-title">Por Que a Casa Fratello é o <span class="highlight">Lugar Perfeito</span></h2>
        <p class="section-subtitle">
          Projetada especificamente para eventos sociais e corporativos, com diferenciais que proporcionam tranquilidade para os anfitriões e encantamento para os convidados em Cachoeirinha.
        </p>
      </div>

      <div class="venue-highlights-grid">
        <div class="venue-feature-card" v-for="(feat, idx) in features" :key="idx">
          <div class="venue-feature-icon">{{ feat.icon }}</div>
          <h3 class="venue-feature-title">{{ feat.title }}</h3>
          <p class="venue-feature-text">{{ feat.text }}</p>
        </div>
      </div>

      <!-- Banner de Visita Agendada -->
      <div style="margin-top: 50px; background: var(--terracota-subtle); border: 1.5px solid var(--borda); border-radius: var(--raio-lg); padding: 36px; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 24px;">
        <div>
          <h3 style="font-size: 1.6rem; color: var(--texto); margin-bottom: 6px;">Quer conhecer a Casa Fratello pessoalmente?</h3>
          <p style="color: var(--texto-suave); font-size: 0.95rem;">Agende uma visita guiada para visualizar a montagem, iluminação e possibilidades do seu evento.</p>
        </div>
        <a :href="`https://wa.me/${espacoPhone}?text=Ol%C3%A1!%20Gostaria%20de%20agendar%20uma%20visita%20para%20conhecer%20a%20Casa%20Fratello%20em%20Cachoeirinha.`" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
          <span>Agendar Visita ao Salão</span>
          <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
          </svg>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  espacoPhone: { type: String, default: '5551999990002' }
})

const features = [
  {
    icon: '❄️',
    title: 'Climatização Integral',
    text: 'Sistema de ar-condicionado de alta capacidade em todo o salão, garantindo temperatura agradável em qualquer época do ano.'
  },
  {
    icon: '🪑',
    title: 'Mobiliário Incluso',
    text: 'Mesas nobres, cadeiras confortáveis, bistrôs para recepção e lounges completos, reduzindo seus custos com locação extra.'
  },
  {
    icon: '👑',
    title: 'Suíte Privativa (Camarim)',
    text: 'Espaço reservado exclusivo para noivas, debutantes ou palestrantes relaxarem, retocarem a maquiagem e receberem apoio.'
  },
  {
    icon: '🎶',
    title: 'Acústica & Pista Integrada',
    text: 'Espaço de dança estruturado para DJ e bandas sem atrapalhar a conversa nas mesas dos familiares e convidados.'
  },
  {
    icon: '🍳',
    title: 'Cozinha Técnica Própria',
    text: 'Cozinha industrial planejada para que todos os pratos cheguem à mesa quentes, frescos e com padrão impecável.'
  },
  {
    icon: '📍',
    title: 'Fácil Acesso em Cachoeirinha',
    text: 'Localização estratégica com vias amplas, proximidade de Porto Alegre e Gravataí, e comodidade no embarque e desembarque.'
  }
]
</script>
