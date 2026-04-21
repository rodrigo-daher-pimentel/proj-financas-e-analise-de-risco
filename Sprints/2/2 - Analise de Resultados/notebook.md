# Analise de Resultados -- BESS + UFV Belmonte

Analise dos resultados da otimizacao de despacho com informacao perfeita (Sprint 2). Carrega os resultados pre-computados do LP diario (980 dias) e o consolidado horario para analises de risco, sazonalidade e preco capturado.

**Dependencia**: executar primeiro `1 - Otimizacao de Despacho.ipynb` para gerar `resultados_despacho.parquet`.

    Resultados: 980 dias, colunas: ['dia', 'receita_otima', 'receita_baseline', 'delta', 'geracao_total_mwh', 'pld_medio', 'pld_spread', 'mes', 'ano', 'delta_pct']
    Consolidado: 23,520 registros, 980 dias
    

## 1. Análise de Resultados — Visão Global

Panorama geral dos 980 dias otimizados. A receita baseline corresponde a vender toda a geração solar diretamente no mercado spot, sem bateria. A receita ótima inclui o valor adicionado pela arbitragem temporal via BESS.

O delta (valor adicionado pela bateria) apresenta forte assimetria: em muitos dias o spread do PLD é zero ou quase zero, tornando a arbitragem inviável. Nos dias com spread expressivo, a bateria agrega valor significativo.

    === Resultados Globais (980 dias) ===
    
    Receita total baseline (sem BESS): R$  299,841,310.13
    Receita total otima (com BESS):    R$  313,976,973.62
    Valor total do BESS:               R$   14,135,663.50
    
    --- Distribuicao do Delta Diario ---
    Media:    R$  14,424.15
    Mediana:  R$      29.52
    Max:      R$ 162,941.20
    Dias com delta > 0: 491 / 980 (50.1%)
    


    
![png](notebook_files/notebook_4_0.png)
    


### Interpretação — Visão Global

O valor total do BESS sob informação perfeita atinge R$ 14,1 milhões ao longo dos 980 dias (2,68 anos), com média diária de R$ 14.424. A mediana de R$ 29,52 — duas ordens de grandeza inferior — revela uma distribuição dominada pela cauda direita: metade dos dias contribui com delta próximo de zero, enquanto um subconjunto de dias de spread elevado concentra a quase totalidade do ganho incremental.

Apenas 491 dos 980 dias (50,1%) apresentam delta positivo. Nos demais, o spread intradiário do PLD é nulo ou insuficiente para superar as perdas de round-trip (η_rt = 90%). O delta máximo observado (R$ 162.941) equivale a 1,1% do valor total acumulado, evidenciando o peso de eventos extremos. O histograma confirma esse padrão: distribuição fortemente concentrada em valores baixos com uma cauda longa à direita.

## 2. Análise Estratificada por Mês

O spread de arbitragem não é estacionário ao longo do ano. O perfil de geração solar, o nível dos reservatórios e a demanda variam entre estações, alterando o padrão de PLD intradiário. Conforme discutido no planejamento do projeto, misturar receitas de todos os meses numa média global distorce a análise.

A estratificação mensal separa os regimes sazonais e permite identificar em quais meses o BESS agrega mais valor. As métricas são calculadas independentemente para cada mês: receita média, delta, VaR e CVaR.

    === Receita Media Diaria por Mes ===
    
      Mes | Dias |     Baseline |        Otima |      Delta |  Delta% | Spread PLD |  Geracao
    ------------------------------------------------------------------------------------------
      Jan |   93 | R$   296,963 | R$   301,307 | R$   4,344 |   1.5% |     38.9 |    2744
      Fev |   85 | R$   356,963 | R$   368,379 | R$  11,415 |   3.2% |     99.4 |    2748
      Mar |   92 | R$   185,188 | R$   208,255 | R$  23,067 |  12.5% |    178.9 |    2825
      Abr |   60 | R$   218,252 | R$   223,020 | R$   4,768 |   2.2% |     38.8 |    2881
      Mai |   62 | R$   203,385 | R$   206,815 | R$   3,430 |   1.7% |     37.9 |    2351
      Jun |   60 | R$   288,436 | R$   302,247 | R$  13,811 |   4.8% |    120.1 |    2253
      Jul |   69 | R$   226,108 | R$   238,535 | R$  12,428 |   5.5% |    110.9 |    1883
      Ago |   93 | R$   192,391 | R$   208,708 | R$  16,318 |   8.5% |    148.7 |    1339
      Set |   90 | R$   320,637 | R$   347,571 | R$  26,934 |   8.4% |    200.0 |    1897
      Out |   93 | R$   588,214 | R$   614,332 | R$  26,118 |   4.4% |    212.3 |    2416
      Nov |   90 | R$   380,451 | R$   395,641 | R$  15,190 |   4.0% |    139.5 |    3081
      Dez |   93 | R$   328,365 | R$   336,071 | R$   7,706 |   2.3% |     73.5 |    2761
    

    C:\Users\rodri\AppData\Local\Temp\ipykernel_57492\900548795.py:32: MatplotlibDeprecationWarning: The 'labels' parameter of boxplot() has been renamed 'tick_labels' since Matplotlib 3.9; support for the old name will be dropped in 3.11.
      bp = ax.boxplot(data_box, labels=labels_box, patch_artist=True, showfliers=False)
    


    
![png](notebook_files/notebook_8_1.png)
    


### Interpretação — Sazonalidade

A estratificação mensal revela três regimes distintos de valor para o BESS.

A **transição seca (set–out)** concentra os maiores deltas absolutos: R$ 26.934/dia (Set) e R$ 26.118/dia (Out), impulsionados por spreads superiores a R$ 200/MWh. Outubro combina o maior spread do ano (R$ 212,3/MWh) com geração elevada (2.416 MWh/dia), gerando a receita baseline mais alta entre todos os meses (R$ 588.214/dia). O **período seco (jun–ago)** apresenta spreads crescentes com geração declinante; agosto registra 8,5% de delta percentual mesmo com a menor geração média mensal (1.339 MWh/dia), sinalizando que o BESS é proporcionalmente mais valioso quando a geração é escassa mas o spread é alto. O **período chuvoso (jan–mai, dez)** caracteriza-se por spreads estreitos (37–99 R$/MWh) e deltas reduzidos (R$ 3.430–11.415/dia).

Março constitui um caso à parte: delta percentual de 12,5% — o maior do ano — apesar de um delta absoluto moderado (R$ 23.067). O resultado decorre da receita baseline mais baixa do ano (R$ 185.188/dia), que amplifica o impacto relativo do BESS. O scatter de geração versus delta percentual sintetiza essa relação: o spread intradiário do PLD (representado pelo tamanho dos pontos) é o principal driver do valor absoluto, mas o nível da receita baseline modula o impacto relativo.

## 3. Medidas de Risco — VaR e CVaR por Mês

Aplicação das métricas de risco estudadas na Aula 11. O VaR e o CVaR são calculados sobre a distribuição de **receitas ótimas diárias** (com BESS) estratificada por mês. Utilizamos a formulação da Definição 4 (Aula 11) para o CVaR:

$$CVaR_\alpha(X) = -\left(z - \frac{\mathbb{E}[(z - X)^+]}{1-\alpha}\right)$$

onde $z = -VaR_\alpha(X)$ e $(x)^+ = \max\{x, 0\}$.

O nível de significância adotado é $(1-\alpha) = 5\%$, isto é, $\alpha = 95\%$. O VaR indica a receita mínima esperada com 95% de confiança; o CVaR indica a receita média nos 5% piores dias.

    === Medidas de Risco Globais (alpha = 0.95) ===
    
    E[R*]:              R$   320,384.67
    VaR_95%(R*):       R$    37,476.68
    CVaR_95%(R*):      R$     7,396.93
    Desvio-padrao:      R$   326,325.40
    

    === VaR e CVaR da Receita Otima por Mes (alpha = 95%) ===
    
      Mes |        E[R*] |      Std[R*] |      VaR_95% |     CVaR_95%
    -----------------------------------------------------------------
      Jan | R$   301,307 | R$   234,411 | R$    77,923 | R$    57,966
      Fev | R$   368,379 | R$   363,836 | R$    82,880 | R$    44,731
      Mar | R$   208,255 | R$    72,400 | R$   112,495 | R$    95,644
      Abr | R$   223,020 | R$   145,495 | R$   107,990 | R$    71,489
      Mai | R$   206,815 | R$   188,292 | R$    62,628 | R$    43,941
      Jun | R$   302,247 | R$   252,163 | R$    59,572 | R$    40,496
      Jul | R$   238,535 | R$   199,473 | R$     4,247 | R$     1,316
      Ago | R$   208,708 | R$   229,357 | R$         0 | R$         0
      Set | R$   347,571 | R$   320,652 | R$    14,714 | R$     3,657
      Out | R$   614,332 | R$   608,146 | R$    92,768 | R$    60,740
      Nov | R$   395,641 | R$   300,015 | R$   121,087 | R$    75,036
      Dez | R$   336,071 | R$   289,823 | R$    87,867 | R$    60,687
    


    
![png](notebook_files/notebook_13_0.png)
    


### Interpretação — VaR e CVaR

O CVaR global de R$ 7.397 indica que, nos 5% piores dias, a receita média com BESS é inferior a R$ 7.400 — 43 vezes menor que a média de R$ 320.385. O desvio-padrão (R$ 326.325) supera a própria média, refletindo a dispersão extrema entre dias de receita nula e dias de spread elevado.

A estratificação mensal revela assimetrias relevantes de risco entre regimes sazonais. Agosto registra VaR e CVaR de R$ 0: ao menos 5% dos dias do mês apresentam receita nula, associada a combinações de geração muito baixa no auge do período seco. No extremo oposto, março apresenta o piso mais alto do ano (CVaR = R$ 95.644), refletindo a regularidade da geração solar no período chuvoso combinada com PLD estruturalmente positivo. O scatter risco-retorno posiciona outubro como o mês de maior retorno esperado, porém com desvio-padrão proporcional, enquanto os meses do seco (jul–ago) ocupam a região menos favorável: baixo retorno com risco relativo elevado.

## 4. Análise do Valor Adicionado pelo BESS — Heatmap Mensal

Visualização consolidada do valor adicionado pela bateria, por mês e ano, para capturar tanto a sazonalidade quanto a evolução temporal. Cada célula do heatmap representa a soma do delta (R*_otima - R*_baseline) para o par (ano, mês).


    
![png](notebook_files/notebook_16_0.png)
    


## 5. Análise por Tipo de Dia — Útil vs. Fim de Semana

O PLD horário brasileiro é determinado pelo DESSEM, que responde ao perfil de demanda do sistema. Dias úteis concentram carga industrial e comercial, produzindo spreads intradiários mais acentuados. Fins de semana operam com demanda achatada, reduzindo a janela de arbitragem disponível para o BESS.

A segregação por tipo de dia identifica se o valor da bateria está concentrado em dias úteis ou se fins de semana contribuem de forma relevante para a receita. A classificação utiliza o dia da semana (segunda a sexta = dia útil; sábado e domingo = fim de semana), sem distinção de feriados nacionais.

    === Receita Média Diária por Tipo de Dia ===
    
               Tipo |     N |     Baseline |        Ótima |      Delta |  Std Delta |  Delta% | Spread PLD
    ----------------------------------------------------------------------------------------------------
           Dia Útil |   700 | R$   349,545 | R$   362,884 | R$  13,339 | R$  22,278 |   3.8% |    122.9
      Fim de Semana |   280 | R$   197,000 | R$   214,137 | R$  17,137 | R$  22,694 |   8.7% |    117.9
    


    
![png](notebook_files/notebook_19_0.png)
    


    C:\Users\rodri\AppData\Local\Temp\ipykernel_57492\3601541035.py:10: MatplotlibDeprecationWarning: The 'labels' parameter of boxplot() has been renamed 'tick_labels' since Matplotlib 3.9; support for the old name will be dropped in 3.11.
      bp = ax.boxplot(data_box, labels=labels_box, patch_artist=True, showfliers=True,
    


    
![png](notebook_files/notebook_20_1.png)
    


    === VaR e CVaR por Tipo de Dia (alpha = 95%) ===
    
               Tipo |        E[R*] |      Std[R*] |      VaR 95% |     CVaR 95% |     E[Delta] |    VaR Delta |   CVaR Delta
    ------------------------------------------------------------------------------------------------------------------------
           Dia Útil | R$   362,884 | R$   355,569 | R$    42,053 | R$     7,465 | R$    13,339 | R$         0 | R$         0
      Fim de Semana | R$   214,137 | R$   202,067 | R$    33,587 | R$     7,712 | R$    17,137 | R$         0 | R$         0
    

    === Delta Médio Diário: Mês x Tipo de Dia ===
    
      Mês | Útil (n) |   Delta Útil |  FdS (n) |    Delta FdS | Razão Útil/FdS
    ---------------------------------------------------------------------------
      Jan |       68 | R$     1,636 |       25 | R$    11,710 |         0.14x
      Fev |       61 | R$     8,412 |       24 | R$    19,049 |         0.44x
      Mar |       63 | R$    26,346 |       29 | R$    15,946 |         1.65x
      Abr |       44 | R$     3,919 |       16 | R$     7,103 |         0.55x
      Mai |       45 | R$     2,806 |       17 | R$     5,082 |         0.55x
      Jun |       41 | R$    12,274 |       19 | R$    17,129 |         0.72x
      Jul |       51 | R$    11,509 |       18 | R$    15,030 |         0.77x
      Ago |       66 | R$    14,127 |       27 | R$    21,673 |         0.65x
      Set |       64 | R$    25,962 |       26 | R$    29,327 |         0.89x
      Out |       68 | R$    25,237 |       25 | R$    28,513 |         0.89x
      Nov |       63 | R$    13,573 |       27 | R$    18,963 |         0.72x
      Dez |       66 | R$     7,564 |       27 | R$     8,052 |         0.94x
    


    
![png](notebook_files/notebook_23_0.png)
    


### Interpretação — Tipo de Dia

O resultado contraria a hipótese formulada na introdução desta seção: fins de semana apresentam delta médio de R$ 17.137/dia contra R$ 13.339/dia em dias úteis — 28,5% superior. Em termos percentuais a disparidade é ainda mais acentuada (8,7% vs. 3,8%), em parte porque a receita baseline de fins de semana (R$ 197.000/dia) é significativamente inferior à de dias úteis (R$ 349.545/dia).

O spread médio do PLD é praticamente equivalente entre os dois tipos (122,9 vs. 117,9 R$/MWh). O valor superior dos fins de semana não se explica pela amplitude do spread, mas pela forma do perfil intradiário — a distribuição dos preços ao longo das 24 horas em relação ao perfil de geração solar. O gráfico de perfis horários permite visualizar essa diferença estrutural. O padrão é robusto: fins de semana superam dias úteis em 11 dos 12 meses, com exceção apenas de março (razão útil/FdS = 1,65×).

Para ambos os tipos de dia, o VaR e o CVaR do delta são R$ 0 ao nível de 95%, consistente com o fato de que aproximadamente metade dos dias de cada tipo não apresenta oportunidade de arbitragem. A diferença de valor entre tipos se manifesta exclusivamente nos dias com delta positivo.

## 6. Síntese e Receita Anualizada Ponderada

Receita anualizada calculada como soma das médias mensais multiplicadas pelo número de dias de cada mês — diferente de uma média global ingênua. Essa abordagem preserva o peso sazonal de cada mês na composição da receita anual.

    === Receita Anualizada Ponderada por Mes ===
    
      Mes | Dias/ano |     R* media |   Base media | Delta media |  Delta anual
    --------------------------------------------------------------------------------
      Jan |    31.00 | R$   301,307 | R$   296,963 | R$    4,344 | R$   134,664
      Fev |    28.25 | R$   368,379 | R$   356,963 | R$   11,415 | R$   322,482
      Mar |    31.00 | R$   208,255 | R$   185,188 | R$   23,067 | R$   715,088
      Abr |    30.00 | R$   223,020 | R$   218,252 | R$    4,768 | R$   143,045
      Mai |    31.00 | R$   206,815 | R$   203,385 | R$    3,430 | R$   106,328
      Jun |    30.00 | R$   302,247 | R$   288,436 | R$   13,811 | R$   414,340
      Jul |    31.00 | R$   238,535 | R$   226,108 | R$   12,428 | R$   385,254
      Ago |    31.00 | R$   208,708 | R$   192,391 | R$   16,318 | R$   505,850
      Set |    30.00 | R$   347,571 | R$   320,637 | R$   26,934 | R$   808,011
      Out |    31.00 | R$   614,332 | R$   588,214 | R$   26,118 | R$   809,658
      Nov |    30.00 | R$   395,641 | R$   380,451 | R$   15,190 | R$   455,691
      Dez |    31.00 | R$   336,071 | R$   328,365 | R$    7,706 | R$   238,871
    --------------------------------------------------------------------------------
    TOTAL |   365.25 | R$113,995,751 | R$108,956,467 |             | R$ 5,039,284
    
    === Resumo Final ===
    Receita anual com BESS:      R$ 113,995,750.66
    Receita anual sem BESS:      R$ 108,956,466.62
    Valor anual do BESS:         R$ 5,039,284.04
    Incremento percentual:       4.63%
    

### Interpretação — Receita Anualizada

O valor anualizado do BESS sob informação perfeita é de **R$ 5,04 milhões**, um incremento de **4,63%** sobre a receita baseline de R$ 109,0 milhões. A ponderação mensal (média diária × dias no mês) evita viés de meses com distribuição desigual de dias amostrados no dataset.

A concentração sazonal é pronunciada: setembro e outubro respondem juntos por R$ 1,62 milhão — 32% do valor anual. No extremo oposto, janeiro e maio somam R$ 241 mil (4,8%). Esse resultado estabelece a referência direta para a Sprint 3, que quantificará quanto desse upper bound é preservado quando o fator de capacidade é tratado como incerto (PLD permanecendo conhecido D-1). A diferença medirá o custo da incerteza de previsão solar sobre a receita de arbitragem.

## 7. Preço Capturado e Capture Rate

O título do projeto é "Otimização do **Preço Capturado** de um Ativo Solar com BESS". O preço capturado é a média ponderada do PLD pela geração horária:

$$\text{Preço Capturado} = \frac{\sum_{t} G(t) \cdot \text{PLD}(t)}{\sum_{t} G(t)}$$

O **capture rate** normaliza pelo PLD médio do período:

$$\text{Capture Rate} = \frac{\text{Preço Capturado}}{\overline{\text{PLD}}}$$

Capture rate < 1 indica que o gerador solar vende, em média, abaixo do preço de mercado — consequência direta da canibalização solar (geração concentrada em horas de PLD baixo). O BESS desloca energia para horas de PLD alto, elevando o preço capturado efetivo:

$$\text{Preço Capturado}_{\text{BESS}} = \frac{\sum_{t} \bigl[G(t) - p_c(t) + p_d(t)\bigr] \cdot \text{PLD}(t)}{\sum_{t} G(t)}$$

O denominador permanece $\sum G(t)$ (geração total da usina): o BESS redistribui temporalmente a energia, não a gera.

    === Preço Capturado e Capture Rate por Mês ===
    
      Mês |  PLD Médio | P.Cap Base |  CR Base | P.Cap BESS |  CR BESS |     Uplift | Uplift CR
    -----------------------------------------------------------------------------------------------
      Jan | R$  119.73 | R$  108.21 |   0.904 | R$  109.79 |   0.917 | R$    1.58 |   +1.32 pp
      Fev | R$  165.41 | R$  129.90 |   0.785 | R$  134.05 |   0.810 | R$    4.15 |   +2.51 pp
      Mar | R$  122.08 | R$   65.55 |   0.537 | R$   73.71 |   0.604 | R$    8.16 |   +6.69 pp
      Abr | R$   84.17 | R$   75.75 |   0.900 | R$   77.40 |   0.920 | R$    1.65 |   +1.97 pp
      Mai | R$   93.03 | R$   86.50 |   0.930 | R$   87.96 |   0.946 | R$    1.46 |   +1.57 pp
      Jun | R$  148.65 | R$  128.02 |   0.861 | R$  134.15 |   0.902 | R$    6.13 |   +4.12 pp
      Jul | R$  137.22 | R$  120.05 |   0.875 | R$  126.65 |   0.923 | R$    6.60 |   +4.81 pp
      Ago | R$  147.18 | R$  143.66 |   0.976 | R$  155.84 |   1.059 | R$   12.18 |   +8.28 pp
      Set | R$  189.84 | R$  169.05 |   0.890 | R$  183.25 |   0.965 | R$   14.20 |   +7.48 pp
      Out | R$  247.68 | R$  243.50 |   0.983 | R$  254.31 |   1.027 | R$   10.81 |   +4.37 pp
      Nov | R$  153.86 | R$  123.47 |   0.802 | R$  128.40 |   0.834 | R$    4.93 |   +3.20 pp
      Dez | R$  134.92 | R$  118.92 |   0.881 | R$  121.71 |   0.902 | R$    2.79 |   +2.07 pp
    -----------------------------------------------------------------------------------------------
    TOTAL | R$  148.81 | R$  125.64 |   0.844 | R$  131.56 |   0.884 | R$    5.92 |   +3.98 pp
    

### Interpretação — Preço Capturado

O capture rate global sem BESS é de **0,844** — a usina vende sua energia, em média, a 84,4% do PLD médio do submercado Nordeste. Cada MWh gerado é vendido a R$ 125,64, contra um PLD médio de R$ 148,81. O desconto de 15,6% quantifica a canibalização solar: a concentração da geração nas horas de menor preço penaliza sistematicamente o gerador.

O BESS eleva o capture rate para **0,884** (+3,98 pontos percentuais), deslocando R$ 5,92/MWh adicionais para horas de preço mais favorável. A melhoria varia significativamente entre meses:

- **Agosto e setembro** apresentam os maiores uplifts (+8,28 pp e +7,48 pp). São meses de transição seca, com PLD volátil e spreads intradiários elevados — condições ideais para arbitragem.
- **Agosto e outubro** são os únicos meses em que o capture rate com BESS **supera 1,0** (1,059 e 1,027), indicando que a bateria desloca energia suficiente para vender acima do preço médio do submercado.
- **Março** apresenta o menor capture rate base (0,537) e um uplift expressivo (+6,69 pp), mas o capture rate com BESS permanece em 0,604 — o patamar de PLD estruturalmente baixo nesse mês limita o ganho absoluto da arbitragem.
- **Janeiro e maio** têm os menores uplifts (+1,32 pp e +1,57 pp), consistentes com spreads intradiários estreitos nesses meses. **Abril** (+1,97 pp) e **dezembro** (+2,07 pp) seguem logo acima, completando o grupo de meses com contribuição marginal reduzida do BESS.

O capture rate é a métrica que conecta o valor do BESS ao fenômeno de canibalização solar. Enquanto a receita absoluta (R$ 5,04M/ano) depende do tamanho da usina, o capture rate é comparável entre usinas de portes diferentes e permite avaliar a severidade da canibalização e a eficácia do armazenamento em mitigá-la.
