# Projeto BESS + UFV Belmonte

## Objetivo

Otimizar a receita da UFV Belmonte via sistema de armazenamento (BESS), realizando arbitragem de energia no mercado spot brasileiro. O projeto deve conter: modelo estocastico, simulacao e modelo de decisao/otimizacao.

**Why:** Disciplina de Analise de Decisao e Risco (PUC-Rio, Eng. Producao). O projeto exige os tres componentes acima e deve se alinhar com os metodos ensinados em aula.

## Contexto de Mercado

- **Curtailment solar Nordeste:** 21% da geracao potencial cortada no 1o semestre de 2025, chegando a 36% em ago/2025. Prejuizo acumulado de R$ 3,2 bi em 7 meses (Canal Solar, PV Magazine, 2025).
- **PLD horario 2025:** piso R$ 58,60/MWh, teto R$ 1.542,23/MWh. A volatilidade intradiaria cria o spread para arbitragem com BESS.
- **Custo BESS utility-scale (2025):** ~US$ 110/kWh para sistemas de 4h (BNEF/Ember). Queda de ~40% vs. 2023.
- **Lei 15.269/2025:** reconhece armazenamento como atividade regulada pela ANEEL. Primeiro leilao de BESS previsto para 2026 (min. 30 MW, 4h, 85% eficiencia).

## Dados

- **PLD horario** por submercado (CCEE/ONS) — preco spot do mercado de energia
- **Fator de capacidade horario** do Conj. Belmonte (ONS) — FC_h = Geracao_h / P_instalada
- Correlacao negativa intradiaria: solar gera quando PLD esta baixo, BESS permite deslocar energia para horas de PLD alto

## Formulacao — Progressao Metodologica

O projeto segue uma progressao que adiciona uma camada de complexidade por sprint:

1. **Sprint 2 — Informacao perfeita**: PLD e FC conhecidos. LP deterministico diario. Upper bound teorico.
2. **Sprint 3 — FC estocastico, PLD conhecido**: reflete a realidade operacional do mercado brasileiro (PLD divulgado D-1). Bateria fixa (50 MW / 200 MWh), SAA + CVaR sobre cenarios de FC. Isola o custo da incerteza de geracao solar.
3. **Sprint 4 — PLD + FC estocasticos, dimensionamento como 1o estagio**: problema genuino dois estagios (Aula 5). No horizonte de investimento, ambas as variaveis sao incertas. Decisao here-and-now: tamanho da bateria (P_max, E_max).

Restricoes: limites de potencia, balanco SoC, limites de estado de carga, nao simultaneidade carga/descarga, ciclagem diaria.

## Mapeamento Teorico

| Componente | Metodo | Aula |
|---|---|---|
| Modelo estocastico | SAA sobre cenarios de FC (Sprint 3) e PLD+FC (Sprint 4) | Aula 7 (Modelos Prob.) |
| Simulacao | Reamostragem de perfis historicos com estratificacao mensal | Aula 7 (Simulacao + SAA) |
| Otimizacao | LP estocastico com CVaR na F.O. (Sprint 3) + dois estagios (Sprint 4) | Aulas 5, 7, 11 |
| Analise de risco | Fronteira eficiente E[R] vs. CVaR, VaR, sensibilidade | Aulas 8, 11 |

## Estrutura de Sprints

1. **Sprint 1 — ETL:** PLD + FC + Curtailment horarios, merge por timestamp, Consolidado.parquet
2. **Sprint 2 — Otimizacao deterministica:** LP diario x 980 dias, bootstrap, sensibilidades, EDA
3. **Sprint 3 — Otimizacao estocastica (operacional):** FC como incerteza, PLD conhecido, bateria fixa, SAA + CVaR, VSS, fronteira eficiente
4. **Sprint 4 — Otimizacao estocastica (investimento):** PLD + FC incertos, dimensionamento como 1o estagio, superficie de valor

## Decisoes resolvidas

- **Dados**: coletados via API ONS/CCEE. Consolidado.parquet com 23.520 linhas (980 dias x 24h).
- **BESS**: capacidade fixa (50 MW / 200 MWh) na Sprint 3; dimensionamento como variavel de decisao na Sprint 4.
- **Horizonte**: otimizacao diaria (24h) com ciclagem diaria.
- **Escopo**: apenas solar (UFV Conjunto Belmonte, 455 MW).
- **Incerteza**: FC como unica incerteza operacional (Sprint 3); PLD + FC como incertezas conjuntas no horizonte de investimento (Sprint 4). PLD e conhecido D-1 no mercado brasileiro.

## Referencias

Artigos que fundamentam as escolhas metodologicas do projeto:

1. **Krishnamurthy et al. (2018)** — "Energy Storage Arbitrage Under Day-Ahead and Real-Time Price Uncertainty." IEEE Trans. Power Systems, 33(1), 84-93. *Two-stage SP para arbitragem BESS; stochastic supera deterministico em ate 32%.*
2. **Moazeni, Powell & Hajimiragha (2015)** — "Mean-CVaR Optimal Energy Storage Operation in the Presence of Transaction Costs." IEEE Trans. Power Systems, 30(3), 1222-1232. *Valida Mean-CVaR para storage: reducao substancial de risco com ~1% de perda no retorno esperado.*
3. **Terlouw et al. (2021)** — "A Stochastic Planning Model for BESS Coupled with Utility-Scale Solar PV." Energies, 14(5), 1244. *Two-stage SP para sizing BESS co-located com solar; representacao cronologica do SoC e critica.*
4. **IEEE (2020)** — "Economic Analysis of an Energy Storage System in the Context of Hourly Electricity Spot Price in Brazil." *PLD horario cria oportunidades de arbitragem quantificaveis para BESS.*
5. **Energy (2024)** — "Optimal Dispatch of BESS for Multi-Service Provision in a Co-located PV Plant Considering Battery Ageing." *Degradacao altera significativamente a politica otima de despacho.*
