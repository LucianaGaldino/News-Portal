# Portal de Notícias - Tech News

Implementação de uma single-page layout para um portal de notícias de tecnologia, desenvolvida com foco em HTML semântico e arquitetura CSS modular e responsiva.

### 1. Visão Geral

O objetivo principal deste projeto foi criar uma aplicação web estática e funcional para um portal de notícias. O foco esteve na implementação visual precisa, na criação de uma base de código limpa, manutenível e escalável, utilizando as melhores práticas de desenvolvimento front-end.

Link do Projeto: https://newsportalluciana.netlify.app/

### 2. Funcionalidades Principais

- **Layout Responsivo:** A interface se adapta a diferentes viewports, de desktops a dispositivos móveis.
- **Grids de Conteúdo:** Utilização de CSS Grid para criar layouts complexos e assimétricos para a exibição de artigos.
- **Sistema de Componentes Reutilizáveis:** Componentes como `.content-tag`, `.news-card`, e `.section-header` foram criados para garantir consistência visual e reutilização de código.
- **Design System Centralizado:** Todas as definições de design (cores, tipografia, pesos de fonte) foram implementadas como Design Tokens através de variáveis CSS.
- **Interatividade:** Botões funcionais para menu e busca, implementados com CSS puro.

### 3. Arquitetura e Stack de Tecnologias

O projeto foi construído utilizando apenas tecnologias fundamentais da web, com ênfase em práticas modernas.

- **HTML5 Semântico:** A estrutura do documento foi construída com tags semânticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`) para otimizar a acessibilidade e o SEO.

- **CSS3 Moderno:**
  - **CSS Grid Layout:** Utilizado para a macro-estrutura da página, como o grid principal de notícias e o layout de duas colunas.
  - **Flexbox:** Empregado para o alinhamento de componentes em micro-layouts, como o cabeçalho principal, os cards e os cabeçalhos de seção.
  - **Custom Properties (Variáveis CSS):** Todo o style guide foi implementado como variáveis no seletor `:root`, permitindo a centralização e fácil manutenção dos Design Tokens do projeto.
  - **Animações e Transições:** Adicionadas para melhorar a experiência do usuário.

- **Arquitetura de Estilos:**
  - A estilização foi componentizada seguindo uma abordagem modular. Cada componente ou seção principal da interface possui seu próprio arquivo CSS, importado pelo `index.html`. Esta separação de preocupações torna o código mais limpo e fácil de manter.

### 4. Como Usar

1. Clone ou baixe o repositório.
2. Abra o arquivo `index.html` em um navegador web.
3. Navegue pelo portal de notícias.

### 5. Estrutura do Projeto

- `index.html`: Arquivo principal da página.
- `styles/`: Pasta contendo os arquivos CSS modulares.
  - `global.css`: Reset, variáveis e estilos globais.
  - `header.css`: Estilos do cabeçalho e barra de busca.
  - `nav.css`: Estilos da navegação.
  - `news-card.css`: Estilos dos cards de notícias.
  - `featured-news.css`: Estilos da seção de notícias em destaque.
  - `most-read.css`: Estilos da seção de mais lidas.
  - `article-section.css`: Estilos da seção de artigos.
- `assets/`: Imagens e ícones utilizados no projeto.

### 6. Autor
Luciana Galdino
Desenvolvido como um projeto pessoal para prática de desenvolvimento web.

---

# Tech News Portal (English Version)

Implementation of a single-page layout for a technology news portal, developed with a focus on semantic HTML and modular, responsive CSS architecture.

Link Project: https://newsportalluciana.netlify.app/

### 1. Overview

The main objective of this project was to create a static and functional web application for a news portal. The focus was on precise visual implementation, creating a clean, maintainable, and scalable codebase, using front-end development best practices.

### 2. Main Features

- **Responsive Layout:** The interface adapts to different viewports, from desktops to mobile devices.
- **Content Grids:** Use of CSS Grid to create complex and asymmetrical layouts for displaying articles.
- **Reusable Component System:** Components such as `.content-tag`, `.news-card`, and `.section-header` were created to ensure visual consistency and code reuse.
- **Centralized Design System:** All design definitions (colors, typography, font weights) were implemented as Design Tokens through CSS variables.
- **Interactivity:** Functional buttons for menu and search, implemented with pure CSS.

### 3. Architecture and Tech Stack

The project was built using only fundamental web technologies, with an emphasis on modern practices.

- **Semantic HTML5:** The document structure was built with semantic tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`) to optimize accessibility and SEO.

- **Modern CSS3:**
  - **CSS Grid Layout:** Used for the page's macro-structure, such as the main news grid and the two-column layout.
  - **Flexbox:** Employed for aligning components in micro-layouts, such as the main header, cards, and section headers.
  - **Custom Properties (CSS Variables):** The entire style guide was implemented as variables in the `:root` selector, allowing for centralized and easy maintenance of the project's Design Tokens.
  - **Animations and Transitions:** Added to enhance the user experience.

- **Style Architecture:**
  - Styling was componentized following a modular approach. Each component or main section of the interface has its own CSS file, imported by `index.html`. This separation of concerns makes the code cleaner and easier to maintain.

### 4. How to Use

1. Clone or download the repository.
2. Open the `index.html` file in a web browser.
3. Navigate through the news portal.

### 5. Project Structure

- `index.html`: Main page file.
- `styles/`: Folder containing modular CSS files.
  - `global.css`: Reset, variables, and global styles.
  - `header.css`: Header and search bar styles.
  - `nav.css`: Navigation styles.
  - `news-card.css`: News card styles.
  - `featured-news.css`: Featured news section styles.
  - `most-read.css`: Most read section styles.
  - `article-section.css`: Article section styles.
- `assets/`: Images and icons used in the project.

### 6. Author
Luciana Galdino
Developed as a personal project for web development practice.
