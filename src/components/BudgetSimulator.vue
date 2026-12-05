<template>
  <section id="simulador" class="section">
    <div class="container">
      <div style="text-align: center;">
        <div class="section-badge">Planejamento Inteligente</div>
        <h2 class="section-title">Monte o Cenário do <span class="highlight">Seu Grande Dia</span></h2>
        <p class="section-subtitle">
          Personalize as etapas abaixo para nos contar sobre o seu evento. Ao finalizar, as informações serão encaminhadas à equipe responsável, e um de nossos consultores entrará em contato para compreender os detalhes e orientar os próximos passos.
        </p>
      </div>

      <div class="simulator-container">
        <div class="simulator-grid">
          <!-- Passos Interativos -->
          <div class="simulator-steps">
            
            <!-- Campos Iniciais: Data Prevista & Local -->
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px;">
              <div class="sim-field-group">
                <label class="step-label" for="vueSimEventDate" style="margin-bottom: 8px; display: block;">Data Prevista do Evento</label>
                <div class="sim-input-wrapper">
                  <input 
                    type="date" 
                    id="vueSimEventDate" 
                    v-model="state.date" 
                    class="sim-input"
                  >
                </div>
              </div>

              <div class="sim-field-group" v-if="state.scope !== 'cf'">
                <label class="step-label" for="vueSimVenueInput" style="margin-bottom: 8px; display: block;">Local Previsto do Evento</label>
                <div class="sim-input-wrapper">
                  <input 
                    type="text" 
                    id="vueSimVenueInput" 
                    v-model="state.venue" 
                    placeholder="Ex: Sítio, condomínio, empresa ou cidade" 
                    class="sim-input"
                  >
                </div>
              </div>
            </div>

            <!-- Passo 1: O que você precisa? -->
            <div>
              <div class="step-label">Passo 1 • O que você precisa?</div>
              <div class="step-options-grid">
                <button 
                  v-for="opt in scopeOptions" 
                  :key="opt.val"
                  :class="['step-option-btn', { active: state.scope === opt.val }]"
                  @click="handleScopeChange(opt.val)"
                >
                  <span class="step-option-icon">{{ opt.icon }}</span>
                  <span>{{ opt.label }}</span>
                </button>
              </div>
            </div>

            <!-- Passo 2: Tipo de Celebração / Evento -->
            <div>
              <div class="step-label">Passo 2 • Tipo de Celebração</div>
              <div class="step-options-grid step-options-single-row">
                <button 
                  v-for="evt in currentEventOptions" 
                  :key="evt.val"
                  :class="['step-option-btn', { active: state.event === evt.val }]"
                  @click="state.event = evt.val"
                >
                  <span class="step-option-icon">{{ evt.icon }}</span>
                  <span>{{ evt.label }}</span>
                </button>
              </div>
            </div>

            <!-- Passo 3: Quantidade de Convidados / Participantes -->
            <div>
              <div class="step-label">Passo 3 • Número Estimado de Convidados / Participantes</div>
              <div class="guest-slider-box">
                <div class="guest-slider-header">
                  <span style="font-size: 0.9rem; color: var(--texto-suave);">Selecione a faixa prevista:</span>
                  <div class="guest-count-display">
                    {{ state.guests }} 
                    <span style="font-size: 1rem; font-weight: normal; color: var(--texto-suave);">pessoas</span>
                  </div>
                </div>
                <input 
                  type="range" 
                  :min="30" 
                  :max="maxGuests" 
                  step="5" 
                  v-model.number="state.guests" 
                  class="range-slider"
                >
                <div style="display: flex; justify-content: space-between; font-size: 0.76rem; color: var(--texto-mutado); margin-top: 8px;">
                  <template v-if="state.scope === 'cf'">
                    <span>40 (Intimista)</span>
                    <span>120 (Sentadas)</span>
                    <span>150 (Formato Híbrido)</span>
                  </template>
                  <template v-else>
                    <span>30 (Pequeno Porte)</span>
                    <span>150 (Médio Porte)</span>
                    <span>250+ (Grande Porte / Feiras)</span>
                  </template>
                </div>
              </div>
            </div>

            <!-- Passo 4: Formato Gastronômico -->
            <div>
              <div class="step-label">Passo 4 • Formato Gastronômico</div>
              <div class="step-options-grid step-options-single-row">
                <button 
                  v-for="menu in currentMenuOptions" 
                  :key="menu.val"
                  :class="['step-option-btn', { active: state.menu === menu.val }]"
                  @click="state.menu = menu.val"
                >
                  <span class="step-option-icon">{{ menu.icon }}</span>
                  <span>{{ menu.label }}</span>
                </button>
              </div>
            </div>

          </div>

          <!-- Resumo em Tempo Real -->
          <div class="simulator-summary-card">
            <div class="summary-header">
              <div class="summary-tag">Resumo da sua Configuração</div>
              <h3 class="summary-title">{{ summaryData.title }}</h3>
            </div>

            <div class="summary-items">
              <div class="summary-row">
                <span class="summary-row-label">Modalidade:</span>
                <span class="summary-row-val">{{ summaryData.scopeName }}</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Tipo de Evento:</span>
                <span class="summary-row-val">{{ state.event }}</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Data Prevista:</span>
                <span class="summary-row-val">{{ formattedDate }}</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Local Previsto:</span>
                <span class="summary-row-val">{{ venueDisplay }}</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Participantes:</span>
                <span class="summary-row-val">{{ state.guests }} pessoas</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Formato Gastronômico:</span>
                <span class="summary-row-val">{{ state.menu }}</span>
              </div>
            </div>

            <div class="summary-recommended-box">
              {{ summaryData.benefits }}
            </div>

            <a 
              :href="whatsAppUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="btn btn-whatsapp" 
              style="width: 100%;"
            >
              <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.969.587 1.961.954 3.011.954l.004-.001c3.181 0 5.767-2.586 5.768-5.766 0-3.18-2.587-5.766-5.769-5.766zm9.969 5.766c0 5.421-4.407 9.828-9.828 9.828-1.745 0-3.376-.457-4.793-1.253l-5.379 1.409 1.433-5.244c-.878-1.468-1.383-3.185-1.383-5.018 0-5.421 4.407-9.828 9.828-9.828 5.421 0 9.828 4.407 9.828 9.828z"/>
              </svg>
              <span>Solicitar Orçamento no WhatsApp</span>
            </a>
            <p style="font-size: 0.75rem; text-align: center; color: var(--texto-mutado); margin-top: 10px;">
              Resposta rápida • Atendimento humanizado sem compromisso
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive, computed } from 'vue'

const props = defineProps({
  gastroPhone: { type: String, default: '5551991314007' },
  espacoPhone: { type: String, default: '5551991658385' }
})

const state = reactive({
  scope: 'cf',
  event: 'Casamento',
  date: '',
  venue: '',
  guests: 100,
  menu: 'Buffet'
})

const scopeOptions = [
  { val: 'cf', label: 'Casa Fratello (Evento completo)', icon: '🏛️' },
  { val: 'gastro', label: 'Fratello Gastronomia (No local do seu evento)', icon: '🍷' },
  { val: 'corp', label: 'Corporativo', icon: '💼' }
]

const socialEvents = [
  { val: 'Casamento', label: 'Casamento', icon: '💍' },
  { val: '15 Anos', label: '15 Anos', icon: '👑' },
  { val: 'Formatura', label: 'Formatura', icon: '🎓' },
  { val: 'Aniversário', label: 'Aniversário', icon: '🎂' },
  { val: 'Bodas', label: 'Bodas', icon: '🥂' }
]

const corpEvents = [
  { val: 'Reunião ou Treinamento', label: 'Reunião ou Treinamento', icon: '📊' },
  { val: 'Palestra ou Seminário', label: 'Palestra ou Seminário', icon: '🎙️' },
  { val: 'Congresso ou Convenção', label: 'Congresso ou Convenção', icon: '🏷️' },
  { val: 'Feira ou Stand', label: 'Feira ou Stand', icon: '🎪' },
  { val: 'Lançamento ou Ativação de Marca', label: 'Lançamento ou Ativação de Marca', icon: '📢' },
  { val: 'Confraternização Corporativa', label: 'Confraternização Corporativa', icon: '🥂' }
]

const socialMenus = [
  { val: 'Coffee', label: 'Coffee', icon: '☕' },
  { val: 'Finger food', label: 'Finger food', icon: '🍢' },
  { val: 'Buffet', label: 'Buffet', icon: '🍽️' },
  { val: 'Empratado', label: 'Empratado', icon: '🍷' },
  { val: 'Mesas Gourmet', label: 'Mesas Gourmet', icon: '🥐' }
]

const corpMenus = [
  { val: 'Welcome Coffee & Coffee Break', label: 'Welcome Coffee & Coffee Break', icon: '☕' },
  { val: 'Brunch & Mesas Gourmet', label: 'Brunch & Mesas Gourmet', icon: '🥐' },
  { val: 'Coquetel & Finger Food', label: 'Coquetel & Finger Food', icon: '🍸' },
  { val: 'Almoço ou Jantar Executivo', label: 'Almoço ou Jantar Executivo', icon: '🍽️' },
  { val: 'Coffee Station / Serviço Contínuo', label: 'Coffee Station / Serviço Contínuo', icon: '🫖' },
  { val: 'Atendimento VIP / Camarim', label: 'Atendimento VIP / Camarim', icon: '⭐' }
]

const currentEventOptions = computed(() => {
  return state.scope === 'corp' ? corpEvents : socialEvents
})

const currentMenuOptions = computed(() => {
  return state.scope === 'corp' ? corpMenus : socialMenus
})

const maxGuests = computed(() => {
  return state.scope === 'cf' ? 150 : 300
})

function handleScopeChange(val) {
  state.scope = val
  if (val === 'cf') {
    state.venue = 'Casa Fratello - Cachoeirinha'
    if (state.guests > 150) state.guests = 120
  }
  // Verificar se o evento selecionado existe na nova lista
  const evtExists = currentEventOptions.value.some(e => e.val === state.event)
  if (!evtExists) {
    state.event = currentEventOptions.value[0].val
  }
  // Verificar se o menu selecionado existe na nova lista
  const menuExists = currentMenuOptions.value.some(m => m.val === state.menu)
  if (!menuExists) {
    state.menu = currentMenuOptions.value[0].val
  }
}

const formattedDate = computed(() => {
  if (!state.date) return 'A definir'
  const parts = state.date.split('-')
  if (parts.length === 3) {
    return `${parts[2]}/${parts[1]}/${parts[0]}`
  }
  return state.date
})

const venueDisplay = computed(() => {
  if (state.scope === 'cf') return 'Casa Fratello - Cachoeirinha'
  return state.venue.trim() || 'No local da sua preferência'
})

const summaryData = computed(() => {
  if (state.scope === 'cf') {
    return {
      title: 'Casa Fratello (Evento completo)',
      scopeName: 'Casa Fratello',
      benefits: 'Experiência Casa Fratello: espaço climatizado, gastronomia própria, bebidas, mobiliário, equipe de atendimento, DJ, iluminação, pista de dança, lounge e espaço reservado para o anfitrião. A composição final dos serviços será definida conforme o formato e o pacote escolhido.',
      targetPhone: props.espacoPhone
    }
  } else if (state.scope === 'gastro') {
    return {
      title: 'Fratello Gastronomia',
      scopeName: 'Fratello Gastronomia (Externo)',
      benefits: 'Experiência Fratello Gastronomia: gastronomia e bebidas personalizadas, equipe completa e operação planejada de acordo com o perfil do evento e a estrutura disponível no local. A composição final dos serviços será definida após a análise das informações e necessidades do projeto.',
      targetPhone: props.gastroPhone
    }
  } else {
    return {
      title: 'Experiência Corporativa Fratello',
      scopeName: 'Corporativo & Catering',
      benefits: 'Experiência Corporativa Fratello: menu personalizado, apresentação alinhada ao perfil da empresa, equipe treinada e operação planejada conforme a programação, o número de participantes e a estrutura do local. A composição final dos serviços será definida de acordo com as necessidades do evento.',
      targetPhone: props.gastroPhone
    }
  }
})

const whatsAppUrl = computed(() => {
  const phone = summaryData.value.targetPhone
  const message = 
    `Olá equipe Fratello!\n\n` +
    `Gostaria de uma proposta personalizada para o meu evento:\n` +
    `• Modalidade: ${summaryData.value.title}\n` +
    `• Tipo de Evento: ${state.event}\n` +
    `• Data Prevista: ${formattedDate.value}\n` +
    `• Local Previsto: ${venueDisplay.value}\n` +
    `• Participantes Estimados: ${state.guests} pessoas\n` +
    `• Formato Gastronômico: ${state.menu}\n\n` +
    `Poderiam verificar disponibilidade e me enviar os detalhes? Obrigado!`

  return `https://wa.me/${phone}?text=${encodeURIComponent(message)}`
})
</script>
