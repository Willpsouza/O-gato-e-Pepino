# ARQUIVO.EXE — Arquitetura Técnica

**Versão:** 1.0.0  
**Status:** Planejamento  
**Última Atualização:** 2024

---

## 1. Visão Geral da Arquitetura

### 1.1. Princípios Fundamentais

- **Simplicidade**: Menos complexidade, mais confiabilidade
- **Performance**: Velocidade como feature fundamental
- **Acessibilidade**: Funcionar para todos os usuários
- **Manutenibilidade**: Código e estrutura compreensíveis
- **Escalabilidade**: Crescer organicamente sem reescrita
- **Estático Primeiro**: Sem servidor quando possível

### 1.2. Decisões Arquiteturais Chave

| Decisão | Escolha | Justificativa |
|---------|---------|---------------|
| Tipo de Site | Estático (SSG) | Performance, segurança, custo |
| Hosting | CDN Global | Latência mínima, disponibilidade |
| Banco de Dados | Nenhum (inicial) | Conteúdo é arquivos markdown |
| Backend | Mínimo ou nenhum | Reduzir superfície de ataque |
| JavaScript | Progressivo/enhancement | Funcionar sem JS |
| CSS | Puro, sem frameworks pesados | Performance, controle |

---

## 2. Stack Tecnológico

### 2.1. Core

#### HTML5
- Semântico e acessível
- Meta tags completas
- Schema markup embutido
- Estrutura documental clara

#### CSS3
- Variáveis CSS custom properties
- Flexbox e Grid para layout
- Media queries para responsividade
- Sem pré-processadores (manter simples)

#### JavaScript (ES6+)
- Vanilla JS, sem frameworks pesados
- Modules nativos
- Progressive enhancement
- Defer/async para não-bloqueio

### 2.2. Build e Tooling

#### Static Site Generator (Opcional)
**Opções consideradas:**
- **Eleventy (11ty)**: Recomendado - simples, flexível, rápido
- **Hugo**: Muito rápido, Go-based
- **Astro**: Moderno, component islands
- **Next.js (Static Export)**: Se React necessário

**Recomendação:** Eleventy pela simplicidade e curva de aprendizado.

#### Build Tools
- **npm scripts**: Automação simples
- **esbuild**: Bundling rápido se necessário
- **PostCSS**: Otimizações CSS mínimas
- **Sharp**: Processamento de imagens

### 2.3. Versionamento e CI/CD

#### Git
- GitHub como remote principal
- Branch protection em main
- Pull requests obrigatórios
- Tags semânticas para releases

#### CI/CD Pipeline
```yaml
Trigger: Push para main
Steps:
  1. Install dependencies
  2. Lint code
  3. Build site
  4. Run tests (se aplicável)
  5. Deploy to staging
  6. Manual approval
  7. Deploy to production
```

**Ferramentas:**
- GitHub Actions (recomendado)
- Netlify CI
- Vercel

---

## 3. Infraestrutura

### 3.1. Hosting

#### Opção A: Netlify (Recomendado)
**Prós:**
- Deploy automático do Git
- CDN global incluído
- SSL automático
- Forms handling
- Functions serverless (se necessário)
- Preview deployments

**Configuração:**
```toml
# netlify.toml
[build]
  publish = "dist"
  command = "npm run build"

[[redirects]]
  from = "/*"
  to = "/404.html"
  status = 404
```

#### Opção B: Vercel
**Prós:**
- Similar ao Netlify
- Excelente para Next.js
- Edge functions

#### Opção C: GitHub Pages + Cloudflare
**Prós:**
- Gratuito
- Integração nativa com GitHub
- Cloudflare CDN e segurança

**Contras:**
- Mais configuração manual
- Menos features built-in

### 3.2. CDN

**Cloudflare** (recomendado sobre CDN do hosting):
- DNS management
- DDoS protection
- Web Application Firewall
- Cache otimizado
- Minificação automática

### 3.3. Domínio e DNS

#### Configuração DNS
```
Tipo    | Nome          | Valor                | TTL
--------|---------------|----------------------|-----
A       | @             | IP do hosting        | Auto
A       | www           | IP do hosting        | Auto
CNAME   | cdn           | CDN endpoint         | Auto
TXT     | @             | Verification records | Auto
MX      | @             | Email service        | Auto
```

#### HTTPS
- SSL/TLS obrigatório
- Redirect HTTP → HTTPS
- HSTS header habilitado
- TLS 1.3 preferencial

---

## 4. Estrutura de Dados

### 4.1. Conteúdo como Arquivos

#### Markdown Front Matter
```markdown
---
title: "Título do Artigo"
slug: "slug-url-amigavel"
date: 2024-01-15
modified: 2024-01-20
author: "Nome do Autor"
category: "hardware"
tags: ["processador", "intel", "historia"]
summary: "Resumo de 2-3 frases."
draft: false
---

Conteúdo do artigo...
```

#### Coleções
- Artigos organizados por categoria
- Tags para navegação transversal
- Índices gerados no build

### 4.2. Metadados

#### Site-wide
```json
{
  "name": "ARQUIVO.EXE",
  "url": "https://arquivo.exe",
  "language": "pt-BR",
  "description": "Memória Técnica Preservada",
  "author": "Equipe ARQUIVO.EXE"
}
```

#### Por Página
- Title tag dinâmica
- Meta description única
- Open Graph tags
- Twitter Cards
- Canonical URL

### 4.3. Busca

#### Abordagem: Client-Side Search

**Opção A: Fuse.js**
- Lightweight (~5KB)
- Fuzzy search
- Indexação no build

**Opção B: Pagefind**
- Específico para SSG
- Index pré-construído
- Sem dependências runtime

**Implementação:**
1. Gerar índice JSON no build
2. Carregar índice no client
3. Buscar via JavaScript
4. Mostrar resultados inline

---

## 5. Componentes Arquiteturais

### 5.1. Layout System

```
/layouts/
├── base.njk          # Template base (HTML shell)
├── page.njk          # Layout padrão de página
├── article.njk       # Layout de artigos
├── category.njk      # Layout de categorias
└── home.njk          # Layout da homepage
```

### 5.2. Componentes Reutilizáveis

```
/components/
├── header.njk        # Navegação superior
├── footer.njk        # Rodapé
├── sidebar.njk       # Navegação lateral
├── card.njk          # Card de artigo
├── pagination.njk    # Paginação
├── search.njk        # Barra de busca
└── theme-toggle.njk  # Switch claro/escuro
```

### 5.3. Includes Parciais

```
/includes/
├── head.njk          # Meta tags, CSS
├── scripts.njk       # JavaScript
├── analytics.njk     # Tracking codes
└── social-share.njk  # Botões de share
```

---

## 6. Performance

### 6.1. Orçamentos de Performance

| Métrica | Budget | Critical |
|---------|--------|----------|
| HTML Size | < 30KB | < 15KB |
| CSS Total | < 50KB | < 30KB |
| JS Total | < 100KB | < 50KB |
| Images/page | < 500KB | < 200KB |
| Fonts | < 100KB | < 50KB |
| Total page | < 800KB | < 400KB |

### 6.2. Estratégias de Otimização

#### Critical CSS
- Extrair CSS above-the-fold
- Inline no `<head>`
- Restante carregar async

#### Imagens
- Formato moderno (WebP, AVIF)
- srcset para responsive images
- Lazy loading nativo
- Dimensões explícitas (prevenir CLS)

#### Fontes
- font-display: swap
- Subset de caracteres
- Preload de fontes críticas
- System fonts como fallback

#### JavaScript
- Defer tudo que não é crítico
- Code splitting se necessário
- Tree shaking
- Minificação

### 6.3. Caching Strategy

#### Headers HTTP
```
Cache-Control: public, max-age=31536000, immutable (assets versionados)
Cache-Control: no-cache (HTML documents)
ETag: Habilitado
```

#### Service Worker (Opcional)
- Cache de assets estáticos
- Offline fallback page
- Background sync (se necessário)

---

## 7. Segurança

### 7.1. Headers de Segurança

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'; ...
```

### 7.2. Content Security Policy

```
default-src 'self'
script-src 'self' 'unsafe-inline' https://www.googletagmanager.com
style-src 'self' 'unsafe-inline' https://fonts.googleapis.com
font-src 'self' https://fonts.gstatic.com
img-src 'self' data: https:
connect-src 'self' https://www.google-analytics.com
frame-ancestors 'none'
```

### 7.3. Práticas Seguras

- HTTPS everywhere
- Sanitização de inputs (se houver forms)
- Proteção contra XSS
- Rate limiting (se houver API)
- Dependencies atualizadas
- Security headers configurados

---

## 8. Acessibilidade

### 8.1. Padrões Alvo

- **WCAG 2.1 Level AA**
- Seção 508 compliance
- Navegação por teclado completa

### 8.2. Implementações Obrigatórias

- Skip links
- Focus visible
- Alt text em imagens
- Aria labels onde necessário
- Contraste de cores adequado
- Tamanho de fonte legível
- Landmarks semânticos

### 8.3. Testing

- axe-core automated testing
- Screen reader testing (NVDA, VoiceOver)
- Keyboard-only navigation
- Color contrast checkers

---

## 9. Monitoramento e Analytics

### 9.1. Ferramentas

#### Google Analytics 4
- Page views
- User behavior
- Traffic sources
- Custom events

#### Google Search Console
- Search performance
- Indexing status
- Core Web Vitals
- Security issues

#### Real User Monitoring (Opcional)
- Crux API
- SpeedCurve
- New Relic Browser

### 9.2. Privacy-First Analytics (Alternativa)

- **Fathom Analytics**: GDPR compliant, lightweight
- **Plausible**: Open source, privacy-focused
- **Umami**: Self-hosted option

### 9.3. Error Tracking

- Sentry (se JavaScript complexo)
- Log errors to console em development
- Graceful degradation

---

## 10. Escalabilidade

### 10.1. Escala Horizontal

- CDN distribui carga automaticamente
- Static files escalam infinitamente
- Sem gargalos de banco de dados

### 10.2. Limites a Considerar

| Plataforma | Limite | Solução |
|------------|--------|---------|
| Netlify Free | 100GB bandwidth | Upgrade ou CDN extra |
| GitHub Pages | 1GB repo, 100GB/mo | Adequado para início |
| Cloudflare | Generoso free tier | Bom para crescimento |

### 10.3. Estratégia de Crescimento

**Fase 1 (0-10K pageviews/mês):**
- Netlify free tier
- Cloudflare free
- Sem otimizações complexas

**Fase 2 (10K-100K pageviews/mês):**
- Netlify Pro ou similar
- Otimização de imagens agressiva
- Caching aprimorado

**Fase 3 (100K+ pageviews/mês):**
- Multi-CDN strategy
- Edge computing para personalização
- Infrastructure as code

---

## 11. Backup e Recuperação

### 11.1. Backup Strategy

- **Git**: Todo código e conteúdo versionado
- **Hosting**: Snapshots automáticos
- **DNS**: Exportar configurações periodicamente
- **Analytics**: Exportar dados mensalmente

### 11.2. Disaster Recovery

1. Repository Git é source of truth
2. Re-deploy a partir do Git
3. DNS restore se necessário
4. Analytics histórico separado

### 11.3. RTO/RPO

- **RTO (Recovery Time Objective)**: < 1 hora
- **RPO (Recovery Point Objective)**: Último commit Git

---

## 12. Documentação Técnica

### 12.1. Documentos Obrigatórios

- README.md no root
- CONTRIBUTING.md para colaboradores
- CHANGELOG.md para versões
- docs/ARCHITECTURE.md (este documento)

### 12.2. Diagramas

- Fluxo de deploy
- Estrutura de diretórios
- Component hierarchy

### 12.3. Runbooks

- Como fazer deploy
- Como adicionar conteúdo
- Como resolver problemas comuns

---

**Documento Aprovado Por:** Chief Software Architect & Technical Product Manager  
**Data de Criação:** 2024  
**Próxima Revisão:** Sprint 12 ou conforme necessidade

---

*Esta arquitetura prioriza simplicidade, performance e manutenibilidade.*
