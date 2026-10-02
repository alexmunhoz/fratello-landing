<template>
  <footer class="site-footer">
    <div class="container">
      <div class="footer-grid">
        <!-- Coluna Marca -->
        <div class="footer-brand">
          <a href="#inicio" class="brand-link">
            <span class="brand-name">FRATELLO<span>.</span></span>
            <span class="brand-subtext">Gastronomia & Casa de Festas</span>
          </a>
          <p>
            Dedicados a transformar celebrações em memórias inesquecíveis através da alta gastronomia e da hospitalidade impecável em Cachoeirinha - RS.
          </p>
          <div style="margin-top: 18px; display: flex; gap: 12px;">
            <a :href="`https://instagram.com/${gastroInsta}`" target="_blank" rel="noopener noreferrer" style="color: var(--terracota); font-weight: 600; font-size: 0.85rem;">
              @{{ gastroInsta }}
            </a>
            <span style="color: var(--texto-mutado);">•</span>
            <a :href="`https://instagram.com/${espacoInsta}`" target="_blank" rel="noopener noreferrer" style="color: var(--dourado); font-weight: 600; font-size: 0.85rem;">
              @{{ espacoInsta }}
            </a>
          </div>
        </div>

        <!-- Coluna Gastronomia -->
        <div class="footer-col">
          <h4>Fratello Gastronomia</h4>
          <ul class="footer-links">
            <li><a href="#nichos">Welcome Coffee, Brunch & Antepastos</a></li>
            <li><a href="#nichos">Coquetéis & Finger Food</a></li>
            <li><a href="#nichos">Buffets & Jantares Empratados</a></li>
            <li><a href="#nichos">Curadoria & Degustação Prévia</a></li>
            <li><a :href="`https://wa.me/${gastroPhone}`" target="_blank">Falar com Fratello Gastronomia (WhatsApp)</a></li>
          </ul>
        </div>

        <!-- Coluna Casa Fratello -->
        <div class="footer-col">
          <h4>Casa Fratello</h4>
          <ul class="footer-links">
            <li><a href="#estrutura">Salão Nobre & Conforto</a></li>
            <li><a href="#galeria">Fotos dos Ambientes</a></li>
            <li><a href="#estrutura">Mobiliário Incluso & Pista</a></li>
            <li><a :href="`https://wa.me/${espacoPhone}`" target="_blank">Agendar Visita ao Salão</a></li>
            <li><a href="#faq">Dúvidas Frequentes</a></li>
          </ul>
        </div>

        <!-- Coluna Contatos & Localização -->
        <div class="footer-col">
          <h4>Atendimento & Local</h4>
          <div class="footer-contact-list">
            <div class="footer-contact-item">
              <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
              </svg>
              <span>Cachoeirinha, RS - Brasil<br><small style="color: var(--texto-mutado);">Região Metropolitana de Porto Alegre</small></span>
            </div>
            <div class="footer-contact-item">
              <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
              </svg>
              <span><strong>Gastronomia:</strong> {{ gastroDisplay }}<br><strong>Casa Fratello:</strong> {{ espacoDisplay }}</span>
            </div>
            <div class="footer-contact-item">
              <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
              <span>Atendimento com visitação pré-agendada</span>
            </div>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <div>
          © 2024 - 2026 Casa Fratello Gastronomia para Eventos e Serviços Ltda. Todos os direitos reservados.
        </div>
        <div>
          Feito com excelência para momentos únicos em Cachoeirinha - RS.
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
defineProps({
  gastroPhone: { type: String, default: '5551991314007' },
  gastroDisplay: { type: String, default: '(51) 99131-4007' },
  gastroInsta: { type: String, default: 'fratello.gastronomia' },
  espacoPhone: { type: String, default: '5551991658385' },
  espacoDisplay: { type: String, default: '(51) 99165-8385' },
  espacoInsta: { type: String, default: 'fratello.eventos' }
})
</script>
