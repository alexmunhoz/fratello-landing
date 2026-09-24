# Fratello Gastronomia & Casa Fratello — Landing Page

Landing page premium e de alta conversão desenvolvida sob medida para a **Fratello Gastronomia** e para o salão de festas **Casa Fratello** em Cachoeirinha - RS.

O projeto foi construído para eliminar totalmente a aparência genérica e fria ("pobre de IA"), trazendo direção de arte editorial de luxo, hierarquia tipográfica refinada, fotografia de alto padrão e soluções completas para os **dois nichos da empresa**.

---

## 🌟 Principais Diferenciais e Recursos

1. **Separação Clara dos 2 Nichos (Dual Channels)**:
   - **Fratello Gastronomia**: Focado em buffets, catering sob medida, ilhas de antepastos, finger food e jantares empratados (atendendo tanto na Casa Fratello quanto no local do cliente).
   - **Casa Fratello (Cachoeirinha)**: Focado no espaço físico próprio, salão climatizado, mobiliário incluso, pista com isolamento acústico e suíte de noiva/debutante.

2. **Canais Separados de WhatsApp & Instagram**:
   - Botões com mensagens personalizadas pré-configuradas para o WhatsApp de Gastronomia ou para a Casa Fratello.
   - Cards visuais dedicados para cada perfil do Instagram (`@fratellogastronomia` e `@casafratello`).
   - Widget flutuante no canto inferior direito com menu de escolha rápida.

3. **Simulador Interativo ("Monte seu Evento")**:
   - O visitante seleciona a modalidade (*Combo Completo*, *Apenas Gastronomia* ou *Apenas Salão*), o tipo de celebração (*Casamento, 15 Anos, Formatura, Corporativo*), a quantidade de convidados no slider (30 a 250) e o estilo de menu.
   - O resumo é gerado em tempo real e um botão abre o WhatsApp já com a mensagem perfeitamente preenchida, aumentando drasticamente a conversão de leads!

4. **Galeria Interativa com Lightbox & Filtros**:
   - Abas de filtro: *Todos os Momentos*, *Alta Gastronomia*, *Espaço Casa Fratello*, *Mesa Posta & Cenografia*.
   - Fotos reais e selecionadas em alta resolução (sem placeholders cinzas genéricos).
   - Modal Lightbox com ampliação em tela cheia e legendas.

5. **Design System & Paleta de Cores Oficial**:
   - Preservadas as variáveis exatas da marca:
     - Terracota: `#992D20`
     - Preto / Fundo Principal: `#050608`
     - Fundo Secundário: `#0E1014` / `#121418`
     - Borda sutil: `rgba(153, 45, 32, 0.3)`
     - Acentos dourados refinados: `#C9A86A`
   - Suporte completo a **Modo Escuro (Dark)** e **Modo Claro (Light)** com alternância suave e gravação da preferência no navegador (`localStorage`).

---

## 📁 Estrutura de Arquivos

```
fratello-landing/
├── index.html                   # Versão Standalone completa (pronta para abrir no navegador!)
├── README.md                    # Documentação e guia de uso
├── package.json                 # Configuração para projetos Vite / Vue 3
├── vite.config.js               # Configuração do Vite
└── src/
    ├── main.js                  # Entry point do Vue 3
    ├── App.vue                  # Componente raiz modular
    ├── styles/
    │   └── main.css             # Design System completo e variáveis CSS
    └── components/
        ├── HeaderNav.vue        # Cabeçalho com dropdown dual e alternador de tema
        ├── HeroSection.vue      # Hero com seletor de nicho e métricas
        ├── DualChannels.vue     # Apresentação dos 2 pilares, WhatsApps e Instagrams
        ├── BudgetSimulator.vue  # Simulador interativo "Monte seu Evento"
        ├── Gallery.vue          # Galeria com filtros e modal lightbox
        ├── VenueHighlights.vue  # Diferenciais e estrutura da Casa Fratello
        ├── Testimonials.vue     # Depoimentos e prova social
        ├── FaqSection.vue       # Perguntas frequentes em acordeão
        ├── FloatingWhatsApp.vue # Botão flutuante com escolha do canal
        └── FooterSection.vue    # Rodapé completo com endereços e canais
```

---

## 🚀 Como Visualizar Agora Mesmo

### Opção 1: Abrir diretamente no navegador (Zero dependências)
Basta clicar duas vezes no arquivo `index.html` ou abri-lo pelo seu navegador favorito (Chrome, Safari, Edge, Firefox).

Ou rodar um servidor HTTP nativo do Mac via terminal:
```bash
cd /Users/alexmunhoz/.gemini/antigravity/scratch/fratello-landing
python3 -m http.server 8000
```
E acessar no navegador: `http://localhost:8000`

### Opção 2: Em um projeto Vue 3 / Vite existente
Se você já possui um projeto Vue 3 com Node.js instalado no seu Mac:
```bash
cd /Users/alexmunhoz/.gemini/antigravity/scratch/fratello-landing
npm install
npm run dev
```

---

## ⚙️ Como Alterar os Telefones e Instagrams

No arquivo `index.html` (por volta da linha 395) ou em `src/App.vue`:
```javascript
const contacts = {
  gastroPhone: '5551999990001',      // Coloque o DDD + número do WhatsApp de Gastronomia
  gastroDisplay: '(51) 99999-0001',  // Formato exibido no rodapé
  gastroInsta: 'fratellogastronomia', // Usuário do Instagram de Gastronomia
  espacoPhone: '5551999990002',      // Coloque o DDD + número do WhatsApp da Casa Fratello
  espacoDisplay: '(51) 99999-0002',  // Formato exibido no rodapé
  espacoInsta: 'casafratello'        // Usuário do Instagram da Casa de Festas
};
```
Ao atualizar esses dados, todos os botões da página, links de WhatsApp, rodapé e simulador de orçamento passam a usar os números reais automaticamente!
