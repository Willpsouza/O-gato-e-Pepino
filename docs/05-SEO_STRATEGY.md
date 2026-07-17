# ARQUIVO.EXE — Estratégia de SEO

**Versão:** 1.0.0  
**Status:** Planejamento  
**Última Atualização:** 2024

---

## 1. Visão Geral

### 1.1. Objetivo

Estabelecer diretrizes de Search Engine Optimization (SEO) para maximizar a descoberta orgânica do conteúdo do ARQUIVO.EXE, mantendo integridade editorial e experiência do usuário.

### 1.2. Princípios

- **Conteúdo Primeiro**: SEO serve ao conteúdo, não o contrário
- **Ético**: Sem black-hat, manipulação ou truques
- **Sustentável**: Estratégias que permanecem através de atualizações de algoritmo
- **Usuário Final**: Otimizar para humanos, não apenas bots

---

## 2. Pesquisa de Palavras-Chave

### 2.1. Categorias de Keywords

#### 2.1.1. Head Terms (Alto Volume)
- Ex: "história da computação", "sistema operacional"
- Uso: Páginas categoria, landing pages
- Competição: Alta

#### 2.1.2. Long-Tail (Específico)
- Ex: "como funcionava o sistema de arquivos FAT16 MS-DOS"
- Uso: Artigos específicos
- Competição: Baixa a média
- Conversão: Alta (intenção clara)

#### 2.1.3. Técnicas
- Ex: "arquitetura von Neumann explicação", "8086 instruction set"
- Uso: Documentação técnica
- Audiência: Desenvolvedores, estudantes avançados

#### 2.1.4. Educacionais
- Ex: "o que é um kernel de sistema operacional", "história da internet Brasil"
- Uso: Conteúdo introdutório
- Audiência: Estudantes, curiosos

### 2.2. Processo de Pesquisa

1. **Brainstorming**: Listar tópicos do artigo
2. **Ferramentas**: Google Keyword Planner, Ahrefs, SEMrush
3. **Análise de Competidores**: O que rankeia para termos similares
4. **Search Intent**: Classificar intenção (informacional, navegacional, transacional)
5. **Priorização**: Volume vs. Relevância vs. Competição

### 2.3. Mapeamento de Keywords

| Tipo de Página | Primary Keyword | Secondary Keywords | Tertiary |
|----------------|-----------------|-------------------|----------|
| Homepage | arquivo técnico preservação | história computação Portugal | documentação software |
| Categoria Hardware | hardware histórico | computadores antigos | processadores vintage |
| Artigo Técnico | [tópico específico] | [variações] | [relacionados] |

---

## 3. SEO On-Page

### 3.1. Title Tags

#### Formato Padrão
```
Título do Artigo | ARQUIVO.EXE
```

#### Regras
- **Comprimento**: 50-60 caracteres máximo
- **Keyword Principal**: Início do título
- **Marca**: No final, separada por pipe
- **Único**: Cada página deve ter title único

#### Exemplos
✅ `Sistema de Arquivos FAT: Origens e Legado | ARQUIVO.EXE`  
✅ `Processador 8086: Arquitetura e Impacto | ARQUIVO.EXE`  
❌ `ARQUIVO.EXE - Sistema de Arquivos FAT` (marca no início)  
❌ `Tudo Sobre FAT Que Você Precisa Saber!!! | ARQUIVO.EXE` (clickbait)

### 3.2. Meta Descriptions

#### Formato
```
Resumo convincente de 150-160 caracteres que inclui keyword principal 
e chama para ação implícita.
```

#### Regras
- **Comprimento**: 150-160 caracteres
- **Keyword**: Incluída naturalmente
- **CTA Implícito**: "Saiba mais", "Entenda", "Descubra"
- **Única**: Cada página com description única

#### Exemplo
```html
<meta name="description" content="Entenda a origem e evolução do sistema 
de arquivos FAT, do MS-DOS aos dias atuais. Especificações técnicas, 
limitações e legado na computação moderna.">
```

### 3.3. Headings (H1-H6)

#### Hierarquia Obrigatória
```markdown
# H1 — Título da Página (1 por página, inclui keyword principal)
## H2 — Seções Principais (keywords secundárias)
### H3 — Subseções (long-tail variations)
#### H4+ — Conforme necessário
```

#### Regras
- Apenas um H1 por página
- Ordem sequencial (não pular níveis)
- Descritivo, não genérico ("Introdução" é ruim)

### 3.4. URLs Amigáveis

#### Formato
```
arquivo.exe/categoria/slug-do-artigo
```

#### Regras
- **Lowercase**: Sempre minúsculas
- **Hyphens**: Usar hífens, não underscores
- **Português**: Manter acentos (codificados na URL)
- **Curto**: Máximo 5 palavras no slug
- **Keywords**: Incluir termo principal

#### Exemplos
✅ `arquivo.exe/hardware/processador-8086-arquitetura`  
✅ `arquivo.exe/software/sistema-arquivos-fat-historia`  
❌ `arquivo.exe/artigo?id=123` (parâmetros)  
❌ `arquivo.exe/Hardware/Processador_8086` (uppercase, underscore)

### 3.5. Conteúdo Otimizado

#### Densidade de Keywords
- **Natural**: 1-2% densidade
- **Posições Estratégicas**:
  - Primeiras 100 palavras
  - Pelo menos um H2
  - Conclusão
  - Alt text de imagens relevantes

#### Evitar
- Keyword stuffing
- Texto escondido
- Cloaking
- Conteúdo duplicado

### 3.6. Links Internos

#### Estratégia
- **Mínimo**: 3-5 links internos por artigo
- **Relevância**: Linkar apenas conteúdo relacionado
- **Âncora**: Texto descritivo (evitar "clique aqui")
- **Profundidade**: Distribuir link juice por todo site

#### Exemplo
```markdown
Bom: "O [processador 8086](/hardware/8086) introduziu..."
Ruim: "Veja mais [aqui](/hardware/8086) sobre o processador."
```

### 3.7. Imagens Otimizadas

#### Nome de Arquivo
✅ `processador-intel-8086-diagrama.png`  
❌ `IMG_1234.png`

#### Alt Text
✅ `Diagrama da arquitetura interna do processador Intel 8086 mostrando unidades de execução e barramentos`  
❌ `imagem do processador`  
❌ (vazio, exceto imagens decorativas)

#### Tamanho
- **Max**: 200KB
- **Formato**: WebP preferencial, PNG para diagramas
- **Lazy Loading**: Habilitado para imagens abaixo da dobra

---

## 4. SEO Técnico

### 4.1. Performance Core Web Vitals

#### Metas
| Métrica | Target | Limite |
|---------|--------|--------|
| LCP (Largest Contentful Paint) | < 2.0s | < 2.5s |
| FID (First Input Delay) | < 50ms | < 100ms |
| CLS (Cumulative Layout Shift) | < 0.05 | < 0.1 |

#### Otimizações
- **Imagens**: Compressão, formatos modernos, dimensões explícitas
- **CSS**: Crítico inline, resto async
- **JS**: Mínimo, defer/async, tree-shaking
- **Server**: CDN, caching, compressão Brotli
- **Fontes**: font-display: swap, subset quando possível

### 4.2. Mobile-First

- Design responsivo obrigatório
- Touch targets: 44x44px mínimo
- Fontes legíveis em mobile (16px base)
- Navigation acessível em telas pequenas
- Testar em dispositivos reais

### 4.3. Schema Markup

#### Tipos Implementar

**Article** (para artigos):
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Título do Artigo",
  "author": {
    "@type": "Person",
    "name": "Nome do Autor"
  },
  "datePublished": "2024-01-15",
  "dateModified": "2024-01-20",
  "publisher": {
    "@type": "Organization",
    "name": "ARQUIVO.EXE",
    "logo": {
      "@type": "ImageObject",
      "url": "https://arquivo.exe/logo.png"
    }
  },
  "description": "Meta description do artigo"
}
```

**BreadcrumbList**:
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [{
    "@type": "ListItem",
    "position": 1,
    "name": "Hardware",
    "item": "https://arquivo.exe/hardware"
  }, {
    "@type": "ListItem",
    "position": 2,
    "name": "Processadores",
    "item": "https://arquivo.exe/hardware/processadores"
  }]
}
```

### 4.4. Sitemap XML

#### Estrutura
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://arquivo.exe/artigo/slug</loc>
    <lastmod>2024-01-20</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

#### Regras
- Incluir apenas páginas canônicas
- Atualizar automaticamente com novo conteúdo
- Submit via Google Search Console
- Manter sob 50MB (dividir se necessário)

### 4.5. Robots.txt

```txt
User-agent: *
Allow: /

# Bloquear áreas administrativas
Disallow: /admin/
Disallow: /api/

# Sitemap location
Sitemap: https://arquivo.exe/sitemap.xml
```

### 4.6. Canonical URLs

Prevenir conteúdo duplicado:
```html
<link rel="canonical" href="https://arquivo.exe/url-canonical" />
```

Casos de uso:
- Parâmetros de tracking (UTM)
- Versões HTTP/HTTPS
- WWW vs non-WWW
- Conteúdo similar

---

## 5. SEO de Conteúdo

### 5.1. Qualidade Editorial como SEO

Fatores de ranking alinhados com qualidade:
- **E-E-A-T**: Experience, Expertise, Authoritativeness, Trustworthiness
- **Profundidade**: Conteúdo abrangente rankeia melhor
- **Atualização**: Conteúdo revisado regularmente
- **Engajamento**: Tempo na página, bounce rate

### 5.2. Estrutura de Conteúdo

#### Intro (Primeiras 100 palavras)
- Contexto do tópico
- Keyword principal
- O que o leitor vai aprender

#### Corpo
- Headings hierárquicos
- Parágrafos curtos (3-5 frases)
- Listas e tabelas para scannability
- Imagens/diagramas ilustrativos

#### Conclusão
- Resumo dos pontos principais
- Keyword secundária
- Call-to-action (ler artigo relacionado)

### 5.3. Conteúdo Evergreen

Priorizar tópicos atemporais:
- ✅ "História do Processador 8086"
- ❌ "Melhores Processadores de 2024"

Manutenção:
- Revisar anualmente
- Atualizar datas e estatísticas
- Corrigir links quebrados

### 5.4. Conteúdo Pillar

Criar páginas pillar para tópicos amplos:

**Exemplo: "História da Computação"**
- Página pillar abrangente
- Links para cluster de artigos relacionados:
  - "Primeiros Computadores Mecânicos"
  - "Era dos Mainframes"
  - "Revolução do PC Pessoal"
  - etc.

---

## 6. Link Building

### 6.1. Estratégia Orgânica

**Foco**: Criar conteúdo linkável naturalmente

**Táticas**:
- Estatísticas originais
- Diagramas exclusivos
- Pesquisas e análises
- Recursos comprehensivos

### 6.2. Outreach Ético

**Permitido**:
- Guest posts em sites relevantes
- Menções em newsletters do nicho
- Parcerias educacionais
- Contribuições em comunidades

**Proibido**:
- Compra de links
- Link schemes
- PBNs (Private Blog Networks)
- Comment spam

### 6.3. Monitoramento

Ferramentas:
- Google Search Console (links inbound)
- Ahrefs/SEMrush (backlink profile)
- Mention (brand mentions)

Métricas:
- Domínios referenciando
- Domain Authority médio
- Anchor text distribution
- Links perdidos/ganhos

---

## 7. SEO Local (Se Aplicável)

### 7.1. Google Business Profile

Se houver entidade física/equipe identificável:
- Criar e otimizar perfil
- Fotos e informações completas
- Responder reviews

### 7.2. NAP Consistency

Name, Address, Phone consistent across:
- Website
- Redes sociais
- Diretórios
- Perfis de autores

---

## 8. Monitoramento e Analytics

### 8.1. Ferramentas

#### Gratuitas
- Google Search Console
- Google Analytics 4
- Bing Webmaster Tools

#### Pagas (Opcional)
- Ahrefs/SEMrush
- Screaming Frog
- Hotjar (UX insights)

### 8.2. KPIs Principais

| Métrica | Target | Frequência |
|---------|--------|------------|
| Organic Traffic | Crescimento MoM | Semanal |
| Keyword Rankings (Top 10) | Aumento | Mensal |
| Click-Through Rate | > 3% | Semanal |
| Bounce Rate | < 60% | Semanal |
| Avg Time on Page | > 2 min | Semanal |
| Backlinks Novos | Crescimento | Mensal |

### 8.3. Relatórios

**Semanal**:
- Tráfego orgânico
- Top páginas
- Queries principais

**Mensal**:
- Ranking keywords
- Backlinks adquiridos
- Technical issues

**Trimestral**:
- Auditoria completa
- Análise competitiva
- Ajustes de estratégia

---

## 9. SEO Internacional (Futuro)

### 9.1. hreflang Implementation

Quando expandir para outros idiomas:
```html
<link rel="alternate" hreflang="pt" href="https://arquivo.exe/pt/page" />
<link rel="alternate" hreflang="en" href="https://arquivo.exe/en/page" />
<link rel="alternate" hreflang="x-default" href="https://arquivo.exe/page" />
```

### 9.2. Considerações

- Conteúdo traduzido, não apenas copiado
- Keywords pesquisadas em cada idioma
- Cultura e contexto localizados

---

## 10. Checklist de Publicação SEO

Antes de publicar cada artigo:

- [ ] Keyword principal definida
- [ ] Title tag otimizada (50-60 chars)
- [ ] Meta description (150-160 chars)
- [ ] URL amigável com keyword
- [ ] H1 único com keyword
- [ ] Headings hierárquicos (H2, H3)
- [ ] 3-5 links internos
- [ ] Imagens com alt text
- [ ] Schema markup implementado
- [ ] Mobile-friendly verificado
- [ ] Performance testada (PageSpeed)
- [ ] Conteúdo original (plagiarism check)

---

## 11. Atualizações de Algoritmo

### 11.1. Monitoramento

- Seguir blogs oficiais (Google Search Central)
- Communities: r/TechSEO, Twitter SEO
- Alertas para mudanças significativas

### 11.2. Resposta

Para atualizações impactantes:
1. Analisar impacto nas métricas
2. Identificar causas prováveis
3. Ajustar táticas se necessário
4. Manter princípios fundamentais

### 11.3. Filosofia

Não perseguir algoritmos. Conteúdo de qualidade + SEO técnico sólido = sucesso sustentável.

---

**Documento Aprovado Por:** Chief Software Architect & Technical Product Manager  
**Data de Criação:** 2024  
**Próxima Revisão:** Sprint 12 ou conforme necessidade

---

*Esta estratégia de SEO é ética, sustentável e focada em longo prazo.*
