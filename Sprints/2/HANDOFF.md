# HANDOFF — Sprint 2: Correções Pendentes

## Contexto

A correção conceitual (PLD divulgado D-1, FC como única incerteza operacional) e a reconstrução do EDA alteraram a interpretação dos resultados da Sprint 2. O código dos notebooks 1-4 permanece correto — o LP determinístico com informação perfeita não depende da estrutura informacional. As correções são exclusivamente de **narrativa e referências a sprints futuras** nas células Markdown.

## O que o EDA revelou de novo

| Achado | Impacto nos notebooks 1-4 |
|---|---|
| FC tem autocorrelação inter-diária moderada (~0,62 no lag 1) vs. PLD (~0,85) | Muda a interpretação do Bootstrap: dias isolados são aceitáveis para FC (Sprint 3), blocos contíguos necessários apenas para PLD (Sprint 4) |
| FC é estacionário (ADF p=0,0009); PLD é I(1) | Reforça a separação: reamostragem simples para FC, estratificação rigorosa para PLD |
| Seco é o regime de FC mais variável (CV 0,55-0,80), não a transição | Transição domina pelo spread de PLD, não pela incerteza de FC |

## Correções por notebook

### NB1 — Otimização de Despacho

- **Código**: sem alteração.
- **Markdown**: verificar se alguma célula antecipa a Sprint 3 com framing incorreto (e.g., "na próxima etapa, trataremos PLD como incerto"). Se houver, corrigir para: "a Sprint 3 trata o FC como única incerteza (PLD conhecido D-1); a Sprint 4 estende para incerteza conjunta PLD+FC".

### NB2 — Análise de Resultados

- **Código**: sem alteração.
- **Markdown**: verificar se a interpretação do delta como "valor sob incerteza" precisa ser ajustada para "valor com informação perfeita (upper bound)". VaR/CVaR sobre delta permanecem válidos como medidas de risco do upper bound.

### NB3 — Sensibilidades

- **Código**: sem alteração.
- **Markdown**: se houver menção a "dimensionamento como decisão de primeiro estágio na Sprint 3", corrigir para Sprint 4. O dimensionamento estocástico (grid P_max × E_max) pertence à Sprint 4.

### NB4 — Bootstrap

- **Código**: sem alteração.
- **Interpretação a corrigir**:
  - Bootstrap A (blocos de dias inteiros) → gerador de cenários da **Sprint 4** (PLD+FC como par), não da Sprint 3.
  - Sprint 3 usa cenários de **FC apenas** (perfis de 24h amostrados com estratificação mensal, dias isolados aceitáveis dado ACF ~0,62).
  - A lição do Bootstrap B (inflação 4,6× por destruir autocorrelação) permanece válida e se aplica a ambas as sprints — mas por razões diferentes: na Sprint 3, a autocorrelação intradiária do FC (ciclo dia/noite); na Sprint 4, a autocorrelação do PLD.
  - Adicionar menção ao achado do EDA: a autocorrelação inter-diária do FC (~0,62) é significativamente menor que a do PLD (~0,85), o que justifica dias isolados para o FC mas não para o PLD.

## Prioridade

Baixa. As correções são cosméticas — não afetam resultados numéricos nem a validade do upper bound. Recomenda-se fazer antes de iniciar a Sprint 3, para manter consistência narrativa entre os notebooks.
