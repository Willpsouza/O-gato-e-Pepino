# ARQUIVO.EXE — Registro de Decisões (Architecture Decision Records)

**Versão:** 1.0.0  
**Status:** Planejamento  
**Última Atualização:** 2024

---

## 1. Propósito deste Documento

Este documento registra todas as decisões arquiteturais e estratégicas significativas tomadas durante o desenvolvimento do ARQUIVO.EXE. Cada decisão é documentada com contexto, alternativas consideradas, e justificativa da escolha final.

### 1.1. O que é um ADR?

**Architecture Decision Record (ADR)** é um registro de:
- Uma decisão significativa
- O contexto em que foi tomada
- Alternativas consideradas
- Consequências da decisão

### 1.2. Por que Importa?

- **Memória Institucional**: Novos membros entendem o "porquê"
- **Transparência**: Stakeholders veem racional por trás de escolhas
- **Revisibilidade**: Decisões podem ser revisitadas com contexto
- **Accountability**: Decisões são atribuídas e datadas

---

## 2. Template de ADR

Cada decisão segue este formato:

```markdown
## ADR-XXX: [Título Curto e Descritivo]

**Data:** YYYY-MM-DD  
**Status:** [Proposto | Aceito | Rejeitado | Deprecated | Superseded]  
**Decisor:** [Nome/Papel]  

### Contexto

[Descrever o problema/oportunidade, contexto técnico, restrições, 
forças atuantes]

### Decisão

[A decisão tomada, claramente declarada]

### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| Opção A | ... | ... | ... |
| Opção B | ... | ... | ... |

### Consequências

#### Positivas
- [O que ganhamos com esta decisão]

#### Negativas
- [Trade-offs aceitos]

#### Neutras
- [Compromissos a serem gerenciados]

### Compliance

- [ ] Documentação atualizada
- [ ] Equipe comunicada
- [ ] Implementação planejada

### Links Relacionados

- [Links para issues, PRs, docs relacionados]

### Notas de Revisão

[Se aplicável: quando e por que esta decisão foi revisada]
```

---

## 3. Decisões Registradas

### ADR-001: Escolha do Static Site Generator

**Data:** 2024-01-15  
**Status:** Aceito  
**Decisor:** Chief Software Architect

#### Contexto

Precisamos de uma solução para gerar o site estático do ARQUIVO.EXE. Requisitos:
- Performance excelente (Lighthouse > 90)
- Simplicidade de manutenção
- Curva de aprendizado suave
- Ecossistema ativo
- Suporte a Markdown nativo

#### Decisão

Utilizar **Eleventy (11ty)** como Static Site Generator principal.

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **Eleventy** | Simples, flexível, rápido, JS-based | Menos opinionated | **ESCOLHIDO** |
| Hugo | Extremamente rápido, Go-based | Curva de aprendizado Go, menos flexível | Complexidade desnecessária |
| Next.js (SSG) | React ecosystem, popular | Overkill para site estático, bundle size | Peso desnecessário |
| Astro | Moderno, component islands | Projeto muito novo, ecossistema menor | Risco de maturidade |
| Gatsby | React, plugins | Build lento, complexo | Performance de build |

#### Consequências

**Positivas:**
- Build rápido (< 5s para centenas de páginas)
- Templates simples (Nunjucks, Liquid)
- Zero JavaScript runtime por default
- Comunidade ativa e documentação sólida

**Negativas:**
- Menos convenções que frameworks opinionated
- Requer mais decisões de arquitetura da equipe

**Neutras:**
- Precisaremos criar nossa própria estrutura de componentes

#### Links Relacionados

- [Documentação Eleventy](https://www.11ty.dev/docs/)
- Issue #001: Setup inicial do projeto

---

### ADR-002: Estrutura de Conteúdo em Markdown

**Data:** 2024-01-15  
**Status:** Aceito  
**Decisor:** Chief Software Architect & Technical Product Manager

#### Contexto

Como armazenar e estruturar o conteúdo editorial do site?

Requisitos:
- Versionável no Git
- Legível por humanos
- Fácil de escrever
- Suporte a metadados ricos
- Portável entre sistemas

#### Decisão

Armazenar todo conteúdo em **arquivos Markdown com Front Matter YAML**, organizados por categoria em diretórios.

#### Estrutura Definida

```
src/content/
├── articles/
│   ├── hardware/
│   │   └── artigo-slug.md
│   ├── software/
│   └── ...
├── pages/
├── categories/
└── authors/
```

#### Front Matter Padrão

```yaml
---
title: "Título"
slug: "url-slug"
date: 2024-01-15
modified: 2024-01-20
author: "nome-autor"
category: "hardware"
tags: ["tag1", "tag2"]
summary: "Resumo"
draft: false
---
```

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **Markdown + Front Matter** | Simples, universal, versionável | Sem validação schema | **ESCOLHIDO** |
| CMS Headless (Contentful) | UI amigável, workflow | Custo, vendor lock-in, overkill | Complexidade/custo |
| Banco de Dados | Queries poderosas | Não versionável, requer backend | Contra princípios do projeto |
| JSON/XML | Estruturado | Não legível para escrita longa | UX ruim para autores |

#### Consequências

**Positivas:**
- Conteúdo versionado no Git
- Review via Pull Request
- Portabilidade total
- Sem dependência de serviços externos

**Negativas:**
- Sem preview visual antes do build
- Validação de schema manual/custom
- Autores precisam conhecer Git/Markdown

**Neutras:**
- Necessidade de ferramenta de validação de front matter

---

### ADR-003: Hosting e Deploy

**Data:** 2024-01-16  
**Status:** Aceito  
**Decisor:** Chief Software Architect

#### Contexto

Onde hospedar o site em produção? Critérios:
- Performance (CDN global)
- Confiabilidade (uptime > 99.9%)
- Custo inicial baixo
- SSL automático
- Deploy automatizado

#### Decisão

Utilizar **Netlify** como plataforma de hosting primária, com **Cloudflare** como CDN e DNS.

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **Netlify + Cloudflare** | Deploy automático, CDN, forms, functions | Custo aumenta com escala | **ESCOLHIDO** |
| Vercel | Similar Netlify, ótimo para Next.js | Menos features para SSG puro | Netlify mais maduro para 11ty |
| GitHub Pages | Gratuito, integração Git | Features limitadas, sem CDN próprio | Limitações de funcionalidade |
| AWS S3 + CloudFront | Escalável, controle total | Complexidade operacional | Over-engineering |
| DigitalOcean App Platform | Simples, preço fixo | CDN menos robusto | Netlify melhor para static |

#### Consequências

**Positivas:**
- Deploy automático via Git push
- Preview deployments para PRs
- SSL automático
- Forms handling built-in
- Rollback fácil

**Negativas:**
- Vendor dependency (mitigado por ser static)
- Custo pode aumentar com tráfego

**Neutras:**
- Need to configure Cloudflare separately

---

### ADR-004: Sistema de Busca Client-Side

**Data:** 2024-01-17  
**Status:** Aceito  
**Decisor:** Tech Lead

#### Contexto

Como implementar busca de artigos sem backend?

Requisitos:
- Funcionar sem servidor
- Rápido (< 100ms para resultados)
- Fuzzy search (tolerar erros de digitação)
- Baixo impacto no bundle size

#### Decisão

Implementar busca client-side usando **Pagefind**, gerando índice estático no build.

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **Pagefind** | Feito para SSG, zero runtime, rápido | Projeto relativamente novo | **ESCOLHIDO** |
| Fuse.js | Leve, fuzzy search bom | Precisa carregar índice completo | Performance com muitos artigos |
| Algolia | Excelente, hosted | Custo, dependência externa | Preferir self-contained |
| Elasticlunr.js | Funcional | Bundle size maior | Pagefind mais otimizado |
| Backend search API | Poderoso | Requer servidor, complexo | Contra arquitetura static |

#### Consequências

**Positivas:**
- Zero dependência de servidor
- Índice pré-construído no build
- Busca instantânea
- Sem custos adicionais

**Negativas:**
- Índice precisa ser rebuildado com novo conteúdo
- Limite prático de ~10k documentos

**Neutras:**
- JavaScript necessário para busca funcionar

---

### ADR-005: Temas Claro e Escuro

**Data:** 2024-01-18  
**Status:** Aceito  
**Decisor:** Design Lead

#### Contexto

Implementar modo escuro é essencial para a identidade terminal do projeto. Deve haver opção de modo claro para leitura prolongada.

#### Decisão

Implementar **dois temas oficiais**:
1. **Dark (Terminal)**: Default, identidade principal
2. **Light (Paper)**: Alternativa para leitura

Persistir preferência do usuário em localStorage e respeitar prefers-color-scheme do sistema.

#### Implementação Técnica

```css
:root {
  /* Tema dark default */
  --color-bg-primary: #0A0A0A;
  --color-text-primary: #E8E8E8;
}

[data-theme="light"] {
  /* Overrides do tema light */
  --color-bg-primary: #FAFAF5;
  --color-text-primary: #1A1A1A;
}
```

```javascript
// Respeitar preferência do sistema
if (window.matchMedia('(prefers-color-scheme: light)').matches) {
  document.documentElement.setAttribute('data-theme', 'light');
}
```

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **Dois temas manuais** | Controle total, identidade consistente | Mais CSS para manter | **ESCOLHIDO** |
| prefers-color-scheme apenas | Automático, sem toggle | Sem escolha do usuário | Usuário deve ter controle |
| Múltiplos temas | Flexibilidade | Complexidade, maintenance | Overkill para MVP |
| Apenas dark mode | Identidade forte | Acessibilidade reduzida | Excluir usuários sensíveis |

#### Consequências

**Positivas:**
- Identidade visual forte (dark mode terminal)
- Acessibilidade melhorada
- Preferência do usuário respeitada

**Negativas:**
- Dobrar esforço de teste visual
- Mais CSS para manter

**Neutras:**
- Toggle UI necessária

---

### ADR-006: Sem Framework CSS

**Data:** 2024-01-19  
**Status:** Aceito  
**Decisor:** Tech Lead

#### Contexto

Qual abordagem para CSS?

Opções:
- Framework completo (Bootstrap, Tailwind)
- CSS puro com metodologia
- CSS-in-JS
- Utility-first

#### Decisão

Utilizar **CSS Puro com Variáveis CSS (Custom Properties)** e metodologia BEM, sem frameworks pesados.

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **CSS Puro + Variables** | Controle total, zero dependency, performance | Mais código para escrever | **ESCOLHIDO** |
| Tailwind CSS | Rápido desenvolvimento, utility-first | Build step, learning curve, bundle | Preferir CSS explícito |
| Bootstrap | Components prontos, rápido | Generic look, bundle pesado | Against design custom |
| Styled Components | Scoped styles, dynamic | Runtime JS, complexidade | Overkill para static |
| Sass/SCSS | Features extras | Build step adicional | CSS nativo suficiente |

#### Consequências

**Positivas:**
- Bundle CSS mínimo
- Sem dependências externas
- Controle total sobre cada regra
- Performance ótima

**Negativas:**
- Mais código para escrever
- Sem components prontos
- Requer disciplina de organização

**Neutras:**
- PostCSS para autoprefixer ainda necessário

---

### ADR-007: Monolingue Português (Inicialmente)

**Data:** 2024-01-20  
**Status:** Aceito  
**Decisor:** Product Manager

#### Contexto

Em qual idioma lançar o projeto?

Considerações:
- Público-alvo principal: Brasil/Portugal
- Diferencial: Conteúdo técnico de qualidade em português
- Esforço de tradução
- SEO em português menos competitivo

#### Decisão

Lançar **exclusivamente em Português Brasileiro (pt-BR)** inicialmente. Internacionalização será considerada após consolidação (Ano 2+).

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **Português apenas** | Foco, diferencial, menos esforço | Mercado menor | **ESCOLHIDO** |
| Português + Inglês | Alcance global | 2x esforço, diluição de foco | Complexidade prematura |
| Inglês apenas | Mercado global | Perde diferencial, mais competição | Contra missão de democratizar em PT |

#### Consequências

**Positivas:**
- Foco em audiência específica
- Diferencial competitivo (conteúdo PT de qualidade)
- SEO menos competitivo
- Menor esforço inicial

**Negativas:**
- Mercado limitado a falantes de português
- Expansão futura requer retrabalho

**Neutras:**
- Estrutura deve permitir i18n futuro

---

### ADR-008: AdSense como Monetização Primária

**Data:** 2024-01-21  
**Status:** Aceito  
**Decisor:** Product Manager

#### Contexto

Como monetizar o projeto sustentavelmente?

Opções:
- Ads (AdSense)
- Assinaturas/Paywall
- Doações
- Afiliados
- Produtos próprios

#### Decisão

Iniciar com **Google AdSense** como fonte primária, complementando com **affiliate marketing** e **doações**. Paywall é explicitamente excluído.

#### Princípios

- Nunca colocar conteúdo essencial atrás de paywall
- Anúncios devem ser discretos e não intrusivos
- Transparência total sobre monetização
- Diversificar receita ao longo do tempo

#### Alternativas Consideradas

| Alternativa | Prós | Contras | Por que não escolhida |
|-------------|------|---------|----------------------|
| **AdSense + Affiliates** | Passivo, escala, alinhado com conteúdo | Revenue variável, UX impact | **ESCOLHIDO** |
| Assinaturas | Revenue recorrente previsível | Barreira de acesso, contra missão | Exclui audiência |
| Apenas doações | Comunidade-driven | Pouco previsível, geralmente baixo | Insustentável sozinho |
| Produtos próprios | Margem alta | Requer desenvolvimento, desvia foco | Fase posterior |
| Patrocínios diretos | Valor maior | Sales effort, conflito potencial | Complementar apenas |

#### Consequências

**Positivas:**
- Revenue passivo escalável
- Alinhado com conteúdo gratuito
- Baixo overhead operacional

**Negativas:**
- Revenue imprevisível inicialmente
- Dependência de políticas do Google
- Impacto mínimo em performance/UX

**Neutras:**
- Necessário compliance rigoroso com políticas AdSense

---

## 4. Processo para Novas Decisões

### 4.1. Quando Criar um ADR

Criar um ADR quando:
- Decisão arquitetural significativa
- Mudança de direção estratégica
- Seleção de tecnologia/ferramenta
- Definição de padrão que afetará múltiplas áreas

Não criar ADR para:
- Mudanças cosméticas
- Correções de bugs
- Decisões reversíveis facilmente

### 4.2. Processo de Aprovação

1. **Proposta**: Abrir issue com template de ADR
2. **Discussão**: Período de 48-72h para comentários
3. **Decisão**: Decisor nomeado faz escolha final
4. **Merge**: ADR aprovado vai para DECISIONS.md
5. **Implementação**: Tasks criadas no backlog

### 4.3. Revisando Decisões

Decisões podem ser revisitadas quando:
- Contexto mudou significativamente
- Nova tecnologia/opportunity surgiu
- Problemas não antecipados emergiram

Processo:
1. Criar novo ADR marcando anterior como "Superseded"
2. Documentar razão da mudança
3. Plano de migração se aplicável

---

## 5. Status dos ADRs

| ID | Título | Status | Data |
|----|--------|--------|------|
| ADR-001 | Static Site Generator | Aceito | 2024-01-15 |
| ADR-002 | Estrutura de Conteúdo | Aceito | 2024-01-15 |
| ADR-003 | Hosting e Deploy | Aceito | 2024-01-16 |
| ADR-004 | Sistema de Busca | Aceito | 2024-01-17 |
| ADR-005 | Temas Claro/Escuro | Aceito | 2024-01-18 |
| ADR-006 | Sem Framework CSS | Aceito | 2024-01-19 |
| ADR-007 | Idioma Português | Aceito | 2024-01-20 |
| ADR-008 | Monetização AdSense | Aceito | 2024-01-21 |

---

## 6. Referências

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [GitHub ADR Template](https://github.com/joelparkerhenderson/architecture_decision_record)
- [Madrias ADR Format](https://adr.github.io/)

---

**Documento Aprovado Por:** Chief Software Architect & Technical Product Manager  
**Data de Criação:** 2024  
**Próxima Revisão:** Conforme novas decisões forem necessárias

---

*Decisões bem documentadas são o presente que deixamos para nosso eu futuro.*
