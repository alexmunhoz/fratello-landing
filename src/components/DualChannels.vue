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

      <div class="dual-channels-grid" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 32px; align-items: stretch;">
        <!-- Card 1: Fratello Gastronomia -->
        <div class="channel-card" style="display: flex; flex-direction: column; height: 100%;">
          <div class="channel-badge">GASTRONOMIA PARA EVENTOS SOCIAIS E CORPORATIVOS</div>
          <h3 class="channel-title">Fratello Gastronomia</h3>
          <p class="channel-description">
            Levamos a experiência da Fratello ao local escolhido por você, com soluções gastronômicas personalizadas para eventos sociais e corporativos, feiras, congressos, formaturas, aniversários, casamentos e ativações de marca. Unimos gastronomia, apresentação e cuidado em cada detalhe para criar uma experiência alinhada ao perfil de cada evento.
          </p>

          <ul class="channel-features" style="flex-grow: 1; margin-bottom: 24px;">
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Welcome Coffee, Coffee Break, Brunch e mesas de antepastos</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Coquetéis, Finger Food, menus volantes e estações gastronômicas</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Buffets e jantares empratados</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon">✓</span>
              <span>Curadoria personalizada, degustação prévia, equipe treinada e operação completa</span>
            </li>
          </ul>

          <!-- Box Instagram Gastronomia -->
          <div class="channel-social-box" style="margin-top: auto; margin-bottom: 24px; min-height: 84px;">
            <div class="social-profile-info">
              <div class="social-avatar">
                <img src="/assets/img/instagram-gastronomia.jpg" :alt="`@${gastroInsta}`" class="social-avatar-img">
              </div>
              <div>
                <div class="social-handle">@{{ gastroInsta }}</div>
                <div class="social-hint">Eventos, gastronomia e bastidores da Fratello</div>
              </div>
            </div>
            <a :href="`https://instagram.com/${gastroInsta}`" target="_blank" rel="noopener noreferrer" class="btn btn-outline-terracota btn-sm" style="white-space: nowrap; flex-shrink: 0;">
              Ver Instagram
            </a>
          </div>

          <!-- Ação WhatsApp Gastronomia -->
          <div class="channel-actions">
            <a :href="`https://wa.me/${gastroPhone}?text=Ol%C3%A1!%20Gostaria%20de%20solicitar%20uma%20proposta%20com%20a%20Fratello%20Gastronomia.`" target="_blank" rel="noopener noreferrer" class="btn btn-whatsapp">
              <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.969.587 1.961.954 3.011.954l.004-.001c3.181 0 5.767-2.586 5.768-5.766 0-3.18-2.587-5.766-5.769-5.766zm9.969 5.766c0 5.421-4.407 9.828-9.828 9.828-1.745 0-3.376-.457-4.793-1.253l-5.379 1.409 1.433-5.244c-.878-1.468-1.383-3.185-1.383-5.018 0-5.421 4.407-9.828 9.828-9.828 5.421 0 9.828 4.407 9.828 9.828z"/>
              </svg>
              <span>Whatsapp Fratello Gastronomia</span>
            </a>
          </div>
        </div>

        <!-- Card 2: Casa Fratello -->
        <div class="channel-card" style="display: flex; flex-direction: column; height: 100%;">
          <div class="channel-badge" style="background: var(--dourado-glow); color: var(--dourado); border: 1px solid var(--borda-dourada);">
            EVENTOS COMPLETOS EM CACHOEIRINHA
          </div>
          <h3 class="channel-title">Casa Fratello</h3>
          <p class="channel-description">
            Mais do que um espaço, a Casa Fratello oferece uma experiência completa para casamentos, aniversários, 15 anos, formaturas e eventos corporativos. Reunimos ambiente, gastronomia própria, bebidas, atendimento e estrutura em um único lugar, para que você aproveite cada momento com tranquilidade.
          </p>

          <ul class="channel-features" style="flex-grow: 1; margin-bottom: 24px;">
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>Ambiente climatizado, acessível e versátil para até 150 convidados</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>Gastronomia própria, bebidas, recepcionista e equipe completa de atendimento</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>Mobiliário, louças, rouparia e decoração conforme o pacote escolhido</span>
            </li>
            <li class="channel-feature-item">
              <span class="channel-feature-icon" style="color: var(--dourado);">✓</span>
              <span>DJ, iluminação, pista de dança, lounge e espaço reservado para o anfitrião</span>
            </li>
          </ul>

          <!-- Box Instagram Casa Fratello -->
          <div class="channel-social-box" style="margin-top: auto; margin-bottom: 24px; min-height: 84px;">
            <div class="social-profile-info">
              <div class="social-avatar">
                <img src="/assets/img/instagram-eventos.jpg" :alt="`@${espacoInsta}`" class="social-avatar-img">
              </div>
              <div>
                <div class="social-handle">@{{ espacoInsta }}</div>
                <div class="social-hint">Eventos, ambientes e bastidores da Casa Fratello</div>
              </div>
            </div>
            <a :href="`https://instagram.com/${espacoInsta}`" target="_blank" rel="noopener noreferrer" class="btn btn-outline-terracota btn-sm" style="white-space: nowrap; flex-shrink: 0;">
              Ver Instagram
            </a>
          </div>

          <!-- Ação WhatsApp Casa Fratello -->
          <div class="channel-actions">
            <a :href="`https://wa.me/${espacoPhone}?text=Ol%C3%A1!%20Gostaria%20de%20agendar%20uma%20visita%20e%20consultar%20disponibilidade%20para%20evento%20completo%20na%20Casa%20Fratello.`" target="_blank" rel="noopener noreferrer" class="btn btn-primary" style="background: linear-gradient(135deg, #1f2530 0%, #12151b 100%); border: 1px solid var(--borda);">
              <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.969.587 1.961.954 3.011.954l.004-.001c3.181 0 5.767-2.586 5.768-5.766 0-3.18-2.587-5.766-5.769-5.766zm9.969 5.766c0 5.421-4.407 9.828-9.828 9.828-1.745 0-3.376-.457-4.793-1.253l-5.379 1.409 1.433-5.244c-.878-1.468-1.383-3.185-1.383-5.018 0-5.421 4.407-9.828 9.828-9.828 5.421 0 9.828 4.407 9.828 9.828z"/>
              </svg>
              <span>Whatsapp Casa Fratello</span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  gastroPhone: { type: String, default: '5551991314007' },
  gastroInsta: { type: String, default: 'fratello.gastronomia' },
  espacoPhone: { type: String, default: '5551991658385' },
  espacoInsta: { type: String, default: 'fratello.eventos' }
})
</script>
