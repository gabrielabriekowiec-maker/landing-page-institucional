# 🚀 Landing Page Institucional — Inovação e Performance

Landing page institucional moderna e responsiva desenvolvida com **HTML5** e **CSS3 puro**, sem dependência de JavaScript ou frameworks externos. O projeto explora semântica web, layout fluido e efeitos visuais avançados com gradientes e iluminação difusa (*glow*).

🔗 **Acesse o projeto online:** [landing-page-institucional.onrender.com](https://landing-page-institucional.onrender.com)

---

## 🎯 Funcionalidades e Destaques Técnicos

- **HTML5 Semântico:** Estrutura organizada com `<header>`, `<nav>`, `<main>` e `<section>` para melhor acessibilidade e leitura por mecanismos de busca (SEO).
- **Design System com Variáveis CSS:** Paleta de cores centralizada no `:root` para facilitar a manutenção do tema escuro (*dark mode*) e dos pontos de luz em gradiente radial.
- **Tipografia Fluida:** Uso da função `clamp()` para adaptar títulos e parágrafos proporcionalmente ao tamanho da tela sem quebras bruscas.
- **Microinterações e Efeito Glow:**
  - Texto de destaque com preenchimento em gradiente via `background-clip: text`.
  - Botões com sombra luminosa direcionada (`box-shadow` multi-camadas) acompanhando a direção do degradê.
  - Cards de planos com borda e fundo em degradê pastel ativados suavemente no `:hover` usando `background-clip: padding-box, border-box`.
- **Layout Responsivo:** Combinação de **Flexbox** e **CSS Grid** com media queries (`@media`) para adaptação entre desktop, tablet e smartphone.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**
- **CSS3** (Flexbox, CSS Grid, Custom Properties, Media Queries, Gradients)

---

## 📂 Estrutura de Arquivos

```text
├── index.html   # Estrutura semântica da landing page
├── style.css    # Estilização, variáveis de tema, efeitos de hover e responsividade
└── README.md    # Documentação do projeto
