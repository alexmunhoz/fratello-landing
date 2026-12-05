<template>
  <section id="galeria" class="section bg-alt">
    <div class="container">
      <div class="section-header-center">
        <div class="section-badge">Portfólio Visual</div>
        <h2 class="section-title">Galeria de <span class="highlight">Experiências</span></h2>
        <p class="section-subtitle">
          Conheça um pouco da gastronomia, dos eventos e dos ambientes que traduzem o cuidado e a identidade da Fratello.
        </p>
      </div>

      <!-- Filtros da Galeria (Conforme Especificação Pág. 6) -->
      <div class="gallery-filters">
        <button 
          v-for="filter in filters" 
          :key="filter.id"
          :class="['filter-btn', { active: currentFilter === filter.id }]"
          @click="setFilter(filter.id)"
        >
          {{ filter.label }}
        </button>
      </div>
      
      <!-- Carrossel de Fotos em Linha Única -->
      <div class="gallery-carousel-wrapper">
        <button class="carousel-nav-btn prev" id="galleryPrevBtn" @click="slide(-1)" aria-label="Foto anterior">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="15 18 9 12 15 6"></polyline>
          </svg>
        </button>

        <div class="gallery-carousel-track" ref="trackRef">
          <div 
            v-for="(item, index) in filteredItems" 
            :key="index" 
            class="gallery-card"
            @click="openLightbox(item)"
          >
            <img :src="item.src" :alt="item.alt" loading="lazy">
            <div class="gallery-overlay">
              <span class="gallery-tag-pill" :style="item.category === 'casafratello' ? 'background: var(--dourado);' : 'background: var(--terracota);'">
                {{ item.tag }}
              </span>
              <h4 class="gallery-item-title">{{ item.title }}</h4>
              <p class="gallery-item-desc">{{ item.desc }}</p>
            </div>
          </div>
        </div>

        <button class="carousel-nav-btn next" id="galleryNextBtn" @click="slide(1)" aria-label="Próxima foto">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="9 18 15 12 9 6"></polyline>
          </svg>
        </button>
      </div>

      <div class="carousel-footer-hint">
        <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4"/>
        </svg>
        <span>Arraste para os lados ou use as setas para navegar pelas fotos</span>
      </div>
    </div>

    <!-- Lightbox Modal -->
    <Teleport to="body">
      <div v-if="activeLightboxItem" class="lightbox-modal active" @click.self="closeLightbox">
        <div class="lightbox-content">
          <button class="lightbox-close-btn" @click="closeLightbox">&times;</button>
          <img :src="activeLightboxItem.fullSrc || activeLightboxItem.src" :alt="activeLightboxItem.alt">
          <div class="lightbox-caption">
            <h4 style="font-size: 1.3rem; margin-bottom: 6px;">{{ activeLightboxItem.title }}</h4>
            <span class="gallery-tag-pill" :style="activeLightboxItem.category === 'casafratello' ? 'background: var(--dourado);' : 'background: var(--terracota);'">{{ activeLightboxItem.tag }}</span>
            <p style="color: #ccc; font-size: 0.88rem; margin-top: 6px;">{{ activeLightboxItem.desc }}</p>
          </div>
        </div>
      </div>
    </Teleport>
  </section>
</template>

<script setup>
import { ref, computed, nextTick } from 'vue'

const currentFilter = ref('all')
const activeLightboxItem = ref(null)
const trackRef = ref(null)

const filters = [
  { id: 'all', label: 'Todos' },
  { id: 'coffeebreak', label: 'Welcome Coffee & Coffee Break' },
  { id: 'brunch', label: 'Brunch & Mesas Gourmet' },
  { id: 'refeicoes', label: 'Almoços, Jantares & Coquetéis' },
  { id: 'feiras', label: 'Feiras, Congressos & Stands' },
  { id: 'casafratello', label: 'Casa Fratello' }
]

const items = [
  { 
    category: 'coffeebreak', 
    tag: 'Welcome Coffee & Coffee Break',
    title: 'Coffee Break Corporativo & Pâtisserie',
    desc: 'Croissants folhados, mini quiches assadas, cafeteria premium e frutas selecionadas.',
    src: 'https://images.unsplash.com/photo-1517256064527-09c73fc73e38?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1517256064527-09c73fc73e38?auto=format&fit=crop&w=1400&q=80',
    alt: 'Coffee break corporativo executivo com cafeteria premium' 
  },
  { 
    category: 'coffeebreak', 
    tag: 'Welcome Coffee & Coffee Break',
    title: 'Estação de Pães & Cafeteria Gourmet',
    desc: 'Pães artesanais, folhados quentinhos e cafeteria contínua para pausas e reuniões executivas.',
    src: 'https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=1400&q=80',
    alt: 'Estação de pães artesanais e coffee break' 
  },
  { 
    category: 'brunch', 
    tag: 'Brunch & Mesas Gourmet',
    title: 'Ilha de Antepastos Gourmet',
    desc: 'Queijos nobres, charcutaria artesanal, frutas frescas e pães de fermentação natural.',
    src: 'https://images.unsplash.com/photo-1555244162-803834f70033?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1555244162-803834f70033?auto=format&fit=crop&w=1400&q=80',
    alt: 'Ilha de antepastos e finger food para casamentos e eventos' 
  },
  { 
    category: 'brunch', 
    tag: 'Brunch & Mesas Gourmet',
    title: 'Mesa Gourmet & Brunch Especial',
    desc: 'Apresentação elegante e acolhedora com itens doces e salgados para celebrações diurnas.',
    src: 'https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=1400&q=80',
    alt: 'Mesa de brunch sofisticada' 
  },
  { 
    category: 'refeicoes', 
    tag: 'Almoços & Jantares',
    title: 'Jantar Empratado Autoral',
    desc: 'Carnes nobres em redução de vinho tinto e purê trufado com assinatura do Chef.',
    src: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=1400&q=80',
    alt: 'Prato principal refinado empratado' 
  },
  { 
    category: 'refeicoes', 
    tag: 'Coquetéis',
    title: 'Coquetelaria Fina & Bar de Drinks',
    desc: 'Drinks clássicos e autorais preparados ao vivo por equipe de bartenders especializados.',
    src: 'https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=1400&q=80',
    alt: 'Bar de drinks e coquetéis para eventos' 
  },
  { 
    category: 'refeicoes', 
    tag: 'Coquetéis & Finger Food',
    title: 'Serviço Volante & Finger Foods',
    desc: 'Canapés sofisticados e empratamentos volantes com alto padrão estético para recepções dinâmicas.',
    src: 'https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=1400&q=80',
    alt: 'Serviço de canapés volantes e finger foods' 
  },
  { 
    category: 'feiras', 
    tag: 'Feiras, Congressos & Stands',
    title: 'Catering para Stands & Feiras',
    desc: 'Soluções completas de A&B e atendimento VIP com pontualidade para feiras e exposições.',
    src: 'https://images.unsplash.com/photo-1511578314322-379afb476865?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1511578314322-379afb476865?auto=format&fit=crop&w=1400&q=80',
    alt: 'Catering corporativo para feiras de negócios e exposições' 
  },
  { 
    category: 'feiras', 
    tag: 'Feiras, Congressos & Stands',
    title: 'Estações de Café para Congressos',
    desc: 'Operação contínua de café gourmet e snacks funcionais para conferências e seminários.',
    src: 'https://images.unsplash.com/photo-1475721027785-f74eccf877e2?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1475721027785-f74eccf877e2?auto=format&fit=crop&w=1400&q=80',
    alt: 'Estação de cafeteria e atendimento para congressos' 
  },
  { 
    category: 'casafratello', 
    tag: 'Casa Fratello',
    title: 'Salão Nobre Climatizado Casa Fratello',
    desc: 'Estrutura acolhedora em Cachoeirinha com mobiliário sofisticado incluso e acústica de ponta.',
    src: 'https://images.unsplash.com/photo-1519167758481-83f550bb49b3?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1519167758481-83f550bb49b3?auto=format&fit=crop&w=1400&q=80',
    alt: 'Salão de festas Casa Fratello em Cachoeirinha' 
  },
  { 
    category: 'casafratello', 
    tag: 'Casa Fratello',
    title: 'Mesa Posta Imperial & Cenografia',
    desc: 'Harmonia entre louçaria fina, arranjos florais, muro inglês e iluminação à luz de velas.',
    src: 'https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&w=1400&q=80',
    alt: 'Mesa posta decorada com cristais e arranjos florais' 
  },
  { 
    category: 'casafratello', 
    tag: 'Casa Fratello',
    title: 'Pista de Dança & Iluminação Cênica',
    desc: 'Estrutura acústica com DJ, sonorização e PAR LEDs integrados para o ápice da comemoração.',
    src: 'https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?auto=format&fit=crop&w=1400&q=80',
    alt: 'Pista de dança com efeitos visuais e iluminação profissional' 
  },
  { 
    category: 'casafratello', 
    tag: 'Casa Fratello',
    title: 'Lounge Sofisticado & Convivência',
    desc: 'Bistrôs, sofás modernos e tapetes planejados para proporcionar aconchego aos seus convidados.',
    src: 'https://images.unsplash.com/photo-1464366400600-7168b8af9bc3?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1464366400600-7168b8af9bc3?auto=format&fit=crop&w=1400&q=80',
    alt: 'Lounge moderno com bistrôs e sofás aconchegantes' 
  }
]

const filteredItems = computed(() => {
  if (currentFilter.value === 'all') return items
  return items.filter(item => item.category === currentFilter.value)
})

function setFilter(id) {
  currentFilter.value = id
  nextTick(() => {
    if (trackRef.value) {
      trackRef.value.scrollTo({ left: 0, behavior: 'smooth' })
    }
  })
}

function slide(direction) {
  if (!trackRef.value) return
  const card = trackRef.value.querySelector('.gallery-card')
  const cardWidth = card ? card.offsetWidth + 22 : 320
  trackRef.value.scrollBy({ left: direction * cardWidth, behavior: 'smooth' })
}

function openLightbox(item) {
  activeLightboxItem.value = item
  document.body.style.overflow = 'hidden'
}

function closeLightbox() {
  activeLightboxItem.value = null
  document.body.style.overflow = ''
}
</script>

<style scoped>
.section-header-center {
  text-align: center;
}

.gallery-filters {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: nowrap;
  gap: 8px;
  margin-bottom: 36px;
  overflow-x: auto;
  scrollbar-width: none;
  -webkit-overflow-scrolling: touch;
}

.gallery-filters::-webkit-scrollbar {
  display: none;
}

.filter-btn {
  background: var(--card-fundo);
  border: 1px solid var(--borda-suave);
  color: var(--texto-suave);
  padding: 9px 14px;
  cursor: pointer;
  border-radius: var(--raio-pill);
  font-size: 0.79rem;
  font-weight: 600;
  white-space: nowrap;
  flex-shrink: 0;
  transition: var(--transicao-suave);
}

@media (max-width: 1180px) {
  .gallery-filters {
    gap: 6px;
  }
  .filter-btn {
    padding: 8px 11px;
    font-size: 0.74rem;
  }
}

@media (max-width: 920px) {
  .gallery-filters {
    justify-content: flex-start;
    padding-bottom: 4px;
  }
}

.filter-btn:hover {
  border-color: var(--terracota);
  color: var(--texto);
}

.filter-btn.active {
  background: var(--terracota);
  color: #FFFFFF;
  border-color: var(--terracota);
  box-shadow: 0 4px 16px -2px var(--terracota-glow);
}

.gallery-carousel-wrapper {
  position: relative;
  width: 100%;
  display: flex;
  align-items: center;
}

.gallery-carousel-track {
  display: flex;
  flex-direction: row;
  gap: 22px;
  overflow-x: auto;
  scroll-behavior: smooth;
  scroll-snap-type: x mandatory;
  padding: 14px 6px 20px 6px;
  width: 100%;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}

.gallery-carousel-track::-webkit-scrollbar {
  display: none;
}

.gallery-card {
  position: relative;
  flex: 0 0 calc((100% - 44px) / 3);
  min-width: 290px;
  height: 380px;
  border-radius: var(--raio-md);
  overflow: hidden;
  background-color: var(--card-fundo);
  border: 1px solid var(--borda-suave);
  cursor: pointer;
  scroll-snap-align: start;
  transition: var(--transicao-suave);
}

@media (max-width: 1024px) {
  .gallery-card {
    flex: 0 0 calc((100% - 22px) / 2);
    min-width: 270px;
    height: 340px;
  }
}

@media (max-width: 640px) {
  .gallery-card {
    flex: 0 0 85%;
    min-width: 250px;
    height: 320px;
  }
}

.gallery-card:hover {
  transform: translateY(-5px);
  border-color: var(--terracota);
  box-shadow: var(--sombra-card);
}

.gallery-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.gallery-card:hover img {
  transform: scale(1.08);
}

.gallery-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(5,6,8,0) 40%, rgba(5,6,8,0.88) 100%);
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 24px;
  opacity: 0.95;
  transition: var(--transicao-suave);
}

.gallery-tag-pill {
  align-self: flex-start;
  background: var(--terracota);
  color: #FFFFFF;
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  padding: 3px 10px;
  border-radius: var(--raio-pill);
  margin-bottom: 8px;
}

.gallery-item-title {
  color: #FFFFFF;
  font-family: var(--fonte-titulo);
  font-size: 1.4rem;
  line-height: 1.2;
}

.gallery-item-desc {
  color: #DDDDDD;
  font-size: 0.8rem;
  margin-top: 4px;
}

.carousel-nav-btn {
  position: absolute;
  top: calc(50% - 10px);
  transform: translateY(-50%);
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--card-fundo);
  border: 1.5px solid var(--borda);
  color: var(--texto);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.4);
  transition: var(--transicao-suave);
}

.carousel-nav-btn:hover {
  background: var(--terracota);
  color: #FFFFFF;
  border-color: var(--terracota);
  transform: translateY(-50%) scale(1.1);
}

.carousel-nav-btn.prev {
  left: -22px;
}

.carousel-nav-btn.next {
  right: -22px;
}

@media (max-width: 768px) {
  .carousel-nav-btn.prev {
    left: -8px;
    width: 40px;
    height: 40px;
  }
  .carousel-nav-btn.next {
    right: -8px;
    width: 40px;
    height: 40px;
  }
}

.carousel-footer-hint {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  margin-top: 14px;
  color: var(--texto-mutado);
  font-size: 0.84rem;
}
</style>
