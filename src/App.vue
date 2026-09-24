<template>
  <div id="app" class="landing-page-root">
    <!-- Header Fixo -->
    <HeaderNav 
      :gastroPhone="contacts.gastroPhone" 
      :espacoPhone="contacts.espacoPhone" 
    />

    <main>
      <!-- Hero de Alto Impacto -->
      <HeroSection />

      <!-- Os 2 Nichos (Gastronomia & Salão) -->
      <DualChannels 
        :gastroPhone="contacts.gastroPhone"
        :gastroInsta="contacts.gastroInsta"
        :espacoPhone="contacts.espacoPhone"
        :espacoInsta="contacts.espacoInsta"
      />

      <!-- Seção Coffee Break Corporativo -->
      <CoffeeBreakSection 
        :gastroPhone="contacts.gastroPhone"
      />

      <!-- Simulador Interativo Monte seu Evento -->
      <BudgetSimulator 
        :gastroPhone="contacts.gastroPhone"
        :espacoPhone="contacts.espacoPhone"
      />

      <!-- Galeria Refinada -->
      <Gallery />

      <!-- Estrutura da Casa Fratello em Cachoeirinha -->
      <VenueHighlights 
        :espacoPhone="contacts.espacoPhone"
      />

      <!-- Depoimentos e Avaliações -->
      <Testimonials />

      <!-- Dúvidas Frequentes -->
      <FaqSection />
    </main>

    <!-- Rodapé Completo -->
    <FooterSection 
      :gastroPhone="contacts.gastroPhone"
      :gastroDisplay="contacts.gastroDisplay"
      :gastroInsta="contacts.gastroInsta"
      :espacoPhone="contacts.espacoPhone"
      :espacoDisplay="contacts.espacoDisplay"
      :espacoInsta="contacts.espacoInsta"
    />

    <!-- Widget Flutuante WhatsApp -->
    <FloatingWhatsApp 
      :gastroPhone="contacts.gastroPhone"
      :espacoPhone="contacts.espacoPhone"
    />
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import './styles/main.css'

import HeaderNav from './components/HeaderNav.vue'
import HeroSection from './components/HeroSection.vue'
import DualChannels from './components/DualChannels.vue'
import CoffeeBreakSection from './components/CoffeeBreakSection.vue'
import BudgetSimulator from './components/BudgetSimulator.vue'
import Gallery from './components/Gallery.vue'
import VenueHighlights from './components/VenueHighlights.vue'
import Testimonials from './components/Testimonials.vue'
import FaqSection from './components/FaqSection.vue'
import FooterSection from './components/FooterSection.vue'
import FloatingWhatsApp from './components/FloatingWhatsApp.vue'

// Contatos Oficiais editáveis
const contacts = reactive({
  gastroPhone: '5551999990001',
  gastroDisplay: '(51) 99999-0001',
  gastroInsta: 'fratellogastronomia',
  espacoPhone: '5551999990002',
  espacoDisplay: '(51) 99999-0002',
  espacoInsta: 'casafratello'
})
</script>

<style>
/* Estilos globais gerenciados em src/styles/main.css */
</style>
