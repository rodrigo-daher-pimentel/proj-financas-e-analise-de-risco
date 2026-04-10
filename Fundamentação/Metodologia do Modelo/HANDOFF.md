# Fundamentacao -- Metodologia do Modelo

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e otimizar a receita da UFV Conjunto Belmonte (PE, submercado Nordeste) via BESS, realizando arbitragem de energia no mercado spot brasileiro.

O projeto deve conter tres componentes alinhados com as aulas da disciplina:

| Componente | Metodo | Aula |
|---|---|---|
| Modelo estocastico | Distribuicoes marginais (PLD, FC) por hora + correlacao | Aula 7 (Modelos Probabilisticos) |
| Simulacao | Monte Carlo com SAA (Sample Average Approximation) | Aula 7 (Simulacao + SAA) |
| Otimizacao | Programacao estocastica 2 estagios + CVaR | Aulas 5 (Recurso), 7 (Otim. sob Incerteza), 11 (CVaR) |

A Sprint 2 resolveu o problema sob **informacao perfeita** (LP deterministico por dia, 980 dias, upper bound R$ 5,04M/ano). A Sprint 3 deve resolver sob **incerteza** usando SAA + CVaR na funcao objetivo.

Materiais de referencia: PDFs em `Materiais Teóricos/Análise de Decisão e Risco/`, especialmente Aulas 5, 7 e 11.

---

## Escopo deste Documento

Investigar as questoes metodologicas da transicao da Sprint 2 (informacao perfeita) para a Sprint 3 (otimizacao sob incerteza): geracao de cenarios, formulacao SAA, CVaR na funcao objetivo, e metricas de avaliacao.

---

## O que ja Sabemos

- **SAA (Sample Average Approximation)**: substitui a integral E[Q(x, xi)] por um somatorio sobre S cenarios amostrados. A Aula 7 descreve a convergencia: a solucao aproximada converge para a solucao real a medida que S cresce.
- **CVaR na funcao objetivo**: a Aula 11 define CVaR como medida coerente de risco. A linearizacao de Rockafellar & Uryasev permite incluir CVaR diretamente no LP. A funcao objetivo combinada e: max (1-lambda) * E[R] - lambda * CVaR.
- **VSS (Value of Stochastic Solution)**: diferenca entre a solucao estocastica e a solucao usando o valor esperado dos parametros. Mede o custo de ignorar a incerteza.
- **Insight critico do Bootstrap B**: reamostrar horas independentemente infla o valor do BESS em 4,6x porque destroi a autocorrelacao temporal do PLD. Qualquer gerador de cenarios para SAA deve preservar a estrutura temporal intradiaria.
- **Dados**: Consolidado com 23.520 observacoes horarias (980 dias x 24h). PLD e FC por hora.

---

## Questoes de Investigacao

### Q1 — Geracao de Cenarios: Como Preservar Autocorrelacao Temporal?

O Bootstrap B da Sprint 2 provou que cenarios sem autocorrelacao temporal superestimam o valor do BESS em 4,6x. Para a Sprint 3, os cenarios devem preservar a estrutura temporal do PLD ao longo das 24 horas.

Abordagens possiveis:

- **Reamostragem de dias inteiros (blocos de 24h)**: sortear S dias do historico com reposicao. Preserva tudo (autocorrelacao, correlacao PLD-FC, perfil intradiario). Limitacao: maximo de 980 cenarios unicos. E suficiente para SAA? A Aula 7 sugere que centenas bastam para convergencia.
- **Block bootstrap temporal**: sortear blocos de 24h com reposicao, possivelmente estratificados por mes/estacao. Variante: sortear blocos de dias consecutivos para capturar dependencia inter-dia.
- **Modelo parametrico por hora**: ajustar distribuicoes marginais para cada hora (PLD_h, FC_h) e recombinar usando copulas para preservar correlacao. Mais flexivel (cenarios ilimitados), mas muito mais complexo. Alinha com a Aula 7 (ajuste de distribuicoes)?
- **ARIMA sazonal**: Krishnamurthy et al. (2018) usa ARIMA com sazonalidade para gerar cenarios de preco. Aplicavel ao PLD horario?
- **Cenarios condicionais por mes**: gerar cenarios de dias tipicos de cada mes, preservando a sazonalidade. Combina reamostragem de blocos com estratificacao.

Qual abordagem se alinha melhor com o conteudo das Aulas 7 e 11? A escolha deve ser justificavel pedagogicamente.

### Q2 — Quantos Cenarios Sao Necessarios?

A Aula 7 discute convergencia da SAA. Investigar:

- Qual e o tamanho minimo de S para convergencia aceitavel no nosso problema? (72 variaveis por cenario, ~168 restricoes por cenario)
- Metodo de avaliacao: rodar SAA com S crescente (50, 100, 200, 500, 1000) e verificar estabilidade da funcao objetivo. Quando a variacao cai abaixo de, por exemplo, 2%?
- Com reamostragem de blocos, S esta limitado a 980 cenarios unicos. Se isso for insuficiente, precisamos de um modelo parametrico.
- Trade-off computacional: cada cenario adiciona 72 variaveis e ~168 restricoes ao LP. Com S = 500, o LP tem ~36.000 variaveis -- tratavel por HiGHS. Com S = 5.000, ~360.000 variaveis -- ainda tratavel?

### Q3 — Formulacao do Modelo Estocastico de Dois Estagios

Definir claramente o que e decisao de 1o estagio vs. 2o estagio no contexto do BESS.

Opcoes de 1o estagio:
- **(a) Dimensionamento**: P_max e E_max como variaveis. 2o estagio: despacho horario por cenario. Isso exige incluir o custo de investimento na funcao objetivo.
- **(b) Politica day-ahead**: comprometer um perfil de despacho (carga/descarga por hora) antes de observar a incerteza. 2o estagio: ajustes em tempo real dado o cenario realizado.
- **(c) Sem 1o estagio explicito**: todos os despachos sao de 2o estagio (wait-and-see), e o modelo otimiza a politica media sobre cenarios. Isso e tecnicamente "valor esperado da informacao perfeita" (EVPI), nao programacao estocastica pura.

Qual formulacao se alinha com a Aula 5? Reler a definicao de "decisao sob incerteza com recurso" para escolher.

### Q4 — CVaR na Funcao Objetivo: Mecanica e Impacto

Na Sprint 2, CVaR e calculado a posteriori. Na Sprint 3, entra na funcao objetivo. Investigar a mecanica:

- **Formulacao linearizada (Rockafellar & Uryasev)**:
  ```
  max (1-lambda) * (1/S) * SUM_s R(s) - lambda * [z + 1/(S*(1-alpha)) * SUM_s u(s)]
  s.t. u(s) >= -R(s) - z,  u(s) >= 0
  ```
  Confirmar que esta formulacao esta alinhada com a Aula 11. O sinal e correto (maximizacao de receita, CVaR sobre perdas)?

- **Efeito do lambda**: como lambda afeta o despacho? Hipotese: com lambda > 0, o solver evita estrategias que geram receitas muito altas em alguns cenarios mas muito baixas em outros. O despacho fica mais "conservador" -- talvez cicle menos a bateria para evitar perdas de eficiencia em cenarios desfavoraveis.

- **Fronteira eficiente**: variar lambda de 0 a 1 e tracar E[R] vs. CVaR. Isso gera uma fronteira analoga a de Markowitz (Aula 8). Qual e o formato esperado? Convexa? O "joelho" da curva indica o lambda otimo?

- **Nivel alpha**: tipicamente 95%. Sensibilidade: como o resultado muda com alpha = 90%, 95%, 99%?

### Q5 — VSS (Value of Stochastic Solution)

O VSS mede o custo de ignorar a incerteza. Definicao (Aula 7):

```
VSS = z_SP - z_EV
```

onde z_SP e a receita da solucao estocastica e z_EV e a receita obtida fixando as decisoes nos valores esperados dos parametros.

Subquestoes:
- No contexto do BESS: z_EV seria o despacho otimizado para o "dia medio" (PLD e geracao medios por hora), aplicado a todos os cenarios? O desempenho desse despacho fixo nos cenarios reais seria inferior ao despacho adaptativo.
- VSS alto indica que a incerteza e material e justifica o modelo estocastico. VSS baixo indicaria que um modelo deterministico simples (ex.: Sprint 2 com dia medio) e suficiente.
- Qual VSS esperamos? Os dados da Sprint 2 mostram alta variabilidade (desvio-padrao do delta ~ R$ 22k vs. media de R$ 14k). Isso sugere que a incerteza e material e o VSS sera significativo.

### Q6 — Horizonte de Dados: 980 Dias Sao Suficientes?

O PLD horario existe desde jan/2021. Nossos dados cobrem jul/2023 a mar/2026 (~2,7 anos). Investigar:

- **Ciclos hidrologicos**: o Brasil tem ciclos hidrologicos de 5-7 anos. Com 2,7 anos, nao temos um ciclo completo. O periodo 2023-2026 e representativo de longo prazo?
- **Regime de PLD**: 2023-2024 teve reservatorios relativamente cheios (PLD mais baixo?). 2025 teve seca e PLD mais alto? A distribuicao observada pode nao conter caudas extremas (tipo crise hidrica de 2021).
- **Estacionariedade**: a distribuicao do PLD e do FC e estacionaria ao longo do periodo? Ou ha tendencia (mais solar no sistema, canibalizacao progressiva)?
- **Implicacao para SAA**: se usamos reamostragem de blocos de dias historicos, estamos implicitamente assumindo que o futuro sera parecido com jul/2023-mar/2026. Quanto essa premissa e fragil?

### Q7 — Alinhamento com os Materiais de Aula

O CLAUDE.md exige que o codigo reflita a teoria conforme apresentada em aula. Verificar:

- A formulacao SAA corresponde a da Aula 7 (pag. 8)?
- A linearizacao do CVaR corresponde a da Aula 11?
- O modelo de dois estagios corresponde a Definicao 1 ou 2 da Aula 5?
- Usar as notacoes das aulas (x, y, xi, W, T, h, q) ou adaptar para o contexto (p_c, p_d, SoC, PLD, G)?

---

## Fontes Sugeridas

- **Materiais das aulas** (prioridade maxima):
  - `Materiais Teóricos/Análise de Decisão e Risco/ADR - Aula 5 - Decisao sob Incerteza com Recurso.pdf`
  - `Materiais Teóricos/Análise de Decisão e Risco/ADR - Aula 7 - Otimizacao sob Incerteza.pdf`
  - `Materiais Teóricos/Análise de Decisão e Risco/ADR - Aula 7 - Modelos Probabilisticos e Simulacao.pdf`
  - `Materiais Teóricos/Análise de Decisão e Risco/ADR - Aula 11 - Medidas de Risco.pdf`
- Krishnamurthy et al. (2018): geracao de cenarios ARIMA + SAA para BESS
- Moazeni, Powell & Hajimiragha (2015): Mean-CVaR para operacao de armazenamento
- Birge & Louveaux: "Introduction to Stochastic Programming" (referencia classica)

---

## Criterio de Conclusao

Concluido quando:
1. A abordagem de geracao de cenarios estiver escolhida e justificada (preservacao de autocorrelacao + alinhamento com aulas).
2. A formulacao do modelo de dois estagios estiver completa (1o e 2o estagio, funcao objetivo com CVaR, restricoes).
3. O calculo do VSS estiver definido operacionalmente.
4. O numero de cenarios necessario estiver estimado (convergencia SAA).
5. O alinhamento com os materiais de aula estiver verificado.
