<template>
  <section class="section" id="faq">
    <div class="container">
      <div style="text-align: center;">
        <div class="section-badge">Perguntas Frequentes</div>
        <h2 class="section-title">Tire Suas Dúvidas sobre <span class="highlight">Nossos Serviços</span></h2>
        <p class="section-subtitle">
          Respondemos com transparência às questões mais comuns sobre contratação, visitas e cardápios.
        </p>
      </div>

      <div class="faq-list">
        <div 
          v-for="(faq, index) in faqs" 
          :key="index"
          class="faq-item"
          :class="{ active: openIndex === index }"
        >
          <button class="faq-question-btn" @click="toggleFaq(index)">
            <span>{{ faq.q }}</span>
            <div class="faq-arrow">▼</div>
          </button>
          <div class="faq-answer">
            <p v-html="faq.a"></p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const openIndex = ref(0)

const faqs = [
  {
    q: 'É possível alugar apenas o salão da Casa Fratello sem o serviço de buffet?',
    a: '<strong>Não trabalhamos com locação isolada do espaço.</strong> A Casa Fratello atua exclusivamente com eventos integrados com a gastronomia própria da Fratello. Essa união garante sincronia perfeita entre a preparação na cozinha industrial e o serviço aos convidados, mantendo o mais rigoroso controle de qualidade, higiene, pontualidade e padrão visual.'
  },
  {
    q: 'A Fratello Gastronomia atende apenas na Casa Fratello ou também em outros locais?',
    a: 'Atendemos em ambos os formatos! Você pode realizar seu evento completo dentro do nosso salão de festas <strong>Casa Fratello em Cachoeirinha</strong>, ou contratar a <strong>Fratello Gastronomia</strong> para preparar e servir o buffet no local de sua preferência (sítios, condomínios, empresas ou outras casas de festas em Cachoeirinha, Porto Alegre e Região Metropolitana).'
  },
  {
    q: 'Vocês atendem Coffee Break corporativo no local da minha empresa?',
    a: 'Sim! Atendemos empresas com estrutura completa de Coffee Break, café da manhã executivo e brunches corporativos para reuniões, treinamentos e convenções em toda a Região Metropolitana, além de podermos sediar o evento na própria Casa Fratello.'
  },
  {
    q: 'Como funciona a degustação do menu antes do evento?',
    a: 'Após a definição da proposta inicial de cardápio, agendamos uma sessão exclusiva de degustação para os noivos ou anfitriões. Nela, vocês provam os pratos selecionados, ajustam temperos e decidem os detalhes finais da apresentação junto ao nosso Chef.'
  },
  {
    q: 'Qual a capacidade de público da Casa Fratello?',
    a: 'A Casa Fratello acomoda confortavelmente até 120 pessoas sentadas e 150 no formato híbrido, atendendo também celebrações intimistas a partir de 40 pessoas.'
  },
  {
    q: 'O mobiliário do salão já está incluído no aluguel do espaço?',
    a: 'Sim. A Casa Fratello dispõe de mesas, cadeiras, móveis, tapetes e lounge para compor diferentes formatos de evento. A distribuição e a quantidade do mobiliário são definidas conforme o número de convidados, a proposta de ambientação e o pacote contratado.'
  },
  {
    q: 'Cobram taxa de rolha caso eu queira levar minhas próprias bebidas?',
    a: 'Trabalhamos com flexibilidade e transparência. Podemos fornecer pacotes completos de chopp artesanal, espumantes e coquetelaria, ou negociar condições especiais com isenção ou taxa mínima para bebidas trazidas pelos anfitriões.'
  }
]

function toggleFaq(index) {
  openIndex.value = openIndex.value === index ? -1 : index
}
</script>
