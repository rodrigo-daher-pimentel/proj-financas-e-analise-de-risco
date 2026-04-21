# Bootstrap — Intervalos de Confiança e Expansão de Cenários

Bootstrap com 1.000 simulações para expandir o conjunto de cenários e produzir intervalos de confiança para as métricas de receita. Duas abordagens complementares, cada uma respondendo a uma pergunta distinta.

**Dependência**: `resultados_despacho.parquet` (Bootstrap A) e consolidado horário + função LP (Bootstrap B).

    Resultados: 980 dias
    Consolidado: 23,520 registros
    

    Funcoes calc_var e calc_cvar definidas.
    

    Função solve_daily_lp definida.
    

## 1. Bootstrap A — Reamostragem de Blocos (Dias Inteiros)

O bootstrap de blocos reamostra **dias inteiros** (vetores de 24 horas) com reposição, preservando a autocorrelação temporal intradiária do PLD e a correlação cruzada PLD × FC. Cada amostra bootstrap contém 980 dias e produz estimativas de E[Delta], VaR e CVaR. O procedimento é repetido 1.000 vezes para construir intervalos de confiança.

Essa abordagem preserva o **par (PLD, FC) como bloco indissociável**, o que a torna adequada para geração de cenários na Sprint 4 — onde ambas as variáveis são incertas no horizonte de investimento. A Sprint 3, que trata o FC como única incerteza (PLD conhecido D-1), requer cenários de FC apenas (perfis de 24h amostrados com estratificação mensal).

    Bootstrap A concluido: 1000 amostras em 0.47s
    
    === Intervalos de Confianca 95% — Bootstrap de Blocos ===
    
    Metrica                  Media bootstrap         IC 2.5%        IC 97.5%
    --------------------------------------------------------------------------
    E[R*]                   R$   320,273.55  R$ 299,653.46  R$ 341,097.20
    E[Delta]                R$    14,377.97  R$  13,064.21  R$  15,753.30
    VaR 95% (R*)            R$    35,668.96  R$  11,873.41  R$  47,141.59
    CVaR 95% (R*)           R$     8,394.95  R$   1,774.05  R$  16,845.98
    VaR 95% (Delta)         R$         0.00  R$       0.00  R$       0.00
    CVaR 95% (Delta)        R$         0.00  R$       0.00  R$       0.00
    Delta anualizado        R$ 5,024,899.73  R$ 4,603,622.61  R$ 5,458,267.50
    


    
![png](notebook_files/notebook_6_0.png)
    



    
![png](notebook_files/notebook_6_1.png)
    


### Interpretação — Bootstrap A

O bootstrap de blocos confirma a robustez da estimativa pontual do valor do BESS. O E[Delta] = R\$ 14.424/dia apresenta intervalo de confiança 95% de **[R\$ 13.064, R\$ 15.753]**, uma faixa de ±9,3% em torno da estimativa central. Com anualização ponderada (média mensal × dias no mês), o delta anualizado situa-se entre **R\$ 4,60M e R\$ 5,46M** com 95% de confiança, centrado em R\$ 5,02M — consistente com a estimativa pontual de R\$ 5,04M obtida nos notebooks anteriores.

Dois padrões relevantes emergem das métricas de risco:

- **VaR e CVaR do delta são zero em todas as 1.000 amostras.** A distribuição histórica de delta concentra massa em zero: uma fração substancial dos 980 dias apresenta delta nulo (perfil de PLD plano, sem oportunidade de arbitragem). O quantil 5% é consistentemente zero independentemente da reamostragem, o que confirma que o BESS gera valor apenas nos dias com spread intradiário relevante.

- **VaR e CVaR da receita ótima R\* têm intervalos largos** (VaR 95%: [R\$ 11.873, R\$ 47.142]; CVaR 95%: [R\$ 1.774, R\$ 16.846]). Estimativas de quantis extremos são inerentemente sensíveis à composição da amostra — comportamento esperado para uma distribuição com cauda pesada à direita.

A distribuição amostral de E[Delta] é aproximadamente simétrica e unimodal, consistente com o Teorema Central do Limite para amostras de tamanho 980.

## 2. Bootstrap B — Dias Sintéticos (Reamostragem Estratificada por Hora)

Contraponto ao Bootstrap A: reamostra **horas independentemente**, construindo dias sintéticos onde a hora 0 vem de um dia e a hora 1 de outro. Essa abordagem **destrói a autocorrelação temporal** do PLD e a coerência intradiária do par (PLD, geração).

Cada dia sintético é submetido ao LP determinístico. O objetivo é quantificar o impacto da autocorrelação temporal sobre o valor do BESS — funciona como upper bound teórico sob volatilidade máxima.

    Pools construidos: 24 horas, 980 observacoes por hora
    
      250/1000 dias sinteticos (4.1s)
      500/1000 dias sinteticos (8.7s)
      750/1000 dias sinteticos (13.0s)
      1000/1000 dias sinteticos (17.3s)
    
    Bootstrap B concluido: 1000 dias resolvidos, 0 falhas, 17.3s
    

    === Metricas — Bootstrap B (Dias Sinteticos) ===
    
    Dias sinteticos resolvidos:  1000
    Falhas de otimizacao:        0
    
    E[R*]:              R$   375,784.85
    E[Baseline]:        R$   308,962.50
    E[Delta]:           R$    66,822.35
    Desvio-padrao(R*):  R$   120,986.67
    Desvio-padrao(D):   R$    17,035.56
    VaR 95% (R*):       R$   204,475.84
    CVaR 95% (R*):      R$   182,683.65
    VaR 95% (Delta):    R$    41,626.61
    CVaR 95% (Delta):   R$    35,520.10
    Delta anualizado:   R$ 24,406,863.48
    


    
![png](notebook_files/notebook_11_0.png)
    


### Interpretação — Bootstrap B

Os dias sintéticos produzem um delta médio de **R\$ 66.822/dia** — 4,6 vezes superior ao histórico (R\$ 14.424/dia). Em termos anualizados, o valor salta de R\$ 5,04M (histórico, anualização ponderada) para R\$ 24,41M (sintético). A distribuição comparativa no histograma torna a divergência visualmente inequívoca: o histórico concentra massa em torno de zero, enquanto os dias sintéticos se distribuem entre R\$ 30k e R\$ 120k.

A causa é estrutural e decorre da **destruição da autocorrelação temporal** na reamostragem por hora:

1. **Spreads de PLD inflados.** No histórico, o PLD tem persistência temporal — se está alto às 14h, provavelmente permanece alto às 15h. Ao sortear cada hora de forma independente, os perfis sintéticos combinam horas de PLD muito alto com horas de PLD muito baixo dentro do mesmo dia, gerando spreads intradiários artificialmente grandes.

2. **O LP explora qualquer spread.** Com informação perfeita (solver determinístico), o BESS carrega nos vales e descarrega nos picos do PLD sintético. Quanto maior o spread, maior a receita de arbitragem — e o solver captura 100% da oportunidade.

3. **Pares (PLD, geração) recombinados.** Embora cada par horário preserve a correlação PLD-geração daquele instante, a combinação de 24 pares de dias diferentes cria condições que nunca coexistiram na prática.

O Bootstrap B não deve ser interpretado como estimativa realista do valor do BESS. Funciona como **upper bound teórico**: o valor que o BESS teria se a volatilidade intradiária do PLD fosse máxima (sem correlação serial) e o operador tivesse previsão perfeita. A comparação com o Bootstrap A delimita a faixa entre o cenário conservador (estrutura temporal preservada) e o cenário otimista (volatilidade máxima).

## 3. Comparação e Síntese — Histórico vs. Bootstrap A vs. Bootstrap B

Tabela consolidada das três abordagens de avaliação do BESS.

    === Comparacao: Historico vs. Bootstrap A vs. Bootstrap B ===
    
    Metrica                    Historico   Boot. A (media)         [IC 2.5%, IC 97.5%]       Boot. B
    ----------------------------------------------------------------------------------------------------
    E[R*]                   R$   320,385  R$       320,274  [   299,653,     341,097]  R$   375,785
    E[Delta]                R$    14,424  R$        14,378  [    13,064,      15,753]  R$    66,822
    VaR 95% (R*)            R$    37,477  R$        35,669  [    11,873,      47,142]  R$   204,476
    CVaR 95% (R*)           R$     7,397  R$         8,395  [     1,774,      16,846]  R$   182,684
    VaR 95% (Delta)         R$         0  R$             0  [         0,           0]  R$    41,627
    CVaR 95% (Delta)        R$         0  R$             0  [         0,           0]  R$    35,520
    Delta anualizado        R$ 5,039,284  R$     5,024,900  [ 4,603,623,   5,458,268]  R$ 24,406,863
    
    Amostra                 n = 980 dias     1000 amostras                              n = 1000 dias
    

### Síntese

A tabela comparativa revela três regimes distintos de avaliação do BESS:

| Abordagem | E[Delta] diário | Delta anualizado | Interpretação |
|---|---|---|---|
| Histórico | R\$ 14.424 | R\$ 5,04M | Estimativa pontual (LP com informação perfeita sobre 980 dias reais) |
| Bootstrap A | R\$ 14.378 [13.064, 15.753] | R\$ 5,02M [4,60M, 5,46M] | Incerteza amostral sobre a estimativa histórica |
| Bootstrap B | R\$ 66.822 | R\$ 24,41M | Upper bound com volatilidade intradiária máxima |

**Bootstrap A** confirma que a estimativa histórica é estatisticamente estável. O IC 95% do delta anualizado tem amplitude de R\$ 855k (17% do valor central), aceitável para uma amostra de 980 dias. A distribuição amostral é simétrica e unimodal, reforçando a confiabilidade da média como estimador.

**Bootstrap B** quantifica o teto teórico da arbitragem intradiária. A divergência de 4,6× em relação ao histórico dimensiona o papel da autocorrelação temporal do PLD na limitação das oportunidades de arbitragem. O valor realizável do BESS depende de quão "serrilhado" é o perfil de PLD em cada dia — algo que a reamostragem horária independente superestima por construção.

A lição do Bootstrap B — que a destruição da autocorrelação temporal infla o valor em 4,6× — aplica-se às duas sprints seguintes, por razões distintas. Na **Sprint 3** (FC como única incerteza, PLD conhecido D-1), a autocorrelação relevante é a **intradiária do fator de capacidade**: o ciclo dia/noite da geração solar. Na **Sprint 4** (PLD e FC ambos incertos no horizonte de investimento), a **autocorrelação do PLD** domina. O EDA confirmou que a autocorrelação inter-diária do FC (~0,62 no lag 1) é significativamente menor que a do PLD (~0,85), o que justifica abordagens distintas de reamostragem: dias isolados são aceitáveis para o FC (Sprint 3), enquanto o PLD exige blocos contíguos (Sprint 4, conforme o Bootstrap A).

O **Bootstrap A fornece a faixa operacional relevante**: entre R\$ 4,60M e R\$ 5,46M/ano de valor adicionado pelo BESS, sob a premissa de despacho ótimo com informação perfeita — o upper bound que as sprints seguintes reduzirão ao incorporar incerteza.

# Bootstrap — Intervalos de Confiança e Expansão de Cenários

Bootstrap com 1.000 simulações para expandir o conjunto de cenários e produzir intervalos de confiança para as métricas de receita. Duas abordagens complementares, cada uma respondendo a uma pergunta distinta.

**Dependência**: `resultados_despacho.parquet` (Bootstrap A) e consolidado horário + função LP (Bootstrap B).

    Resultados: 980 dias
    Consolidado: 23,520 registros
    

    Funcoes calc_var e calc_cvar definidas.
    

    Função solve_daily_lp definida.
    

## 1. Bootstrap A — Reamostragem de Blocos (Dias Inteiros)

O bootstrap de blocos reamostra **dias inteiros** (vetores de 24 horas) com reposição, preservando a autocorrelação temporal intradiária do PLD e a correlação cruzada PLD × FC. Cada amostra bootstrap contém 980 dias e produz estimativas de E[Delta], VaR e CVaR. O procedimento é repetido 1.000 vezes para construir intervalos de confiança.

Essa abordagem preserva o **par (PLD, FC) como bloco indissociável**, o que a torna adequada para geração de cenários na Sprint 4 — onde ambas as variáveis são incertas no horizonte de investimento. A Sprint 3, que trata o FC como única incerteza (PLD conhecido D-1), requer cenários de FC apenas (perfis de 24h amostrados com estratificação mensal).

    Bootstrap A concluido: 1000 amostras em 0.47s
    
    === Intervalos de Confianca 95% — Bootstrap de Blocos ===
    
    Metrica                  Media bootstrap         IC 2.5%        IC 97.5%
    --------------------------------------------------------------------------
    E[R*]                   R$   320,273.55  R$ 299,653.46  R$ 341,097.20
    E[Delta]                R$    14,377.97  R$  13,064.21  R$  15,753.30
    VaR 95% (R*)            R$    35,668.96  R$  11,873.41  R$  47,141.59
    CVaR 95% (R*)           R$     8,394.95  R$   1,774.05  R$  16,845.98
    VaR 95% (Delta)         R$         0.00  R$       0.00  R$       0.00
    CVaR 95% (Delta)        R$         0.00  R$       0.00  R$       0.00
    Delta anualizado        R$ 5,024,899.73  R$ 4,603,622.61  R$ 5,458,267.50
    


    
![png](notebook_files/notebook_22_0.png)
    



    
![png](notebook_files/notebook_22_1.png)
    


### Interpretação — Bootstrap A

O bootstrap de blocos confirma a robustez da estimativa pontual do valor do BESS. O E[Delta] = R\$ 14.424/dia apresenta intervalo de confiança 95% de **[R\$ 13.064, R\$ 15.753]**, uma faixa de ±9,3% em torno da estimativa central. Com anualização ponderada (média mensal × dias no mês), o delta anualizado situa-se entre **R\$ 4,60M e R\$ 5,46M** com 95% de confiança, centrado em R\$ 5,02M — consistente com a estimativa pontual de R\$ 5,04M obtida nos notebooks anteriores.

Dois padrões relevantes emergem das métricas de risco:

- **VaR e CVaR do delta são zero em todas as 1.000 amostras.** A distribuição histórica de delta concentra massa em zero: uma fração substancial dos 980 dias apresenta delta nulo (perfil de PLD plano, sem oportunidade de arbitragem). O quantil 5% é consistentemente zero independentemente da reamostragem, o que confirma que o BESS gera valor apenas nos dias com spread intradiário relevante.

- **VaR e CVaR da receita ótima R\* têm intervalos largos** (VaR 95%: [R\$ 11.873, R\$ 47.142]; CVaR 95%: [R\$ 1.774, R\$ 16.846]). Estimativas de quantis extremos são inerentemente sensíveis à composição da amostra — comportamento esperado para uma distribuição com cauda pesada à direita.

A distribuição amostral de E[Delta] é aproximadamente simétrica e unimodal, consistente com o Teorema Central do Limite para amostras de tamanho 980.

## 2. Bootstrap B — Dias Sintéticos (Reamostragem Estratificada por Hora)

Contraponto ao Bootstrap A: reamostra **horas independentemente**, construindo dias sintéticos onde a hora 0 vem de um dia e a hora 1 de outro. Essa abordagem **destrói a autocorrelação temporal** do PLD e a coerência intradiária do par (PLD, geração).

Cada dia sintético é submetido ao LP determinístico. O objetivo é quantificar o impacto da autocorrelação temporal sobre o valor do BESS — funciona como upper bound teórico sob volatilidade máxima.

    Pools construidos: 24 horas, 980 observacoes por hora
    
      250/1000 dias sinteticos (4.1s)
      500/1000 dias sinteticos (8.7s)
      750/1000 dias sinteticos (13.0s)
      1000/1000 dias sinteticos (17.3s)
    
    Bootstrap B concluido: 1000 dias resolvidos, 0 falhas, 17.3s
    

    === Metricas — Bootstrap B (Dias Sinteticos) ===
    
    Dias sinteticos resolvidos:  1000
    Falhas de otimizacao:        0
    
    E[R*]:              R$   375,784.85
    E[Baseline]:        R$   308,962.50
    E[Delta]:           R$    66,822.35
    Desvio-padrao(R*):  R$   120,986.67
    Desvio-padrao(D):   R$    17,035.56
    VaR 95% (R*):       R$   204,475.84
    CVaR 95% (R*):      R$   182,683.65
    VaR 95% (Delta):    R$    41,626.61
    CVaR 95% (Delta):   R$    35,520.10
    Delta anualizado:   R$ 24,406,863.48
    


    
![png](notebook_files/notebook_27_0.png)
    


### Interpretação — Bootstrap B

Os dias sintéticos produzem um delta médio de **R\$ 66.822/dia** — 4,6 vezes superior ao histórico (R\$ 14.424/dia). Em termos anualizados, o valor salta de R\$ 5,04M (histórico, anualização ponderada) para R\$ 24,41M (sintético). A distribuição comparativa no histograma torna a divergência visualmente inequívoca: o histórico concentra massa em torno de zero, enquanto os dias sintéticos se distribuem entre R\$ 30k e R\$ 120k.

A causa é estrutural e decorre da **destruição da autocorrelação temporal** na reamostragem por hora:

1. **Spreads de PLD inflados.** No histórico, o PLD tem persistência temporal — se está alto às 14h, provavelmente permanece alto às 15h. Ao sortear cada hora de forma independente, os perfis sintéticos combinam horas de PLD muito alto com horas de PLD muito baixo dentro do mesmo dia, gerando spreads intradiários artificialmente grandes.

2. **O LP explora qualquer spread.** Com informação perfeita (solver determinístico), o BESS carrega nos vales e descarrega nos picos do PLD sintético. Quanto maior o spread, maior a receita de arbitragem — e o solver captura 100% da oportunidade.

3. **Pares (PLD, geração) recombinados.** Embora cada par horário preserve a correlação PLD-geração daquele instante, a combinação de 24 pares de dias diferentes cria condições que nunca coexistiram na prática.

O Bootstrap B não deve ser interpretado como estimativa realista do valor do BESS. Funciona como **upper bound teórico**: o valor que o BESS teria se a volatilidade intradiária do PLD fosse máxima (sem correlação serial) e o operador tivesse previsão perfeita. A comparação com o Bootstrap A delimita a faixa entre o cenário conservador (estrutura temporal preservada) e o cenário otimista (volatilidade máxima).

## 3. Comparação e Síntese — Histórico vs. Bootstrap A vs. Bootstrap B

Tabela consolidada das três abordagens de avaliação do BESS.

    === Comparacao: Historico vs. Bootstrap A vs. Bootstrap B ===
    
    Metrica                    Historico   Boot. A (media)         [IC 2.5%, IC 97.5%]       Boot. B
    ----------------------------------------------------------------------------------------------------
    E[R*]                   R$   320,385  R$       320,274  [   299,653,     341,097]  R$   375,785
    E[Delta]                R$    14,424  R$        14,378  [    13,064,      15,753]  R$    66,822
    VaR 95% (R*)            R$    37,477  R$        35,669  [    11,873,      47,142]  R$   204,476
    CVaR 95% (R*)           R$     7,397  R$         8,395  [     1,774,      16,846]  R$   182,684
    VaR 95% (Delta)         R$         0  R$             0  [         0,           0]  R$    41,627
    CVaR 95% (Delta)        R$         0  R$             0  [         0,           0]  R$    35,520
    Delta anualizado        R$ 5,039,284  R$     5,024,900  [ 4,603,623,   5,458,268]  R$ 24,406,863
    
    Amostra                 n = 980 dias     1000 amostras                              n = 1000 dias
    

### Síntese

A tabela comparativa revela três regimes distintos de avaliação do BESS:

| Abordagem | E[Delta] diário | Delta anualizado | Interpretação |
|---|---|---|---|
| Histórico | R\$ 14.424 | R\$ 5,04M | Estimativa pontual (LP com informação perfeita sobre 980 dias reais) |
| Bootstrap A | R\$ 14.378 [13.064, 15.753] | R\$ 5,02M [4,60M, 5,46M] | Incerteza amostral sobre a estimativa histórica |
| Bootstrap B | R\$ 66.822 | R\$ 24,41M | Upper bound com volatilidade intradiária máxima |

**Bootstrap A** confirma que a estimativa histórica é estatisticamente estável. O IC 95% do delta anualizado tem amplitude de R\$ 855k (17% do valor central), aceitável para uma amostra de 980 dias. A distribuição amostral é simétrica e unimodal, reforçando a confiabilidade da média como estimador.

**Bootstrap B** quantifica o teto teórico da arbitragem intradiária. A divergência de 4,6× em relação ao histórico dimensiona o papel da autocorrelação temporal do PLD na limitação das oportunidades de arbitragem. O valor realizável do BESS depende de quão "serrilhado" é o perfil de PLD em cada dia — algo que a reamostragem horária independente superestima por construção.

A lição do Bootstrap B — que a destruição da autocorrelação temporal infla o valor em 4,6× — aplica-se às duas sprints seguintes, por razões distintas. Na **Sprint 3** (FC como única incerteza, PLD conhecido D-1), a autocorrelação relevante é a **intradiária do fator de capacidade**: o ciclo dia/noite da geração solar. Na **Sprint 4** (PLD e FC ambos incertos no horizonte de investimento), a **autocorrelação do PLD** domina. O EDA confirmou que a autocorrelação inter-diária do FC (~0,62 no lag 1) é significativamente menor que a do PLD (~0,85), o que justifica abordagens distintas de reamostragem: dias isolados são aceitáveis para o FC (Sprint 3), enquanto o PLD exige blocos contíguos (Sprint 4, conforme o Bootstrap A).

O **Bootstrap A fornece a faixa operacional relevante**: entre R\$ 4,60M e R\$ 5,46M/ano de valor adicionado pelo BESS, sob a premissa de despacho ótimo com informação perfeita — o upper bound que as sprints seguintes reduzirão ao incorporar incerteza.
