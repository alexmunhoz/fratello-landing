<template>
  <section id="simulador" class="section bg-alt">
    <div class="container">
      <div style="text-align: center;">
        <div class="section-badge">Planejamento Inteligente</div>
        <h2 class="section-title">Monte o Cenário do <span class="highlight">Seu Grande Dia</span></h2>
        <p class="section-subtitle">
          Personalize as etapas abaixo para calcular as necessidades do seu evento e receber um orçamento detalhado diretamente pelo WhatsApp correspondente.
        </p>
      </div>

      <div class="simulator-container">
        <div class="simulator-grid">
          <!-- Passos Interativos -->
          <div class="simulator-steps">
            
            <!-- Passo 1: Necessidade -->
            <div>
              <div class="step-label">Passo 1 • O que você precisa?</div>
              <div class="step-options-grid">
                <button 
                  v-for="opt in scopeOptions" 
                  :key="opt.val"
                  :class="['step-option-btn', { active: state.scope === opt.val }]"
                  @click="state.scope = opt.val"
                >
                  <span class="step-option-icon">{{ opt.icon }}</span>
                  <span>{{ opt.label }}</span>
                </button>
              </div>
            </div>

            <!-- Passo 2: Ocasião -->
            <div>
              <div class="step-label">Passo 2 • Tipo de Celebração</div>
              <div class="step-options-grid">
                <button 
                  v-for="evt in eventTypes" 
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
                  min="30" 
                  max="250" 
                  step="5" 
                  v-model.number="state.guests" 
                  class="range-slider"
                >
                <div style="display: flex; justify-content: space-between; font-size: 0.76rem; color: var(--texto-mutado); margin-top: 8px;">
                  <span>30 (Intimista / Reunião)</span>
                  <span>100 (Médio Porte)</span>
                  <span>250 (Capacidade Máxima Casa Fratello)</span>
                </div>
              </div>
            </div>

            <!-- Passo 4: Estilo de Cardápio Desejado -->
            <div>
              <div class="step-label">Passo 4 • Formato Gastronômico Preferido</div>
              <div class="step-options-grid">
                <button 
                  v-for="menu in menuStyles" 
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
                <span class="summary-row-label">Tipo de Evento:</span>
                <span class="summary-row-val">{{ state.event }}</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Participantes / Convidados:</span>
                <span class="summary-row-val">{{ state.guests }} pessoas</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Formato do Cardápio:</span>
                <span class="summary-row-val">{{ state.menu }}</span>
              </div>
              <div class="summary-row">
                <span class="summary-row-label">Local Previsto:</span>
                <span class="summary-row-val">{{ summaryData.venue }}</span>
              </div>
            </div>

            <div class="summary-recommended-box">
              <strong>Vantagens:</strong> {{ summaryData.benefits }}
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
              Resposta rápida • Proposta detalhada sem compromisso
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
  gastroPhone: { type: String, default: '5551999990001' },
  espacoPhone: { type: String, default: '5551999990002' }
})

const state = reactive({
  scope: 'combo',
  event: 'Casamento',
  guests: 120,
  menu: 'Jantar Franco-Americano'
})

const scopeOptions = [
  { val: 'combo', label: 'Combo Casa Fratello (Espaço + Buffet)', icon: '✨' },
  { val: 'gastro', label: 'Gastronomia Externa (meu local)', icon: '🍷' },
  { val: 'coffeebreak', label: 'Coffee Break Corporativo', icon: '☕' }
]

const eventTypes = [
  { val: 'Casamento', label: 'Casamento', icon: '💍' },
  { val: 'Festa de 15 Anos', label: '15 Anos', icon: '👑' },
  { val: 'Formatura', label: 'Formatura', icon: '🎓' },
  { val: 'Coffee Break / Corporativo', label: 'Corporativo / Coffee', icon: '💼' },
  { val: 'Aniversário / Bodas', label: 'Aniversário / Bodas', icon: '🥂' }
]

const menuStyles = [
  { val: 'Jantar Franco-Americano', label: 'Franco-Americano', icon: '🍽️' },
  { val: 'Jantar Empratado Especial', label: 'Empratado Gourmet', icon: '🍷' },
  { val: 'Ilhas Gastronômicas & Finger Food', label: 'Ilhas & Finger Food', icon: '🧀' },
  { val: 'Coffee Break Premium & Viennoiserie', label: 'Coffee Break & Pâtisserie', icon: '☕' },
  { val: 'Coquetel & Bar de Drinks', label: 'Coquetel & Drinks', icon: '🍸' }
]

const summaryData = computed(() => {
  if (state.scope === 'combo') {
    return {
      title: 'Combo Casa Fratello (Espaço + Buffet)',
      venue: 'Salão Nobre Casa Fratello (Cachoeirinha)',
      benefits: 'Salão 100% climatizado com mobiliário nobre incluso, suíte privativa de noiva/debutante, isolamento acústico na pista de dança e buffet completo com degustação prévia.',
      targetPhone: props.espacoPhone
    }
  } else if (state.scope === 'gastro') {
    return {
      title: 'Fratello Gastronomia (Buffet Externo)',
      venue: 'No local escolhido pelo cliente (RS)',
      benefits: 'Menu 100% autoral pelo Chef, louças finas, sousplats, degustação prévia e equipe completa de garçons e apoio à copa.',
      targetPhone: props.gastroPhone
    }
  } else {
    return {
      title: 'Coffee Break & Brunch Corporativo',
      venue: 'Na sua empresa ou na Casa Fratello',
      benefits: 'Cafés especiais em grãos moídos na hora, croissants folhados artesanais, mini quiches assadas, frutas laminadas, sucos naturais e pontualidade britânica para sua equipe.',
      targetPhone: props.gastroPhone
    }
  }
})

const whatsAppUrl = computed(() => {
  const phone = summaryData.value.targetPhone
  const scopeText = state.scope === 'combo' ? 'Combo Casa Fratello (Espaço + Buffet Próprio)' :
                   state.scope === 'gastro' ? 'Gastronomia Externa (Buffet para meu local)' : 'Coffee Break Corporativo'

  const message = 
    `Olá equipe Fratello!\n\n` +
    `Gostaria de uma proposta personalizada para o meu evento:\n` +
    `• Modalidade: ${scopeText}\n` +
    `• Tipo de Evento: ${state.event}\n` +
    `• Participantes / Convidados: ${state.guests} pessoas\n` +
    `• Estilo de Menu Desejado: ${state.menu}\n` +
    `\nPoderiam verificar disponibilidade de datas e me enviar os detalhes? Obrigado!`

  return `https://wa.me/${phone}?text=${encodeURIComponent(message)}`
})
</script>
