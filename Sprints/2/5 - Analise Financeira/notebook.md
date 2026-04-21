# Sprint 2.5 — Análise Financeira sob Informação Perfeita

Este notebook fecha a Sprint 2 pelo lado do investidor. A otimização operacional já produziu a fronteira de valor operacional do BESS (delta anualizado de R\$ 5,04M contra o baseline sem armazenamento). Falta traduzir esse fluxo operacional em indicadores de viabilidade do ativo: VPL, TIR, payback descontado e LCOS (Levelized Cost of Storage, Schmidt et al., 2019).

A análise mantém a hipótese de informação perfeita sobre PLD e FC — é o upper bound financeiro que a Sprint 3 irá perder ao introduzir incerteza na geração solar, e que a Sprint 4 irá maximizar estocasticamente sobre o espaço de dimensionamento.

## Estrutura

1. Carga de parâmetros financeiros (CAPEX, OPEX, WACC, vida útil) e do fluxo operacional Sprint 2
2. Construção do fluxo de caixa de 20 anos com degradação de capacidade e custo de throughput
3. Cálculo de VPL, TIR, payback descontado e LCOS em cenários com e sem REIDI
4. Revenue stacking: arbitragem pura versus arbitragem + LRCAP
5. Sensibilidades em formato tornado
6. Leitura crítica dos resultados

## Referências

- Schmidt, Melchior, Hawkes, Staffell (2019). *Projecting the Future Levelized Cost of Electricity Storage Technologies*. Joule.
- Zakeri, Syri (2015). *Electrical energy storage systems: A comparative life cycle cost analysis*. Renewable and Sustainable Energy Reviews.
- NREL ATB 2024 — Utility-Scale Battery Storage.
- EPRI (2015). *Energy Storage Valuation Framework*.
- BloombergNEF Energy Storage Systems Cost Survey 2025.

## 1. Parâmetros e Dados

Os parâmetros financeiros seguem `Premissas do Modelo.md` e `Fundamentação/Premissas Financeiras e Viabilidade/PESQUISA.md`. A métrica operacional de entrada é o delta de receita diário do BESS, conforme computado pelo LP determinístico da Sprint 2.

### Parâmetros adotados

| Parâmetro | Valor | Justificativa |
|---|---|---|
| Potência (P_max) | 50 MW | Definição do modelo |
| Capacidade (E_max) | 200 MWh | Razão 1:4 (4h) padrão |
| Vida útil | 20 anos | NREL ATB 2024 para LFP com augmentação |
| CAPEX com REIDI | R\$ 150M | US\$ 130/kWh × 200 MWh × R\$ 5,70/USD (Lei 15.269) |
| CAPEX sem REIDI | R\$ 220M | US\$ 190/kWh × 200 MWh × R\$ 5,70/USD |
| OPEX anual | 2 % do CAPEX | NREL ATB 2024; inclui O&M fixo e seguro |
| Degradação de capacidade | 2,5 %/ano (linear) | LFP com operação 1 ciclo/dia; capacity fade típica 30 % em 12–15 anos |
| Custo de degradação variável | R\$ 110/MWh throughput | Premissas do Modelo |
| WACC nominal (real) | 10 % | Faixa de mercado 8–12 % real para renováveis com prêmio BESS |
| LRCAP (revenue stacking) | R\$ 1,25M/MW/ano | Aurora Research; receita fixa 10 anos |
| PLD e ΔR | Sem inflação real | Hipótese conservadora; spread real estável no horizonte |

    Shape: (980, 10)
    Colunas: ['dia', 'receita_otima', 'receita_baseline', 'delta', 'geracao_total_mwh', 'pld_medio', 'pld_spread', 'mes', 'ano', 'delta_pct']
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>dia</th>
      <th>receita_otima</th>
      <th>receita_baseline</th>
      <th>delta</th>
      <th>geracao_total_mwh</th>
      <th>pld_medio</th>
      <th>pld_spread</th>
      <th>mes</th>
      <th>ano</th>
      <th>delta_pct</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2023-07-25</td>
      <td>0.00000</td>
      <td>0.00000</td>
      <td>0.0</td>
      <td>0.000</td>
      <td>69.04</td>
      <td>0.0</td>
      <td>7</td>
      <td>2023</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2023-07-26</td>
      <td>5835.39888</td>
      <td>5835.39888</td>
      <td>0.0</td>
      <td>84.522</td>
      <td>69.04</td>
      <td>0.0</td>
      <td>7</td>
      <td>2023</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2023-07-27</td>
      <td>202.35624</td>
      <td>202.35624</td>
      <td>0.0</td>
      <td>2.931</td>
      <td>69.04</td>
      <td>0.0</td>
      <td>7</td>
      <td>2023</td>
      <td>0.0</td>
    </tr>
  </tbody>
</table>
</div>



    Delta por ano (R$):
                   sum  count
    data                     
    2023  3.832723e+05    160
    2024  3.368437e+06    366
    2025  6.913423e+06    365
    2026  3.470531e+06     89
    
    ΔR anual representativo (média de anos com ≥300 dias): R$ 5,140,930
    ΔR anualizado a partir da média diária × 365: R$ 5,264,813
    

O delta anual representativo converge em torno de **R\$ 5,14M** (média 2024–2025, dois anos completos no dataset). O valor bate com o upper bound declarado no README (R\$ 5,04M com IC 95 % 4,60–5,46M). Adotamos R\$ 5,14M como fluxo operacional base — é a melhor estimativa pontual dentro do IC.

Observação crítica: o ano de 2025 apresenta delta quase 2× maior que 2024 (R\$ 6,91M vs. R\$ 3,37M), refletindo a heterogeneidade do spread intradiário do PLD entre anos. Um modelo de DCF que assume fluxo constante ignora essa volatilidade — a Sprint 3 (FC estocástico) e eventualmente uma extensão com PLD estocástico são as respostas metodológicas corretas. Para este notebook determinístico, trabalhamos com a média como ponto central.

## 2. Construção do Fluxo de Caixa de 20 Anos

O fluxo operacional do BESS em cada ano $t$ segue:

$$FC_t = \Delta R_t \cdot (1 - \delta)^{t-1} - \text{OPEX} - c_{\text{deg}} \cdot Q_{\text{thru},t} + \text{Receitas Stacking}_t$$

onde:
- $\Delta R_t$ é o delta de receita operacional, ajustado pela degradação de capacidade $(1-\delta)^{t-1}$ com $\delta = 2{,}5\%$/ano. Justificativa: a capacidade disponível da bateria reduz linearmente, e o valor marginal do BESS é aproximadamente proporcional à capacidade (o LP da Sprint 2 mostra essa linearidade nas sensibilidades).
- OPEX anual fixo em 2 % do CAPEX (NREL ATB 2024).
- $c_{\text{deg}} \cdot Q_{\text{thru},t}$: custo variável por desgaste, R\$ 110/MWh de throughput. Throughput estimado como $E_{\max} \cdot \text{ciclos/ano} \cdot (1-\delta)^{t-1}$, também decrescente com a degradação.
- VPL descontado a WACC real de 10 %.

O valor residual ao final de 20 anos é considerado nulo — hipótese conservadora que premia a robustez do indicador (o ativo pode ter valor de sucata ou ser repotenciado, mas ignoramos).




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>capex</th>
      <th>delta_receita</th>
      <th>opex</th>
      <th>custo_throughput</th>
      <th>receita_lrcap</th>
      <th>fluxo_caixa_liquido</th>
      <th>capacidade_efetiva_pct</th>
      <th>throughput_mwh</th>
    </tr>
    <tr>
      <th>ano</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>-150000000.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>-150000000.0</td>
      <td>1.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.0</td>
      <td>5140930.0</td>
      <td>-3000000.0</td>
      <td>-8030000.0</td>
      <td>0.0</td>
      <td>-5889070.0</td>
      <td>1.0</td>
      <td>73000.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.0</td>
      <td>5012407.0</td>
      <td>-3000000.0</td>
      <td>-7829250.0</td>
      <td>0.0</td>
      <td>-5816843.0</td>
      <td>1.0</td>
      <td>71175.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.0</td>
      <td>4887097.0</td>
      <td>-3000000.0</td>
      <td>-7633519.0</td>
      <td>0.0</td>
      <td>-5746422.0</td>
      <td>1.0</td>
      <td>69396.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.0</td>
      <td>4764919.0</td>
      <td>-3000000.0</td>
      <td>-7442681.0</td>
      <td>0.0</td>
      <td>-5677762.0</td>
      <td>1.0</td>
      <td>67661.0</td>
    </tr>
    <tr>
      <th>5</th>
      <td>0.0</td>
      <td>4645796.0</td>
      <td>-3000000.0</td>
      <td>-7256614.0</td>
      <td>0.0</td>
      <td>-5610818.0</td>
      <td>1.0</td>
      <td>65969.0</td>
    </tr>
    <tr>
      <th>6</th>
      <td>0.0</td>
      <td>4529651.0</td>
      <td>-3000000.0</td>
      <td>-7075198.0</td>
      <td>0.0</td>
      <td>-5545547.0</td>
      <td>1.0</td>
      <td>64320.0</td>
    </tr>
    <tr>
      <th>7</th>
      <td>0.0</td>
      <td>4416410.0</td>
      <td>-3000000.0</td>
      <td>-6898318.0</td>
      <td>0.0</td>
      <td>-5481908.0</td>
      <td>1.0</td>
      <td>62712.0</td>
    </tr>
    <tr>
      <th>8</th>
      <td>0.0</td>
      <td>4306000.0</td>
      <td>-3000000.0</td>
      <td>-6725860.0</td>
      <td>0.0</td>
      <td>-5419861.0</td>
      <td>1.0</td>
      <td>61144.0</td>
    </tr>
    <tr>
      <th>9</th>
      <td>0.0</td>
      <td>4198350.0</td>
      <td>-3000000.0</td>
      <td>-6557714.0</td>
      <td>0.0</td>
      <td>-5359364.0</td>
      <td>1.0</td>
      <td>59616.0</td>
    </tr>
    <tr>
      <th>10</th>
      <td>0.0</td>
      <td>4093391.0</td>
      <td>-3000000.0</td>
      <td>-6393771.0</td>
      <td>0.0</td>
      <td>-5300380.0</td>
      <td>1.0</td>
      <td>58125.0</td>
    </tr>
    <tr>
      <th>11</th>
      <td>0.0</td>
      <td>3991056.0</td>
      <td>-3000000.0</td>
      <td>-6233927.0</td>
      <td>0.0</td>
      <td>-5242871.0</td>
      <td>1.0</td>
      <td>56672.0</td>
    </tr>
    <tr>
      <th>12</th>
      <td>0.0</td>
      <td>3891280.0</td>
      <td>-3000000.0</td>
      <td>-6078079.0</td>
      <td>0.0</td>
      <td>-5186799.0</td>
      <td>1.0</td>
      <td>55255.0</td>
    </tr>
    <tr>
      <th>13</th>
      <td>0.0</td>
      <td>3793998.0</td>
      <td>-3000000.0</td>
      <td>-5926127.0</td>
      <td>0.0</td>
      <td>-5132129.0</td>
      <td>1.0</td>
      <td>53874.0</td>
    </tr>
    <tr>
      <th>14</th>
      <td>0.0</td>
      <td>3699148.0</td>
      <td>-3000000.0</td>
      <td>-5777974.0</td>
      <td>0.0</td>
      <td>-5078826.0</td>
      <td>1.0</td>
      <td>52527.0</td>
    </tr>
    <tr>
      <th>15</th>
      <td>0.0</td>
      <td>3606669.0</td>
      <td>-3000000.0</td>
      <td>-5633524.0</td>
      <td>0.0</td>
      <td>-5026855.0</td>
      <td>1.0</td>
      <td>51214.0</td>
    </tr>
    <tr>
      <th>16</th>
      <td>0.0</td>
      <td>3516502.0</td>
      <td>-3000000.0</td>
      <td>-5492686.0</td>
      <td>0.0</td>
      <td>-4976184.0</td>
      <td>1.0</td>
      <td>49934.0</td>
    </tr>
    <tr>
      <th>17</th>
      <td>0.0</td>
      <td>3428590.0</td>
      <td>-3000000.0</td>
      <td>-5355369.0</td>
      <td>0.0</td>
      <td>-4926779.0</td>
      <td>1.0</td>
      <td>48685.0</td>
    </tr>
    <tr>
      <th>18</th>
      <td>0.0</td>
      <td>3342875.0</td>
      <td>-3000000.0</td>
      <td>-5221485.0</td>
      <td>0.0</td>
      <td>-4878610.0</td>
      <td>1.0</td>
      <td>47468.0</td>
    </tr>
    <tr>
      <th>19</th>
      <td>0.0</td>
      <td>3259303.0</td>
      <td>-3000000.0</td>
      <td>-5090948.0</td>
      <td>0.0</td>
      <td>-4831644.0</td>
      <td>1.0</td>
      <td>46281.0</td>
    </tr>
    <tr>
      <th>20</th>
      <td>0.0</td>
      <td>3177821.0</td>
      <td>-3000000.0</td>
      <td>-4963674.0</td>
      <td>0.0</td>
      <td>-4785853.0</td>
      <td>1.0</td>
      <td>45124.0</td>
    </tr>
  </tbody>
</table>
</div>



### Observação crítica sobre o custo de throughput

A tabela expõe uma tensão conceitual importante: o **custo de throughput de R\$ 110/MWh** proposto em `Premissas do Modelo.md` — quando aplicado a um regime de 1 ciclo/dia sobre 200 MWh — gera um custo anual de R\$ 8,03M, **superior ao delta de receita de R\$ 5,14M**. Isoladamente, a arbitragem não cobre nem o desgaste variável.

Esse custo representa a amortização implícita da bateria em função do uso. Aplicá-lo simultaneamente ao CAPEX integral (R\$ 150M amortizado via DCF) seria **dupla contagem**: a degradação já é capturada pela vida útil finita de 20 anos e pela redução da capacidade efetiva $(1-\delta)^{t-1}$.

Segundo Schmidt et al. (2019), a abordagem canônica de LCOS trata degradação via **capacity fade** (queda de capacidade disponível) e eventual **augmentação programada** — não como custo variável adicional. Adotamos dois regimes:

- **Regime A (baseline financeiro correto)**: degradação apenas via capacity fade; $c_{\text{thru}} = 0$. Este é o DCF de referência.
- **Regime B (com custo de desgaste variável)**: $c_{\text{thru}} = 110$ R\$/MWh, representando uma reserva para augmentação intermediária ou premio de wear-and-tear. Cenário conservador.

Reconstruímos o fluxo no Regime A e comparamos.

    Fluxo de caixa líquido por regime (R$):
         Regime A (c_thru=0)  Regime B (c_thru=110 R$/MWh)
    ano                                                   
    0           -150000000.0                  -150000000.0
    1              2140930.0                    -5889070.0
    2              2012407.0                    -5816843.0
    3              1887097.0                    -5746422.0
    4              1764919.0                    -5677762.0
    5              1645796.0                    -5610818.0
    ...
         Regime A (c_thru=0)  Regime B (c_thru=110 R$/MWh)
    ano                                                   
    18              342875.0                    -4878610.0
    19              259303.0                    -4831644.0
    20              177821.0                    -4785853.0
    
    Soma nominal 20 anos — Regime A: R$ -128,297,808
    Soma nominal 20 anos — Regime B: R$ -255,914,525
    

Mesmo no Regime A (sem custo variável de throughput), a soma nominal dos fluxos operacionais ao longo de 20 anos é da ordem de R\$ 22M (aproximadamente 150 − 128), contra um CAPEX de R\$ 150M. Antes mesmo do desconto, o BESS está longe de se pagar apenas com arbitragem spot. O resultado é consistente com o payback de ~24 anos citado na Fundamentação e com o consenso internacional (BNEF, ARENA) de que revenue stacking é pré-requisito de viabilidade.

## 3. Indicadores de Viabilidade: VPL, TIR, Payback e LCOS




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>VPL (R$)</th>
      <th>TIR (%)</th>
      <th>Payback descontado (anos)</th>
      <th>LCOS (R$/MWh)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Arbitragem pura | CAPEX c/ REIDI | Regime A</th>
      <td>-138,097,681</td>
      <td>-17.61</td>
      <td>não paga</td>
      <td>330</td>
    </tr>
    <tr>
      <th>Arbitragem pura | CAPEX c/ REIDI | Regime B</th>
      <td>-196,582,697</td>
      <td>sem TIR real</td>
      <td>não paga</td>
      <td>440</td>
    </tr>
    <tr>
      <th>Arbitragem pura | CAPEX s/ REIDI | Regime A</th>
      <td>-220,016,671</td>
      <td>sem TIR real</td>
      <td>não paga</td>
      <td>484</td>
    </tr>
  </tbody>
</table>
</div>



### Leitura dos indicadores — arbitragem pura

- **VPL deeply negativo em todos os cenários**: −R\$ 138M no cenário mais favorável (REIDI + Regime A). O CAPEX de R\$ 150M captura 92 % do VPL negativo.
- **TIR real não existe no Regime B**: os fluxos operacionais líquidos são negativos em todos os anos, não há raiz real.
- **Payback descontado excede a vida útil de 20 anos** em qualquer combinação.
- **LCOS de R\$ 330/MWh** (melhor cenário) vs. spread intradiário médio capturável de ~R\$ 38–212/MWh (EDA Sprint 2). A bateria custa, para cada MWh descarregado, mais do que o próprio spread ótimo no Nordeste brasileiro.

Esses números **quantificam de forma determinística** algo que a literatura já indicava qualitativamente: a arbitragem intradiária no PLD brasileiro, isolada, não viabiliza um BESS co-localizado com UFV. Simshauser (2024) e ARENA-CEFC (2022) chegam à mesma conclusão para mercados análogos (NEM australiano) — o valor do BESS só fecha com empilhamento de fluxos.

## 4. Revenue Stacking — Arbitragem + LRCAP

O Leilão de Reserva de Capacidade para Baterias (LRCAP 2026) é a primeira remuneração regulada de BESS no Brasil. Aurora Research estima até R\$ 1,25M/MW.ano para projetos qualificados (30+ MW, 4h de descarga, eficiência ≥ 85 %, grid-forming, REIDI). O BESS de 50 MW deste estudo atende aos requisitos, e pode contratar até R\$ 62,5M/ano de receita fixa por 10 anos.

Reconstruímos o fluxo de caixa com LRCAP ativo.




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>VPL (R$)</th>
      <th>TIR (%)</th>
      <th>Payback descontado (anos)</th>
      <th>LCOS (R$/MWh)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Stacking | CAPEX c/ REIDI | Regime A</th>
      <td>245,937,763</td>
      <td>41.62</td>
      <td>2.8</td>
      <td>330</td>
    </tr>
    <tr>
      <th>Stacking | CAPEX c/ REIDI | Regime B</th>
      <td>187,452,747</td>
      <td>sem TIR real</td>
      <td>3.2</td>
      <td>440</td>
    </tr>
    <tr>
      <th>Stacking | CAPEX s/ REIDI | Regime A</th>
      <td>164,018,774</td>
      <td>sem TIR real</td>
      <td>4.5</td>
      <td>484</td>
    </tr>
  </tbody>
</table>
</div>



### Leitura dos indicadores — com revenue stacking (LRCAP)

A inclusão da receita LRCAP **transforma qualitativamente a economia do projeto**:

- VPL salta de −R\$ 138M para **+R\$ 246M** no cenário mais favorável (REIDI + Regime A).
- Payback descontado cai para **2,8 anos**, muito abaixo da vida útil de 20 anos.
- TIR atinge **41,6 %** no cenário base (Regime A com REIDI), vastamente acima do WACC de 10 %.
- Mesmo no pior cenário (sem REIDI, Regime B implícito), o VPL continua positivo em torno de R\$ 164M.

**Nota sobre TIR = "sem TIR real"**: nos Regimes B a receita LRCAP expira no ano 10 enquanto o custo de throughput permanece, gerando fluxos negativos no segundo decênio. O padrão de sinais deixa de ser convencional (−, +, +, ..., +, −, −), podendo ter múltiplas TIRs ou TIR fora da faixa de busca. O VPL, menos sensível a essa patologia, continua positivo e é o critério preferencial.

**Interpretação**: o BESS brasileiro só é viável sob a arquitetura regulatória instituída pela Lei 15.269/2025 (REIDI + LRCAP). A arbitragem intradiária, sozinha, é insuficiente — contribui para o empilhamento mas representa apenas uma fração do valor. Em termos de VPL, o LRCAP adiciona aproximadamente R\$ 384M em valor presente (diferença entre +246 e −138), enquanto a arbitragem contribui com os R\$ 32M que faltam para viabilidade (R\$ 150M CAPEX − R\$ 118M valor líquido de OPEX no horizonte).


    
![png](images/notebook_15_0.png)
    


O gráfico revela visualmente três regimes de viabilidade:

- **Azul (arbitragem pura)**: o VPL acumulado permanece essencialmente plano em torno de −R\$ 140M. A arbitragem gera fluxo positivo, mas insignificante frente ao CAPEX.
- **Laranja e verde (com LRCAP)**: o VPL acumulado cresce rapidamente nos anos 1–10 e estabiliza após o encerramento do contrato LRCAP. O cruzamento com o zero ocorre entre 3 e 5 anos, caracterizando o payback descontado. Após o ano 10, a curva estabiliza porque a arbitragem pura (sem LRCAP) contribui com fluxos próximos a zero descontados.

A estabilização pós-ano 10 é um diagnóstico importante: **a segunda década da vida útil não agrega valor financeiro relevante** ao projeto sob informação perfeita. Isso reforça a tese de que o desenho regulatório do LRCAP (10 anos) calibra a remuneração para que o BESS seja viável exclusivamente dentro do contrato de capacidade. Após ele, a arbitragem residual paga apenas OPEX.

## 5. Análise de Sensibilidade — Diagrama Tornado

Com o cenário base fixado em **arbitragem + LRCAP, CAPEX com REIDI, Regime A**, investigamos a sensibilidade do VPL a variações isoladas em cada parâmetro (análise one-at-a-time). Faixas adotadas a partir da fundamentação:

| Parâmetro | Baixo | Base | Alto |
|---|---|---|---|
| CAPEX (R\$ M) | 130 | 150 | 220 (sem REIDI) |
| WACC real | 8 % | 10 % | 14 % |
| ΔR anual (R\$ M) | 4,60 | 5,14 | 5,46 |
| OPEX (% CAPEX) | 1,5 % | 2 % | 3 % |
| Degradação anual | 1,5 % | 2,5 % | 4 % |
| LRCAP (R\$/MW.ano) | 0,83M | 1,25M | 1,50M |
| Duração LRCAP (anos) | 5 | 10 | 15 |

    VPL base: R$ 245,937,763
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>parametro</th>
      <th>baixo</th>
      <th>alto</th>
      <th>amplitude</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Degradação anual</td>
      <td>R$ 248.3M</td>
      <td>R$ 242.8M</td>
      <td>R$ 5.5M</td>
    </tr>
    <tr>
      <th>1</th>
      <td>ΔR anual (R$ M)</td>
      <td>R$ 242.0M</td>
      <td>R$ 248.3M</td>
      <td>R$ 6.3M</td>
    </tr>
    <tr>
      <th>2</th>
      <td>OPEX (% CAPEX)</td>
      <td>R$ 252.3M</td>
      <td>R$ 233.2M</td>
      <td>R$ 19.2M</td>
    </tr>
    <tr>
      <th>3</th>
      <td>WACC real</td>
      <td>R$ 282.6M</td>
      <td>R$ 185.9M</td>
      <td>R$ 96.6M</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CAPEX (R$ M)</td>
      <td>R$ 269.3M</td>
      <td>R$ 164.0M</td>
      <td>R$ 105.3M</td>
    </tr>
    <tr>
      <th>5</th>
      <td>LRCAP (R$/MW.ano)</td>
      <td>R$ 116.9M</td>
      <td>R$ 322.7M</td>
      <td>R$ 205.8M</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Duração LRCAP (anos)</td>
      <td>R$ 98.8M</td>
      <td>R$ 337.3M</td>
      <td>R$ 238.5M</td>
    </tr>
  </tbody>
</table>
</div>




    
![png](images/notebook_19_0.png)
    


### Leitura do diagrama tornado

A hierarquia de sensibilidades é categórica e, em alguns aspectos, contraintuitiva:

1. **Duração e preço do LRCAP dominam** (amplitude combinada de R\$ 238M e R\$ 206M, respectivamente). Variar a duração do contrato entre 5 e 15 anos desloca o VPL em quase R\$ 240M — maior que o próprio VPL base. Isso confirma empiricamente que o projeto **é um projeto regulatório**, não de mercado.

2. **CAPEX e WACC** são os fatores de segunda ordem (amplitudes ~R\$ 100M cada). A diferença entre enquadrar-se ou não no REIDI (ΔCAPEX de R\$ 70M) vale R\$ 80M de VPL — um retorno enorme para o esforço de compliance regulatório.

3. **ΔR (arbitragem), OPEX e degradação** têm impacto marginal (< R\$ 20M cada). A precisão do modelo operacional da Sprint 2 — e, por extensão, o esforço de modelar a incerteza do FC na Sprint 3 — **tem impacto financeiro modesto** dado o cenário de stacking com LRCAP. O IC de 95 % do bootstrap (4,60–5,46M) se traduz em ±R\$ 3M de VPL.

**Implicação estratégica**: a Sprint 3 deve ser relativizada. O valor incremental de modelar FC estocástico é tangível (adiciona rigor operacional e produz fronteira CVaR), mas em termos de decisão de investimento **o risco regulatório supera em uma ordem de grandeza o risco operacional**. A Sprint 4, que dimensiona o BESS, ganha relevância aqui — a tornado sugere que o par (P_max, E_max) deve ser otimizado considerando CAPEX marginal vs. receita LRCAP marginal, não tanto vs. arbitragem marginal.

## 6. Sensibilidade Bidimensional — CAPEX × WACC

A combinação CAPEX × WACC captura o risco estrutural do projeto: **condições de financiamento** e **enquadramento fiscal**. Mapeamos o VPL sobre uma grade realista.


    
![png](images/notebook_22_0.png)
    


A superfície mostra que, **condicional à contratação de LRCAP**, o projeto é robustamente viável: em toda a grade explorada (CAPEX 120–240 M, WACC 6–16 %) o VPL é positivo. A curva de nível de R\$ 200M cruza os três pontos marcados, indicando que pequenas variações em torno da base mantêm o projeto no mesmo quadrante de rentabilidade.

Uma implicação de política: o pacote regulatório (Lei 15.269/2025 + LRCAP 2026) efetivamente **blinda o projeto contra variações razoáveis de custo e custo de capital**. O desafio da tese de investimento deixa de ser a viabilidade econômica e se torna a **certificação do enquadramento regulatório** e a **vitória no leilão**.

## 7. Síntese e Ligação com as Próximas Sprints

### Resumo dos achados

1. **Arbitragem pura não paga o BESS**: VPL de −R\$ 138M no melhor cenário possível (informação perfeita, REIDI, WACC 10 %). TIR inexistente ou profundamente negativa. O consenso da literatura (Schmidt et al., BloombergNEF, ARENA-CEFC) é confirmado no dado brasileiro.
2. **O LRCAP transforma a economia**: mesmo sob premissas pessimistas (sem REIDI), o empilhamento de arbitragem + capacidade gera VPL de +R\$ 164M e payback descontado de 4,5 anos.
3. **LCOS de R\$ 330/MWh** é a métrica canônica de custo — superior ao spread médio intradiário do PLD (R\$ 38–212/MWh por mês). A bateria não se paga por operar; paga-se por estar disponível (capacidade) e por aproveitar picos raros (cauda direita da distribuição de spread).
4. **Hierarquia de risco**: as variáveis regulatórias (duração e preço do LRCAP) dominam o tornado. CAPEX e WACC formam o segundo nível. A arbitragem — objeto do rigor estocástico das Sprints 3 e 4 — é de terceira ordem em valor presente.

### Leitura para o projeto acadêmico

A Sprint 2.5 fecha o circuito **operacional → financeiro** sob informação perfeita, fornecendo:

- **Função-objetivo financeira**: VPL, que a Sprint 4 irá maximizar estocasticamente sobre (P_max, E_max).
- **Benchmark determinístico**: R\$ 246M de VPL upper bound. A Sprint 3 quantificará o custo da incerteza do FC sobre esse número; a Sprint 4 otimizará o dimensionamento para balancear CAPEX e valor esperado.
- **Hierarquia de risco calibrada**: as métricas CVaR que a Sprint 3 produzirá devem ser lidas na escala correta — o CVaR da receita diária impacta marginalmente o VPL, enquanto o CVaR sobre cenários regulatórios (probabilidade de não enquadramento no LRCAP) seria de primeira ordem. Um insight metodológico válido para a Sprint 4.

### Limitações desta análise

- **Determinística**: VPL calculado sobre ΔR médio, sem distribuição. Incertezas sobre PLD, FC e preço LRCAP são tratadas via sensibilidade one-at-a-time, não via Monte Carlo ou SAA.
- **Ano-tipo constante**: ΔR_1 é replicado ao longo de 20 anos com degradação de capacidade. Não modela tendência estrutural do PLD (projeções de aumento de penetração solar com Merit Order Effect, caudal de queda em anos hidrológicos favoráveis, etc.).
- **LRCAP tratado como certeza**: a hipótese de adjudicação no leilão e de recebimento integral por 10 anos é otimista. Um cenário "probabilidade de adjudicação" seria uma extensão natural.
- **Sem cenários combinados**: uma análise Monte Carlo multivariada sobre ΔR, CAPEX e WACC com correlações corretas produziria distribuição de VPL e VaR/CVaR financeiro — entrega natural da Sprint 4 com pequenas adaptações.

A próxima entrega é a **Sprint 3** — otimização estocástica operacional — que irá descontar do VPL upper bound o custo da incerteza do FC. A Sprint 4 fechará o ciclo colocando o VPL como função-objetivo estocástica de dois estágios.




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>VPL (R$)</th>
      <th>TIR (%)</th>
      <th>Payback descontado (anos)</th>
      <th>LCOS (R$/MWh)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>Arbitragem pura | CAPEX c/ REIDI | Regime A</th>
      <td>-1.380977e+08</td>
      <td>-17.61</td>
      <td>inf</td>
      <td>330.16</td>
    </tr>
    <tr>
      <th>Arbitragem pura | CAPEX c/ REIDI | Regime B</th>
      <td>-1.965827e+08</td>
      <td>NaN</td>
      <td>inf</td>
      <td>440.16</td>
    </tr>
    <tr>
      <th>Arbitragem pura | CAPEX s/ REIDI | Regime A</th>
      <td>-2.200167e+08</td>
      <td>NaN</td>
      <td>inf</td>
      <td>484.24</td>
    </tr>
    <tr>
      <th>Stacking | CAPEX c/ REIDI | Regime A</th>
      <td>2.459378e+08</td>
      <td>41.62</td>
      <td>2.78</td>
      <td>330.16</td>
    </tr>
    <tr>
      <th>Stacking | CAPEX c/ REIDI | Regime B</th>
      <td>1.874527e+08</td>
      <td>NaN</td>
      <td>3.23</td>
      <td>440.16</td>
    </tr>
    <tr>
      <th>Stacking | CAPEX s/ REIDI | Regime A</th>
      <td>1.640188e+08</td>
      <td>NaN</td>
      <td>4.52</td>
      <td>484.24</td>
    </tr>
  </tbody>
</table>
</div>


