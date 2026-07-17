# ARQUIVO.EXE — Design System

**Versão:** 1.0.0  
**Status:** Planejamento  
**Última Atualização:** 2024

---

## 1. Introdução

### 1.1. Propósito

Este documento define o sistema de design do ARQUIVO.EXE — um conjunto de princípios, padrões e componentes que garantem consistência visual, acessibilidade e identidade em toda a experiência do usuário.

### 1.2. Filosofia de Design

**"Forma segue função, estética segue identidade"**

O design do ARQUIVO.EXE prioriza:
- Legibilidade sobre ornamentação
- Conteúdo sobre chrome
- Performance sobre efeitos
- Acessibilidade sobre tendências
- Atemporalidade sobre modismos

### 1.3. Princípios Fundamentais

#### 1.3.1. Minimalismo Técnico
Cada elemento deve ter propósito claro. Remover é melhor que adicionar.

#### 1.3.2. Hierarquia Clara
O olho deve saber para onde ir. Importância visual reflete importância informacional.

#### 1.3.3. Consistência Sistemática
Padrões repetíveis criam familiaridade. Familiaridade cria confiança.

#### 1.3.4. Acessibilidade Nativa
Acessível não é feature, é fundamento. Projetar para todos desde o início.

#### 1.3.5. Performance como Design
Velocidade é experiência de usuário. Latência é ruptura de imersão.

---

## 2. Cores

### 2.1. Sistema de Cores

#### 2.1.1. Modo Escuro (Default)

| Token | Valor | Uso |
|-------|-------|-----|
| `--color-bg-primary` | `#0A0A0A` | Fundo principal da página |
| `--color-bg-secondary` | `#141414` | Cards, sidebars, elementos elevados |
| `--color-bg-tertiary` | `#1E1E1E` | Inputs, áreas destacadas |
| `--color-bg-elevated` | `#2A2A2A` | Modais, dropdowns, popovers |
| `--color-text-primary` | `#E8E8E8` | Texto principal, títulos |
| `--color-text-secondary` | `#A0A0A0` | Texto secundário, metadados |
| `--color-text-tertiary` | `#6A6A6A` | Texto desabilitado, placeholders |
| `--color-accent-green` | `#00FF00` | Links, CTAs primários, destaque terminal |
| `--color-accent-amber` | `#FFB000` | Warnings, destaques secundários |
| `--color-accent-blue` | `#4A90D9` | Links alternativos, informações |
| `--color-error` | `#FF3333` | Erros, alertas críticos |
| `--color-success` | `#00CC66` | Sucesso, confirmações |
| `--color-border` | `#2A2A2A` | Bordas, divisores |
| `--color-border-light` | `#3A3A3A` | Bordas secundárias |

#### 2.1.2. Modo Claro

| Token | Valor | Uso |
|-------|-------|-----|
| `--color-bg-primary` | `#FAFAF5` | Fundo principal da página |
| `--color-bg-secondary` | `#F0F0EB` | Cards, sidebars, elementos elevados |
| `--color-bg-tertiary` | `#E5E5E0` | Inputs, áreas destacadas |
| `--color-bg-elevated` | `#FFFFFF` | Modais, dropdowns, popovers |
| `--color-text-primary` | `#1A1A1A` | Texto principal, títulos |
| `--color-text-secondary` | `#4A4A4A` | Texto secundário, metadados |
| `--color-text-tertiary` | `#8A8A8A` | Texto desabilitado, placeholders |
| `--color-accent-green` | `#00AA00` | Links, CTAs primários |
| `--color-accent-amber` | `#CC8800` | Warnings, destaques secundários |
| `--color-accent-blue` | `#3A7BC8` | Links alternativos, informações |
| `--color-error` | `#CC0000` | Erros, alertas críticos |
| `--color-success` | `#009944` | Sucesso, confirmações |
| `--color-border` | `#D0D0C8` | Bordas, divisores |
| `--color-border-light` | `#E0E0D8` | Bordas secundárias |

### 2.2. Regras de Uso de Cor

#### 2.2.1. Contraste Mínimo

- Texto normal: **4.5:1** mínimo (WCAG AA)
- Texto grande (18px+): **3:1** mínimo
- Elementos UI: **3:1** mínimo contra fundo adjacente

#### 2.2.2. Uso Semântico

- Verde terminal: Ação primária, links principais
- Âmbar: Atenção, warnings, destaque histórico
- Azul: Informação, links secundários
- Vermelho: Erros, ações destrutivas, alertas críticos

#### 2.2.3. Proibições

- Nunca usar cor como único indicador de informação
- Nunca usar cores não definidas neste sistema
- Nunca criar gradientes complexos
- Nunca usar sombras coloridas

---

## 3. Tipografia

### 3.1. Fontes

#### 3.1.1. Primária (Monoespaçada)

**IBM Plex Mono** (Google Fonts)

```css
font-family: 'IBM Plex Mono', 'Courier New', Courier, monospace;
```

**Pesos:**
- Regular (400) — Corpo de código, elementos técnicos
- Medium (500) — Subtítulos, ênfase
- SemiBold (600) — Títulos menores
- Bold (700) — Títulos principais, logo

**Fallback Stack:**
```css
'IBM Plex Mono', 'Courier New', Courier, monospace
```

#### 3.1.2. Secundária (Sans-Serif)

**Inter** (Google Fonts) ou System Font Stack

```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 
             Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
```

**Pesos:**
- Regular (400) — Corpo de texto longo
- Medium (500) — Ênfase, botões
- SemiBold (600) — Títulos de seção
- Bold (700) — Títulos principais

**Fallback Stack:**
```css
'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 
sans-serif
```

### 3.2. Escala Tipográfica

Base: **16px** (1rem)

| Nome | Tamanho | Line Height | Peso | Uso |
|------|---------|-------------|------|-----|
| `text-xs` | 0.75rem (12px) | 1.5 | 400 | Metadados, captions |
| `text-sm` | 0.875rem (14px) | 1.5 | 400 | Legendas, notas |
| `text-base` | 1rem (16px) | 1.75 | 400 | Corpo de texto |
| `text-lg` | 1.125rem (18px) | 1.75 | 400 | Corpo destacado |
| `text-xl` | 1.25rem (20px) | 1.6 | 600 | H4, subtítulos |
| `text-2xl` | 1.5rem (24px) | 1.5 | 600 | H3 |
| `text-3xl` | 1.875rem (30px) | 1.4 | 700 | H2 |
| `text-4xl` | 2.25rem (36px) | 1.3 | 700 | H1 |
| `text-5xl` | 3rem (48px) | 1.2 | 700 | Hero titles |
| `text-mono` | 0.875rem (14px) | 1.6 | 400 | Código inline |

### 3.3. Hierarquia de Títulos

```markdown
# H1 — Título da Página (text-4xl, único por página)
## H2 — Seções Principais (text-3xl)
### H3 — Subseções (text-2xl)
#### H4 — Divisões Internas (text-xl)
##### H5 — Quando Necessário (text-lg, 600)
###### H6 — Raro (text-base, 600)
```

### 3.4. Regras Tipográficas

- **Comprimento de Linha**: 45-75 caracteres ideal para corpo
- **Alinhamento**: Esquerda para texto longo, nunca justificado
- **Espaçamento entre Parágrafos**: 1.5× line-height
- **Viúvas e Órfãs**: Evitar quando possível
- **Texto em Maiúsculas**: Apenas para labels curtos, nunca parágrafos

---

## 4. Espaçamento e Layout

### 4.1. Sistema de Grid

**Base:** 8px (0.5rem)

Todas as medidas de espaçamento devem ser múltiplos de 8px.

| Token | Valor | Uso |
|-------|-------|-----|
| `space-1` | 0.25rem (4px) | Micro-espaçamento interno |
| `space-2` | 0.5rem (8px) | Espaçamento interno tight |
| `space-3` | 0.75rem (12px) | Espaçamento interno padrão |
| `space-4` | 1rem (16px) | Espaçamento interno confortável |
| `space-5` | 1.25rem (20px) | Espaçamento entre elementos |
| `space-6` | 1.5rem (24px) | Espaçamento entre seções pequenas |
| `space-8` | 2rem (32px) | Espaçamento entre seções médias |
| `space-10` | 2.5rem (40px) | Espaçamento entre seções grandes |
| `space-12` | 3rem (48px) | Espaçamento entre seções hero |
| `space-16` | 4rem (64px) | Espaçamento máximo |

### 4.2. Layout Principal

#### 4.2.1. Container

- **Largura Máxima**: 1200px
- **Padding Lateral**: space-6 (24px) em mobile, space-8 (32px) em desktop
- **Centralização**: Automática (margin: 0 auto)

#### 4.2.2. Breakpoints

| Nome | Min Width | Uso |
|------|-----------|-----|
| `sm` | 640px | Mobile landscape |
| `md` | 768px | Tablets |
| `lg` | 1024px | Laptops |
| `xl` | 1280px | Desktops |
| `2xl` | 1536px | Monitores grandes |

#### 4.2.3. Estrutura de Página

```
┌─────────────────────────────────────┐
│           Header                    │
├─────────────────────────────────────┤
│  Nav    │              Main         │
│  Side   │                           │
│         │                           │
│         │                           │
├─────────┴───────────────────────────┤
│           Footer                    │
└─────────────────────────────────────┘
```

- **Sidebar Navigation**: 280px fixed (desktop), hidden (mobile)
- **Main Content**: Flex-grow, max-width 800px para legibilidade
- **Header**: 64px height
- **Footer**: Auto height based on content

### 4.3. Z-Index Scale

| Token | Valor | Uso |
|-------|-------|-----|
| `z-0` | 0 | Default |
| `z-10` | 10 | Elementos elevados (cards) |
| `z-20` | 20 | Dropdowns |
| `z-30` | 30 | Overlays |
| `z-40` | 40 | Modais |
| `z-50` | 50 | Toasts, notificações |

---

## 5. Componentes

### 5.1. Botões

#### 5.1.1. Tipos

**Primário:**
- Background: accent-green (modo escuro) / accent-green (modo claro)
- Texto: bg-primary (contraste adequado)
- Uso: Call-to-action principal

**Secundário:**
- Background: transparent
- Border: 1px solid border
- Texto: text-primary
- Uso: Ações secundárias

**Ghost:**
- Background: transparent
- Border: none
- Texto: text-secondary
- Hover: bg-secondary
- Uso: Links estilizados como botão

#### 5.1.2. Tamanhos

| Tamanho | Height | Padding-X | Text Size |
|---------|--------|-----------|-----------|
| Small | 32px | 12px | text-sm |
| Medium | 40px | 16px | text-base |
| Large | 48px | 24px | text-lg |

#### 5.1.3. Estados

- **Default**: Conforme definido acima
- **Hover**: Aumentar brightness 10%
- **Active**: Reduzir brightness 10%
- **Disabled**: Opacity 50%, cursor not-allowed
- **Focus**: Outline 2px accent-green

#### 5.1.4. Bordas

- Border Radius: 4px (leve arredondamento, manter angular)
- Nunca completamente redondo (border-radius: 9999px proibido)

### 5.2. Links

#### 5.2.1. Estilo Padrão

- Cor: accent-green (modo escuro) / accent-blue (modo claro)
- Text Decoration: underline no hover
- Transition: 150ms ease

#### 5.2.2. Estados

- **Default**: Cor deaccent, sem underline
- **Hover**: Underline, brightness +10%
- **Visited**: Cor levemente dessaturada
- **Active**: Durante clique

### 5.3. Cards

#### 5.3.1. Estrutura

```
┌─────────────────────────┐
│ [Header Opcional]       │
├─────────────────────────┤
│ [Conteúdo]              │
│                         │
│ [Footer Opcional]       │
└─────────────────────────┘
```

#### 5.3.2. Estilos

- Background: bg-secondary
- Border: 1px solid border
- Border Radius: 4px
- Padding: space-6
- Shadow: None (flat design)

#### 5.3.3. Variações

- **Interactive**: Hover state com border-color accent
- **Highlighted**: Border-left 3px accent-green
- **Minimal**: Sem border, apenas background difference

### 5.4. Inputs

#### 5.4.1. Estilo Base

- Background: bg-tertiary
- Border: 1px solid border
- Border Radius: 4px
- Padding: space-3 vertical, space-4 horizontal
- Height: 40px

#### 5.4.2. Estados

- **Default**: Conforme acima
- **Focus**: Border-color accent-green, outline none
- **Error**: Border-color error
- **Disabled**: Opacity 50%, cursor not-allowed
- **Readonly**: Background bg-secondary

#### 5.4.3. Labels

- Posição: Acima do input
- Font: text-sm, text-secondary
- Margin-bottom: space-2

### 5.5. Navegação

#### 5.5.1. Header

- Height: 64px
- Background: bg-primary
- Border-bottom: 1px solid border
- Logo à esquerda, navegação à direita

#### 5.5.2. Sidebar

- Width: 280px
- Background: bg-secondary
- Border-right: 1px solid border
- Scrollable independentemente do main

#### 5.5.3. Menu Items

- Padding: space-3 vertical, space-4 horizontal
- Hover: bg-tertiary
- Active: border-left 3px accent-green, bg-tertiary
- Ícones: 16px, margin-right space-3

### 5.6. Badges e Tags

#### 5.6.1. Estilo

- Font: text-xs, monoespaçada
- Padding: space-1 vertical, space-2 horizontal
- Border Radius: 3px
- Background: bg-tertiary
- Border: 1px solid border

#### 5.6.2. Cores Semânticas

- **Info**: accent-blue background sutil
- **Success**: success background sutil
- **Warning**: accent-amber background sutil
- **Error**: error background sutil
- **Default**: bg-tertiary

### 5.7. Código

#### 5.7.1. Inline

- Font: IBM Plex Mono, text-mono
- Background: bg-tertiary
- Padding: space-1 horizontal, 0 vertical
- Border Radius: 3px

#### 5.7.2. Blocos

- Background: bg-secondary
- Border: 1px solid border
- Border Radius: 4px
- Padding: space-4
- Overflow-x: auto
- Syntax highlighting: Tema monocores (verde/âmbar sobre escuro)

#### 5.7.3. Syntax Highlighting (Tema Terminal)

```
Comentários: text-tertiary (cinza)
Keywords: accent-green
Strings: accent-amber
Números: accent-blue
Funções: text-primary
Variáveis: text-primary
```

### 5.8. Tabelas

#### 5.8.1. Estrutura

- Border-collapse: collapse
- Width: 100%
- Header: bg-tertiary, text-primary, font-semibold
- Rows: border-bottom 1px solid border
- Padding: space-3 vertical, space-4 horizontal

#### 5.8.2. Variações

- **Striped**: Alternar bg-secondary/bg-transparent
- **Hover**: Row hover bg-tertiary
- **Compact**: Padding reduzido para dados densos

### 5.9. Alertas

#### 5.9.1. Tipos

| Tipo | Border-Left | Background |
|------|-------------|------------|
| Info | accent-blue | bg-secondary |
| Success | success | bg-secondary |
| Warning | accent-amber | bg-secondary |
| Error | error | bg-secondary |

#### 5.9.2. Estrutura

```
┌────────────────────────────────┐
│ [Ícone] [Título]               │
│          [Descrição]           │
└────────────────────────────────┘
```

- Padding: space-4
- Border-left: 4px
- Margin: space-6 vertical

---

## 6. Ícones

### 6.1. Biblioteca

**Lucide Icons** ou **Feather Icons**

- Estilo: Line icons, 1.5px stroke
- Tamanho base: 16px, 20px, 24px
- Cor: Herdada do texto pai

### 6.2. Tamanhos Padronizados

| Nome | Tamanho | Uso |
|------|---------|-----|
| `icon-xs` | 12px | Inline com texto pequeno |
| `icon-sm` | 16px | Inline com texto base |
| `icon-md` | 20px | Botões, menu items |
| `icon-lg` | 24px | Headers, destaques |
| `icon-xl` | 32px | Hero, ilustrações |

### 6.3. Regras de Uso

- Manter proporção square (viewBox consistente)
- Alinhar opticalmente com texto
- Não rotacionar exceto quando funcional (dropdowns)
- Manter stroke width consistente

---

## 7. Animações e Transições

### 7.1. Durações

| Token | Valor | Uso |
|-------|-------|-----|
| `duration-75` | 75ms | Micro-interações |
| `duration-100` | 100ms | Hover states |
| `duration-150` | 150ms | Transições padrão |
| `duration-200` | 200ms | Transições suaves |
| `duration-300` | 300ms | Entradas/saídas |
| `duration-500` | 500ms | Animações complexas |

### 7.2. Easing Functions

- **Padrão**: `ease-out` (entrada rápida, saída suave)
- **Entrada**: `ease-in` (suave entrada)
- **Saída**: `ease-out` (suave saída)
- **Padrão UI**: `cubic-bezier(0.4, 0, 0.2, 1)`

### 7.3. Animações Permitidas

- Hover em botões e links
- Transição de tema claro/escuro
- Loading skeletons
- Fade-in de conteúdo
- Slide de menus mobile

### 7.4. Animações Proibidas

- Auto-play de vídeos/animações
- Piscar excessivo
- Movimento sem gatilho do usuário
- Durações acima de 500ms sem necessidade
- Animações que causam motion sickness

### 7.5. Reduced Motion

Respeitar preferência do sistema:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 8. Acessibilidade

### 8.1. Requisitos WCAG

- **Nível Alvo**: AA
- **Contraste**: 4.5:1 texto normal, 3:1 texto grande
- **Focus Visible**: Todos os elementos interativos
- **Keyboard Navigation**: Completo sem mouse

### 8.2. Focus States

- Outline: 2px solid accent-green
- Offset: 2px do elemento
- Never: outline:none sem alternativa

### 8.3. Screen Readers

- Alt text descritivo em imagens
- Aria-labels em ícones sem texto
- Skip links para navegação
- Landmarks HTML semânticos

### 8.4. Interação

- Tamanho mínimo de toque: 44x44px
- Espaçamento entre elementos clicáveis: 8px mínimo
- Alvos importantes acima da dobra em mobile

---

## 9. Temas

### 9.1. Sistema de Temas

Dois temas oficiais:

1. **Dark (Terminal)**: Default, identidade principal
2. **Light (Paper)**: Alternativa para leitura prolongada

### 9.2. Implementação

```css
:root {
  /* Variáveis CSS custom properties */
  --color-bg-primary: #0A0A0A;
  /* ... todas as variáveis */
}

[data-theme="light"] {
  --color-bg-primary: #FAFAF5;
  /* ... overrides do modo claro */
}
```

### 9.3. Persistência

- Preferência salva em localStorage
- Respeitar prefers-color-scheme do sistema
- Toggle acessível via keyboard

---

## 10. Responsividade

### 10.1. Abordagem

**Mobile-first**: Começar do menor breakpoint, expandir progressivamente.

### 10.2. Padrões por Breakpoint

#### Mobile (< 768px)
- Sidebar oculta, menu hamburger
- Coluna única
- Padding reduzido
- Fontes ligeiramente menores

#### Tablet (768px - 1024px)
- Sidebar opcional/colapsável
- Duas colunas quando apropriado
- Padding padrão

#### Desktop (> 1024px)
- Sidebar sempre visível
- Layout completo
- Espaço adicional para whitespace

### 10.3. Imagens Responsivas

- Max-width: 100%
- Height: auto
- srcset para diferentes resoluções
- Lazy loading habilitado

---

## 11. Performance

### 11.1. Orçamentos

| Recurso | Budget |
|---------|--------|
| CSS Total | < 50KB gzipped |
| JS Total | < 100KB gzipped |
| Fontes | < 100KB total |
| Imagens | < 200KB por imagem |
| LCP | < 2.5s |
| FID | < 100ms |
| CLS | < 0.1 |

### 11.2. Otimizações Obrigatórias

- CSS crítico inline
- Fontes com font-display: swap
- Imagens em formato moderno (WebP/AVIF)
- Lazy loading abaixo da dobra
- Preconnect para Google Fonts

### 11.3. Proibições

- Bibliotecas pesadas desnecessárias
- Icon fonts (usar SVG inline)
- Imagens de background grandes
- Frameworks CSS completos

---

## 12. Governança

### 12.1. Adição de Componentes

Novos componentes requerem:
1. Justificativa de necessidade
2. Documentação completa
3. Exemplos de uso
4. Aprovação do tech lead

### 12.2. Mudanças em Tokens

Alterações em tokens fundamentais requerem:
1. Análise de impacto
2. Versionamento semântico
3. Migration guide
4. Período de depreciação

### 12.3. Auditoria

Revisão trimestral para:
- Consistência de implementação
- Novas necessidades
- Oportunidades de simplificação
- Acessibilidade compliance

---

**Documento Aprovado Por:** Chief Software Architect & Technical Product Manager  
**Data de Criação:** 2024  
**Próxima Revisão:** Sprint 12 ou conforme necessidade

---

*Este Design System é a fonte única de verdade para decisões de UI/UX no ARQUIVO.EXE.*
