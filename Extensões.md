# Extensões do Projeto

Extensões que fortalecem o core metodológico do projeto (modelo estocástico, simulação, otimização) sem adicionar complexidade fora de escopo. Extensões são incorporadas apenas se o cronograma permitir.

**Nota**: o dimensionamento contínuo no primeiro estágio, anteriormente listado aqui como extensão, foi promovido a Sprint 4 — modelo dois estágios completo com PLD + FC como incertezas conjuntas e (P_max, E_max) como variáveis de decisão de 1o estágio. Ver `Sprints/4/HANDOFF.md` e `Abordagens de Otimização.md`, seção 5.

## Extensão prioritária

### 1. Curtailment específico de Belmonte (COFF/ONS)

Enriquece os **dados de entrada** do modelo com um segundo pilar de receita (carga a custo zero), sem alterar a estrutura metodológica. O ETL já foi iniciado (Sprint 1).

O dataset de COFF desagrega eventos de corte por razão (`cod_razaorestricao`): restrição no parecer de acesso, razão energética, requisitos de confiabilidade e indisponibilidade. Restrição de acesso e razão energética representam energia recuperável pelo BESS a custo zero; indisponibilidade não gera energia para armazenar.

**Magnitudes**: curtailment solar no Nordeste projetado em 23,5% médio para 2026 (ONS), com 96% classificado como estrutural até 2029.

**Dados**: `restricao_coff_fotovoltaica` (ONS Dados Abertos), parcialmente coletado em `Sprints/1/ETL/Curtailment/`.

**Implementação**: o LP atual tem uma única variável de carga `c_t ≤ G_t` com custo de oportunidade PLD_t. A extensão decompõe a carga em duas variáveis:

```
c_t^solar ≤ G_t                   custo de oportunidade = PLD_t
c_t^curt  ≤ curtailment_mw(t)     custo de oportunidade = 0
```

A dinâmica do SoC absorve ambas: `SoC_{t+1} = SoC_t + η_c × (c_t^solar + c_t^curt) − d_t / η_d`. A função objetivo e o delta permanecem `Σ_t (d_t − c_t^solar) × PLD_t` — Q_c e P_contrato continuam se cancelando porque `c_t^curt` não aparece no settlement de t (energia curtailada nunca foi injetada na rede naquele instante). O curtailment aumenta ΔR indiretamente: a energia gratuita abastece o SoC sem sacrificar receita spot, viabilizando descargas maiores em horários de PLD alto. Requer integração do COFF no Consolidado (`Sprints/1/ETL/Curtailment/HANDOFF.md`) e filtragem por `cod_razaorestricao` (apenas restrição de acesso e razão energética são recuperáveis). Aplicável tanto à Sprint 3 quanto à Sprint 4.

## Extensões secundárias (se o cronograma permitir)

As extensões abaixo adicionam complexidade fora do core metodológico. Registradas como referência para eventual incorporação futura.

- **Dimensionamento contínuo no LP**: tratar (P_max, E_max) como variáveis contínuas dentro do LP da Sprint 4, em vez do grid paramétrico discreto. Ganho: exploração completa do espaço de decisão.
- **Tendência de canibalização do spread**: verificar se o spread intradiário do PLD cai ao longo do período amostral (jul/2023–mar/2026) com a expansão solar. Regressão simples com dados existentes.
- **Degradação calendária com temperatura**: modelar perda de eficiência e vida útil por temperatura do semiárido. Requer dados de temperatura (INMET ou NASA POWER).
- **Stress testing**: decompor os 5% piores e melhores dias para entender drivers de valor extremo. Análise sobre dados existentes da Sprint 2.
- **Revenue stacking (LRCAP)**: receita fixa de capacidade via leilão (Portaria MME 878/2025). Cenário adicional na análise financeira.
- **Cenário de contratação realista**: modelar exposição parcial ao spot (autoproducão + PPA).
- **Cenários tributários**: VPL sob diferentes regimes (REIDI, pós-2030, IBS/CBS).

---

## Ranking de adições da auditoria acadêmica (2026-04-21)

Lista ranqueada de adições que fortalecem a defensibilidade acadêmica do trabalho, derivada de revisão sistemática da literatura 2020–2026 (22 fontes Tier A revisadas por pares, 8 Tier B setoriais). Cada item informa: (i) o que é, (ii) por que importa, (iii) esforço em células de notebook, (iv) sprint de aplicação, (v) referências-chave. Priorização por ganho acadêmico por unidade de esforço.

| # | Adição | Sprint | Esforço | Severidade | Referência-chave |
|---|---|---|---|---|---|
| 1 | Calibrar bloco do bootstrap (Politis-White 2004) | 2 | Baixo (2-3 células) | Warning | POLITIS; WHITE (2004) |
| 2 | Desagregar curtailment por razão de restrição | 2, 3, 4 | Médio (5-8 células) | Blocker | BRASIL (2025); ANEEL (2022) |
| 3 | Choques estocásticos sobre PLD na Sprint 3 | 3 | Médio (4-6 células) | Warning | WU; XU; ANDERSON (2025) |
| 4 | Validação out-of-sample walk-forward | 3 | Médio (10-15 células) | Blocker | SHAPIRO et al. (2021) |
| 5 | Modelar dependência conjunta PLD x FC na Sprint 4 | 4 | Médio (8-12 células) | Blocker | AWAD et al. (2021) |
| 6 | Benchmark LP vs. MIP em amostra de 20 dias | 2 | Baixo (3-5 células) | Warning | PRAT; LUSBY; PINSON (2025) |
| 7 | LRCAP como primeira etapa na Sprint 4 | 4 | Alto (15-25 células) | Warning | ABSAE (2025); EIXOS (2025) |
| 8 | Eficiência ATB NREL (0,85 central, faixa 0,80-0,90) | 2, 3, 4 | Baixo (1-2 células) | Warning | COLE; KARMAKAR (2024) |
| 9 | Horizonte e valor residual documentados na Sprint 4 | 4 | Baixo (1-2 células + texto) | Warning | SHAPIRO et al. (2021) |
| 10 | Sensibilidade CVaR em alpha ∈ {0,90, 0,95, 0,99} | 3 | Baixo (3-5 células) | Warning | ROCKAFELLAR; URYASEV (2000) |

**Detalhamento por item**: os achados correspondentes estão distribuídos nas seções "Achados da Auditoria Acadêmica" dos blocos `Fundamentação/Metodologia do Modelo/PESQUISA.md` (itens 1, 3, 4, 5, 10), `Fundamentação/PLD/PESQUISA.md` (item 3), `Fundamentação/Fator de Capacidade e Curtailment/PESQUISA.md` (item 2), `Fundamentação/Modelagem do BESS/PESQUISA.md` (itens 6, 8), `Fundamentação/Enquadramento Regulatório/PESQUISA.md` (itens 2, 7), `Fundamentação/Premissas Financeiras e Viabilidade/PESQUISA.md` (itens 7, 9) e `Fundamentação/Preço Capturado e Canibalização/PESQUISA.md` (item 5).

## Referências bibliográficas da auditoria

- ABSAE. Baterias podem gerar economia superior a R$ 3 bilhões por ano no Leilão de Reserva de Capacidade. 2025.
- ANEEL. Resolução Normativa nº 1.030, de 26 de julho de 2022.
- ANEEL. Leilões de Reserva de Capacidade de 2026. 2026.
- AWAD, A. S. A. et al. A Stochastic Planning Model for Battery Energy Storage Systems Coupled with Utility-Scale Solar Photovoltaics. *Energies*, v. 14, n. 5, p. 1244, 2021.
- BRASIL. Lei nº 15.269, de 24 de novembro de 2025.
- COLE, W.; KARMAKAR, A. *Cost Projections for Utility-Scale Battery Storage: 2024 Update*. NREL Technical Report NREL/TP-6A40-93281, 2024.
- DUPACOVA, J.; GROEWE-KUSKA, N.; ROEMISCH, W. Scenario reduction in stochastic programming. *Computational Optimization and Applications*, v. 24, p. 203–220, 2003.
- EKISTICA; ARENA; CEFC. *Generator Operations Series Report 6: Unlocking Curtailed Solar Energy on the NEM Through Storage*. 2022.
- FÜLLNER, C.; REBENNACK, S. Stochastic Dual Dynamic Programming and Its Variants: A Review. *SIAM Review*, 2023.
- IEA. Cost of Capital Observatory — Brazil solar WACC 10,75%. 2024.
- INSTITUTO ACENDE BRASIL. Cortes de geração: o novo (e preocupante) normal. 2025.
- KRISHNAMURTHY, D. et al. Energy Storage Arbitrage Under Day-Ahead and Real-Time Price Uncertainty. *IEEE TPWRS*, v. 33, n. 1, p. 84–93, 2018.
- LEITE, A. L. S.; LIMA, M. V. A. A GARCH Model to Understand the Volatility of the Electricity Spot Price in Brazil. *IJEEP*, v. 13, n. 5, p. 332–338, 2023.
- MACEIRA, M. E. P. et al. Ten years of application of stochastic dual dynamic programming in Brazil — NEWAVE. *EPSR*, 2008.
- MOAZENI, S.; POWELL, W. B.; HAJIMIRAGHA, A. H. Mean-Conditional Value-at-Risk Optimal Energy Storage Operation. *IEEE TPWRS*, v. 30, n. 3, p. 1222–1232, 2015.
- POLITIS, D. N.; ROMANO, J. P. The Stationary Bootstrap. *JASA*, v. 89, n. 428, p. 1303–1313, 1994.
- POLITIS, D. N.; WHITE, H. Automatic Block-Length Selection for the Dependent Bootstrap. *Econometric Reviews*, v. 23, n. 1, p. 53–70, 2004.
- PRAT, E.; LUSBY, R.; PINSON, P. Sufficient A Priori Conditions for the Linear Relaxation of the Energy Storage Scheduling Problem. arXiv:2508.12999, 2025.
- ROCKAFELLAR, R. T.; URYASEV, S. Optimization of Conditional Value-at-Risk. *Journal of Risk*, v. 2, n. 3, p. 21–41, 2000.
- SANTOS, T. N. et al. Hourly pricing and day-ahead dispatch setting in Brazil: the DESSEM model. *EPSR*, v. 189, 2020.
- SHAPIRO, A.; DENTCHEVA, D.; RUSZCZYŃSKI, A. *Lectures on Stochastic Programming: Modeling and Theory*. 3. ed. SIAM, 2021.
- WU, Y.; XU, B.; ANDERSON, J. Energy Storage Arbitrage Under Price Uncertainty: Market Risks and Opportunities. arXiv:2501.08472, 2025.
- XU, B. et al. Factoring the Cycle Aging Cost of Batteries Participating in Electricity Markets. *IEEE TPWRS*, 2018 (arXiv:1707.04567).
