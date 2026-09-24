<template>
  <section class="section" id="coffeebreak">
    <div class="container">
      <div style="text-align: center;">
        <div class="section-badge">Soluções Corporativas</div>
        <h2 class="section-title">Coffee Break Corporativo & <span class="highlight">Brunches de Alto Padrão</span></h2>
        <p class="section-subtitle">
          Eleve o nível de convenções, treinamentos, reuniões executivas e palestras com uma pausa gastronômica impecável e pontual, na sua empresa ou na Casa Fratello.
        </p>
      </div>

      <div class="venue-highlights-grid" style="grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));">
        <div class="venue-feature-card">
          <div class="venue-feature-icon">☕</div>
          <h3 class="venue-feature-title" style="font-size: 1.15rem;">Cafeteria & Bebidas</h3>
          <p class="venue-feature-text">Café especial em grãos moído na hora, seleção de chás finos, sucos integrais naturais da Serra e água aromatizada com frutas e ervas frescas.</p>
        </div>

        <div class="venue-feature-card">
          <div class="venue-feature-icon">🥐</div>
          <h3 class="venue-feature-title" style="font-size: 1.15rem;">Viennoiserie & Pâtisserie</h3>
          <p class="venue-feature-text">Croissants franceses folhados amanteigados, mini carolinas recheadas, bolos artesanais fatiados e mini brownies com flor de sal.</p>
        </div>

        <div class="venue-feature-card">
          <div class="venue-feature-icon">🥧</div>
          <h3 class="venue-feature-title" style="font-size: 1.15rem;">Salgados Finos Assados</h3>
          <p class="venue-feature-text">Mini quiches artesanais (alho-poró, Lorraine e quatro queijos), pães de queijo tradicionais quentinhos e mini empadas nobres.</p>
        </div>

        <div class="venue-feature-card">
          <div class="venue-feature-icon">🍇</div>
          <h3 class="venue-feature-title" style="font-size: 1.15rem;">Frutas & Bem-Estar</h3>
          <p class="venue-feature-text">Lâminas de frutas frescas da estação selecionadas, opções funcionais sem glúten/lactose sob demanda e apresentação requintada.</p>
        </div>
      </div>

      <div style="margin-top: 36px; text-align: center;">
        <a 
          :href="`https://wa.me/${gastroPhone}?text=Ol%C3%A1!%20Gostaria%20de%20um%20or%C3%A7amento%20para%20Coffee%20Break%20Corporativo%20com%20a%20Fratello.`" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="btn btn-whatsapp"
        >
          <svg width="20" height="20" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.711 2.598 2.664-.698c.969.587 1.961.954 3.011.954l.004-.001c3.181 0 5.767-2.586 5.768-5.766 0-3.18-2.587-5.766-5.769-5.766zm9.969 5.766c0 5.421-4.407 9.828-9.828 9.828-1.745 0-3.376-.457-4.793-1.253l-5.379 1.409 1.433-5.244c-.878-1.468-1.383-3.185-1.383-5.018 0-5.421 4.407-9.828 9.828-9.828 5.421 0 9.828 4.407 9.828 9.828z"/>
          </svg>
          <span>Solicitar Proposta de Coffee Break Corporativo</span>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
defineProps({
  gastroPhone: { type: String, default: '5551999990001' }
})
</script>
