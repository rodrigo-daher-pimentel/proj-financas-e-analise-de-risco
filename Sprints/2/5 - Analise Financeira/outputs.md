# Sprint 2.5 — Análise Financeira sob Informação Perfeita

Fluxo de caixa de 20 anos e indicadores de viabilidade a partir do delta operacional produzido pela Sprint 2.

## Entregáveis

- `notebook.ipynb` — análise completa
- `resultados_financeiros.parquet` — indicadores consolidados por cenário
- `files/fluxo_caixa_acumulado.png` — VPL acumulado descontado
- `files/tornado_vpl.png` — sensibilidade one-at-a-time do VPL
- `files/heatmap_capex_wacc.png` — superfície VPL sobre (CAPEX, WACC)

## Resultados principais

### Tabela de indicadores

| Cenário | VPL (R$ M) | TIR | Payback desc. | LCOS (R$/MWh) |
|---|---|---|---|---|
| Arbitragem pura, REIDI, Regime A | −138 | −17,6 % | não paga | 330 |
| Arbitragem pura, REIDI, Regime B | −197 | n.a. | não paga | 440 |
| Arbitragem pura, sem REIDI, Regime A | −220 | n.a. | não paga | 484 |
| Stacking (LRCAP), REIDI, Regime A | **+246** | **41,6 %** | **2,8 anos** | 330 |
| Stacking (LRCAP), REIDI, Regime B | +187 | múltiplas raízes | 3,2 anos | 440 |
| Stacking (LRCAP), sem REIDI, Regime A | +164 | múltiplas raízes | 4,5 anos | 484 |

### Delta operacional base

- ΔR anual representativo (média 2024–2025): **R$ 5,14M** (consistente com upper bound declarado R$ 5,04M, IC 95 % 4,60–5,46M).
- Heterogeneidade entre anos: 2024 = R$ 3,37M, 2025 = R$ 6,91M (variação 2×) — reflete volatilidade do spread intradiário do PLD.

### Hierarquia de sensibilidades (tornado)

1. Duração LRCAP (5–15 anos): amplitude R$ 238M
2. Preço LRCAP (R$ 0,83–1,50M/MW.ano): R$ 206M
3. CAPEX (R$ 130–220M): R$ 105M
4. WACC real (8–14 %): R$ 97M
5. OPEX (1,5–3 % CAPEX): R$ 19M
6. ΔR anual (4,60–5,46M): R$ 6M
7. Degradação (1,5–4 % aa): R$ 6M

## Conclusões

1. **Arbitragem pura não viabiliza o BESS** — resultado robusto. VPL negativo em todos os cenários de arbitragem pura, mesmo sob informação perfeita.
2. **O LRCAP é condição necessária e suficiente para viabilidade** — sozinho adiciona cerca de R$ 384M de VPL ao melhor cenário de arbitragem pura.
3. **Risco é regulatório, não operacional** — a precisão da modelagem estocástica do FC (Sprint 3) impacta VPL em ordem de grandeza menor que incertezas sobre duração e preço do LRCAP.
4. **LCOS do projeto (R$ 330/MWh)** é superior ao spread intradiário médio do PLD (R$ 38–212/MWh). A bateria gera valor por disponibilidade (capacidade), não por operação.
5. **Segunda década (anos 11–20) não agrega valor relevante** no cenário base. Arbitragem residual paga apenas OPEX após encerramento do LRCAP.

## Limitações

- Análise determinística; distribuição de VPL requer Monte Carlo multivariado.
- ΔR tratado como constante com degradação de capacidade; não modela tendência estrutural do PLD.
- LRCAP como certeza regulatória; probabilidade de adjudicação não incluída.
- Sensibilidades one-at-a-time; cenários combinados virão na Sprint 4.

## Próximos passos

Sprint 3 — FC estocástico: quantificar desconto do VPL upper bound de R$ 246M sob incerteza da geração solar.
