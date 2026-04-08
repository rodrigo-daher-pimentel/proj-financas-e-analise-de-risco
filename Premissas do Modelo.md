# Premissas do Modelo — BESS + UFV Belmonte

Documento consolidando os parâmetros financeiros, regulatórios e de engenharia que fundamentam as escolhas do modelo de otimização. Baseia-se nas pesquisas realizadas em `Fundamentação/` (8 blocos de PESQUISA.md).

---

## 1. Parâmetros do BESS

| Parâmetro | Valor no modelo | Faixa realista (pesquisa) | Nota |
|---|---|---|---|
| Potência máxima (P_max) | 50 MW | 25–75 MW | Cobre ~11% do complexo ONS (455 MW = Belmonte I + II) |
| Capacidade (E_max) | 200 MWh | 100–300 MWh | Razão 1:4 (4h) é padrão da indústria |
| SoC mínimo | 10% (20 MWh) | 5–20% | Preserva vida útil |
| Eficiência round-trip | 90% (upper bound) | 80–90% | NREL ATB 2024: 85%. Campo (Accure): 70–80% |
| Degradação por ciclo | Não modelada | ~0,02% capacidade/ciclo (LFP) | Custo equivalente: ~R$ 110/MWh de throughput |
| Ciclagem | Diária (SoC₀ = SoC₂₃) | 0,5–1,5 ciclos/dia | Justificada para BESS 4h; relaxar para semanal adiciona ~2–5% |
| Carga | Apenas geração própria | Conservadora, justificada | Dual tariff TUSD/TUST inviabiliza carga pela rede |
| Não-simultaneidade | Sem variáveis binárias | Correto com PLD > 0 e eta_rt < 1 | PLD piso regulatório positivo garante relaxação LP exata |

### Estrutura de informação

O PLD horário é divulgado pela CCEE no dia anterior (D-1). No modelo operacional (Sprint 3), o PLD é tratado como **parâmetro determinístico** — informação disponível ao decisor antes do despacho. A única variável de incerteza no nível operacional é o **fator de capacidade** (geração solar). No modelo de investimento (Sprint 4), ambos são incertos no horizonte de anos.

### Sensibilidades recomendadas

| Parâmetro | Valores a testar |
|---|---|
| eta_rt | {80%, 85%, 90%} |
| E_max (MWh) | {50, 100, 150, 200, 250, 300} |
| P_max (MW) | {25, 50, 75} |
| c_deg (R$/MWh throughput) | {0, 55, 110, 165} |

---

## 2. Premissas Financeiras

### CAPEX

| Cenário | Custo unitário (US$/kWh) | Custo total (200 MWh) | Premissa |
|---|---|---|---|
| Global FOB (BNEF 2025) | 110 | US$ 22M (~R$ 125M) | Sem impostos, sem BOS local |
| Brasil com REIDI | 130–155 | R$ 150–180M | Lei 15.269: II zero, PIS/COFINS isento |
| Brasil sem REIDI | 170–200 | R$ 200–240M | Cascata tributária plena (~40–60% sobre CIF) |

O CAPEX de US$ 110/kWh citado nos HANDOFFs é o custo FOB global, não o custo instalado no Brasil. A faixa **R$ 150–180M com REIDI** é a referência mais provável para projetos enquadrados na Lei 15.269/2025.

### OPEX

| Item | Valor estimado (R$/ano) |
|---|---|
| O&M fixo (monitoramento, manutenção, augmentation) | 3,5–5,0M |
| Seguro | 0,5–0,9M |
| HVAC (consumo elétrico adicional no semiárido) | 0,3–0,7M |
| Provisão para substituição de inversores (ano 10–12) | 0,8–1,2M |
| Encargos de rede (TUSD/TUST) | Pendente de regulamentação |
| **Total (sem encargos de rede)** | **5,1–7,8M** |

Dado crítico: a receita de arbitragem pura (R$ 5,27M/ano, upper bound Sprint 2) mal cobre o OPEX estimado.

### Taxa de desconto

| Cenário | WACC real | Premissa |
|---|---|---|
| Base | 10% | Sem alavancagem BNDES, risco BESS |
| Otimista | 8% | 60–70% de dívida BNDES (TLP + 1,3–2,5%) |
| Conservador | 12% | Projeto merchant puro, sem contrato de capacidade |

WACC regulatório ANEEL (geração, 2026): 8,00% real após impostos. BESS exige prêmio de 2–4 p.p. por risco tecnológico.

### Vida útil e degradação

- **LFP a 80% DoD**: ~6.000 ciclos completos até 80% de capacidade (EoL)
- **1 ciclo/dia**: vida de ~16 anos
- **1,5 ciclos/dia** (arbitragem + capacidade): ~11 anos
- **Augmentation** (reposição parcial de módulos): anos 8–12, custo embutido no FOM (NREL: 2,5% do CAPEX/ano)
- **Substituição de inversores**: anos 10–12, ~US$ 50–80/kW

### Viabilidade — arbitragem pura vs. revenue stacking

| Métrica | Arbitragem pura | Com LRCAP (capacidade) |
|---|---|---|
| Receita anual | R$ 5,27M (upper bound) | R$ 5,27M + R$ 62,5M = ~R$ 68M |
| Payback simples | 28–45 anos (excede vida útil) | 2–4 anos |
| Break-even CAPEX | US$ 36/kWh (impossível hoje) | US$ 467/kWh (amplamente viável) |

**Conclusão**: arbitragem pura de energia não viabiliza o BESS no mercado brasileiro atual. A viabilidade depende de **revenue stacking** — empilhar arbitragem com receita de capacidade (LRCAP), curtailment evitado e, futuramente, serviços ancilares. Esse resultado é consistente com a literatura internacional (EPE, Lazard, World Bank).

Para o projeto acadêmico, a receita de arbitragem isolada é uma métrica válida para quantificar o valor da flexibilidade temporal. A análise de viabilidade com revenue stacking é complementar.

---

## 3. Premissas Regulatórias

### Marco legal

- **Lei 15.269/2025**: sancionada em **24 de novembro de 2025** (não abril, como indicado em alguns HANDOFFs). Define armazenamento como atividade regulada distinta. Permite co-localização, REIDI para BESS (2026–2030, teto R$ 1 bi/ano), II zero para baterias.
- **ANEEL**: prazo de 12 meses para regulamentar (expira nov/2026). NT 13/2025 define três modalidades de SAE (co-localizado, associado, autônomo).
- **LRCAP 2026**: primeiro leilão de baterias previsto para abr–jun/2026. Requisitos: 30 MW mínimo, 4h, 85% eficiência, grid-forming, contratos 10 anos.

### Classificação das premissas do modelo

| Premissa | Status regulatório | Risco | Decisão |
|---|---|---|---|
| BESS co-localizado com UFV | Permitido (Lei 15.269, outorga Sol de Brotas 7) | Baixo | Manter |
| Carga apenas com geração própria | Conservadora, sem impedimento legal | Baixo | Manter |
| Medição conjunta (injeção líquida) | NT 13/2025 define SAE co-localizado assim | Baixo | Manter |
| Venda no spot (PLD) | Depende de regras de liquidação CCEE (em elaboração) | Médio | Declarar como simplificação |
| Sem TUSD/TUST sobre armazenamento | NT 13/2025 propõe isenção de encargos setoriais | Médio | Declarar; cenário de risco se regulamentação divergir |
| Sem ICMS sobre carga própria | Sem jurisprudência para BESS estacionário | Médio | Declarar como hipótese |
| Operação livre hora a hora | Depende de restrições operacionais do ONS | Médio | Manter |
| 100% de exposição ao spot | Belmonte opera sob autoproducão (RIMA) | Alto | Declarar explicitamente como cenário acadêmico |

---

## 4. Dados da Usina — Divergências com o Modelo

| Parâmetro | Modelo do projeto | Dado real (DF 2024) | Tratamento |
|---|---|---|---|
| Capacidade | 50 MW (P_max BESS) | 455 MW no ONS (Belmonte I 155 MW + Belmonte II ~300 MW) | BESS cobre ~11%; CJU_PEBELM = 455 MW |
| Regime de venda | 100% spot (PLD) | Autoproducão por equiparação (RIMA) | Simplificação declarada — cenário de referência |
| TUST | Não modelado | R$ 10,2M/ano (com desconto 50% fonte incentivada) | Declarar como custo omitido |
| Seguros | Não modelado | R$ 3,4M/ano (UFV); BESS adicional ~R$ 0,5–0,9M | Declarar como custo omitido |
| Compra de energia (déficit) | Não modelado | R$ 5,6M/ano (CCEE + compras) | BESS reduziria esse custo (benefício não capturado) |
| Depreciação solar | Não modelado | R$ 24,3M/ano (3,28% a.a.) | Relevante para VPL, não para despacho |
| Carga tributária | Não modelada | ~13,7% da receita bruta | Declarar como custo omitido |
| Garantia física | Não modelada | Estimada 31–43 MWm (20–28% de 155 MW) | BESS não altera GF |

Cada divergência deve ser tratada como (a) custo omitido declarado ou (b) benefício não capturado, conforme a coluna "Tratamento".
