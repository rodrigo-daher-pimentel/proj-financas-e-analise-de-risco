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

## Formulacao — Dois Estagios com Recurso

- **1o estagio (here and now):** dimensionamento do BESS — capacidade E_max (MWh) e potencia P_max (MW)
- **2o estagio (wait and see):** despacho horario otimo (carga/descarga) por cenario

Funcao objetivo: maximizar E[Receita] - Custo_BESS - Custo_degradacao, com controle de risco via CVaR.

O custo de degradacao penaliza a energia ciclada (R$/MWh throughput), evitando que o otimizador abuse de ciclos de carga/descarga. Papers mostram que ignorar degradacao distorce a politica otima de despacho (Energy, 2024).

Restricoes: limites de potencia, balanco SoC, limites de estado de carga, nao simultaneidade carga/descarga.

## Mapeamento Teorico

| Componente | Metodo | Aula |
|---|---|---|
| Modelo estocastico | Distribuicoes marginais (PLD, FC) por hora + correlacao | Aula 7 (Modelos Prob.) |
| Simulacao | Monte Carlo com SAA | Aula 7 (Simulacao + SAA) |
| Otimizacao | Prog. estocastica 2 estagios + CVaR | Aulas 5, 7 (Otim.), 11 (CVaR) |
| Analise de risco | Fronteira eficiente, VaR, CVaR, sensibilidade | Aulas 8, 11 |

## Estrutura de Notebooks

1. **NB1 — Coleta e ETL:** PLD + FC horarios, merge por timestamp
2. **NB2 — EDA + Modelo Estocastico:** perfis horarios, sazonalidade, ajuste de distribuicoes, correlacao
3. **NB3 — Simulacao Monte Carlo:** N cenarios conjuntos (PLD, FC), validacao, baseline sem BESS
4. **NB4 — Otimizacao (SAA + CVaR):** modelo 2 estagios via PuLP, VSS, linearizacao CVaR
5. **NB5 — Backtest e Sensibilidade:** comparacao com/sem BESS, tornado, fronteira eficiente, viabilidade

## Decisoes pendentes

- Dados ja disponiveis ou coletar via API ONS/CCEE?
- BESS: dimensionamento livre (variavel) ou capacidade fixa?
- Horizonte: otimizacao diaria (24h) ou mensal?
- Escopo: apenas solar (Pitch) ou incluir eolicas?

## Referencias

Artigos que fundamentam as escolhas metodologicas do projeto:

1. **Krishnamurthy et al. (2018)** — "Energy Storage Arbitrage Under Day-Ahead and Real-Time Price Uncertainty." IEEE Trans. Power Systems, 33(1), 84-93. *Two-stage SP para arbitragem BESS; stochastic supera deterministico em ate 32%.*
2. **Moazeni, Powell & Hajimiragha (2015)** — "Mean-CVaR Optimal Energy Storage Operation in the Presence of Transaction Costs." IEEE Trans. Power Systems, 30(3), 1222-1232. *Valida Mean-CVaR para storage: reducao substancial de risco com ~1% de perda no retorno esperado.*
3. **Terlouw et al. (2021)** — "A Stochastic Planning Model for BESS Coupled with Utility-Scale Solar PV." Energies, 14(5), 1244. *Two-stage SP para sizing BESS co-located com solar; representacao cronologica do SoC e critica.*
4. **IEEE (2020)** — "Economic Analysis of an Energy Storage System in the Context of Hourly Electricity Spot Price in Brazil." *PLD horario cria oportunidades de arbitragem quantificaveis para BESS.*
5. **Energy (2024)** — "Optimal Dispatch of BESS for Multi-Service Provision in a Co-located PV Plant Considering Battery Ageing." *Degradacao altera significativamente a politica otima de despacho.*
