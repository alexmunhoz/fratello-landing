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

        <!-- Destaque: Localização Estratégica & Rota Google Maps -->
        <div class="venue-feature-card-wide">
          <div class="venue-location-info">
            <div style="display: flex; align-items: center; gap: 14px;">
              <div class="venue-feature-icon" style="margin-bottom: 0;">📍</div>
              <div>
                <div class="section-badge" style="margin-bottom: 4px; font-size: 0.72rem;">Localização & Rota</div>
                <h3 class="venue-feature-title" style="margin-bottom: 0;">Localização Estratégica e Fácil Acesso</h3>
              </div>
            </div>
            
            <p class="venue-feature-text" style="font-size: 1rem; color: var(--texto);">
              Em Cachoeirinha, próxima às principais vias de acesso e à Freeway, com deslocamento facilitado para convidados de Porto Alegre, Gravataí, Canoas e demais cidades da região metropolitana.
            </p>

            <div class="venue-location-pills">
              <span class="venue-location-pill">
                <span>🚗</span> Acesso rápido pela Freeway (BR-290)
              </span>
              <span class="venue-location-pill">
                <span>🏙️</span> Minutos de Porto Alegre, Gravataí e Canoas
              </span>
              <span class="venue-location-pill">
                <span>🅿️</span> Embarque e desembarque facilitado
              </span>
            </div>

            <div class="venue-location-actions">
              <a 
                href="https://www.google.com/maps/dir/?api=1&destination=Casa+Fratello,+Cachoeirinha+-+RS" 
                target="_blank" 
                rel="noopener noreferrer" 
                class="btn-route-maps" 
                @click="openGoogleMapsRoute"
                title="Traçar rota no Google Maps com sua localização atual como origem"
              >
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
                </svg>
                <span>Traçar Rota no Google Maps</span>
                <svg width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
                </svg>
              </a>
              <span style="font-size: 0.8rem; color: var(--texto-mutado);">
                Origem: Sua localização atual • Destino: Casa Fratello
              </span>
            </div>
          </div>

          <div class="venue-map-column">
            <div class="venue-map-container" @click="openGoogleMapsRoute" style="cursor: pointer;" title="Clique para abrir sua rota no Google Maps">
              <iframe 
                src="https://maps.google.com/maps?q=Casa+Fratello,+Cachoeirinha+-+RS&t=&z=14&ie=UTF8&iwloc=&output=embed" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Localização Casa Fratello em Cachoeirinha"
              ></iframe>
              <div class="venue-map-badge">
                <span class="venue-map-badge-dot"></span>
                <span>Casa Fratello • Cachoeirinha - RS</span>
              </div>
              <div class="venue-map-overlay-hint">
                <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
                </svg>
                <span>Clique para traçar rota</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Banner de Visita Agendada -->
      <div style="margin-top: 40px; background: var(--terracota-subtle); border: 1.5px solid var(--borda); border-radius: var(--raio-lg); padding: 32px; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 24px;">
        <div>
          <h3 style="font-size: 1.5rem; color: var(--texto); margin-bottom: 6px;">Quer conhecer a Casa Fratello pessoalmente?</h3>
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
  espacoPhone: { type: String, default: '5551991658385' }
})

const features = [
  {
    icon: '🪑',
    title: 'Ambiente e Mobiliário Inclusos',
    text: 'Salão totalmente cortinado, com mesas, cadeiras, bistrôs, mobiliário moderno, muro inglês e lounge para proporcionar conforto e compor diferentes formatos de evento. Reduzindo seus custos com locação extra.'
  },
  {
    icon: '👑',
    title: 'Sala Reservada para o Anfitrião',
    text: 'Um ambiente exclusivo para noivas, debutantes, formandos, aniversariantes ou palestrantes se prepararem, realizarem os últimos retoques e terem mais privacidade durante o evento.'
  },
  {
    icon: '🎶',
    title: 'DJ, Som e Iluminação Profissional',
    text: 'DJ, sonorização, iluminação profissional de pista e PAR LEDs integrados a uma estrutura com tratamento acústico, criando a atmosfera ideal para a celebração com conforto para todos os convidados.'
  },
  {
    icon: '❄️',
    title: 'Climatização Integral',
    text: 'Sistema de ar-condicionado de alta capacidade em todo o salão, garantindo temperatura agradável em qualquer época do ano.'
  },
  {
    icon: '🍳',
    title: 'Cozinha Técnica Própria',
    text: 'Cozinha industrial planejada para que todos os pratos cheguem à mesa quentes, frescos e com padrão impecável.'
  },
  {
    icon: '✨',
    title: 'Personalização e Serviços Especiais',
    text: 'Cerimonialista, identidade visual, convites, papelaria personalizada, sinalização e outros serviços pensados para criar uma celebração única, coerente e alinhada ao estilo de cada anfitrião.'
  }
]

function openGoogleMapsRoute(e) {
  if (e) {
    e.preventDefault()
    e.stopPropagation()
  }
  const destination = encodeURIComponent('Casa Fratello, Cachoeirinha - RS')
  const defaultUrl = `https://www.google.com/maps/dir/?api=1&destination=${destination}`

  if (typeof navigator !== 'undefined' && 'geolocation' in navigator) {
    navigator.geolocation.getCurrentPosition(
      (pos) => {
        const lat = pos.coords.latitude
        const lng = pos.coords.longitude
        window.open(`https://www.google.com/maps/dir/?api=1&origin=${lat},${lng}&destination=${destination}`, '_blank')
      },
      () => {
        window.open(defaultUrl, '_blank')
      },
      { timeout: 4000, enableHighAccuracy: true }
    )
  } else {
    window.open(defaultUrl, '_blank')
  }
}
</script>
