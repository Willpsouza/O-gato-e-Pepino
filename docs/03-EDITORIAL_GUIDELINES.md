# ARQUIVO.EXE — Diretrizes Editoriais

**Versão:** 1.0.0  
**Status:** Planejamento  
**Última Atualização:** 2024

---

## 1. Propósito das Diretrizes

Este documento estabelece os padrões editoriais que garantem consistência, qualidade e identidade em todo conteúdo publicado no ARQUIVO.EXE. Seguir estas diretrizes não é opcional — é requisito para publicação.

---

## 2. Princípios Editoriais Fundamentais

### 2.1. Precisão Factual

- Toda afirmação deve ser verificável
- Fontes devem ser citadas adequadamente
- Incertezas devem ser declaradas explicitamente
- Especulação deve ser identificada como tal
- Correções devem ser publicadas transparentemente

### 2.2. Profundidade Adequada

- Superficialidade é inimiga do arquivo
- Explicar "porquê" além de "o quê"
- Contexto histórico é obrigatório quando relevante
- Detalhes técnicos importam
- Não subestimar a inteligência do leitor

### 2.3. Clareza na Complexidade

- Linguagem técnica correta, mas explicada
- Jargão permitido com definição prévia
- Estrutura lógica e progressiva
- Exemplos concretos para conceitos abstratos
- Resumo executivo para artigos longos

### 2.4. Atemporalidade

- Evitar referências temporais excessivas ("atualmente", "hoje em dia")
- Focar em fundamentos que permanecem
- Atualizar conteúdo quando necessário
- Indicar data de publicação e revisão claramente

---

## 3. Estrutura Padrão de Artigos

### 3.1. Template Obrigatório

```markdown
# Título do Artigo

**Resumo:** 2-3 sentences que capturam a essência do artigo.

**Tempo de Leitura:** X minutos  
**Nível:** Iniciante / Intermediário / Avançado  
**Publicado:** YYYY-MM-DD  
**Revisado:** YYYY-MM-DD  

---

## Contexto Histórico

[Obrigatório] Situar o leitor no tempo e espaço. Quando, onde, por que este 
tópico é relevante? Qual era o cenário tecnológico da época?

## Especificação Técnica

[Obrigatório para artigos técnicos] Detalhes concretos, especificações, 
arquitetura, implementação. Dados precisos e verificáveis.

## Análise e Impacto

[Obrigatório] Por que isso importa? Qual foi o impacto na indústria? Como 
influenciou desenvolvimentos posteriores?

## Legado

[Obrigatório] O que permanece hoje? Como isso se relaciona com tecnologia 
contemporânea? Lições aprendidas?

## Referências e Fontes

[Obrigatório] Lista completa de fontes consultadas, documentações originais, 
artigos relacionados.

## Veja Também

[Recomendado] Links para artigos relacionados dentro do ARQUIVO.EXE.
```

### 3.2. Seções Opcionais (quando aplicável)

- **Biografia**: Para artigos sobre pessoas
- **Linha do Tempo**: Para eventos sequenciais complexos
- **Glossário**: Para artigos com muitos termos técnicos
- **FAQ**: Para tópicos com perguntas frequentes
- **Mitocommon**: Para desmistificar concepções erradas
- **Código/Exemplos**: Para documentação técnica prática

---

## 4. Padrões de Escrita

### 4.1. Títulos

#### Formato
- **Bom**: "O Sistema de Arquivos FAT: Origens e Legado"
- **Ruim**: "Tudo Sobre FAT Que Você Precisa Saber"
- **Péssimo**: "Você Não Vai Acreditar Neste Sistema de Arquivos!"

#### Regras
- Máximo 70 caracteres
- Sem clickbait
- Descritivo e específico
- Incluir termo-chave principal
- Capitalização: Apenas primeira letra e próprios

### 4.2. Primeiros Parágrafos

- Resumo deve aparecer antes da primeira seção
- 2-3 frases máximo
- Capturar essência sem spoilers completos
- Incluir contexto temporal quando relevante

### 4.3. Corpo do Texto

#### Parágrafos
- 3-5 frases por parágrafo
- Uma ideia principal por parágrafo
- Transições suaves entre parágrafos
- Evitar parágrafos de uma frase apenas

#### Sentenças
- Preferir voz ativa
- Variar comprimento para ritmo
- Máximo 30 palavras por sentença (média)
- Evitar subordinadas excessivas

#### Vocabulário
- Técnico quando preciso
- Acessível quando possível
- Definir termos na primeira menção
- Evitar repetição excessiva

### 4.4. Tom e Estilo

#### Permitido
- Primeira pessoa do plural ("vamos examinar")
- Segunda pessoa sparingly ("você pode observar")
- Voz passiva apenas quando objeto é mais importante que sujeito
- Humor seco e técnico (uso moderado)

#### Proibido
- Gírias contemporâneas
- Expressões excessivamente informais
- Sarcasmo que possa ser mal interpretado
- Opinião pessoal não fundamentada
- Sensacionalismo

### 4.5. Números e Dados

- Usar algarismos para dados técnicos (128KB, não "cento e vinte e oito KB")
- Por extenso para números pequenos em narrativa ("três anos depois")
- Sempre incluir unidades
- Converter para métrico quando possível, manter original entre parênteses
- Datas no formato YYYY-MM-DD em metadados

---

## 5. Citações e Referências

### 5.1. Sistema de Citação

Usar estilo adaptado APA:

**No texto:**
> Segundo Tanenbaum (1987), a arquitetura...

**Na lista de referências:**
> Tanenbaum, A. S. (1987). *Operating Systems: Design and Implementation*. Prentice-Hall.

### 5.2. Tipos de Fonte

#### Primárias (Preferir)
- Documentações originais
- Patentes
- Especificações técnicas
- Código fonte original
- Entrevistas diretas

#### Secundárias (Aceitável)
- Livros técnicos publicados
- Artigos acadêmicos revisados por pares
- Documentações oficiais preservadas

#### Terciárias (Evitar como fonte única)
- Wikis abertas (Wikipedia como ponto de partida apenas)
- Fóruns e comunidades
- Blogs não verificados
- Redes sociais

### 5.3. Formato de Referências

```markdown
## Referências

1. **Autor**. *Título*. Publicação, Ano. URL (se disponível)
2. **Organização**. *Documento*. Versão, Data. URL
3. **Entrevistado**. Entrevista por **Entrevistador**. Data. URL/Arquivo
```

### 5.4. Links

- URLs completas e funcionais
- Usar archive.org para links históricos quando original indisponível
- Indicar data de acesso para fontes online
- Texto âncora descritivo (evitar "clique aqui")

---

## 6. Elementos Visuais no Texto

### 6.1. Código e Comandos

#### Inline
Usar crases simples: `comando` ou `variavel`

#### Blocos de Código
````markdown
```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```
````

#### Regras para Código
- Sempre especificar linguagem
- Comentários explicativos quando necessário
- Manter formatação original quando histórico
- Sintaxe destacada quando possível

### 6.2. Tabelas

| Coluna 1 | Coluna 2 | Coluna 3 |
|----------|----------|----------|
| Dado 1   | Dado 2   | Dado 3   |

- Cabeçalhos descritivos
- Alinhamento consistente
- Não usar para layout
- Manter simples e legível

### 6.3. Imagens e Diagramas

```markdown
![Descrição alternativa obrigatória](caminho/imagem.png)
*Legenda: Explicação contextual da imagem.*
```

**Regras:**
- Alt text obrigatório e descritivo
- Legenda abaixo da imagem
- Créditos quando necessário
- Formato: PNG para diagramas, JPG para fotos
- Tamanho otimizado (<200KB ideal)

### 6.4. Citações em Bloco

> Texto citado vai aqui. Mantenha citações diretas entre aspas dentro do bloco se for citação dentro de citação.
>
> — Autor, *Obra*, Ano

---

## 7. SEO Editorial

### 7.1. Palavras-Chave

- Identificar 3-5 keywords principais antes de escrever
- Distribuir naturalmente pelo texto
- Incluir no título, subtítulos e primeiro parágrafo
- Não fazer keyword stuffing

### 7.2. Meta Description

- 150-160 caracteres
- Resumo convincente do conteúdo
- Incluir palavra-chave principal
- Chamada implícita para leitura

### 7.3. Headings Hierárquicas

```markdown
# H1 — Título do Artigo (apenas um)
## H2 — Seções Principais
### H3 — Subseções
#### H4 — Quando necessário (uso sparing)
```

- Nunca pular níveis
- Cada H2 deve ter conteúdo substancial
- H3+ apenas quando estrutura exigir

### 7.4. Links Internos

- Linkar para artigos relacionados do arquivo
- Texto âncora descritivo
- 3-5 links internos por artigo (mínimo)
- Manter relevância temática

---

## 8. Processo Editorial

### 8.1. Fluxo de Publicação

```
[Rascunho] → [Revisão Técnica] → [Revisão Editorial] → [Aprovação] → [Publicação]
```

### 8.2. Checklist Pré-Publicação

- [ ] Estrutura segue template obrigatório
- [ ] Todas as seções obrigatórias presentes
- [ ] Fontes verificadas e citadas
- [ ] Sem erros ortográficos ou gramaticais
- [ ] Links funcionando
- [ ] Imagens com alt text e legenda
- [ ] Metadados completos
- [ ] SEO básico implementado
- [ ] Tom de voz adequado
- [ ] Aprovado por revisor técnico

### 8.3. Revisão Técnica

- Verificar precisão factual
- Confirmar especificações técnicas
- Validar comparações e benchmarks históricos
- Aprovar ou solicitar correções

### 8.4. Revisão Editorial

- Verificar aderência a diretrizes
- Avaliar clareza e fluidez
- Confirmar tom de voz
- Aprovar ou solicitar ajustes

---

## 9. Manutenção de Conteúdo

### 9.1. Ciclo de Revisão

- **Artigos Técnicos**: Revisar anualmente
- **Artigos Históricos**: Revisar bienalmente
- **Biografias**: Revisar conforme novos dados
- **Notícias/Efêmeros**: Não aplicar (não publicamos)

### 9.2. Indicadores de Revisão Necessária

- Fontes originais tornaram-se disponíveis
- Novas informações históricas descobertas
- Erros reportados por leitores
- Links quebrados (>10% das referências)
- Mudanças na compreensão histórica

### 9.3. Processo de Atualização

1. Identificar necessidade de revisão
2. Documentar mudanças propostas
3. Revisar conteúdo afetado
4. Atualizar data de revisão
5. Adicionar nota de atualização se significativo
6. republicar com changelog

### 9.4. Notas de Atualização

Quando mudanças substantivas forem feitas:

```markdown
> **Nota de Atualização (YYYY-MM-DD):** Este artigo foi revisado para 
> incluir novas informações sobre [tópico]. Seções atualizadas: [lista].
```

---

## 10. Estilo Específico por Tipo de Conteúdo

### 10.1. Documentação Técnica

- Foco em precisão e reprodutibilidade
- Especificações exatas
- Exemplos testados quando possível
- Advertências claras sobre limitações

### 10.2. Análise Histórica

- Contexto temporal detalhado
- Múltiplas perspectivas quando existirem
- Separação clara entre fato e interpretação
- Fontes primárias privilegiadas

### 10.3. Biografias

- Cronologia clara
- Conquistas e contribuições específicas
- Contexto da época
- Fontes biográficas confiáveis

### 10.4. Estudos de Caso

- Problema claro definido
- Solução documentada
- Resultados mensuráveis quando possível
- Lições extraídas explícitas

### 10.5. Comparativos

- Critérios de comparação explícitos
- Contexto justo para cada item
- Dados verificáveis
- Conclusões fundamentadas

---

## 11. Erros Comuns a Evitar

### 11.1. Fatais (Impedem Publicação)

- Afirmações factuais incorretas
- Plágio ou atribuição inadequada
- Especulação apresentada como fato
- Fontes não verificáveis como base principal

### 11.2. Graves (Requerem Correção)

- Erros ortográficos múltiplos
- Links quebrados
- Estrutura fora do template
- Tom de voz inadequado

### 11.3. Menores (Corrigir Quando Notado)

- Formatação inconsistente
- Repetição de palavras
- Frases muito longas
- SEO subótimo

---

## 12. Exemplos Práticos

### 12.1. Bom vs. Ruim: Abertura

**✅ Bom:**
> O MS-DOS, lançado em 1981, tornou-se o sistema operacional dominante para computadores pessoais IBM PC compatíveis durante a década de 1980. Sua arquitetura de 16 bits e interface de linha de comando definiram uma geração de computação pessoal.

**❌ Ruim:**
> O DOS foi um sistema operacional muito importante que todo mundo usava antigamente. Foi criado pela Microsoft e fez muito sucesso nos PCs.

### 12.2. Bom vs. Ruim: Citação Técnica

**✅ Bom:**
> Segundo a documentação original da Intel (1978), o 8086 suportava endereçamento de até 1MB de memória através de seu barramento de 20 bits¹.

**❌ Ruim:**
> O 8086 podia acessar mais ou menos 1MB de memória, se não me engano.

### 12.3. Bom vs. Ruim: Tom Opinativo

**✅ Bom:**
> A decisão da IBM de usar componentes off-the-shelf provou-se controversa. Enquanto acelerou o time-to-market, também permitiu que competidores criassem clones compatíveis².

**❌ Ruim:**
> A IBM errou feio ao usar componentes genéricos. Qualquer um poderia copiar!

---

## 13. Glossário de Termos Editoriais

- **Lead**: Primeiro parágrafo/resumo do artigo
- **Subheading**: Títulos de seções (H2, H3, etc.)
- **Pull Quote**: Citação destacada do texto
- **Sidebar**: Informação complementar em caixa separada
- **Changelog**: Registro de alterações em atualizações

---

## 14. Conformidade e Exceções

### 14.1. Adesão Obrigatória

Todos os colaboradores devem seguir estas diretrizes. Não há exceções automáticas.

### 14.2. Solicitação de Exceção

Exceções podem ser solicitadas quando:
- Natureza do conteúdo exige variação
- Preservação de documento histórico requer formato original
- Parceria editorial com requisitos diferentes

Processo:
1. Documentar exceção solicitada
2. Justificar razão
3. Aprovação do Product Manager
4. Registrar em DECISIONS.md

### 14.3. Violações

Violações repetidas resultam em:
- Primeira ocorrência: Feedback e orientação
- Segunda ocorrência: Treinamento adicional
- Terceira ocorrência: Revisão de participação no projeto

---

**Documento Aprovado Por:** Chief Software Architect & Technical Product Manager  
**Data de Criação:** 2024  
**Próxima Revisão:** Sprint 12 ou conforme necessidade

---

*Estas diretrizes são vivas. Sugestões de melhoria devem ser submetidas para revisão trimestral.*
