<template>
  <section class="section bg-alt" id="depoimentos">
    <div class="container">
      <div style="text-align: center;">
        <div class="section-badge">Depoimentos</div>
        <h2 class="section-title">Experiências que Contam a <span class="highlight">Nossa História</span></h2>
        <p class="section-subtitle">
          Conheça a experiência de clientes, empresas e parceiros que confiaram à Fratello a realização de seus eventos, dentro ou fora da Casa Fratello.
        </p>
      </div>

      <div class="testimonials-grid">
        <div class="testimonial-card" v-for="(item, i) in testimonials" :key="i">
          <div>
            <div class="testimonial-rating">★★★★★</div>
            <p class="testimonial-quote">"{{ item.quote }}"</p>
          </div>
          <div class="testimonial-author-box">
            <div class="testimonial-author-info">
              <h4>{{ item.name }}</h4>
              <p>{{ item.meta }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const testimonials = [
  {
    quote: 'Fizemos nosso casamento com a Fratello e foi a melhor escolha! Os convidados até hoje elogiam a comida, quentinha e saborosíssima. A Casa Fratello estava linda demais e o atendimento de toda a equipe nos deixou super tranquilos.',
    name: 'Camila & Rodrigo',
    meta: 'Casamento na Casa Fratello • 140 convidados'
  },
  {
    quote: 'A festa de 15 anos da nossa filha superou todas as expectativas. A pista de dança bombou a noite inteira, a suíte para troca de vestido foi fundamental e o buffet de finger foods foi um espetáculo. Recomendo de olhos fechados!',
    name: 'Mariana Silveira',
    meta: 'Festa de 15 Anos • 110 convidados'
  },
  {
    quote: 'Contratamos apenas a Fratello Gastronomia para levar o buffet até a sede campestre da nossa empresa em Porto Alegre. Pontualidade britânica, apresentação requintada e comida de restaurante estrelado.',
    name: 'Eduardo Becker',
    meta: 'Jantar Corporativo de Fim de Ano • 180 convidados'
  }
]
</script>
