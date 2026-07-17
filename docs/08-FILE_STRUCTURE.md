# ARQUIVO.EXE — Estrutura de Arquivos e Diretórios

**Versão:** 1.0.0  
**Status:** Planejamento  
**Última Atualização:** 2024

---

## 1. Visão Geral

### 1.1. Princípios de Organização

- **Clareza**: Nomes descritivos e autoexplicativos
- **Consistência**: Padrões seguidos em toda estrutura
- **Escalabilidade**: Crescer sem reorganização constante
- **Separação de Responsabilidades**: Cada diretório tem propósito único
- **Conteúdo Primeiro**: Estrutura serve ao conteúdo

### 1.2. Convenções de Nomenclatura

#### Diretórios
- lowercase com underscores ou kebab-case
- Singular quando apropriado
- Descritivo do conteúdo

#### Arquivos
- lowercase com hífens para espaços
- Extensão explícita
- Slugified URLs

```
✅ /content/artigos/historia-processador-8086.md
❌ /Content/Artigos/Historia_Processador_8086.md
❌ /artigos/historiaDoProcessador8086.md
```

---

## 2. Estrutura Completa

```
arquivo.exe/
│
├── 📁 .github/                    # Configurações GitHub
│   ├── workflows/                 # CI/CD pipelines
│   │   ├── build.yml
│   │   ├── deploy.yml
│   │   └── lint.yml
│   ├── ISSUE_TEMPLATE/           # Templates de issues
│   │   ├── bug_report.md
│   │   └── content_suggestion.md
│   └── PULL_REQUEST_TEMPLATE.md
│
├── 📁 .vscode/                    # Configurações do editor
│   ├── settings.json
│   └── extensions.json
│
├── 📁 docs/                       # Documentação do projeto
│   ├── 00-VISION.md
│   ├── 01-PRODUCT.md
│   ├── 02-BRAND.md
│   ├── 03-EDITORIAL_GUIDELINES.md
│   ├── 04-DESIGN_SYSTEM.md
│   ├── 05-SEO_STRATEGY.md
│   ├── 06-ADSENSE_POLICY.md
│   ├── 07-TECH_ARCHITECTURE.md
│   ├── 08-FILE_STRUCTURE.md       # Este documento
│   ├── 09-ROADMAP.md
│   ├── 10-QUALITY_ASSURANCE.md
│   └── 11-DECISIONS.md
│
├── 📁 src/                        # Código fonte
│   ├── 📁 content/                # Conteúdo em Markdown
│   │   ├── 📁 articles/           # Artigos principais
│   │   │   ├── hardware/
│   │   │   │   ├── processador-8086-arquitetura.md
│   │   │   │   ├── memoria-ram-evolucao.md
│   │   │   │   └── disco-rigido-historia.md
│   │   │   ├── software/
│   │   │   │   ├── sistema-operacional-msdos.md
│   │   │   │   └── linguagem-c-historia.md
│   │   │   ├── redes/
│   │   │   └── cultura/
│   │   │
│   │   ├── 📁 pages/              # Páginas estáticas
│   │   │   ├── sobre.md
│   │   │   ├── contato.md
│   │   │   ├── privacidade.md
│   │   │   ├── termos.md
│   │   │   └── monetizacao.md
│   │   │
│   │   ├── 📁 categories/         # Descrições de categorias
│   │   │   ├── hardware.md
│   │   │   ├── software.md
│   │   │   └── ...
│   │   │
│   │   └── 📁 authors/            # Perfis de autores
│   │       ├── nome-autor.md
│   │       └── ...
│   │
│   ├── 📁 layouts/                # Templates de layout
│   │   ├── base.njk               # Shell HTML base
│   │   ├── home.njk               # Homepage
│   │   ├── page.njk               # Página genérica
│   │   ├── article.njk            # Artigo
│   │   ├── category.njk           # Lista de categoria
│   │   ├── tag.njk                # Lista de tags
│   │   ├── author.njk             # Perfil de autor
│   │   ├── search.njk             # Página de busca
│   │   └── 404.njk                # Página de erro
│   │
│   ├── 📁 components/             # Componentes reutilizáveis
│   │   ├── header.njk
│   │   ├── footer.njk
│   │   ├── sidebar.njk
│   │   ├── nav-menu.njk
│   │   ├── article-card.njk
│   │   ├── article-list.njk
│   │   ├── pagination.njk
│   │   ├── search-form.njk
│   │   ├── theme-toggle.njk
│   │   ├── social-share.njk
│   │   ├── table-of-contents.njk
│   │   ├── author-bio.njk
│   │   └── related-articles.njk
│   │
│   ├── 📁 includes/               # Parciais menores
│   │   ├── head.njk               # Meta tags, CSS links
│   │   ├── scripts.njk            # JavaScript imports
│   │   ├── analytics.njk          # Tracking codes
│   │   ├── seo.njk                # Open Graph, Twitter Cards
│   │   ├── favicon.njk            # Links de favicon
│   │   └── comments.njk           # Sistema de comentários
│   │
│   ├── 📁 assets/                 # Assets estáticos
│   │   ├── 📁 css/                # Folhas de estilo
│   │   │   ├── main.css           # CSS principal
│   │   │   ├── variables.css      # Custom properties
│   │   │   ├── typography.css     # Estilos tipográficos
│   │   │   ├── layout.css         # Grid e layout
│   │   │   ├── components.css     # Componentes UI
│   │   │   ├── themes.css         # Temas claro/escuro
│   │   │   ├── print.css          # Estilos de impressão
│   │   │   └── critical.css       # Critical path CSS
│   │   │
│   │   ├── 📁 js/                 # JavaScript
│   │   │   ├── main.js            # Script principal
│   │   │   ├── search.js          # Funcionalidade de busca
│   │   │   ├── theme.js           # Toggle de tema
│   │   │   ├── navigation.js      # Menu mobile
│   │   │   ├── analytics.js       # Event tracking
│   │   │   └── utils/             # Utilitários
│   │   │       ├── debounce.js
│   │   │       └── helpers.js
│   │   │
│   │   ├── 📁 images/             # Imagens
│   │   │   ├── 📁 logo/           # Variações do logo
│   │   │   │   ├── logo-dark.svg
│   │   │   │   ├── logo-light.svg
│   │   │   │   └── favicon.ico
│   │   │   │
│   │   │   ├── 📁 icons/          # Ícones SVG
│   │   │   │   ├── menu.svg
│   │   │   │   ├── close.svg
│   │   │   │   ├── search.svg
│   │   │   │   ├── moon.svg
│   │   │   │   ├── sun.svg
│   │   │   │   └── social/
│   │   │   │       ├── twitter.svg
│   │   │   │       ├── github.svg
│   │   │   │       └── ...
│   │   │   │
│   │   │   ├── 📁 illustrations/  # Ilustrações custom
│   │   │   │
│   │   │   └── 📁 articles/       # Imagens específicas de artigos
│   │   │       ├── artigo-slug/
│   │   │       │   ├── featured.webp
│   │   │       │   ├── diagrama-1.png
│   │   │       │   └── foto-2.jpg
│   │   │       └── ...
│   │   │
│   │   └── 📁 fonts/              # Fontes locais (se necessário)
│   │       ├── ibm-plex-mono/
│   │       └── inter/
│   │
│   ├── 📁 data/                   # Dados estruturados
│   │   ├── site.json              # Metadados do site
│   │   ├── navigation.json        # Estrutura de navegação
│   │   ├── authors.json           # Lista de autores
│   │   ├── categories.json        # Definição de categorias
│   │   └── social.json            # Links sociais
│   │
│   ├── 📁 filters/                # Filtros customizados (Eleventy)
│   │   ├── date.js                # Formatação de datas
│   │   ├── markdown.js            # Filtros markdown
│   │   └── string.js              # Manipulação de strings
│   │
│   ├── 📁 plugins/                # Plugins customizados
│   │   └── ...
│   │
│   └── 📁 functions/              # Serverless functions (se necessário)
│       ├── search.js              # API de busca
│       └── newsletter.js          # Signup newsletter
│
├── 📁 public/                     # Assets copiados diretamente para build
│   ├── robots.txt
│   ├── sitemap.xml (gerado)
│   ├── ads.txt
│   ├── favicon.ico
│   └── .well-known/               # Verificações de domínio
│
├── 📁 dist/                       # Build output (gitignore)
│   ├── index.html
│   ├── articles/
│   ├── css/
│   ├── js/
│   └── images/
│
├── 📁 node_modules/               # Dependencies (gitignore)
│
├── 📁 tests/                      # Testes automatizados
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── .gitignore                     # Git ignore rules
├── .eslintrc.js                   # ESLint config
├── .stylelintrc.js                # Stylelint config
├── .prettierrc                    # Prettier config
├── netlify.toml                   # Netlify config
├── eleventy.config.js             # Eleventy config
├── package.json                   # Node dependencies
├── README.md                      # Documentação inicial
├── CONTRIBUTING.md                # Guia de contribuição
├── CHANGELOG.md                   # Histórico de versões
├── LICENSE                        # Licença do projeto
└── index.html                     # Root redirect ou fallback
```

---

## 3. Descrição Detalhada dos Diretórios

### 3.1. `/src/content/`

**Propósito**: Todo o conteúdo escrito em Markdown

#### Estrutura de Artigo

```markdown
---
title: "Título Completo do Artigo"
slug: "slug-url-amigavel"
date: 2024-01-15T10:00:00Z
modified: 2024-01-20T15:30:00Z
author: "nome-autor"
category: "hardware"
tags: ["processador", "intel", "x86", "historia"]
featured_image: "/images/articles/slug/featured.webp"
summary: "Resumo de 2-3 frases que captura a essência do artigo."
draft: false
priority: "high"
---

Conteúdo do artigo em Markdown...
```

#### Regras
- Um arquivo = um artigo
- Slug único em todo o site
- Categoria deve existir em `/content/categories/`
- Tags são criadas automaticamente se não existirem
- Draft=true não é publicado no build production

### 3.2. `/src/layouts/`

**Propósito**: Templates que definem estrutura HTML

#### Hierarquia de Layouts

```
base.njk (HTML shell, <head>, <body>)
    └── page.njk (header, footer, sidebar)
        ├── home.njk
        ├── article.njk
        ├── category.njk
        └── ...
```

### 3.3. `/src/components/`

**Propósito**: Blocos de UI reutilizáveis

#### Padrão de Componente

```njk
{# components/article-card.njk #}
<article class="article-card">
  <a href="{{ article.url }}">
    {% if article.featured_image %}
    <img src="{{ article.featured_image }}" alt="{{ article.title }}" loading="lazy">
    {% endif %}
    <h3>{{ article.title }}</h3>
    <p>{{ article.summary }}</p>
    <span class="meta">{{ article.date | formatDate }}</span>
  </a>
</article>
```

### 3.4. `/src/assets/`

**Propósito**: Assets processados pelo build

#### Processamento de Imagens

```
src/assets/images/articles/artigo/featured.webp
    ↓ (build process)
dist/images/articles/artigo/featured.webp
    - Otimizada
    - Com dimensões corretas
    - Com srcset se necessário
```

### 3.5. `/src/data/`

**Propósito**: Dados disponíveis globalmente nos templates

#### Exemplo: `site.json`

```json
{
  "name": "ARQUIVO.EXE",
  "url": "https://arquivo.exe",
  "language": "pt-BR",
  "description": "Memória Técnica Preservada",
  "author": {
    "name": "Equipe ARQUIVO.EXE",
    "email": "contato@arquivo.exe"
  },
  "social": {
    "twitter": "@arquivo_exe",
    "github": "arquivo-exe"
  }
}
```

---

## 4. Convenções Específicas

### 4.1. URLs e Slugs

| Conteúdo | URL Pattern | Exemplo |
|----------|-------------|---------|
| Artigo | `/artigos/{slug}/` | `/artigos/processador-8086/` |
| Categoria | `/categoria/{slug}/` | `/categoria/hardware/` |
| Tag | `/tag/{slug}/` | `/tag/intel/` |
| Autor | `/autor/{slug}/` | `/autor/joao-silva/` |
| Página | `/{slug}/` | `/sobre/` |

### 4.2. Datas e Timestamps

- Formato ISO 8601: `YYYY-MM-DDTHH:MM:SSZ`
- Timezone: UTC
- Display: Formatado para pt-BR no frontend

### 4.3. IDs e Classes CSS

- **BEM methodology**: `.block__element--modifier`
- **Prefixos por tipo**:
  - `c-` component
  - `o-` object
  - `u-` utility
  - `is-` state

```css
.c-article-card { }
.c-article-card__image { }
.c-article-card__image--featured { }
.is-active { }
.u-hidden { }
```

---

## 5. Git Organization

### 5.1. Branch Strategy

```
main (production-ready)
  └── develop (integration branch)
      ├── feature/nova-funcionalidade
      ├── fix/correcao-bug
      └── content/novo-artigo
```

### 5.2. Commit Convention

```
type(scope): subject

body (optional)

footer (optional)
```

**Types:**
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Documentação
- `content`: Novo conteúdo
- `style`: Formatação, sem mudança lógica
- `refactor`: Refatoração
- `test`: Testes
- `chore`: Manutenção

**Exemplos:**
```
content(artigos): adicionar artigo sobre processador 8086

feat(search): implementar busca fuzzy

fix(css): corrigir contraste em modo escuro
```

### 5.3. .gitignore

```gitignore
# Dependencies
node_modules/

# Build output
dist/
.public/

# Logs
*.log
npm-debug.log*

# Editor
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Environment
.env
.env.local

# Analytics (se local)
analytics-data/
```

---

## 6. Escalabilidade da Estrutura

### 6.1. Quando Adicionar Novas Categorias

1. Criar pasta em `/content/articles/{nova-categoria}/`
2. Criar descrição em `/content/categories/{nova-categoria}.md`
3. Adicionar entrada em `navigation.json`
4. Atualizar `categories.json` se necessário

### 6.2. Quando Adicionar Novos Tipos de Conteúdo

1. Criar layout em `/src/layouts/{tipo}.njk`
2. Definir front matter padrão
3. Criar rota correspondente
4. Documentar em DECISIONS.md

### 6.3. Limites Práticos

| Elemento | Limite Recomendado | Ação ao Exceder |
|----------|-------------------|-----------------|
| Artigos por categoria | 50 | Criar subcategorias |
| Tags por artigo | 5-10 | Revisar taxonomia |
| Components | 30 | Agrupar em subdirs |
| CSS files | 10 | Consolidar ou split |

---

## 7. Ferramentas de Desenvolvimento

### 7.1. Extensões VSCode Recomendadas

```json
{
  "recommendations": [
    "streetsidesoftware.code-spell-checker",
    "davidanson.vscode-markdownlint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "sissel.shopify-liquid"
  ]
}
```

### 7.2. Scripts npm

```json
{
  "scripts": {
    "dev": "eleventy --serve",
    "build": "eleventy",
    "build:prod": "NODE_ENV=production eleventy",
    "lint": "eslint src && stylelint src/assets/css",
    "format": "prettier --write \"src/**/*.{js,css,md,njk}\"",
    "test": "jest",
    "clean": "rm -rf dist"
  }
}
```

---

**Documento Aprovado Por:** Chief Software Architect & Technical Product Manager  
**Data de Criação:** 2024  
**Próxima Revisão:** Sprint 12 ou conforme necessidade

---

*Esta estrutura é projetada para crescer organicamente mantendo organização e clareza.*
