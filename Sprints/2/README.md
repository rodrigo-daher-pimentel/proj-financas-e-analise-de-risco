# Sprint 2 — Otimização de Despacho e Estratégia de Arbitragem

## Objetivo

Quantificar o valor máximo teórico de um sistema de armazenamento por baterias (BESS) acoplado à UFV Conjunto Belmonte (PE, submercado Nordeste), via otimização de arbitragem intradiária no mercado spot brasileiro.

A abordagem adotada resolve um LP determinístico de 24 horas para cada dia histórico do dataset consolidado, assumindo informação perfeita sobre PLD e geração solar. O resultado é um **upper bound**: nenhuma estratégia operacional real supera sistematicamente a receita obtida quando o decisor conhece o futuro.

## Dados

| Dataset | Período | Registros |
|---|---|---|
| Consolidado (PLD horário x Fator de Capacidade) | jul/2023 – mar/2026 | 23.520 horas |
| Dias completos (24h) utilizados na otimização | jul/2023 – mar/2026 | 980 dias |

Fonte dos dados brutos: PLD horário (CCEE/ONS, submercado Nordeste) e Fator de Capacidade horário (ONS, Conj. Belmonte). O merge e a limpeza foram realizados no Sprint 1 (ETL).

## Parâmetros do BESS

| Parâmetro | Valor | Descrição |
|---|---|---|
| P_max | 50 MW | Potência máxima de carga e descarga |
| E_max | 200 MWh | Capacidade de armazenamento (4h a potência máxima) |
| SoC_min | 20 MWh (10%) | Estado de carga mínimo |
| SoC_init | 100 MWh (50%) | Estado de carga inicial e final (ciclagem diária) |
| eta_c | 0,95 | Eficiência de carga |
| eta_d | 0,95 | Eficiência de descarga |
| eta_rt | ~0,90 | Eficiência round-trip (eta_c x eta_d) |

A potência do BESS foi dimensionada para igualar a capacidade instalada da usina (50 MW). A duração de 4 horas segue o padrão de referência para sistemas utility-scale (Lei 15.269/2025).

## Metodologia

### Formulação do LP diário

Para cada dia `d` com horas `t = 0, ..., 23`:

**Função objetivo** — maximizar a receita diária no mercado spot:

```
max  Σ_t  PLD(t) * [ G(t) - p_c(t) + p_d(t) ]
```

onde `G(t)` é a geração solar verificada, `p_c(t)` a potência de carga e `p_d(t)` a potência de descarga.

**Restrições**:
- Dinâmica do SoC: `SoC(t+1) = SoC(t) + eta_c * p_c(t) - p_d(t) / eta_d`
- Limites de SoC: `SoC_min <= SoC(t) <= E_max`
- Limites de potência: `0 <= p_c(t), p_d(t) <= P_max`
- Carga limitada pela geração: `p_c(t) <= G(t)`
- Venda não negativa: `G(t) - p_c(t) + p_d(t) >= 0`
- Ciclagem diária: `SoC(0) = SoC(23) = SoC_init`

**Dimensão**: 72 variáveis e ~168 restrições por dia. Solver: HiGHS via Pyomo.

### Execução

Os 980 LPs foram resolvidos em 17 segundos, sem falhas. Cada dia produz uma receita ótima R*(d) e uma receita baseline R_base(d) = Σ_t PLD(t) * G(t) (venda direta sem bateria). O delta R*(d) - R_base(d) mede o valor adicionado pelo BESS naquele dia.

### Medidas de risco

VaR e CVaR calculados a posteriori sobre a distribuição de receitas diárias, conforme a Definição 4 da Aula 11 (ENG 1515). O nível adotado é alpha = 95%.

- **VaR_95%**: quantil 5% da distribuição — receita mínima esperada com 95% de confiança.
- **CVaR_95%**: média das receitas nos 5% piores dias.

## Resultados

### Visão global

| Métrica | Valor |
|---|---|
| Receita total com BESS (980 dias) | R$ 313.976.974 |
| Receita total sem BESS (980 dias) | R$ 299.841.310 |
| Valor total do BESS | R$ 14.135.664 |
| Receita anual com BESS (ponderada) | R$ 113.995.751 |
| Receita anual sem BESS (ponderada) | R$ 108.956.467 |
| **Valor anual do BESS** | **R$ 5.039.284** |
| Incremento percentual | 4,63% |

A receita anualizada utiliza ponderação mensal (média diária por mês x dias do mês), preservando o peso sazonal de cada período.

### Distribuição do delta diário

| Estatística | Valor |
|---|---|
| Média | R$ 14.424 |
| Mediana | R$ 30 |
| Máximo | R$ 162.941 |
| Desvio-padrão | R$ 22.452 |
| Dias com delta > 0 | 491 / 980 (50,1%) |

A mediana próxima de zero indica que metade dos dias não oferece spread suficiente para arbitragem. O valor do BESS concentra-se em dias de alta volatilidade do PLD, caracterizando uma distribuição assimétrica à direita com cauda pesada.

### Medidas de risco globais (alpha = 95%)

| Métrica | Valor |
|---|---|
| E[R*] | R$ 320.385 |
| VaR_95% | R$ 37.477 |
| CVaR_95% | R$ 7.397 |
| Desvio-padrão | R$ 326.325 |

Nos 5% piores dias, a receita média com BESS cai para R$ 7.397 — valor próximo de dias sem geração solar ou com PLD estagnado (spread zero).

### Estratificação mensal

| Mês | Baseline | Ótima | Delta | Delta% | Spread PLD | Geração (MWh) |
|---|---|---|---|---|---|---|
| Jan | R$ 296.963 | R$ 301.307 | R$ 4.344 | 1,5% | 38,9 | 2.744 |
| Fev | R$ 356.963 | R$ 368.379 | R$ 11.415 | 3,2% | 99,4 | 2.748 |
| Mar | R$ 185.188 | R$ 208.255 | R$ 23.067 | 12,5% | 178,9 | 2.825 |
| Abr | R$ 218.252 | R$ 223.020 | R$ 4.768 | 2,2% | 38,8 | 2.881 |
| Mai | R$ 203.385 | R$ 206.815 | R$ 3.430 | 1,7% | 37,9 | 2.351 |
| Jun | R$ 288.436 | R$ 302.247 | R$ 13.811 | 4,8% | 120,1 | 2.253 |
| Jul | R$ 226.108 | R$ 238.535 | R$ 12.428 | 5,5% | 110,9 | 1.883 |
| Ago | R$ 192.391 | R$ 208.708 | R$ 16.318 | 8,5% | 148,7 | 1.339 |
| Set | R$ 320.637 | R$ 347.571 | R$ 26.934 | 8,4% | 200,0 | 1.897 |
| Out | R$ 588.214 | R$ 614.332 | R$ 26.118 | 4,4% | 212,3 | 2.416 |
| Nov | R$ 380.451 | R$ 395.641 | R$ 15.190 | 4,0% | 139,5 | 3.081 |
| Dez | R$ 328.365 | R$ 336.071 | R$ 7.706 | 2,3% | 73,5 | 2.761 |

Três padrões sazonais se destacam:

1. **Set–Out** concentram os maiores deltas absolutos (R$ 26–27k/dia). Esses meses combinam reservatórios no mínimo, PLD volátil e spread intradiário acima de R$ 200/MWh. Outubro registra a maior receita absoluta (R$ 614k/dia) pela conjunção de PLD elevado com geração solar razoável.

2. **Mar** apresenta o maior delta relativo (12,5%) apesar de receita absoluta modesta. O spread de R$ 179/MWh cria oportunidade de arbitragem mesmo com PLD médio mais baixo.

3. **Jan, Abr, Mai** oferecem pouco valor ao BESS (delta < R$ 5k, spread < R$ 40/MWh). São meses de PLD estável, com pouca diferença entre vale e ponta.

### VaR e CVaR mensais (alpha = 95%)

| Mês | E[R*] | Std[R*] | VaR 95% | CVaR 95% |
|---|---|---|---|---|
| Jan | R$ 301.307 | R$ 234.411 | R$ 77.923 | R$ 57.966 |
| Fev | R$ 368.379 | R$ 363.836 | R$ 82.880 | R$ 44.731 |
| Mar | R$ 208.255 | R$ 72.400 | R$ 112.495 | R$ 95.644 |
| Abr | R$ 223.020 | R$ 145.495 | R$ 107.990 | R$ 71.489 |
| Mai | R$ 206.815 | R$ 188.292 | R$ 62.628 | R$ 43.941 |
| Jun | R$ 302.247 | R$ 252.163 | R$ 59.572 | R$ 40.496 |
| Jul | R$ 238.535 | R$ 199.473 | R$ 4.247 | R$ 1.316 |
| Ago | R$ 208.708 | R$ 229.357 | R$ 0 | R$ 0 |
| Set | R$ 347.571 | R$ 320.652 | R$ 14.714 | R$ 3.657 |
| Out | R$ 614.332 | R$ 608.146 | R$ 92.768 | R$ 60.740 |
| Nov | R$ 395.641 | R$ 300.015 | R$ 121.087 | R$ 75.036 |
| Dez | R$ 336.071 | R$ 289.823 | R$ 87.867 | R$ 60.687 |

Jul e Ago apresentam o pior risco de cauda: CVaR próximo de zero. Esses meses combinam baixa irradiação (inverno) com períodos de PLD estagnado, gerando dias de receita nula ou quase nula. Mar e Nov oferecem a melhor proteção de downside, com VaR acima de R$ 110k e CVaR acima de R$ 75k.

### Análise por tipo de dia — Útil vs. Fim de Semana

| Tipo | N | Baseline | Ótima | Delta | Std Delta | Delta% | Spread PLD |
|---|---|---|---|---|---|---|---|
| Dia Útil | 700 | R$ 349.545 | R$ 362.884 | R$ 13.339 | R$ 22.278 | 3,8% | 122,9 |
| Fim de Semana | 280 | R$ 197.000 | R$ 214.137 | R$ 17.137 | R$ 22.694 | 8,7% | 117,9 |

Resultado contra-intuitivo: **fins de semana geram mais valor relativo para o BESS** (8,7% vs. 3,8%), apesar de receitas absolutas menores. Duas hipóteses explicam o fenômeno:

1. A receita baseline de fins de semana é significativamente menor (R$ 197k vs. R$ 350k), o que amplifica o impacto percentual do delta.
2. O perfil de PLD em fins de semana, com demanda industrial ausente, pode criar spreads mais concentrados em janelas curtas — o que favorece a arbitragem pontual da bateria mesmo com spread médio similar (118 vs. 123 R$/MWh).

**VaR e CVaR por tipo de dia (alpha = 95%)**:

| Tipo | E[R*] | VaR 95% | CVaR 95% | E[Delta] | VaR Delta | CVaR Delta |
|---|---|---|---|---|---|---|
| Dia Útil | R$ 362.884 | R$ 42.053 | R$ 7.465 | R$ 13.339 | R$ 0 | R$ 0 |
| Fim de Semana | R$ 214.137 | R$ 33.587 | R$ 7.712 | R$ 17.137 | R$ 0 | R$ 0 |

O VaR do delta é zero em ambos os grupos: nos 5% piores dias de cada tipo, o BESS não agrega valor (spread nulo). A distribuição do delta é altamente concentrada em zero, com caudas à direita nos dias de oportunidade.

**Cruzamento mês x tipo de dia**:

| Mês | Delta Útil | Delta FdS | Razão Útil/FdS |
|---|---|---|---|
| Jan | R$ 1.636 | R$ 11.710 | 0,14x |
| Fev | R$ 8.412 | R$ 19.049 | 0,44x |
| Mar | R$ 26.346 | R$ 15.946 | 1,65x |
| Abr | R$ 3.919 | R$ 7.103 | 0,55x |
| Mai | R$ 2.806 | R$ 5.082 | 0,55x |
| Jun | R$ 12.274 | R$ 17.129 | 0,72x |
| Jul | R$ 11.509 | R$ 15.030 | 0,77x |
| Ago | R$ 14.127 | R$ 21.673 | 0,65x |
| Set | R$ 25.962 | R$ 29.327 | 0,89x |
| Out | R$ 25.237 | R$ 28.513 | 0,89x |
| Nov | R$ 13.573 | R$ 18.963 | 0,72x |
| Dez | R$ 7.564 | R$ 8.052 | 0,94x |

Em 11 dos 12 meses, fins de semana superam dias úteis em valor adicionado pelo BESS. A exceção é março (razão 1,65x), mês com spread de PLD particularmente alto em dias úteis. Janeiro apresenta a maior disparidade: fins de semana geram 7x mais delta que dias úteis.

## Bootstrap — Intervalos de Confiança e Expansão de Cenários

O professor orientou a adição de bootstrap com 1000 simulações para expandir o conjunto de cenários e produzir intervalos de confiança para as métricas de receita. Duas abordagens complementares foram implementadas, cada uma respondendo a uma pergunta distinta.

### Bootstrap A — Reamostragem de Blocos (Dias Inteiros)

Reamostra 980 dias com reposição a partir dos resultados já calculados pelo LP. Cada iteração gera uma amostra bootstrap do mesmo tamanho do original e recalcula as métricas agregadas. 1000 repetições produzem a distribuição amostral de cada estatística. Não requer resolver novos LPs — execução em 0,24 segundos.

**Intervalos de confiança 95%:**

| Métrica | Média bootstrap | IC 2,5% | IC 97,5% |
|---|---|---|---|
| E[R*] | R$ 320.274 | R$ 299.653 | R$ 341.097 |
| E[Delta] | R$ 14.378 | R$ 13.064 | R$ 15.753 |
| VaR 95% (R*) | R$ 35.669 | R$ 11.873 | R$ 47.142 |
| CVaR 95% (R*) | R$ 8.395 | R$ 1.774 | R$ 16.846 |
| VaR 95% (Delta) | R$ 0 | R$ 0 | R$ 0 |
| CVaR 95% (Delta) | R$ 0 | R$ 0 | R$ 0 |
| **Delta anualizado** | **R$ 5.251.553** | **R$ 4.771.703** | **R$ 5.753.895** |

O IC do delta anualizado tem amplitude de R$ 982k (~18,6% do valor central), aceitável para 980 dias de amostra. A distribuição amostral de E[Delta] é simétrica e unimodal, consistente com o Teorema Central do Limite.

VaR e CVaR do delta colapsam em zero em todas as 1000 amostras: uma fração substancial dos dias históricos apresenta delta nulo (PLD plano, sem oportunidade de arbitragem), e o quantil 5% permanece em zero independentemente da reamostragem. As métricas de risco da receita ótima R* têm intervalos mais largos — estimação de quantis extremos é inerentemente sensível à composição amostral em distribuições de cauda pesada.

### Bootstrap B — Dias Sintéticos (Reamostragem Estratificada por Hora)

Constrói dias que não existem no histórico. Para cada hora h (0 a 23), sorteia um par (PLD_h, Geração_h) do pool de observações daquela mesma hora. Resolve o LP para cada perfil sintético de 24 horas. 1000 dias sintéticos em 17,8 segundos, sem falhas de otimização.

A construção preserva a distribuição marginal de cada hora e a correlação instantânea PLD-geração (o par é sorteado junto). A autocorrelação temporal entre horas consecutivas é destruída.

**Métricas dos 1000 dias sintéticos:**

| Métrica | Dias sintéticos | Histórico | Razão |
|---|---|---|---|
| E[R*] | R$ 375.785 | R$ 320.385 | 1,17x |
| E[Delta] | R$ 66.822 | R$ 14.424 | 4,63x |
| Desvio-padrão (Delta) | R$ 17.036 | R$ 22.452 | 0,76x |
| VaR 95% (Delta) | R$ 41.627 | R$ 0 | — |
| CVaR 95% (Delta) | R$ 35.520 | R$ 0 | — |
| Delta anualizado | R$ 24.406.863 | R$ 5.268.419 | 4,63x |

A divergência de 4,6x no delta médio é o resultado central. Três mecanismos a explicam:

1. **Spreads de PLD inflados.** O PLD real tem persistência temporal — se está alto às 14h, provavelmente permanece alto às 15h. A reamostragem independente por hora gera perfis com vales e picos que não coexistiriam no mesmo dia, aumentando artificialmente o spread intradiário.

2. **O solver captura qualquer spread.** O LP com informação perfeita extrai 100% da oportunidade de arbitragem. Spreads maiores traduzem-se diretamente em deltas maiores.

3. **Recombinação de pares (PLD, geração).** Embora cada par horário preserve a correlação daquele instante, a combinação de 24 pares de dias diferentes cria condições conjuntas inéditas, potencialmente favoráveis à arbitragem.

O desvio-padrão do delta sintético é menor que o histórico (R$ 17k vs. R$ 22k) porque a distribuição sintética concentra massa longe de zero — quase todos os dias sintéticos oferecem oportunidade de arbitragem, eliminando a massa pontual em zero que infla a variância histórica.

### Síntese do Bootstrap

| Abordagem | E[Delta] diário | Delta anualizado | Papel na análise |
|---|---|---|---|
| Histórico | R$ 14.424 | R$ 5,27M | Estimativa pontual (LP com informação perfeita) |
| Bootstrap A | R$ 14.378 [13.064, 15.753] | R$ 5,25M [4,77M, 5,75M] | Incerteza amostral da estimativa histórica |
| Bootstrap B | R$ 66.822 | R$ 24,41M | Upper bound com volatilidade intradiária máxima |

O Bootstrap A confirma a estabilidade estatística da estimativa histórica. Para decisão de investimento, a faixa operacional relevante é **R$ 4,77M a R$ 5,75M/ano** de valor adicionado pelo BESS.

O Bootstrap B quantifica o teto teórico: o valor que o BESS teria se a volatilidade intradiária do PLD fosse máxima e o operador tivesse previsão perfeita. A divergência de 4,6x dimensiona o papel da autocorrelação temporal do PLD na limitação das oportunidades de arbitragem — e motiva a transição para otimização sob incerteza (programação estocástica com SAA), onde o decisor opera sem conhecer o futuro.

## Sensibilidade à Degradação

A formulação base não penaliza ciclagem. Na prática, cada MWh processado pela bateria reduz a capacidade residual (custo estimado de ~R$ 110/MWh de throughput para LFP). Adicionando custo linear `c_deg` na função objetivo, ciclos com spread líquido inferior ao custo de desgaste deixam de ser executados.

Cenários testados: `c_deg` ∈ {0, 55, 110, 165} R$/MWh. Resultados detalhados no notebook, seção 18.

## Sensibilidade ao Dimensionamento (P_max × E_max)

O BESS de referência (50 MW / 200 MWh) não é necessariamente ótimo para Belmonte. Um sweep sobre 18 configurações (`P_max` ∈ {25, 50, 75} MW × `E_max` ∈ {50, 100, 150, 200, 250, 300} MWh) identifica o retorno marginal por tamanho e o "joelho" da curva de investimento. Resultados detalhados no notebook, seção 19, incluindo heatmap e curva de valor marginal.

## Arquivos de saída

| Arquivo | Descrição |
|---|---|
| `Otimização de Despacho e Arbitragem.ipynb` | Notebook completo com código, visualizações e resultados |
| `resultados_despacho.parquet` | DataFrame com 980 linhas e 11 colunas: receitas diárias, delta, métricas de PLD, classificação por tipo de dia |

Colunas do parquet: `dia`, `receita_otima`, `receita_baseline`, `delta`, `geracao_total_mwh`, `pld_medio`, `pld_spread`, `mes`, `ano`, `delta_pct`, `dia_util`.

## Limitações

- **Upper bound**: informação perfeita não é operacionalmente realizável. A receita real será inferior.
- **Sem otimização sob risco**: VaR e CVaR são calculados a posteriori, sem influenciar a decisão de despacho.
- **Ciclagem diária fixa**: SoC(0) = SoC(23) impede arbitragem multi-dia.
- **Degradação como sensibilidade**: custo de degradação modelado como cenário paramétrico (c_deg ∈ {0, 55, 110, 165} R$/MWh), não incorporado no modelo base.
- **Feriados não diferenciados**: a análise por tipo de dia usa apenas dia da semana (seg-sex vs. sáb-dom), sem calendário de feriados nacionais.
- **Bootstrap B destrói autocorrelação temporal**: dias sintéticos superestimam o valor do BESS por gerar spreads intradiários artificialmente altos. Serve como upper bound teórico, não como projeção operacional.

## Fundamentação teórica

| Componente | Método | Referência |
|---|---|---|
| Otimização linear | LP diário com restrições de bateria | Aula 5 (ENG 1515) |
| Informação perfeita | Upper bound — decisor conhece a realização antes de agir | Aula 5, pág. 7 |
| VaR e CVaR | Aplicados a posteriori sobre distribuição de receitas | Aula 11, Definições 2 e 4 |
| Estratificação sazonal | Análise mensal independente | Preserva regimes hidrológicos distintos |
| Bootstrap de blocos | Reamostragem com reposição de dias inteiros | Efron & Tibshirani (1993) |
| Bootstrap estratificado | Reamostragem por hora preservando marginais | Extensão do bootstrap clássico para dados estruturados |

Referências externas: Krishnamurthy et al. (2018), Moazeni, Powell & Hajimiragha (2015). Detalhes completos em `Abordagens de Otimização.md`.
