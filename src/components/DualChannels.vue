<template>
  <section id="nichos" class="section bg-alt">
    <div class="container">
      <div style="text-align: center;">
        <div class="section-badge">Soluções para o seu Evento</div>
        <h2 class="section-title">Dois Universos Criados para <span class="highlight">Fazer História</span></h2>
        <p class="section-subtitle">
          Quer você precise de uma gastronomia inesquecível no local da sua preferência ou de um Coffee Break corporativo, até o evento completo no salão nobre da Casa Fratello em Cachoeirinha, nós temos a proposta ideal.
        </p>
      </div>

      <div class="dual-channels-grid">
        <!-- Card 1: Fratello Gastronomia & Coffee Break -->
        <div class="channel-card">
          <div class="channel-badge">Buffet & Coffee Break Especializado</div>
          <h3 class="channel-title">Fratello Gastronomia</h3>
          <p class="channel-description">
            Criações culinárias que aliam técnicas da alta gastronomia à memória afetiva. Elaboramos buffets completos para celebrações em locais externos e fornecemos serviços corporativos de <strong>Coffee Break & Brunch</strong> para empresas em todo o RS.
          </p>

          <ul class="channel-features">
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Menus volantes, finger food contemporâneo e grazing tables</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Jantares empratados e estações ao vivo de risotos & massas</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Coffee Break corporativo com cafés especiais, viennoiserie e quiches</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Degustação prévia para anfitriões e consultoria gastronômica</span>
            </li>
          </ul>

          <!-- Box Instagram Gastronomia -->
          <div class="channel-social-box">
            <div class="social-profile-info">
              <div class="social-avatar">
                <div class="social-avatar-inner">🍷</div>
              </div>
              <div>
                <div class="social-handle">@{{ gastroInsta }}</div>
                <div class="social-hint">Pratos autorais, coffee breaks e bastidores</div>
              </div>
            </div>
            <a :href="`https://instagram.com/${gastroInsta}`" target="_blank" rel="noopener noreferrer" class="btn btn-outline-terracota btn-sm">
              Ver Perfil
            </a>
          </div>

          <!-- Ação WhatsApp Gastronomia -->
          <div class="channel-actions">
            <a :href="`https://wa.me/${gastroPhone}?text=Ol%C3%A1!%20Gostaria%20de%20solicitar%20uma%20proposta%20de%20buffet%20ou%20coffee%20break%20com%20a%20Fratello%20Gastronomia.`" target="_blank" rel="noopener noreferrer" class="btn btn-whatsapp">
              <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.969.587 1.961.954 3.011.954l.004-.001c3.181 0 5.767-2.586 5.768-5.766 0-3.18-2.587-5.766-5.769-5.766zm9.969 5.766c0 5.421-4.407 9.828-9.828 9.828-1.745 0-3.376-.457-4.793-1.253l-5.379 1.409 1.433-5.244c-.878-1.468-1.383-3.185-1.383-5.018 0-5.421 4.407-9.828 9.828-9.828 5.421 0 9.828 4.407 9.828 9.828z"/>
              </svg>
              <span>WhatsApp Gastronomia & Coffee Break</span>
            </a>
          </div>
        </div>

        <!-- Card 2: Casa Fratello -->
        <div class="channel-card">
          <div class="channel-badge" style="background: var(--dourado-glow); color: var(--dourado); border: 1px solid var(--borda-dourada);">
            Espaço com Gastronomia Própria Inclusa
          </div>
          <h3 class="channel-title">Casa Fratello</h3>
          <p class="channel-description">
            O cenário perfeito em Cachoeirinha com serviço gastronômico exclusivo incluso. Não trabalhamos com locação isolada sem buffet: oferecemos a experiência completa com espaço nobre, mobiliário contemporâneo e buffet impecável no mesmo lugar.
          </p>

          <ul class="channel-features">
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>Salão nobre com ar-condicionado central de alta capacidade</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>Mobiliário completo incluso (mesas, cadeiras nobres e lounges)</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>Pista de dança integrada com estrutura de iluminação cênica</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>Suíte privativa para noivas e debutantes com conforto total</span>
            </li>
          </ul>

          <!-- Box Instagram Casa Fratello -->
          <div class="channel-social-box">
            <div class="social-profile-info">
              <div class="social-avatar">
                <div class="social-avatar-inner" style="color: var(--dourado);">🏛️</div>
              </div>
              <div>
                <div class="social-handle">@{{ espacoInsta }}</div>
                <div class="social-hint">Cenários, decorações e eventos no salão</div>
              </div>
            </div>
            <a :href="`https://instagram.com/${espacoInsta}`" target="_blank" rel="noopener noreferrer" class="btn btn-outline-terracota btn-sm">
              Ver Perfil
            </a>
          </div>

          <!-- Ação WhatsApp Casa Fratello -->
          <div class="channel-actions">
            <a :href="`https://wa.me/${espacoPhone}?text=Ol%C3%A1!%20Gostaria%20de%20agendar%20uma%20visita%20e%20consultar%20disponibilidade%20para%20evento%20completo%20na%20Casa%20Fratello.`" target="_blank" rel="noopener noreferrer" class="btn btn-primary" style="background: linear-gradient(135deg, #1f2530 0%, #12151b 100%); border: 1px solid var(--borda);">
              <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.969.587 1.961.954 3.011.954l.004-.001c3.181 0 5.767-2.586 5.768-5.766 0-3.18-2.587-5.766-5.769-5.766zm9.969 5.766c0 5.421-4.407 9.828-9.828 9.828-1.745 0-3.376-.457-4.793-1.253l-5.379 1.409 1.433-5.244c-.878-1.468-1.383-3.185-1.383-5.018 0-5.421 4.407-9.828 9.828-9.828 5.421 0 9.828 4.407 9.828 9.828z"/>
              </svg>
              <span>WhatsApp Casa Fratello (Espaço + Buffet)</span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  gastroPhone: { type: String, default: '5551999990001' },
  gastroInsta: { type: String, default: 'fratellogastronomia' },
  espacoPhone: { type: String, default: '5551999990002' },
  espacoInsta: { type: String, default: 'casafratello' }
})
</script>
