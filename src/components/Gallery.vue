<template>
  <section id="galeria" class="section bg-alt">
    <div class="container">
      <div class="section-header-center">
        <div class="section-badge">Portfólio Visual</div>
        <h2 class="section-title">Galeria de Experiências & <span class="highlight">Ambientes</span></h2>
        <p class="section-subtitle">
          Inspire-se com os pratos criados pelo nosso Chef, nossos coffee breaks corporativos e com a ambientação sofisticada da Casa Fratello em Cachoeirinha.
        </p>
      </div>

      <!-- Filtros da Galeria -->
      <div class="gallery-filters">
        <button 
          v-for="filter in filters" 
          :key="filter.id"
          :class="['filter-btn', { active: currentFilter === filter.id }]"
          @click="currentFilter = filter.id"
        >
          {{ filter.label }}
        </button>
      </div>
      
      <!-- Grid de Fotos com Transição -->
      <div class="gallery-grid">
        <div 
          v-for="(item, index) in filteredItems" 
          :key="index" 
          class="gallery-card"
          @click="openLightbox(item)"
        >
          <img :src="item.src" :alt="item.alt" loading="lazy">
          <div class="gallery-overlay">
            <span class="gallery-tag-pill" :style="item.category === 'espaco' ? 'background: var(--dourado);' : ''">
              {{ item.tag }}
            </span>
            <h4 class="gallery-item-title">{{ item.title }}</h4>
            <p class="gallery-item-desc">{{ item.desc }}</p>
          </div>
        </div>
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
            <span class="gallery-tag-pill">{{ activeLightboxItem.tag }}</span>
            <p style="color: #ccc; font-size: 0.88rem; margin-top: 6px;">{{ activeLightboxItem.desc }}</p>
          </div>
        </div>
      </div>
    </Teleport>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const currentFilter = ref('all')
const activeLightboxItem = ref(null)

const filters = [
  { id: 'all', label: 'Todos os Momentos' },
  { id: 'gastronomia', label: 'Alta Gastronomia' },
  { id: 'coffeebreak', label: 'Coffee Break Corporativo' },
  { id: 'espaco', label: 'Espaço Casa Fratello' },
  { id: 'cenografia', label: 'Mesa Posta & Detalhes' }
]

const items = [
  { 
    category: 'gastronomia', 
    tag: 'Gastronomia',
    title: 'Ilha de Antepastos Gourmet',
    desc: 'Queijos nobres, charcutaria artesanal e pães de fermentação natural.',
    src: 'https://images.unsplash.com/photo-1555244162-803834f70033?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1555244162-803834f70033?auto=format&fit=crop&w=1400&q=80',
    alt: 'Ilha de antepastos e finger food para casamentos' 
  },
  { 
    category: 'coffeebreak', 
    tag: 'Coffee Break',
    title: 'Coffee Break Corporativo',
    desc: 'Croissants folhados, mini quiches assadas, cafeteria premium e frutas.',
    src: 'https://images.unsplash.com/photo-1517256064527-09c73fc73e38?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1517256064527-09c73fc73e38?auto=format&fit=crop&w=1400&q=80',
    alt: 'Coffee break corporativo executivo' 
  },
  { 
    category: 'espaco', 
    tag: 'Casa Fratello',
    title: 'Salão Nobre Climatizado',
    desc: 'Arquitetura acolhedora em Cachoeirinha com mobiliário sofisticado incluso.',
    src: 'https://images.unsplash.com/photo-1519167758481-83f550bb49b3?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1519167758481-83f550bb49b3?auto=format&fit=crop&w=1400&q=80',
    alt: 'Salão de festas Casa Fratello' 
  },
  { 
    category: 'gastronomia', 
    tag: 'Gastronomia',
    title: 'Jantar Empratado Autoral',
    desc: 'Carnes nobres em redução de vinho tinto e purê trufado pelo Chef.',
    src: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=1400&q=80',
    alt: 'Prato principal refinado empratado' 
  },
  { 
    category: 'cenografia', 
    tag: 'Cenografia',
    title: 'Mesa Posta Imperial',
    desc: 'Harmonia entre cristais, arranjos orgânicos e iluminação à luz de velas.',
    src: 'https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&w=1400&q=80',
    alt: 'Mesa posta casamento Casa Fratello' 
  },
  { 
    category: 'espaco', 
    tag: 'Casa Fratello',
    title: 'Pista de Dança & Balada',
    desc: 'Isolamento acústico e espaço perfeito para o ápice da celebração.',
    src: 'https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?auto=format&fit=crop&w=1400&q=80',
    alt: 'Pista de dança com iluminação cênica' 
  },
  { 
    category: 'gastronomia', 
    tag: 'Gastronomia',
    title: 'Coquetelaria Fina',
    desc: 'Drinks clássicos e autorais preparados por bartenders especializados.',
    src: 'https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=800&q=80',
    fullSrc: 'https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=1400&q=80',
    alt: 'Bar de drinks e coquetéis para eventos' 
  }
]

const filteredItems = computed(() => {
  if (currentFilter.value === 'all') return items
  return items.filter(item => item.category === currentFilter.value)
})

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
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 40px;
}

.filter-btn {
  background: var(--card-fundo);
  border: 1px solid var(--borda-suave);
  color: var(--texto-suave);
  padding: 10px 24px;
  cursor: pointer;
  border-radius: var(--raio-pill);
  font-size: 0.9rem;
  font-weight: 600;
  transition: var(--transicao-suave);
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

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.gallery-card {
  position: relative;
  border-radius: var(--raio-md);
  overflow: hidden;
  height: 320px;
  background-color: var(--card-fundo);
  border: 1px solid var(--borda-suave);
  cursor: pointer;
  transition: var(--transicao-suave);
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

@media (max-width: 1024px) {
  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .gallery-grid {
    grid-template-columns: 1fr;
  }
}
</style>
