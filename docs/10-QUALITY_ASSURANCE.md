# ARQUIVO.EXE — Garantia de Qualidade (Quality Assurance)

**Versão:** 1.0.0  
**Status:** Planejamento  
**Última Atualização:** 2024

---

## 1. Visão Geral

### 1.1. Propósito

Este documento define os padrões, processos e ferramentas de Quality Assurance (QA) do ARQUIVO.EXE, garantindo que todo conteúdo e código atendam aos mais altos padrões de qualidade antes da publicação.

### 1.2. Princípios de QA

- **Prevenção sobre Correção**: Melhor prevenir erros que corrigi-los
- **Automação quando Possível**: Tests automatizados para consistência
- **Revisão Humana Essencial**: Julgamento humano para qualidade editorial
- **Padrões Claros**: Critérios objetivos de aceitação
- **Melhoria Contínua**: Aprendizado com erros passados

### 1.3. Escopo de QA

| Área | O Que é Testado | Quando |
|------|-----------------|--------|
| Conteúdo Editorial | Precisão, clareza, estilo | Antes de cada publicação |
| Código | Funcionalidade, performance, segurança | CI/CD pipeline |
| UI/UX | Consistência visual, usabilidade | Antes de releases |
| SEO | Meta tags, estrutura, performance | Antes de cada publicação |
| Acessibilidade | WCAG compliance | Audit trimestral + pré-release |

---

## 2. Quality Assurance de Conteúdo

### 2.1. Checklist Editorial Obrigatório

Cada artigo deve passar por esta checklist antes da publicação:

#### Precisão Factual
- [ ] Todas as afirmações são verificáveis
- [ ] Datas e números estão corretos
- [ ] Nomes próprios estão grafados corretamente
- [ ] Citações estão atribuídas corretamente
- [ ] Fontes primárias consultadas quando possível

#### Estrutura e Formato
- [ ] Segue template padrão de artigos
- [ ] Todas as seções obrigatórias presentes
- [ ] Headings em hierarquia correta (H1 → H2 → H3)
- [ ] Parágrafos com tamanho adequado (3-5 frases)
- [ ] Listas e tabelas formatadas corretamente

#### Estilo e Tom
- [ ] Tom de voz consistente com brand guidelines
- [ ] Linguagem técnica precisa mas acessível
- [ ] Sem gírias ou informalidade excessiva
- [ ] Sem sensacionalismo ou clickbait
- [ ] Português correto (gramática, ortografia, pontuação)

#### SEO e Descoberta
- [ ] Title tag otimizada (50-60 caracteres)
- [ ] Meta description (150-160 caracteres)
- [ ] URL slug amigável e descritivo
- [ ] Keywords distribuídas naturalmente
- [ ] Links internos relevantes (mínimo 3)
- [ ] Alt text em todas as imagens

#### Referências e Atribuição
- [ ] Todas as fontes citadas
- [ ] Formato de citação consistente
- [ ] Links para fontes funcionais
- [ ] Archive.org para links históricos quando necessário
- [ ] Sem plágio (verificação via ferramenta)

#### Mídia e Elementos Visuais
- [ ] Imagens otimizadas (<200KB)
- [ ] Formato apropriado (WebP/PNG)
- [ ] Dimensões corretas
- [ ] Legendas informativas
- [ ] Créditos quando necessário

### 2.2. Processo de Revisão Editorial

#### Níveis de Revisão

**Nível 1 — Auto-revisão (Autor)**
```
1. Escrever rascunho
2. Deixar "descansar" por algumas horas
3. Revisar com checklist completo
4. Corrigir problemas identificados
5. Submeter para revisão técnica
```

**Nível 2 — Revisão Técnica (Especialista)**
```
1. Verificar precisão factual
2. Validar especificações técnicas
3. Confirmar comparações e dados
4. Sugerir correções ou melhorias
5. Aprovar ou solicitar mudanças
```

**Nível 3 — Revisão Editorial (Editor)**
```
1. Verificar aderência a guidelines
2. Avaliar clareza e fluidez
3. Confirmar tom de voz
4. Checar SEO básico
5. Aprovação final para publicação
```

#### Matriz de Responsabilidades

| Tipo de Artigo | Auto-revisão | Revisão Técnica | Revisão Editorial |
|----------------|--------------|-----------------|-------------------|
| Técnico Avançado | Obrigatória | Obrigatória | Obrigatória |
| Histórico | Obrigatória | Recomendada | Obrigatória |
| Biografia | Obrigatória | Recomendada | Obrigatória |
| Introdução | Obrigatória | Opcional | Obrigatória |

### 2.3. Ferramentas de QA de Conteúdo

#### Gramática e Ortografia
- **Grammarly** (inglês, se aplicável)
- **LanguageTool** (português)
- **ProWritingAid** (análise profunda)

#### Plagiarismo
- **Copyscape**
- **Quetext**
- **Turnitin** (se parceria acadêmica)

#### Legibilidade
- **Hemingway App**
- **Readable.com**
- **Flesch-Kincaid score** (meta: 50-70)

#### Links Quebrados
- **Screaming Frog**
- **Ahrefs Site Audit**
- **Online Broken Link Checker**

---

## 3. Quality Assurance de Código

### 3.1. Pipeline de CI/CD

#### Stages do Pipeline

```yaml
stages:
  - lint
  - test
  - build
  - audit
  - deploy
```

#### Stage 1: Lint

**Ferramentas:**
- ESLint (JavaScript)
- Stylelint (CSS)
- markdownlint (Markdown)
- Prettier (formatação)

**Regras:**
- Zero warnings permitidos
- Erros bloqueiam merge
- Auto-fix quando disponível

**Configuração Exemplo (.github/workflows/lint.yml):**
```yaml
name: Lint

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
```

#### Stage 2: Test

**Tipos de Teste:**

| Tipo | Cobertura | Ferramenta |
|------|-----------|------------|
| Unit | Funções utilitárias | Jest |
| Integration | Build process | Jest + scripts custom |
| E2E | Fluxos completos | Playwright |
| Visual | Regressão visual | Percy/Lookbook |

**Cobertura Mínima:**
- JavaScript: 80% das funções
- Crítico paths: 100%
- Templates: Teste manual + snapshot

#### Stage 3: Build

**Verificações:**
- Build completa sem erros
- Assets gerados corretamente
- HTML válido (W3C validator)
- Links internos funcionais

**Orçamentos:**
```json
{
  "maxHtmlSize": "30KB",
  "maxCssSize": "50KB",
  "maxJsSize": "100KB",
  "maxImageSize": "200KB"
}
```

#### Stage 4: Security Audit

**Ferramentas:**
- `npm audit` (dependencies)
- Snyk (vulnerabilidades)
- GitHub Dependabot (alerts)

**Política:**
- Vulnerabilidades críticas: Bloqueiam deploy
- Vulnerabilidades altas: Devem ser resolvidas em 48h
- Vulnerabilidades médias: Resolver no próximo sprint
- Vulnerabilidades baixas: Backlog

#### Stage 5: Deploy

**Pré-condições:**
- Todos stages anteriores passaram
- Approval manual para production
- Rollback plan definido

**Pós-deploy:**
- Smoke tests automáticos
- Monitoramento de errors
- Analytics verification

### 3.2. Code Review Checklist

#### Para Pull Requests de Código

- [ ] Código segue padrões do projeto
- [ ] Tests adicionados/atualizados
- [ ] Documentação atualizada se necessário
- [ ] Sem console.logs deixados
- [ ] Variáveis e funções nomeadas claramente
- [ ] Sem duplicação óbvia (DRY)
- [ ] Performance considerada
- [ ] Segurança considerada
- [ ] Acessibilidade considerada

#### Para Pull Requests de Conteúdo

- [ ] Checklist editorial completado
- [ ] Front matter correto
- [ ] Imagens otimizadas
- [ ] Links verificados
- [ ] SEO básico implementado

### 3.3. Definition of Done (DoD)

Uma feature/artigo está "Done" quando:

**Código:**
- ✅ Código escrito e testado
- ✅ Code review aprovado
- ✅ CI/CD pipeline passou
- ✅ Documentação atualizada
- ✅ Deployado em staging
- ✅ QA validado em staging
- ✅ Aprovado para production

**Conteúdo:**
- ✅ Rascunho completo
- ✅ Auto-revisão feita
- ✅ Revisão técnica aprovada
- ✅ Revisão editorial aprovada
- ✅ SEO implementado
- ✅ Publicado em staging
- ✅ Validação final
- ✅ Publicado em production

---

## 4. Testing Strategy

### 4.1. Pirâmide de Testes

```
        /\
       /  \         E2E Tests (poucos, lentos)
      /----\        -------------------------------
     /      \       Integration Tests (alguns)
    /--------\      -------------------------------
   /          \     Unit Tests (muitos, rápidos)
  /------------\    
```

### 4.2. Testes Automatizados

#### Unit Tests

**O que testar:**
- Funções utilitárias
- Filtros customizados
- Helpers de data/string
- Lógica de negócio pura

**Exemplo:**
```javascript
// tests/unit/date.test.js
describe('formatDate', () => {
  test('formats ISO date to pt-BR', () => {
    const input = '2024-01-15T10:00:00Z';
    const expected = '15 de janeiro de 2024';
    expect(formatDate(input)).toBe(expected);
  });
});
```

#### Integration Tests

**O que testar:**
- Build process completo
- Geração de sitemap
- Criação de collections
- Processamento de imagens

#### E2E Tests

**Fluxos críticos:**
- Homepage carrega
- Artigo abre corretamente
- Busca retorna resultados
- Navegação entre páginas
- Toggle de tema funciona

**Exemplo (Playwright):**
```javascript
// tests/e2e/article.spec.js
test('article page loads correctly', async ({ page }) => {
  await page.goto('/artigos/processador-8086/');
  
  await expect(page).toHaveTitle(/Processador 8086/);
  await expect(page.locator('h1')).toBeVisible();
  await expect(page.locator('.article-content')).toBeVisible();
});
```

### 4.3. Testes Manuais

#### Smoke Tests (Pós-deploy)

Checklist rápido (5 minutos):
- [ ] Homepage carrega
- [ ] Artigo aleatório abre
- [ ] Busca funciona
- [ ] Links de navegação funcionam
- [ ] Mobile layout OK
- [ ] Console sem errors

#### Regression Testing (Pré-release)

Testar funcionalidades existentes após mudanças grandes.

#### User Acceptance Testing (UAT)

Antes de features grandes, testar com usuários reais.

---

## 5. Performance QA

### 5.1. Métricas Alvo

| Métrica | Target | Critical Threshold |
|---------|--------|-------------------|
| LCP | < 2.0s | < 2.5s |
| FID | < 50ms | < 100ms |
| CLS | < 0.05 | < 0.1 |
| TTI | < 3.0s | < 5.0s |
| TTFB | < 200ms | < 600ms |

### 5.2. Ferramentas de Performance

- **Lighthouse**: Audit automatizado
- **WebPageTest**: Testes de múltiplas locations
- **PageSpeed Insights**: Core Web Vitals
- **Chrome DevTools**: Profiling local

### 5.3. Performance Budget Enforcement

**No CI/CD:**
```yaml
- name: Performance Budget
  run: |
    npm run lighthouse -- --budget=./budget.json
```

**budget.json:**
```json
{
  "resourceSizes": [
    {"resourceType": "html", "budget": 30},
    {"resourceType": "css", "budget": 50},
    {"resourceType": "js", "budget": 100},
    {"resourceType": "image", "budget": 500}
  ],
  "timings": [
    {"metric": "first-contentful-paint", "budget": 1500},
    {"metric": "largest-contentful-paint", "budget": 2500}
  ]
}
```

---

## 6. Acessibilidade QA

### 6.1. Requisitos WCAG 2.1 AA

**Critérios Obrigatórios:**
- Contraste de cores: 4.5:1 mínimo
- Navegação por teclado: Completa
- Focus indicators: Visíveis
- Alt text: Em todas imagens não-decorativas
- Form labels: Associados corretamente
- Heading hierarchy: Semântica correta
- Skip links: Presentes

### 6.2. Ferramentas de Acessibilidade

- **axe-core**: Automated testing
- **WAVE**: Browser extension
- **Lighthouse Accessibility**: Score target > 90
- **Screen Readers**: NVDA, VoiceOver testing

### 6.3. Audit de Acessibilidade

**Frequência:** Trimestral

**Checklist:**
- [ ] Keyboard navigation completa
- [ ] Screen reader testing
- [ ] Color contrast verification
- [ ] Focus management
- [ ] ARIA usage correto
- [ ] Motion preferences respeitadas
- [ ] Text scaling até 200%

---

## 7. Monitoramento de Qualidade

### 7.1. Dashboards

**Métricas em Tempo Real:**
- Error rate (frontend/backend)
- Page load times
- Uptime percentage
- Core Web Vitals

**Ferramentas:**
- Google Analytics 4
- Sentry (error tracking)
- Uptime Robot (monitoring)
- CrUX API (performance real users)

### 7.2. Alertas

| Condição | Severidade | Ação |
|----------|------------|------|
| Error rate > 1% | Crítico | PagerDuty, Slack |
| LCP > 4s | Alto | Slack, email |
| Downtime detectado | Crítico | PagerDuty, SMS |
| Accessibility score < 80 | Médio | Slack |

### 7.3. Relatórios de Qualidade

**Semanal:**
- Bugs encontrados/resolvidos
- Performance trends
- Content quality metrics

**Mensal:**
- QA summary report
- Top issues category
- Improvement recommendations

**Trimestral:**
- Comprehensive audit
- Process improvements
- Tool evaluation

---

## 8. Gestão de Bugs

### 8.1. Severidade de Bugs

| Severidade | Definição | SLA Resolução |
|------------|-----------|---------------|
| Crítico | Site fora do ar, data loss | Imediato (< 1 hora) |
| Alto | Feature principal quebrada | 24 horas |
| Médio | Feature secundária afetada | 1 semana |
| Baixo | Cosmetic, minor issues | Próximo sprint |

### 8.2. Template de Bug Report

```markdown
## Descrição
[Descrição clara do bug]

## Passos para Reproduzir
1. 
2. 
3. 

## Comportamento Esperado
[O que deveria acontecer]

## Comportamento Atual
[O que aconteceu]

## Screenshots/Vídeos
[Se aplicável]

## Ambiente
- OS: 
- Browser: 
- Device: 
- URL: 

## Severidade
[Crítico/Alto/Médio/Baixo]
```

### 8.3. Post-Mortem de Incidentes

Para bugs críticos ou alto impacto:

**Template:**
1. Resumo do incidente
2. Timeline detalhada
3. Root cause analysis
4. Impacto (usuários, revenue, reputação)
5. Ações corretivas
6. Ações preventivas
7. Lições aprendidas

---

## 9. Melhoria Contínua

### 9.1. Retrospectivas

**Frequência:** Após cada sprint

**Formato:**
- O que funcionou bem?
- O que poderia melhorar?
- Ações para próximo sprint

### 9.2. Metrics-Driven Improvement

**KPIs de Qualidade:**
- Bug escape rate (bugs em production)
- Time to detect
- Time to resolve
- Customer satisfaction (se feedback disponível)

### 9.3. Investimento em QA

**Alocação de Tempo:**
- 20% do tempo de sprint para QA activities
- 1 sprint por trimestre focado em tech debt/QA
- Orçamento anual para ferramentas de QA

---

## 10. Governança de QA

### 10.1. Papéis e Responsabilidades

| Papel | Responsabilidades QA |
|-------|---------------------|
| Autor | Auto-revisão, checklist inicial |
| Revisor Técnico | Validação factual |
| Editor | Validação editorial final |
| Tech Lead | Code review, arquitetura |
| QA Engineer | Tests automatizados, audits |
| Product Manager | Priorização de bugs |

### 10.2. Exceções e Waivers

Em casos raros, pular etapas de QA pode ser necessário:

**Processo:**
1. Justificativa documentada
2. Aprovação do Product Manager + Tech Lead
3. Plano de mitigação de risco
4. QA retroativo agendado
5. Documentado em DECISIONS.md

### 10.3. Compliance

- Manter registros de QA por 12 meses
- Auditoria interna semestral
- Atualizar processos conforme indústria evolves

---

**Documento Aprovado Por:** Chief Software Architect & Technical Product Manager  
**Data de Criação:** 2024  
**Próxima Revisão:** Sprint 12 ou conforme necessidade

---

*Qualidade não é um destino, é uma jornada contínua.*
