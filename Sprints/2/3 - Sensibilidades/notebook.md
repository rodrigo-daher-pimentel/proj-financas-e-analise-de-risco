# Sensibilidades — Eficiência, Degradação e Dimensionamento

Análise de sensibilidade do valor do BESS a três dimensões: eficiência round-trip, custo de degradação e configuração de potência/capacidade. Cada cenário re-resolve os 980 LPs diários com parâmetros alterados.

**Dependência**: usa o consolidado horário diretamente (re-resolve os LPs).

    Consolidado: 23,520 registros, 980 dias
           P_max =    50.00
           E_max =   200.00
         SoC_min =    20.00
        SoC_init =   100.00
           eta_c =     0.95
           eta_d =     0.95
    

    Função solve_daily_lp definida.
    

## 1. Análise de Sensibilidade — Eficiência Round-Trip

O modelo utiliza eficiência round-trip de 90% (eta_c = eta_d = 0,95). O NREL ATB 2024 adota 85% como referência para BESS utility-scale; dados de campo (Accure, 100+ sites) reportam 70–80% em operação real, com perdas parasíticas de HVAC e BMS consumindo 5–10% adicionais.

Para quantificar o impacto dessa premissa, re-executamos os 980 LPs diários com três cenários de eficiência:

| Cenário | eta_c | eta_d | eta_rt | Referência |
|---|---|---|---|---|
| Otimista (modelo atual) | 0,950 | 0,950 | 90,25% | Fabricante, condições nominais |
| NREL ATB 2024 | 0,922 | 0,922 | 85,0% | NREL, referência da indústria |
| Campo pessimista | 0,894 | 0,894 | 80,0% | Dados de campo, clima quente |

      90% (modelo): concluido em 24.6s
      85% (NREL): concluido em 24.0s
      80% (campo): concluido em 16.5s
    
    === Sensibilidade do Valor do BESS à Eficiência Round-Trip ===
    
             Cenário |  eta_rt | E[Delta]/dia |    Delta anual |  Dias delta>0 |  vs. 90%
    -------------------------------------------------------------------------------------
        90% (modelo) |  90.2% | R$    14,424 | R$   5,039,284 |     491 / 980 |   +0.0%
          85% (NREL) |  85.0% | R$    13,519 | R$   4,719,748 |     461 / 980 |   -6.3%
         80% (campo) |  79.9% | R$    12,660 | R$   4,418,032 |     443 / 980 |  -12.3%
    


    
![png](notebook_files/notebook_5_0.png)
    


    
    === Capture Rate Global por Cenário de Eficiência ===
    
          90% (modelo) (eta_rt=90.2%): Preco Capturado = R$ 131.56/MWh, Capture Rate = 0.884
            85% (NREL) (eta_rt=85.0%): Preco Capturado = R$ 131.19/MWh, Capture Rate = 0.882
           80% (campo) (eta_rt=79.9%): Preco Capturado = R$ 130.84/MWh, Capture Rate = 0.879
    

### Interpretação — Sensibilidade à Eficiência

A redução de η_rt de 90% para 85% (referência NREL ATB 2024) diminui o valor anual do BESS em **6,3%**, de R$ 5,04M para R$ 4,72M. A redução para 80% (cenário de campo pessimista, incluindo perdas parasíticas em clima quente) implica queda de **12,3%**, para R$ 4,42M.

A sensibilidade é moderada, não catastrófica. Três fatores explicam a resiliência:

1. **O spread do PLD domina.** A arbitragem depende do diferencial entre PLD de pico e PLD de vale. A eficiência afeta a quantidade de energia entregue, mas o spread permanece o driver principal. Quando o spread é grande (> R$ 200/MWh em set–out), a perda de 10–15% de energia na conversão não anula a oportunidade.

2. **O número de dias com delta positivo cai.** De 491 dias (90%) para 461 (85%) e 443 (80%) — 48 dias adicionais entre os cenários extremos em que a perda de eficiência consome todo o spread disponível. São dias de spread marginal que deixam de ser lucrativos.

3. **O capture rate é pouco afetado.** A variação é de apenas 0,5 pontos percentuais (0,884 para 0,879) entre os cenários extremos. O BESS continua deslocando energia para horas de preço alto; a eficiência reduz o volume deslocado, não a direção.

Para o projeto acadêmico, o cenário base de 90% é defensável como upper bound nominal, desde que acompanhado desta sensibilidade. O cenário NREL (85%) é a referência mais conservadora e recomendável para projeções de viabilidade financeira.

## 2. Sensibilidade à Degradação — Custo Linear por MWh de Throughput

A formulação base não penaliza ciclagem. Na prática, cada MWh processado pela bateria (carga + descarga) reduz a capacidade residual. Para baterias LFP, a taxa de degradação é ~0,02% de capacidade por ciclo completo, resultando em custo equivalente estimado de ~R$ 110/MWh de throughput (ver `Premissas do Modelo.md`).

A extensão é direta: adicionar um custo linear `c_deg` (R$/MWh) por energia processada na função objetivo:

$$\max \sum_t \text{PLD}(t) \cdot [G(t) - p_c(t) + p_d(t)] - c_{deg} \cdot [p_c(t) + p_d(t)]$$

Ciclos com spread líquido inferior a `c_deg` deixam de ser executados. Testamos quatro cenários: `c_deg` $\in$ {0, 55, 110, 165} R$/MWh.

      Sem degradacao: concluido em 14.9s
      c_deg = 55 R$/MWh: concluido em 15.5s
      c_deg = 110 R$/MWh: concluido em 21.5s
      c_deg = 165 R$/MWh: concluido em 17.9s
    
    === Sensibilidade do Valor do BESS ao Custo de Degradacao ===
    
                   Cenario |    c_deg | E[Delta]/dia |    Delta anual |  Dias delta>0 | Throughput/dia | vs. base
    ------------------------------------------------------------------------------------------------------------
            Sem degradacao | R$    0 | R$    14,424 | R$   5,039,284 |     491 / 980 |      153.2 MWh |   +0.0%
         c_deg = 55 R$/MWh | R$   55 | R$     7,894 | R$   2,704,689 |     330 / 980 |      100.6 MWh |  -46.3%
        c_deg = 110 R$/MWh | R$  110 | R$     3,243 | R$   1,077,913 |     231 / 980 |       62.0 MWh |  -78.6%
        c_deg = 165 R$/MWh | R$  165 | R$     1,499 | R$     500,473 |      76 / 980 |       17.5 MWh |  -90.1%
    


    
![png](notebook_files/notebook_9_0.png)
    


### Interpretação — Sensibilidade à Degradação

O custo de degradação altera radicalmente a viabilidade da arbitragem. No cenário de referência para baterias LFP (c_deg = 110 R$/MWh), o valor anual do BESS cai **78,6%** — de R$ 5,04M para R$ 1,08M — e apenas 231 dos 980 dias permanecem rentáveis. O throughput médio recua de 153,2 MWh/dia para 62,0 MWh/dia: o solver elimina ciclos cujo spread líquido não compensa o desgaste.

A relação entre custo de degradação e valor do BESS é fortemente não linear. Os primeiros R$ 55/MWh de penalização consomem 46,3% do valor (R$ 2,33M), enquanto a faixa de 110 a 165 R$/MWh elimina R$ 577k adicionais. Spreads de PLD grandes (> R$ 200/MWh, concentrados em set–out) continuam viáveis mesmo com penalização elevada; o custo de degradação remove primeiro os ciclos marginais de spread baixo.

Duas implicações para o projeto:

1. **A formulação base (sem degradação) é um upper bound.** O valor realista do BESS para arbitragem pura, com degradação LFP típica, situa-se entre R$ 1,08M e R$ 2,70M/ano — uma fração dos R$ 5,04M do cenário sem penalização.

2. **A degradação reforça a importância de receitas complementares.** Serviços ancilares, reserva de capacidade e recuperação de curtailment não sofrem a mesma penalização por throughput e podem sustentar a viabilidade econômica do BESS quando a arbitragem pura é insuficiente.

## 3. Sensibilidade ao Dimensionamento — P_max × E_max

O BESS de referência (50 MW / 200 MWh) segue o padrão de 4 horas de duração adotado pela indústria e pela Lei 15.269/2025. Essa configuração não é necessariamente ótima para Belmonte.

A restrição `p_c(t) ≤ G(t)` limita a carga à geração horária verificada. Com fator de capacidade médio de ~25% sobre 455 MW, a geração horária no pico solar fica em ~100–130 MW, distribuída por ~10 horas. Uma bateria de 50 MW pode carregar na potência máxima durante o sol. A questão é se baterias menores (25 MW) capturariam fração significativa do valor com metade do CAPEX.

Testamos um grid de 18 configurações: `P_max` $\in$ {25, 50, 75} MW $\times$ `E_max` $\in$ {50, 100, 150, 200, 250, 300} MWh.

      P= 25 MW, E= 50 MWh (2.0h): Delta anual R$    1,391,119 (13.9s)
      P= 25 MW, E=100 MWh (4.0h): Delta anual R$    2,527,367 (16.3s)
      P= 25 MW, E=150 MWh (6.0h): Delta anual R$    3,442,189 (15.2s)
      P= 25 MW, E=200 MWh (8.0h): Delta anual R$    4,096,765 (14.6s)
      P= 25 MW, E=250 MWh (10.0h): Delta anual R$    4,466,505 (14.9s)
      P= 25 MW, E=300 MWh (12.0h): Delta anual R$    4,629,598 (14.8s)
      P= 50 MW, E= 50 MWh (1.0h): Delta anual R$    1,429,300 (14.7s)
      P= 50 MW, E=100 MWh (2.0h): Delta anual R$    2,780,368 (16.3s)
      P= 50 MW, E=150 MWh (3.0h): Delta anual R$    3,958,112 (14.7s)
      P= 50 MW, E=200 MWh (4.0h): Delta anual R$    5,039,284 (15.0s)
      P= 50 MW, E=250 MWh (5.0h): Delta anual R$    5,997,102 (14.2s)
      P= 50 MW, E=300 MWh (6.0h): Delta anual R$    6,844,032 (14.7s)
      P= 75 MW, E= 50 MWh (0.7h): Delta anual R$    1,429,300 (14.6s)
      P= 75 MW, E=100 MWh (1.3h): Delta anual R$    2,823,632 (15.1s)
      P= 75 MW, E=150 MWh (2.0h): Delta anual R$    4,163,094 (14.3s)
      P= 75 MW, E=200 MWh (2.7h): Delta anual R$    5,355,711 (15.9s)
      P= 75 MW, E=250 MWh (3.3h): Delta anual R$    6,467,058 (14.7s)
      P= 75 MW, E=300 MWh (4.0h): Delta anual R$    7,527,704 (14.1s)
    
    === Grid de Dimensionamento -- Delta Anualizado (R$ milhoes) ===
    
             |     50 MWh |    100 MWh |    150 MWh |    200 MWh |    250 MWh |    300 MWh
    ----------------------------------------------------------------------------------
       25 MW | R$  1.39M | R$  2.53M | R$  3.44M | R$  4.10M | R$  4.47M | R$  4.63M
       50 MW | R$  1.43M | R$  2.78M | R$  3.96M | R$  5.04M | R$  6.00M | R$  6.84M
       75 MW | R$  1.43M | R$  2.82M | R$  4.16M | R$  5.36M | R$  6.47M | R$  7.53M
    


    
![png](notebook_files/notebook_13_0.png)
    



    
![png](notebook_files/notebook_14_0.png)
    


    
    Nota: CAPEX estimado = R$ 0.80M/MWh (referencia Brasil com REIDI, componente de energia dominante). Simplificacao: nao diferencia custo de potencia por P_max.
    

### Interpretação — Sensibilidade ao Dimensionamento

O grid de 18 configurações revela que **capacidade (E_max) domina potência (P_max)** como driver de valor para o BESS em Belmonte.

**Efeito da potência (P_max)**: para E_max = 200 MWh, aumentar P_max de 50 para 75 MW agrega apenas R$ 316k/ano (+6,3%). A 50 MWh de capacidade, 50 MW e 75 MW produzem valor idêntico (R$ 1,43M) — a potência deixa de ser a restrição ativa. A geração solar de Belmonte raramente ultrapassa 50 MW nas horas de PLD baixo (horas de carga), de modo que potência adicional não encontra energia para armazenar.

**Efeito da capacidade (E_max)**: a 50 MW de potência, cada 50 MWh adicional de capacidade agrega valor decrescente — de R$ 1,35M (50→100 MWh) a R$ 847k (250→300 MWh). A curva de valor por capacidade não satura no range testado, mas a taxa de crescimento desacelera. A 25 MW, a saturação é mais pronunciada: acima de 200 MWh, o retorno marginal é mínimo (R$ 370k e R$ 163k nos dois últimos incrementos), pois a potência limitada impede descarregar a energia armazenada em tempo hábil.

**Retorno sobre CAPEX**: a métrica de eficiência do investimento (delta anual / CAPEX estimado) cai monotonicamente com a capacidade. Configurações menores geram mais valor por real investido — 25 MW / 50 MWh atinge 3,5% de retorno anual sobre CAPEX, contra 3,1% para o caso base de 50 MW / 200 MWh. A diferença de eficiência favorece projetos menores se o objetivo for maximizar retorno percentual, mas projetos maiores se o objetivo for maximizar o valor absoluto capturado.

A configuração de referência (50 MW / 200 MWh / 4h) oferece equilíbrio entre valor absoluto e aderência ao padrão regulatório (Lei 15.269). A análise sugere que, para Belmonte, investir em duração (mais MWh) é mais produtivo que investir em potência (mais MW), desde que a potência cubra a geração típica nas horas de carga.

# Sensibilidades — Eficiência, Degradação e Dimensionamento

Análise de sensibilidade do valor do BESS a três dimensões: eficiência round-trip, custo de degradação e configuração de potência/capacidade. Cada cenário re-resolve os 980 LPs diários com parâmetros alterados.

**Dependência**: usa o consolidado horário diretamente (re-resolve os LPs).

    Consolidado: 23,520 registros, 980 dias
           P_max =    50.00
           E_max =   200.00
         SoC_min =    20.00
        SoC_init =   100.00
           eta_c =     0.95
           eta_d =     0.95
    

    Função solve_daily_lp definida.
    

## 1. Análise de Sensibilidade — Eficiência Round-Trip

O modelo utiliza eficiência round-trip de 90% (eta_c = eta_d = 0,95). O NREL ATB 2024 adota 85% como referência para BESS utility-scale; dados de campo (Accure, 100+ sites) reportam 70–80% em operação real, com perdas parasíticas de HVAC e BMS consumindo 5–10% adicionais.

Para quantificar o impacto dessa premissa, re-executamos os 980 LPs diários com três cenários de eficiência:

| Cenário | eta_c | eta_d | eta_rt | Referência |
|---|---|---|---|---|
| Otimista (modelo atual) | 0,950 | 0,950 | 90,25% | Fabricante, condições nominais |
| NREL ATB 2024 | 0,922 | 0,922 | 85,0% | NREL, referência da indústria |
| Campo pessimista | 0,894 | 0,894 | 80,0% | Dados de campo, clima quente |

      90% (modelo): concluido em 24.6s
      85% (NREL): concluido em 24.0s
      80% (campo): concluido em 16.5s
    
    === Sensibilidade do Valor do BESS à Eficiência Round-Trip ===
    
             Cenário |  eta_rt | E[Delta]/dia |    Delta anual |  Dias delta>0 |  vs. 90%
    -------------------------------------------------------------------------------------
        90% (modelo) |  90.2% | R$    14,424 | R$   5,039,284 |     491 / 980 |   +0.0%
          85% (NREL) |  85.0% | R$    13,519 | R$   4,719,748 |     461 / 980 |   -6.3%
         80% (campo) |  79.9% | R$    12,660 | R$   4,418,032 |     443 / 980 |  -12.3%
    


    
![png](notebook_files/notebook_21_0.png)
    


    
    === Capture Rate Global por Cenário de Eficiência ===
    
          90% (modelo) (eta_rt=90.2%): Preco Capturado = R$ 131.56/MWh, Capture Rate = 0.884
            85% (NREL) (eta_rt=85.0%): Preco Capturado = R$ 131.19/MWh, Capture Rate = 0.882
           80% (campo) (eta_rt=79.9%): Preco Capturado = R$ 130.84/MWh, Capture Rate = 0.879
    

### Interpretação — Sensibilidade à Eficiência

A redução de η_rt de 90% para 85% (referência NREL ATB 2024) diminui o valor anual do BESS em **6,3%**, de R$ 5,04M para R$ 4,72M. A redução para 80% (cenário de campo pessimista, incluindo perdas parasíticas em clima quente) implica queda de **12,3%**, para R$ 4,42M.

A sensibilidade é moderada, não catastrófica. Três fatores explicam a resiliência:

1. **O spread do PLD domina.** A arbitragem depende do diferencial entre PLD de pico e PLD de vale. A eficiência afeta a quantidade de energia entregue, mas o spread permanece o driver principal. Quando o spread é grande (> R$ 200/MWh em set–out), a perda de 10–15% de energia na conversão não anula a oportunidade.

2. **O número de dias com delta positivo cai.** De 491 dias (90%) para 461 (85%) e 443 (80%) — 48 dias adicionais entre os cenários extremos em que a perda de eficiência consome todo o spread disponível. São dias de spread marginal que deixam de ser lucrativos.

3. **O capture rate é pouco afetado.** A variação é de apenas 0,5 pontos percentuais (0,884 para 0,879) entre os cenários extremos. O BESS continua deslocando energia para horas de preço alto; a eficiência reduz o volume deslocado, não a direção.

Para o projeto acadêmico, o cenário base de 90% é defensável como upper bound nominal, desde que acompanhado desta sensibilidade. O cenário NREL (85%) é a referência mais conservadora e recomendável para projeções de viabilidade financeira.

## 2. Sensibilidade à Degradação — Custo Linear por MWh de Throughput

A formulação base não penaliza ciclagem. Na prática, cada MWh processado pela bateria (carga + descarga) reduz a capacidade residual. Para baterias LFP, a taxa de degradação é ~0,02% de capacidade por ciclo completo, resultando em custo equivalente estimado de ~R$ 110/MWh de throughput (ver `Premissas do Modelo.md`).

A extensão é direta: adicionar um custo linear `c_deg` (R$/MWh) por energia processada na função objetivo:

$$\max \sum_t \text{PLD}(t) \cdot [G(t) - p_c(t) + p_d(t)] - c_{deg} \cdot [p_c(t) + p_d(t)]$$

Ciclos com spread líquido inferior a `c_deg` deixam de ser executados. Testamos quatro cenários: `c_deg` $\in$ {0, 55, 110, 165} R$/MWh.

      Sem degradacao: concluido em 14.9s
      c_deg = 55 R$/MWh: concluido em 15.5s
      c_deg = 110 R$/MWh: concluido em 21.5s
      c_deg = 165 R$/MWh: concluido em 17.9s
    
    === Sensibilidade do Valor do BESS ao Custo de Degradacao ===
    
                   Cenario |    c_deg | E[Delta]/dia |    Delta anual |  Dias delta>0 | Throughput/dia | vs. base
    ------------------------------------------------------------------------------------------------------------
            Sem degradacao | R$    0 | R$    14,424 | R$   5,039,284 |     491 / 980 |      153.2 MWh |   +0.0%
         c_deg = 55 R$/MWh | R$   55 | R$     7,894 | R$   2,704,689 |     330 / 980 |      100.6 MWh |  -46.3%
        c_deg = 110 R$/MWh | R$  110 | R$     3,243 | R$   1,077,913 |     231 / 980 |       62.0 MWh |  -78.6%
        c_deg = 165 R$/MWh | R$  165 | R$     1,499 | R$     500,473 |      76 / 980 |       17.5 MWh |  -90.1%
    


    
![png](notebook_files/notebook_25_0.png)
    


### Interpretação — Sensibilidade à Degradação

O custo de degradação altera radicalmente a viabilidade da arbitragem. No cenário de referência para baterias LFP (c_deg = 110 R$/MWh), o valor anual do BESS cai **78,6%** — de R$ 5,04M para R$ 1,08M — e apenas 231 dos 980 dias permanecem rentáveis. O throughput médio recua de 153,2 MWh/dia para 62,0 MWh/dia: o solver elimina ciclos cujo spread líquido não compensa o desgaste.

A relação entre custo de degradação e valor do BESS é fortemente não linear. Os primeiros R$ 55/MWh de penalização consomem 46,3% do valor (R$ 2,33M), enquanto a faixa de 110 a 165 R$/MWh elimina R$ 577k adicionais. Spreads de PLD grandes (> R$ 200/MWh, concentrados em set–out) continuam viáveis mesmo com penalização elevada; o custo de degradação remove primeiro os ciclos marginais de spread baixo.

Duas implicações para o projeto:

1. **A formulação base (sem degradação) é um upper bound.** O valor realista do BESS para arbitragem pura, com degradação LFP típica, situa-se entre R$ 1,08M e R$ 2,70M/ano — uma fração dos R$ 5,04M do cenário sem penalização.

2. **A degradação reforça a importância de receitas complementares.** Serviços ancilares, reserva de capacidade e recuperação de curtailment não sofrem a mesma penalização por throughput e podem sustentar a viabilidade econômica do BESS quando a arbitragem pura é insuficiente.

## 3. Sensibilidade ao Dimensionamento — P_max × E_max

O BESS de referência (50 MW / 200 MWh) segue o padrão de 4 horas de duração adotado pela indústria e pela Lei 15.269/2025. Essa configuração não é necessariamente ótima para Belmonte.

A restrição `p_c(t) ≤ G(t)` limita a carga à geração horária verificada. Com fator de capacidade médio de ~25% sobre 455 MW, a geração horária no pico solar fica em ~100–130 MW, distribuída por ~10 horas. Uma bateria de 50 MW pode carregar na potência máxima durante o sol. A questão é se baterias menores (25 MW) capturariam fração significativa do valor com metade do CAPEX.

Testamos um grid de 18 configurações: `P_max` $\in$ {25, 50, 75} MW $\times$ `E_max` $\in$ {50, 100, 150, 200, 250, 300} MWh.

      P= 25 MW, E= 50 MWh (2.0h): Delta anual R$    1,391,119 (13.9s)
      P= 25 MW, E=100 MWh (4.0h): Delta anual R$    2,527,367 (16.3s)
      P= 25 MW, E=150 MWh (6.0h): Delta anual R$    3,442,189 (15.2s)
      P= 25 MW, E=200 MWh (8.0h): Delta anual R$    4,096,765 (14.6s)
      P= 25 MW, E=250 MWh (10.0h): Delta anual R$    4,466,505 (14.9s)
      P= 25 MW, E=300 MWh (12.0h): Delta anual R$    4,629,598 (14.8s)
      P= 50 MW, E= 50 MWh (1.0h): Delta anual R$    1,429,300 (14.7s)
      P= 50 MW, E=100 MWh (2.0h): Delta anual R$    2,780,368 (16.3s)
      P= 50 MW, E=150 MWh (3.0h): Delta anual R$    3,958,112 (14.7s)
      P= 50 MW, E=200 MWh (4.0h): Delta anual R$    5,039,284 (15.0s)
      P= 50 MW, E=250 MWh (5.0h): Delta anual R$    5,997,102 (14.2s)
      P= 50 MW, E=300 MWh (6.0h): Delta anual R$    6,844,032 (14.7s)
      P= 75 MW, E= 50 MWh (0.7h): Delta anual R$    1,429,300 (14.6s)
      P= 75 MW, E=100 MWh (1.3h): Delta anual R$    2,823,632 (15.1s)
      P= 75 MW, E=150 MWh (2.0h): Delta anual R$    4,163,094 (14.3s)
      P= 75 MW, E=200 MWh (2.7h): Delta anual R$    5,355,711 (15.9s)
      P= 75 MW, E=250 MWh (3.3h): Delta anual R$    6,467,058 (14.7s)
      P= 75 MW, E=300 MWh (4.0h): Delta anual R$    7,527,704 (14.1s)
    
    === Grid de Dimensionamento -- Delta Anualizado (R$ milhoes) ===
    
             |     50 MWh |    100 MWh |    150 MWh |    200 MWh |    250 MWh |    300 MWh
    ----------------------------------------------------------------------------------
       25 MW | R$  1.39M | R$  2.53M | R$  3.44M | R$  4.10M | R$  4.47M | R$  4.63M
       50 MW | R$  1.43M | R$  2.78M | R$  3.96M | R$  5.04M | R$  6.00M | R$  6.84M
       75 MW | R$  1.43M | R$  2.82M | R$  4.16M | R$  5.36M | R$  6.47M | R$  7.53M
    


    
![png](notebook_files/notebook_29_0.png)
    



    
![png](notebook_files/notebook_30_0.png)
    


    
    Nota: CAPEX estimado = R$ 0.80M/MWh (referencia Brasil com REIDI, componente de energia dominante). Simplificacao: nao diferencia custo de potencia por P_max.
    

### Interpretação — Sensibilidade ao Dimensionamento

O grid de 18 configurações revela que **capacidade (E_max) domina potência (P_max)** como driver de valor para o BESS em Belmonte.

**Efeito da potência (P_max)**: para E_max = 200 MWh, aumentar P_max de 50 para 75 MW agrega apenas R$ 316k/ano (+6,3%). A 50 MWh de capacidade, 50 MW e 75 MW produzem valor idêntico (R$ 1,43M) — a potência deixa de ser a restrição ativa. A geração solar de Belmonte raramente ultrapassa 50 MW nas horas de PLD baixo (horas de carga), de modo que potência adicional não encontra energia para armazenar.

**Efeito da capacidade (E_max)**: a 50 MW de potência, cada 50 MWh adicional de capacidade agrega valor decrescente — de R$ 1,35M (50→100 MWh) a R$ 847k (250→300 MWh). A curva de valor por capacidade não satura no range testado, mas a taxa de crescimento desacelera. A 25 MW, a saturação é mais pronunciada: acima de 200 MWh, o retorno marginal é mínimo (R$ 370k e R$ 163k nos dois últimos incrementos), pois a potência limitada impede descarregar a energia armazenada em tempo hábil.

**Retorno sobre CAPEX**: a métrica de eficiência do investimento (delta anual / CAPEX estimado) cai monotonicamente com a capacidade. Configurações menores geram mais valor por real investido — 25 MW / 50 MWh atinge 3,5% de retorno anual sobre CAPEX, contra 3,1% para o caso base de 50 MW / 200 MWh. A diferença de eficiência favorece projetos menores se o objetivo for maximizar retorno percentual, mas projetos maiores se o objetivo for maximizar o valor absoluto capturado.

A configuração de referência (50 MW / 200 MWh / 4h) oferece equilíbrio entre valor absoluto e aderência ao padrão regulatório (Lei 15.269). A análise sugere que, para Belmonte, investir em duração (mais MWh) é mais produtivo que investir em potência (mais MW), desde que a potência cubra a geração típica nas horas de carga.
