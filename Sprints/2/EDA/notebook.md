# Analise Exploratoria de Dados — PLD e Fator de Capacidade

Pre-requisito para as Sprints 3 e 4. O objetivo e caracterizar a estrutura estatistica do PLD horario e do fator de capacidade da UFV Conjunto Belmonte (455 MW, submercado Nordeste), com enfase na variavel de incerteza operacional: o **fator de capacidade**.

A Sprint 3 trata o PLD como parametro determinístico (divulgado D-1 pela CCEE) e modela apenas o FC como incerteza. A Sprint 4 estende o horizonte para investimento, onde ambos sao incertos. Esta EDA fundamenta a geracao de cenarios para ambas as etapas.

**Periodo**: jul/2023 a mar/2026 (980 dias, 23.520 observacoes horarias)

## 1. Setup e Carga de Dados

    Periodo: 25/07/2023 a 30/03/2026
    Dias: 980, Observacoes: 23520
    Capacidade instalada: 50 MW
    

## 2. Perfis Intradiarios e Duck Curve

A assimetria intradiaria entre geracao solar e preco de energia e o fundamento economico do BESS. Esta secao quantifica essa assimetria por regime sazonal e visualiza a duck curve resultante.


    
![png](notebook_files/notebook_5_0.png)
    



    
![png](notebook_files/notebook_6_0.png)
    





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
      <th>fc_medio — Chuvoso (dez-abr)</th>
      <th>fc_medio — Seco (mai-ago)</th>
      <th>fc_medio — Transicao (set-nov)</th>
      <th>pld_medio — Chuvoso (dez-abr)</th>
      <th>pld_medio — Seco (mai-ago)</th>
      <th>pld_medio — Transicao (set-nov)</th>
    </tr>
    <tr>
      <th>hora</th>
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
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>143.96</td>
      <td>147.48</td>
      <td>217.93</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>138.14</td>
      <td>143.24</td>
      <td>210.24</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>134.72</td>
      <td>141.29</td>
      <td>207.69</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>129.79</td>
      <td>139.32</td>
      <td>210.05</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>131.55</td>
      <td>140.34</td>
      <td>211.01</td>
    </tr>
    <tr>
      <th>5</th>
      <td>0.01</td>
      <td>0.00</td>
      <td>0.05</td>
      <td>134.25</td>
      <td>142.31</td>
      <td>210.24</td>
    </tr>
    <tr>
      <th>6</th>
      <td>0.24</td>
      <td>0.13</td>
      <td>0.35</td>
      <td>123.48</td>
      <td>139.52</td>
      <td>161.80</td>
    </tr>
    <tr>
      <th>7</th>
      <td>0.47</td>
      <td>0.31</td>
      <td>0.46</td>
      <td>108.27</td>
      <td>111.50</td>
      <td>112.23</td>
    </tr>
    <tr>
      <th>8</th>
      <td>0.57</td>
      <td>0.37</td>
      <td>0.50</td>
      <td>99.94</td>
      <td>91.08</td>
      <td>103.29</td>
    </tr>
    <tr>
      <th>9</th>
      <td>0.63</td>
      <td>0.39</td>
      <td>0.52</td>
      <td>95.96</td>
      <td>86.68</td>
      <td>114.75</td>
    </tr>
    <tr>
      <th>10</th>
      <td>0.65</td>
      <td>0.41</td>
      <td>0.53</td>
      <td>95.63</td>
      <td>89.91</td>
      <td>127.75</td>
    </tr>
    <tr>
      <th>11</th>
      <td>0.67</td>
      <td>0.43</td>
      <td>0.54</td>
      <td>95.07</td>
      <td>94.78</td>
      <td>139.74</td>
    </tr>
    <tr>
      <th>12</th>
      <td>0.67</td>
      <td>0.44</td>
      <td>0.55</td>
      <td>94.26</td>
      <td>89.00</td>
      <td>141.89</td>
    </tr>
    <tr>
      <th>13</th>
      <td>0.66</td>
      <td>0.47</td>
      <td>0.57</td>
      <td>96.43</td>
      <td>105.07</td>
      <td>167.18</td>
    </tr>
    <tr>
      <th>14</th>
      <td>0.62</td>
      <td>0.49</td>
      <td>0.57</td>
      <td>101.76</td>
      <td>117.59</td>
      <td>183.77</td>
    </tr>
    <tr>
      <th>15</th>
      <td>0.54</td>
      <td>0.46</td>
      <td>0.50</td>
      <td>112.95</td>
      <td>132.89</td>
      <td>207.97</td>
    </tr>
    <tr>
      <th>16</th>
      <td>0.34</td>
      <td>0.24</td>
      <td>0.26</td>
      <td>130.16</td>
      <td>152.23</td>
      <td>241.48</td>
    </tr>
    <tr>
      <th>17</th>
      <td>0.06</td>
      <td>0.02</td>
      <td>0.02</td>
      <td>147.40</td>
      <td>165.59</td>
      <td>258.23</td>
    </tr>
    <tr>
      <th>18</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>162.92</td>
      <td>187.14</td>
      <td>271.33</td>
    </tr>
    <tr>
      <th>19</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>172.66</td>
      <td>164.14</td>
      <td>269.81</td>
    </tr>
    <tr>
      <th>20</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>163.92</td>
      <td>158.30</td>
      <td>251.90</td>
    </tr>
    <tr>
      <th>21</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>162.26</td>
      <td>156.06</td>
      <td>252.16</td>
    </tr>
    <tr>
      <th>22</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>149.77</td>
      <td>153.02</td>
      <td>243.38</td>
    </tr>
    <tr>
      <th>23</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>139.94</td>
      <td>149.47</td>
      <td>228.62</td>
    </tr>
  </tbody>
</table>
</div>




    
![png](notebook_files/notebook_8_0.png)
    


### Interpretacao — Perfis e Duck Curve

Os perfis intradiarios confirmam a relacao inversa entre geracao solar e PLD que fundamenta o valor economico do BESS.

O **PLD** apresenta depressao nas horas solares (8h-15h) em todos os regimes, com recuperacao na ponta noturna (17h-20h). O regime de transicao (set-nov) exibe os niveis mais altos em todas as horas — media de R$ 198/MWh contra R$ 128/MWh no chuvoso — e o maior diferencial diurno-noturno: o PLD salta de ~R$ 103/MWh as 8h para ~R$ 271/MWh as 18h, um spread de ~R$ 170/MWh. No chuvoso, esse spread nao ultrapassa R$ 70/MWh.

O **fator de capacidade** atinge maximo no chuvoso (FC medio de 0,67 as 12h), quando a irradiancia no semiarido pernambucano e maxima. A transicao e o seco apresentam FC mais moderados (pico ~0,57 e ~0,49, respectivamente), com rampas matutinas e vespertinas mais abruptas.

A **duck curve** sintetiza essa assimetria. A area entre as barras de PLD e a curva de receita marginal (PLD x FC) representa a energia vendida a precos abaixo do que o BESS poderia capturar por deslocamento temporal. Na transicao, essa area e visivelmente a maior: o PLD na ponta atinge ~R$ 270/MWh enquanto a receita marginal solar nao ultrapassa ~R$ 120/MWh no pico. O BESS captura exatamente essa diferenca — carrega durante o vale solar e descarrega na ponta.

## 3. Fator de Capacidade — Variavel de Incerteza Operacional

O fator de capacidade e a unica variavel estocastica no modelo operacional (Sprint 3). O PLD e divulgado D-1 pela CCEE; o FC, determinado por irradiancia e curtailment, so e conhecido apos a realizacao. Esta secao caracteriza sua distribuicao, autocorrelacao, variabilidade e estacionaridade — diagnosticos que definem como gerar cenarios realistas.

### 3.1 Distribuicoes do FC por hora e regime


    
![png](notebook_files/notebook_12_0.png)
    



    
![png](notebook_files/notebook_13_0.png)
    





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
      <th>Media</th>
      <th>Desvio Padrao</th>
      <th>Mediana</th>
      <th>P10</th>
      <th>P90</th>
    </tr>
    <tr>
      <th>hora</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>6</th>
      <td>0.237</td>
      <td>0.193</td>
      <td>0.199</td>
      <td>0.027</td>
      <td>0.516</td>
    </tr>
    <tr>
      <th>7</th>
      <td>0.419</td>
      <td>0.275</td>
      <td>0.384</td>
      <td>0.073</td>
      <td>0.803</td>
    </tr>
    <tr>
      <th>8</th>
      <td>0.491</td>
      <td>0.281</td>
      <td>0.502</td>
      <td>0.102</td>
      <td>0.859</td>
    </tr>
    <tr>
      <th>9</th>
      <td>0.530</td>
      <td>0.282</td>
      <td>0.569</td>
      <td>0.117</td>
      <td>0.891</td>
    </tr>
    <tr>
      <th>10</th>
      <td>0.548</td>
      <td>0.279</td>
      <td>0.589</td>
      <td>0.139</td>
      <td>0.901</td>
    </tr>
    <tr>
      <th>11</th>
      <td>0.563</td>
      <td>0.270</td>
      <td>0.606</td>
      <td>0.163</td>
      <td>0.885</td>
    </tr>
    <tr>
      <th>12</th>
      <td>0.569</td>
      <td>0.264</td>
      <td>0.611</td>
      <td>0.187</td>
      <td>0.889</td>
    </tr>
    <tr>
      <th>13</th>
      <td>0.579</td>
      <td>0.256</td>
      <td>0.619</td>
      <td>0.203</td>
      <td>0.883</td>
    </tr>
    <tr>
      <th>14</th>
      <td>0.571</td>
      <td>0.251</td>
      <td>0.617</td>
      <td>0.196</td>
      <td>0.873</td>
    </tr>
    <tr>
      <th>15</th>
      <td>0.505</td>
      <td>0.244</td>
      <td>0.534</td>
      <td>0.154</td>
      <td>0.799</td>
    </tr>
    <tr>
      <th>16</th>
      <td>0.287</td>
      <td>0.172</td>
      <td>0.296</td>
      <td>0.062</td>
      <td>0.507</td>
    </tr>
    <tr>
      <th>17</th>
      <td>0.033</td>
      <td>0.041</td>
      <td>0.020</td>
      <td>0.004</td>
      <td>0.086</td>
    </tr>
    <tr>
      <th>18</th>
      <td>0.001</td>
      <td>0.011</td>
      <td>0.000</td>
      <td>0.000</td>
      <td>0.000</td>
    </tr>
  </tbody>
</table>
</div>



### Interpretacao — Distribuicoes do FC

O box plot revela dispersao substancial do FC em todas as horas solares. No pico (10h-14h), a mediana oscila entre 0,59 e 0,62, mas o intervalo interquartil se estende de ~0,35 a ~0,78. Whiskers atingem 1,0 em varias horas (dias de irradiancia excepcional ou dados de capacidade calibrados) e o limite inferior toca zero mesmo em horas de pico — indicando dias com cobertura de nuvens completa ou curtailment total.

As KDEs por regime e hora mostram que a distribuicao do FC nao e homogenea entre regimes:

- No **chuvoso**, as KDEs sao mais concentradas no intervalo alto (0,5-0,8) para horas 10-12, com moda acima de 0,60. A irradiancia e mais consistente nesse periodo.
- No **seco**, a distribuicao se desloca para a esquerda e se achata, com massa significativa abaixo de 0,3 para todas as horas. A menor inclinacao solar e o curtailment mais frequente reduzem o FC sistematicamente.
- Na **transicao**, a distribuicao e a mais dispersa — quase uniforme entre 0,1 e 0,8 na hora 10, sem moda dominante. Essa heterogeneidade reflete a variabilidade climatica do periodo e produz a maior incerteza operacional.

A tabela de estatisticas confirma: o desvio padrao do FC nas horas 8-14 e de 0,25-0,28 (CV de ~0,45-0,50), uma dispersao consideravel em torno da media. O intervalo P10-P90 tipico no pico solar e de 0,14-0,89 — quase a faixa completa de variacao possivel.

### 3.2 Variabilidade do perfil solar diario

Dentro de um mesmo mes, quanto o perfil de 24h de FC varia de dia para dia? Essa dispersao e exatamente a incerteza que o operador enfrenta na Sprint 3: ele conhece o PLD, mas nao sabe qual sera o perfil solar do dia.


    
![png](notebook_files/notebook_17_0.png)
    



    
![png](notebook_files/notebook_18_0.png)
    


### Interpretacao — Variabilidade do perfil solar

O ribbon plot quantifica a incerteza que o operador do BESS enfrenta na Sprint 3. No **chuvoso**, a banda (media +/- 1 desvio padrao) e a mais estreita dos tres regimes: o perfil solar e relativamente previsivel. No **seco** e na **transicao**, a banda se alarga consideravelmente — a borda superior ultrapassa 0,80 no pico, indicando dias em que o FC real pode divergir muito da media.

O grafico de coeficiente de variacao (CV) refina esse diagnostico. O **seco** apresenta CV sistematicamente superior aos demais regimes em todas as horas (CV de 0,55 a 0,80), refletindo a combinacao de menor irradiancia media e maior frequencia de curtailment. O **chuvoso** e o menos variavel (CV de 0,30 a 0,60), beneficiado pela irradiancia mais consistente do semiarido entre dezembro e abril. A **transicao** ocupa posicao intermediaria (CV de 0,45 a 0,60).

Em todos os regimes, a variabilidade relativa e maior nas horas de rampa matutina (7h, CV ~0,60-0,80) do que no pico solar (12h-13h, CV ~0,30-0,65). A rampa vespertina (16h) tambem eleva o CV para ~0,55-0,60. Essas sao as horas em que a incerteza sobre a geracao e mais critica para a decisao de carga/descarga do BESS.

Para a Sprint 3, a implicacao e clara: cenarios de FC devem ser estratificados por regime, pois a variabilidade nao e uniforme ao longo do ano. Um modelo que amostra perfis solares sem considerar a sazonalidade subestimaria a incerteza no seco e superestimaria no chuvoso.

### 3.3 Autocorrelacao do FC

A autocorrelacao do FC entre dias determina se a geracao solar de hoje informa a de amanha. Isso define se cenarios na Sprint 3 podem ser dias independentes (baixa autocorrelacao) ou exigem blocos contiguos (alta autocorrelacao).


    
![png](notebook_files/notebook_21_0.png)
    



    
![png](notebook_files/notebook_22_0.png)
    


### Interpretacao — Autocorrelacao do FC

**FC horario**: a ACF exibe padrao ciclico de 24 horas nitido, com picos de autocorrelacao nos lags 24, 48 e 72 (~0,75-0,85) e vales nos lags 12, 36 e 60 (~-0,50). Esse ciclo reflete a alternancia deterministica dia/noite — a informacao de que "agora e dia" persiste por definicao. A PACF concentra a informacao nos primeiros lags (lag 1 ~0,95) e no lag 12 (~-0,45), consistente com sazonalidade diaria.

**FC medio diario**: este e o diagnostico critico para a geracao de cenarios. A ACF no lag 1 e de ~0,62 e decai para ~0,15 no lag 60. A PACF concentra-se quase exclusivamente no lag 1 (~0,62), com lags subsequentes proximos de zero — padrao tipico de um processo AR(1).

A comparacao com o PLD e reveladora: a autocorrelacao inter-diaria do PLD e ~0,85 (lag 1), muito superior a do FC (~0,62). Isso significa que **o FC entre dias consecutivos e menos persistente que o PLD**. Na pratica, saber o FC de hoje informa parcialmente o de amanha, mas com ruido significativo. A implicacao para a Sprint 3 e favoravel: a reamostragem de dias isolados (com estratificacao mensal) distorce menos a estrutura temporal do FC do que faria com o PLD. Blocos contiguos nao sao estritamente necessarios para o FC, diferentemente do PLD na Sprint 4.

### 3.4 Estacionaridade do FC


    
![png](notebook_files/notebook_25_0.png)
    


    === Teste ADF (H0: raiz unitaria / nao estacionario) ===
    Estatistica ADF: -4.1207
    p-valor: 0.000895
    Lags utilizados: 21
      Valor critico (1%): -3.4372
      Valor critico (5%): -2.8646
      Valor critico (10%): -2.5684
    
    === Teste KPSS (H0: estacionario) ===
    Estatistica KPSS: 0.6066
    p-valor: 0.0220
      Valor critico (10%): 0.3470
      Valor critico (5%): 0.4630
      Valor critico (2.5%): 0.5740
      Valor critico (1%): 0.7390
    

### Interpretacao — Estacionaridade do FC

Os testes ADF e KPSS produzem resultado aparentemente conflitante. O ADF rejeita a hipotese de raiz unitaria (estatistica = -4,12; p = 0,0009), indicando estacionaridade. O KPSS rejeita a hipotese de estacionaridade (estatistica = 0,607; p = 0,022), sugerindo o contrario. A rejeicao do KPSS, porem, ocorre a 5% mas nao a 1% (valor critico 1% = 0,739) — um caso borderline.

O grafico temporal esclarece: o FC medio diario oscila com padrao sazonal claro (picos no chuvoso ~0,30, vales no seco ~0,15-0,18), mas sem tendencia de longo prazo. A media movel de 30 dias confirma reversao a media dentro de cada ciclo anual. O KPSS reage a variacao sazonal como se fosse nao estacionaridade, mas nao ha raiz unitaria — o processo e estacionario com componente sazonal.

Para a Sprint 3, o diagnostico e positivo: a reamostragem de perfis de FC com estratificacao mensal e valida. A sazonalidade e capturada pela estratificacao, e a ausencia de raiz unitaria garante que nao ha deriva temporal que invalide o uso do historico completo.

## 4. PLD — Parametro Deterministico (Sprint 3) / Incerteza de Longo Prazo (Sprint 4)

O PLD horario e divulgado D-1 pela CCEE com base no modelo DESSEM. No horizonte operacional (Sprint 3), o operador do BESS conhece o vetor PLD(t) antes de decidir o despacho. No horizonte de investimento (Sprint 4), o PLD futuro e incerto. Esta secao caracteriza sua estrutura estatistica de forma condensada — as propriedades relevantes para a Sprint 4.


    
![png](notebook_files/notebook_29_0.png)
    



    
![png](notebook_files/notebook_30_0.png)
    


    === PLD medio diario — Teste ADF (H0: raiz unitaria) ===
    Estatistica ADF: -2.7801
    p-valor: 0.061174
    
    === PLD medio diario — Teste KPSS (H0: estacionario) ===
    Estatistica KPSS: 2.2831
    p-valor: 0.0100
    
    === PLD em primeira diferenca — Teste ADF ===
    Estatistica ADF: -5.8567
    p-valor: 0.000000
    

    C:\Users\rodri\AppData\Local\Temp\ipykernel_48024\1084085604.py:9: InterpolationWarning: The test statistic is outside of the range of p-values available in the
    look-up table. The actual p-value is smaller than the p-value returned.
    
      resultado_kpss_pld = kpss(pld_medio_diario.dropna(), regression="c", nlags="auto")
    

### Interpretacao — PLD

As KDEs confirmam a bimodalidade do PLD: uma moda concentrada no piso regulatorio (~R$ 60-70/MWh) e outra secundaria no patamar termico, cuja posicao varia por hora e regime. Na hora 18 (ponta noturna), a distribuicao da transicao se espalha ate R$ 700+/MWh, enquanto na hora 10 (pico solar) todos os regimes se concentram abaixo de R$ 200/MWh. Essa heterogeneidade hora-a-hora justifica a preservacao de perfis intradiarios completos nos cenarios da Sprint 4.

A ACF do PLD horario permanece acima de 0,50 ate o lag 72, com ciclo diario visivel. A ACF diaria decai lentamente, mantendo-se acima de 0,25 ate o lag 60 — memoria longa tipica de processos nao estacionarios. Os testes confirmam: o PLD nao e estacionario em nivel (ADF p = 0,061; KPSS p < 0,01) mas e estacionario em primeira diferenca (ADF p < 10^-6). A serie e I(1) — integrada de ordem 1.

O contraste com o FC e marcante. Enquanto o FC e estacionario (com sazonalidade) e tem autocorrelacao moderada entre dias (r ~0,62), o PLD apresenta memoria longa (r ~0,85), nao estacionaridade e saltos abruptos vinculados ao ciclo hidrologico. Essa diferenca estrutural justifica a separacao em dois horizontes: na Sprint 3 (operacional, PLD conhecido D-1), a incerteza residual do FC e moderada e tratavel por reamostragem simples. Na Sprint 4 (investimento, PLD incerto), a persistencia e nao estacionaridade do PLD exigem blocos de dias contiguos e estratificacao rigorosa.

## 5. Correlacao PLD x Fator de Capacidade

Na Sprint 3, o PLD e dado — a correlacao PLD-FC nao afeta a geracao de cenarios (cenarios sao apenas perfis de FC). Na Sprint 4, ambos sao incertos e a correlacao determina se podem ser amostrados independentemente ou devem vir do mesmo dia historico.


    
![png](notebook_files/notebook_34_0.png)
    


    c:\ProgramData\anaconda3\Lib\site-packages\numpy\lib\function_base.py:2897: RuntimeWarning: invalid value encountered in divide
      c /= stddev[:, None]
    c:\ProgramData\anaconda3\Lib\site-packages\numpy\lib\function_base.py:2898: RuntimeWarning: invalid value encountered in divide
      c /= stddev[None, :]
    


    
![png](notebook_files/notebook_35_1.png)
    


### Interpretacao — Correlacao PLD x FC

O grafico de barras revela um padrao contraintuitivo: a correlacao PLD-FC e **positiva** durante as horas solares (5h-16h, pico de r = 0,19 as 9h-13h) e **negativa** a noite (0h-4h e 17h-23h, pico de r = -0,13 as 0h-1h). A expectativa inicial de correlacao negativa nas horas solares (mais geracao solar deprimiria o PLD) nao se confirma na media: o efeito sazonal domina. Meses secos e de transicao combinam irradiancia moderada-alta com PLD elevado (reservatorios baixos), produzindo correlacao positiva na margem.

O heatmap mes-hora detalha essa dinamica. As correlacoes positivas mais fortes surgem em agosto-outubro nas horas 10-17 (r = 0,50 a 0,70), periodo de transicao em que PLD elevado e boa irradiancia coexistem. Janeiro-abril apresenta correlacoes fracas e de sinal instavel — o PLD proximo ao piso (baixa variancia) limita a correlacao. As celulas azuis (correlacao negativa) concentram-se nas horas 18-20 de agosto-outubro, onde o fim da geracao solar coincide com ponta de demanda e PLD maximo.

A implicacao pratica difere entre sprints. Na **Sprint 3** (PLD conhecido), a correlacao PLD-FC e irrelevante para a geracao de cenarios — o PLD ja e parametro fixo. Na **Sprint 4** (PLD incerto), a correlacao exige que cenarios preservem pares (PLD, FC) do mesmo dia. Sortear PLD e FC independentemente quebraria a correlacao sazonal positiva nas horas solares e produziria combinacoes de alta irradiancia com PLD baixo que nao existem no historico do periodo seco/transicao.

## 6. Sazonalidade e Valor do BESS

Conexao entre a estrutura sazonal dos dados e o valor do BESS calculado na Sprint 2 (informacao perfeita). A concentracao de valor em determinados meses e regimes orienta a estratificacao da amostragem nas Sprints 3 e 4.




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
      <th>dias</th>
      <th>pld_medio</th>
      <th>fc_medio</th>
      <th>spread_medio</th>
      <th>delta_medio</th>
      <th>delta_total</th>
      <th>dias_positivos</th>
      <th>fracao_dias_positivos</th>
      <th>fracao_valor_total</th>
    </tr>
    <tr>
      <th>regime</th>
      <th></th>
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
      <th>Chuvoso (dez-abr)</th>
      <td>423</td>
      <td>127.7</td>
      <td>0.3</td>
      <td>89.1</td>
      <td>10636.4</td>
      <td>4.499195e+06</td>
      <td>145</td>
      <td>34.3</td>
      <td>31.8</td>
    </tr>
    <tr>
      <th>Seco (mai-ago)</th>
      <td>284</td>
      <td>133.2</td>
      <td>0.2</td>
      <td>109.3</td>
      <td>12029.5</td>
      <td>3.416388e+06</td>
      <td>168</td>
      <td>59.2</td>
      <td>24.2</td>
    </tr>
    <tr>
      <th>Transicao (set-nov)</th>
      <td>273</td>
      <td>197.7</td>
      <td>0.2</td>
      <td>184.2</td>
      <td>22784.2</td>
      <td>6.220080e+06</td>
      <td>178</td>
      <td>65.2</td>
      <td>44.0</td>
    </tr>
  </tbody>
</table>
</div>




    
![png](notebook_files/notebook_39_0.png)
    



    
![png](notebook_files/notebook_40_0.png)
    


### Interpretacao — Sazonalidade e Valor do BESS

A tabela por regime quantifica a concentracao do valor do BESS. O regime de **transicao** (set-nov) gera 44,0% do valor total de arbitragem com apenas 28% dos dias do calendario (273 de 980). O delta medio diario na transicao (R$ 22.784) e mais que o dobro do chuvoso (R$ 10.636). A fracao de dias com delta positivo tambem e a mais alta: 65,2% contra 34,3% no chuvoso. A combinacao de PLD medio elevado (R$ 197,7/MWh), spread medio amplo (R$ 184,2/MWh) e FC moderado-alto cria as condicoes ideais para arbitragem.

O regime **seco** (mai-ago) contribui com 24,2% do valor, com 59,2% de dias positivos. O **chuvoso** (dez-abr) responde por 31,8% do valor total, mas com apenas 34,3% de dias ativos — a maioria dos 423 dias chuvosos tem spread nulo ou quase nulo, sem oportunidade de arbitragem.

O scatter spread vs. delta confirma a relacao quase deterministica entre spread intradiario do PLD e valor do BESS: Pearson = 0,918, Spearman = 0,968. O spread e o preditor mais forte da receita diaria de arbitragem. Os pontos vermelhos (transicao) concentram-se no quadrante de spreads medios a altos (100-400 R$/MWh), enquanto o chuvoso apresenta outliers extremos (spreads > 800 R$/MWh, eventos hidrologicos atipicos).

O heatmap ano x mes revela dois padroes. Primeiro, a concentracao set-out (R$ 37-40k/dia em 2024 e 2025) e robusta entre anos. Segundo, 2025 apresenta valores elevados tambem em jun-ago (R$ 23-40k/dia), sugerindo antecipacao do estresse hidrologico. Marco de 2026 registra o maior delta medio do historico (R$ 70.343/dia), provavelmente associado a um evento extremo de PLD.

A estratificacao mensal na geracao de cenarios e, portanto, obrigatoria. Uma amostragem uniforme diluiria os dias de transicao e subestimaria tanto a media quanto a cauda direita do valor do BESS.

## 7. Sintese — Implicacoes para Sprints 3 e 4

A tabela abaixo consolida os diagnosticos desta EDA e suas implicacoes para a geracao de cenarios, distinguindo o papel de cada variavel conforme o horizonte.

| Analise | Diagnostico | Sprint 3 (operacional, FC incerto) | Sprint 4 (investimento, PLD+FC incertos) |
|---|---|---|---|
| Perfis intradiarios | PLD cai ~R$ 70-170/MWh durante pico solar; assimetria maxima na transicao | Confirma fundamento economico do BESS | Idem |
| Duck curve | Diferencial PLD ponta vs. solar: ~R$ 70 (chuvoso) a ~R$ 170 (transicao) | Cenarios de FC devem preservar a forma do perfil solar por regime | Cenarios devem preservar tanto perfil solar quanto curva de PLD |
| FC — distribuicoes | FC no pico solar: mediana 0,59-0,62, desvio padrao 0,25-0,28; transicao e o regime mais disperso | Estratificacao por mes/regime obrigatoria para capturar heterogeneidade | N/A (FC vem junto com PLD no mesmo dia) |
| FC — variabilidade | CV de 0,4-0,5 no pico solar; horas de rampa (7h, 16h) com CV de 0,6-0,8; seco mais variavel | Incerteza maior na rampa — horas criticas para decisao de carga/descarga | N/A |
| FC — autocorrelacao | ACF diaria: lag 1 ~0,62, decaimento para ~0,15 no lag 60; PACF tipo AR(1) | Dias isolados (com estratificacao mensal) sao aceitaveis — autocorrelacao moderada | N/A |
| FC — estacionaridade | ADF rejeita raiz unitaria (p = 0,0009); KPSS borderline (p = 0,022); sazonalidade sem tendencia | Reamostragem do historico completo e valida com estratificacao mensal | N/A |
| PLD — distribuicoes | Bimodais (piso + patamar termico); caudas ate R$ 700+/MWh na ponta noturna | PLD e parametro fixo (D-1) — nao afeta geracao de cenarios | Reamostragem de dias inteiros preserva marginais por hora |
| PLD — autocorrelacao | ACF diaria: lag 1 ~0,85; significativa ate lag 60; decaimento lento (memoria longa) | N/A (PLD conhecido D-1) | Blocos de 5-7 dias contiguos necessarios para preservar persistencia |
| PLD — estacionaridade | Nao estacionario em nivel (ADF p = 0,061; KPSS p < 0,01); I(1) em primeira diferenca | N/A | Estratificacao por regime obrigatoria |
| Correlacao PLD x FC | Positiva horas solares (r ate 0,19); forte ago-out (r ate 0,70); negativa noturna | N/A (PLD e dado) | Pares (PLD, FC) devem vir do mesmo dia historico |
| Sazonalidade | Transicao gera 44% do valor com 28% dos dias; spread r = 0,97 (Spearman) com delta; set-out robusto entre anos | Estratificacao mensal obrigatoria | Idem |

### Recomendacoes para geracao de cenarios

**Sprint 3 (FC como unica incerteza)**:
1. Cenarios = perfis de FC de 24h, amostrados do historico com estratificacao mensal.
2. Dias isolados sao aceitaveis — a autocorrelacao inter-diaria do FC (~0,62) e moderada e a PACF tipo AR(1) indica que blocos contiguos nao sao necessarios.
3. PLD entra como parametro fixo (vetor de 24h do dia em questao, conhecido D-1).
4. A estratificacao por mes/regime e obrigatoria para preservar a heterogeneidade sazonal do FC.

**Sprint 4 (PLD e FC incertos)**:
1. Cenarios = dias historicos completos (PLD + FC como par), amostrados com estratificacao mensal.
2. Dias inteiros como unidade atomica — preserva autocorrelacao intradiaria, marginais por hora e correlacao cruzada PLD-FC.
3. Blocos de dias contiguos para capturar persistencia inter-diaria do PLD (ACF ~0,85 no lag 1).
4. Estratificacao mensal obrigatoria — respeita nao estacionaridade do PLD e concentracao de valor na transicao.

# Analise Exploratoria de Dados — PLD e Fator de Capacidade

Pre-requisito para as Sprints 3 e 4. O objetivo e caracterizar a estrutura estatistica do PLD horario e do fator de capacidade da UFV Conjunto Belmonte (455 MW, submercado Nordeste), com enfase na variavel de incerteza operacional: o **fator de capacidade**.

A Sprint 3 trata o PLD como parametro determinístico (divulgado D-1 pela CCEE) e modela apenas o FC como incerteza. A Sprint 4 estende o horizonte para investimento, onde ambos sao incertos. Esta EDA fundamenta a geracao de cenarios para ambas as etapas.

**Periodo**: jul/2023 a mar/2026 (980 dias, 23.520 observacoes horarias)

## 1. Setup e Carga de Dados

    Periodo: 25/07/2023 a 30/03/2026
    Dias: 980, Observacoes: 23520
    Capacidade instalada: 50 MW
    

## 2. Perfis Intradiarios e Duck Curve

A assimetria intradiaria entre geracao solar e preco de energia e o fundamento economico do BESS. Esta secao quantifica essa assimetria por regime sazonal e visualiza a duck curve resultante.


    
![png](notebook_files/notebook_48_0.png)
    



    
![png](notebook_files/notebook_49_0.png)
    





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
      <th>fc_medio — Chuvoso (dez-abr)</th>
      <th>fc_medio — Seco (mai-ago)</th>
      <th>fc_medio — Transicao (set-nov)</th>
      <th>pld_medio — Chuvoso (dez-abr)</th>
      <th>pld_medio — Seco (mai-ago)</th>
      <th>pld_medio — Transicao (set-nov)</th>
    </tr>
    <tr>
      <th>hora</th>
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
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>143.96</td>
      <td>147.48</td>
      <td>217.93</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>138.14</td>
      <td>143.24</td>
      <td>210.24</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>134.72</td>
      <td>141.29</td>
      <td>207.69</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>129.79</td>
      <td>139.32</td>
      <td>210.05</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>131.55</td>
      <td>140.34</td>
      <td>211.01</td>
    </tr>
    <tr>
      <th>5</th>
      <td>0.01</td>
      <td>0.00</td>
      <td>0.05</td>
      <td>134.25</td>
      <td>142.31</td>
      <td>210.24</td>
    </tr>
    <tr>
      <th>6</th>
      <td>0.24</td>
      <td>0.13</td>
      <td>0.35</td>
      <td>123.48</td>
      <td>139.52</td>
      <td>161.80</td>
    </tr>
    <tr>
      <th>7</th>
      <td>0.47</td>
      <td>0.31</td>
      <td>0.46</td>
      <td>108.27</td>
      <td>111.50</td>
      <td>112.23</td>
    </tr>
    <tr>
      <th>8</th>
      <td>0.57</td>
      <td>0.37</td>
      <td>0.50</td>
      <td>99.94</td>
      <td>91.08</td>
      <td>103.29</td>
    </tr>
    <tr>
      <th>9</th>
      <td>0.63</td>
      <td>0.39</td>
      <td>0.52</td>
      <td>95.96</td>
      <td>86.68</td>
      <td>114.75</td>
    </tr>
    <tr>
      <th>10</th>
      <td>0.65</td>
      <td>0.41</td>
      <td>0.53</td>
      <td>95.63</td>
      <td>89.91</td>
      <td>127.75</td>
    </tr>
    <tr>
      <th>11</th>
      <td>0.67</td>
      <td>0.43</td>
      <td>0.54</td>
      <td>95.07</td>
      <td>94.78</td>
      <td>139.74</td>
    </tr>
    <tr>
      <th>12</th>
      <td>0.67</td>
      <td>0.44</td>
      <td>0.55</td>
      <td>94.26</td>
      <td>89.00</td>
      <td>141.89</td>
    </tr>
    <tr>
      <th>13</th>
      <td>0.66</td>
      <td>0.47</td>
      <td>0.57</td>
      <td>96.43</td>
      <td>105.07</td>
      <td>167.18</td>
    </tr>
    <tr>
      <th>14</th>
      <td>0.62</td>
      <td>0.49</td>
      <td>0.57</td>
      <td>101.76</td>
      <td>117.59</td>
      <td>183.77</td>
    </tr>
    <tr>
      <th>15</th>
      <td>0.54</td>
      <td>0.46</td>
      <td>0.50</td>
      <td>112.95</td>
      <td>132.89</td>
      <td>207.97</td>
    </tr>
    <tr>
      <th>16</th>
      <td>0.34</td>
      <td>0.24</td>
      <td>0.26</td>
      <td>130.16</td>
      <td>152.23</td>
      <td>241.48</td>
    </tr>
    <tr>
      <th>17</th>
      <td>0.06</td>
      <td>0.02</td>
      <td>0.02</td>
      <td>147.40</td>
      <td>165.59</td>
      <td>258.23</td>
    </tr>
    <tr>
      <th>18</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>162.92</td>
      <td>187.14</td>
      <td>271.33</td>
    </tr>
    <tr>
      <th>19</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>172.66</td>
      <td>164.14</td>
      <td>269.81</td>
    </tr>
    <tr>
      <th>20</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>163.92</td>
      <td>158.30</td>
      <td>251.90</td>
    </tr>
    <tr>
      <th>21</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>162.26</td>
      <td>156.06</td>
      <td>252.16</td>
    </tr>
    <tr>
      <th>22</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>149.77</td>
      <td>153.02</td>
      <td>243.38</td>
    </tr>
    <tr>
      <th>23</th>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>139.94</td>
      <td>149.47</td>
      <td>228.62</td>
    </tr>
  </tbody>
</table>
</div>




    
![png](notebook_files/notebook_51_0.png)
    


### Interpretacao — Perfis e Duck Curve

Os perfis intradiarios confirmam a relacao inversa entre geracao solar e PLD que fundamenta o valor economico do BESS.

O **PLD** apresenta depressao nas horas solares (8h-15h) em todos os regimes, com recuperacao na ponta noturna (17h-20h). O regime de transicao (set-nov) exibe os niveis mais altos em todas as horas — media de R$ 198/MWh contra R$ 128/MWh no chuvoso — e o maior diferencial diurno-noturno: o PLD salta de ~R$ 103/MWh as 8h para ~R$ 271/MWh as 18h, um spread de ~R$ 170/MWh. No chuvoso, esse spread nao ultrapassa R$ 70/MWh.

O **fator de capacidade** atinge maximo no chuvoso (FC medio de 0,67 as 12h), quando a irradiancia no semiarido pernambucano e maxima. A transicao e o seco apresentam FC mais moderados (pico ~0,57 e ~0,49, respectivamente), com rampas matutinas e vespertinas mais abruptas.

A **duck curve** sintetiza essa assimetria. A area entre as barras de PLD e a curva de receita marginal (PLD x FC) representa a energia vendida a precos abaixo do que o BESS poderia capturar por deslocamento temporal. Na transicao, essa area e visivelmente a maior: o PLD na ponta atinge ~R$ 270/MWh enquanto a receita marginal solar nao ultrapassa ~R$ 120/MWh no pico. O BESS captura exatamente essa diferenca — carrega durante o vale solar e descarrega na ponta.

## 3. Fator de Capacidade — Variavel de Incerteza Operacional

O fator de capacidade e a unica variavel estocastica no modelo operacional (Sprint 3). O PLD e divulgado D-1 pela CCEE; o FC, determinado por irradiancia e curtailment, so e conhecido apos a realizacao. Esta secao caracteriza sua distribuicao, autocorrelacao, variabilidade e estacionaridade — diagnosticos que definem como gerar cenarios realistas.

### 3.1 Distribuicoes do FC por hora e regime


    
![png](notebook_files/notebook_55_0.png)
    



    
![png](notebook_files/notebook_56_0.png)
    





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
      <th>Media</th>
      <th>Desvio Padrao</th>
      <th>Mediana</th>
      <th>P10</th>
      <th>P90</th>
    </tr>
    <tr>
      <th>hora</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>6</th>
      <td>0.237</td>
      <td>0.193</td>
      <td>0.199</td>
      <td>0.027</td>
      <td>0.516</td>
    </tr>
    <tr>
      <th>7</th>
      <td>0.419</td>
      <td>0.275</td>
      <td>0.384</td>
      <td>0.073</td>
      <td>0.803</td>
    </tr>
    <tr>
      <th>8</th>
      <td>0.491</td>
      <td>0.281</td>
      <td>0.502</td>
      <td>0.102</td>
      <td>0.859</td>
    </tr>
    <tr>
      <th>9</th>
      <td>0.530</td>
      <td>0.282</td>
      <td>0.569</td>
      <td>0.117</td>
      <td>0.891</td>
    </tr>
    <tr>
      <th>10</th>
      <td>0.548</td>
      <td>0.279</td>
      <td>0.589</td>
      <td>0.139</td>
      <td>0.901</td>
    </tr>
    <tr>
      <th>11</th>
      <td>0.563</td>
      <td>0.270</td>
      <td>0.606</td>
      <td>0.163</td>
      <td>0.885</td>
    </tr>
    <tr>
      <th>12</th>
      <td>0.569</td>
      <td>0.264</td>
      <td>0.611</td>
      <td>0.187</td>
      <td>0.889</td>
    </tr>
    <tr>
      <th>13</th>
      <td>0.579</td>
      <td>0.256</td>
      <td>0.619</td>
      <td>0.203</td>
      <td>0.883</td>
    </tr>
    <tr>
      <th>14</th>
      <td>0.571</td>
      <td>0.251</td>
      <td>0.617</td>
      <td>0.196</td>
      <td>0.873</td>
    </tr>
    <tr>
      <th>15</th>
      <td>0.505</td>
      <td>0.244</td>
      <td>0.534</td>
      <td>0.154</td>
      <td>0.799</td>
    </tr>
    <tr>
      <th>16</th>
      <td>0.287</td>
      <td>0.172</td>
      <td>0.296</td>
      <td>0.062</td>
      <td>0.507</td>
    </tr>
    <tr>
      <th>17</th>
      <td>0.033</td>
      <td>0.041</td>
      <td>0.020</td>
      <td>0.004</td>
      <td>0.086</td>
    </tr>
    <tr>
      <th>18</th>
      <td>0.001</td>
      <td>0.011</td>
      <td>0.000</td>
      <td>0.000</td>
      <td>0.000</td>
    </tr>
  </tbody>
</table>
</div>



### Interpretacao — Distribuicoes do FC

O box plot revela dispersao substancial do FC em todas as horas solares. No pico (10h-14h), a mediana oscila entre 0,59 e 0,62, mas o intervalo interquartil se estende de ~0,35 a ~0,78. Whiskers atingem 1,0 em varias horas (dias de irradiancia excepcional ou dados de capacidade calibrados) e o limite inferior toca zero mesmo em horas de pico — indicando dias com cobertura de nuvens completa ou curtailment total.

As KDEs por regime e hora mostram que a distribuicao do FC nao e homogenea entre regimes:

- No **chuvoso**, as KDEs sao mais concentradas no intervalo alto (0,5-0,8) para horas 10-12, com moda acima de 0,60. A irradiancia e mais consistente nesse periodo.
- No **seco**, a distribuicao se desloca para a esquerda e se achata, com massa significativa abaixo de 0,3 para todas as horas. A menor inclinacao solar e o curtailment mais frequente reduzem o FC sistematicamente.
- Na **transicao**, a distribuicao e a mais dispersa — quase uniforme entre 0,1 e 0,8 na hora 10, sem moda dominante. Essa heterogeneidade reflete a variabilidade climatica do periodo e produz a maior incerteza operacional.

A tabela de estatisticas confirma: o desvio padrao do FC nas horas 8-14 e de 0,25-0,28 (CV de ~0,45-0,50), uma dispersao consideravel em torno da media. O intervalo P10-P90 tipico no pico solar e de 0,14-0,89 — quase a faixa completa de variacao possivel.

### 3.2 Variabilidade do perfil solar diario

Dentro de um mesmo mes, quanto o perfil de 24h de FC varia de dia para dia? Essa dispersao e exatamente a incerteza que o operador enfrenta na Sprint 3: ele conhece o PLD, mas nao sabe qual sera o perfil solar do dia.


    
![png](notebook_files/notebook_60_0.png)
    



    
![png](notebook_files/notebook_61_0.png)
    


### Interpretacao — Variabilidade do perfil solar

O ribbon plot quantifica a incerteza que o operador do BESS enfrenta na Sprint 3. No **chuvoso**, a banda (media +/- 1 desvio padrao) e a mais estreita dos tres regimes: o perfil solar e relativamente previsivel. No **seco** e na **transicao**, a banda se alarga consideravelmente — a borda superior ultrapassa 0,80 no pico, indicando dias em que o FC real pode divergir muito da media.

O grafico de coeficiente de variacao (CV) refina esse diagnostico. O **seco** apresenta CV sistematicamente superior aos demais regimes em todas as horas (CV de 0,55 a 0,80), refletindo a combinacao de menor irradiancia media e maior frequencia de curtailment. O **chuvoso** e o menos variavel (CV de 0,30 a 0,60), beneficiado pela irradiancia mais consistente do semiarido entre dezembro e abril. A **transicao** ocupa posicao intermediaria (CV de 0,45 a 0,60).

Em todos os regimes, a variabilidade relativa e maior nas horas de rampa matutina (7h, CV ~0,60-0,80) do que no pico solar (12h-13h, CV ~0,30-0,65). A rampa vespertina (16h) tambem eleva o CV para ~0,55-0,60. Essas sao as horas em que a incerteza sobre a geracao e mais critica para a decisao de carga/descarga do BESS.

Para a Sprint 3, a implicacao e clara: cenarios de FC devem ser estratificados por regime, pois a variabilidade nao e uniforme ao longo do ano. Um modelo que amostra perfis solares sem considerar a sazonalidade subestimaria a incerteza no seco e superestimaria no chuvoso.

### 3.3 Autocorrelacao do FC

A autocorrelacao do FC entre dias determina se a geracao solar de hoje informa a de amanha. Isso define se cenarios na Sprint 3 podem ser dias independentes (baixa autocorrelacao) ou exigem blocos contiguos (alta autocorrelacao).


    
![png](notebook_files/notebook_64_0.png)
    



    
![png](notebook_files/notebook_65_0.png)
    


### Interpretacao — Autocorrelacao do FC

**FC horario**: a ACF exibe padrao ciclico de 24 horas nitido, com picos de autocorrelacao nos lags 24, 48 e 72 (~0,75-0,85) e vales nos lags 12, 36 e 60 (~-0,50). Esse ciclo reflete a alternancia deterministica dia/noite — a informacao de que "agora e dia" persiste por definicao. A PACF concentra a informacao nos primeiros lags (lag 1 ~0,95) e no lag 12 (~-0,45), consistente com sazonalidade diaria.

**FC medio diario**: este e o diagnostico critico para a geracao de cenarios. A ACF no lag 1 e de ~0,62 e decai para ~0,15 no lag 60. A PACF concentra-se quase exclusivamente no lag 1 (~0,62), com lags subsequentes proximos de zero — padrao tipico de um processo AR(1).

A comparacao com o PLD e reveladora: a autocorrelacao inter-diaria do PLD e ~0,85 (lag 1), muito superior a do FC (~0,62). Isso significa que **o FC entre dias consecutivos e menos persistente que o PLD**. Na pratica, saber o FC de hoje informa parcialmente o de amanha, mas com ruido significativo. A implicacao para a Sprint 3 e favoravel: a reamostragem de dias isolados (com estratificacao mensal) distorce menos a estrutura temporal do FC do que faria com o PLD. Blocos contiguos nao sao estritamente necessarios para o FC, diferentemente do PLD na Sprint 4.

### 3.4 Estacionaridade do FC


    
![png](notebook_files/notebook_68_0.png)
    


    === Teste ADF (H0: raiz unitaria / nao estacionario) ===
    Estatistica ADF: -4.1207
    p-valor: 0.000895
    Lags utilizados: 21
      Valor critico (1%): -3.4372
      Valor critico (5%): -2.8646
      Valor critico (10%): -2.5684
    
    === Teste KPSS (H0: estacionario) ===
    Estatistica KPSS: 0.6066
    p-valor: 0.0220
      Valor critico (10%): 0.3470
      Valor critico (5%): 0.4630
      Valor critico (2.5%): 0.5740
      Valor critico (1%): 0.7390
    

### Interpretacao — Estacionaridade do FC

Os testes ADF e KPSS produzem resultado aparentemente conflitante. O ADF rejeita a hipotese de raiz unitaria (estatistica = -4,12; p = 0,0009), indicando estacionaridade. O KPSS rejeita a hipotese de estacionaridade (estatistica = 0,607; p = 0,022), sugerindo o contrario. A rejeicao do KPSS, porem, ocorre a 5% mas nao a 1% (valor critico 1% = 0,739) — um caso borderline.

O grafico temporal esclarece: o FC medio diario oscila com padrao sazonal claro (picos no chuvoso ~0,30, vales no seco ~0,15-0,18), mas sem tendencia de longo prazo. A media movel de 30 dias confirma reversao a media dentro de cada ciclo anual. O KPSS reage a variacao sazonal como se fosse nao estacionaridade, mas nao ha raiz unitaria — o processo e estacionario com componente sazonal.

Para a Sprint 3, o diagnostico e positivo: a reamostragem de perfis de FC com estratificacao mensal e valida. A sazonalidade e capturada pela estratificacao, e a ausencia de raiz unitaria garante que nao ha deriva temporal que invalide o uso do historico completo.

## 4. PLD — Parametro Deterministico (Sprint 3) / Incerteza de Longo Prazo (Sprint 4)

O PLD horario e divulgado D-1 pela CCEE com base no modelo DESSEM. No horizonte operacional (Sprint 3), o operador do BESS conhece o vetor PLD(t) antes de decidir o despacho. No horizonte de investimento (Sprint 4), o PLD futuro e incerto. Esta secao caracteriza sua estrutura estatistica de forma condensada — as propriedades relevantes para a Sprint 4.


    
![png](notebook_files/notebook_72_0.png)
    



    
![png](notebook_files/notebook_73_0.png)
    


    === PLD medio diario — Teste ADF (H0: raiz unitaria) ===
    Estatistica ADF: -2.7801
    p-valor: 0.061174
    
    === PLD medio diario — Teste KPSS (H0: estacionario) ===
    Estatistica KPSS: 2.2831
    p-valor: 0.0100
    
    === PLD em primeira diferenca — Teste ADF ===
    Estatistica ADF: -5.8567
    p-valor: 0.000000
    

    C:\Users\rodri\AppData\Local\Temp\ipykernel_48024\1084085604.py:9: InterpolationWarning: The test statistic is outside of the range of p-values available in the
    look-up table. The actual p-value is smaller than the p-value returned.
    
      resultado_kpss_pld = kpss(pld_medio_diario.dropna(), regression="c", nlags="auto")
    

### Interpretacao — PLD

As KDEs confirmam a bimodalidade do PLD: uma moda concentrada no piso regulatorio (~R$ 60-70/MWh) e outra secundaria no patamar termico, cuja posicao varia por hora e regime. Na hora 18 (ponta noturna), a distribuicao da transicao se espalha ate R$ 700+/MWh, enquanto na hora 10 (pico solar) todos os regimes se concentram abaixo de R$ 200/MWh. Essa heterogeneidade hora-a-hora justifica a preservacao de perfis intradiarios completos nos cenarios da Sprint 4.

A ACF do PLD horario permanece acima de 0,50 ate o lag 72, com ciclo diario visivel. A ACF diaria decai lentamente, mantendo-se acima de 0,25 ate o lag 60 — memoria longa tipica de processos nao estacionarios. Os testes confirmam: o PLD nao e estacionario em nivel (ADF p = 0,061; KPSS p < 0,01) mas e estacionario em primeira diferenca (ADF p < 10^-6). A serie e I(1) — integrada de ordem 1.

O contraste com o FC e marcante. Enquanto o FC e estacionario (com sazonalidade) e tem autocorrelacao moderada entre dias (r ~0,62), o PLD apresenta memoria longa (r ~0,85), nao estacionaridade e saltos abruptos vinculados ao ciclo hidrologico. Essa diferenca estrutural justifica a separacao em dois horizontes: na Sprint 3 (operacional, PLD conhecido D-1), a incerteza residual do FC e moderada e tratavel por reamostragem simples. Na Sprint 4 (investimento, PLD incerto), a persistencia e nao estacionaridade do PLD exigem blocos de dias contiguos e estratificacao rigorosa.

## 5. Correlacao PLD x Fator de Capacidade

Na Sprint 3, o PLD e dado — a correlacao PLD-FC nao afeta a geracao de cenarios (cenarios sao apenas perfis de FC). Na Sprint 4, ambos sao incertos e a correlacao determina se podem ser amostrados independentemente ou devem vir do mesmo dia historico.


    
![png](notebook_files/notebook_77_0.png)
    


    c:\ProgramData\anaconda3\Lib\site-packages\numpy\lib\function_base.py:2897: RuntimeWarning: invalid value encountered in divide
      c /= stddev[:, None]
    c:\ProgramData\anaconda3\Lib\site-packages\numpy\lib\function_base.py:2898: RuntimeWarning: invalid value encountered in divide
      c /= stddev[None, :]
    


    
![png](notebook_files/notebook_78_1.png)
    


### Interpretacao — Correlacao PLD x FC

O grafico de barras revela um padrao contraintuitivo: a correlacao PLD-FC e **positiva** durante as horas solares (5h-16h, pico de r = 0,19 as 9h-13h) e **negativa** a noite (0h-4h e 17h-23h, pico de r = -0,13 as 0h-1h). A expectativa inicial de correlacao negativa nas horas solares (mais geracao solar deprimiria o PLD) nao se confirma na media: o efeito sazonal domina. Meses secos e de transicao combinam irradiancia moderada-alta com PLD elevado (reservatorios baixos), produzindo correlacao positiva na margem.

O heatmap mes-hora detalha essa dinamica. As correlacoes positivas mais fortes surgem em agosto-outubro nas horas 10-17 (r = 0,50 a 0,70), periodo de transicao em que PLD elevado e boa irradiancia coexistem. Janeiro-abril apresenta correlacoes fracas e de sinal instavel — o PLD proximo ao piso (baixa variancia) limita a correlacao. As celulas azuis (correlacao negativa) concentram-se nas horas 18-20 de agosto-outubro, onde o fim da geracao solar coincide com ponta de demanda e PLD maximo.

A implicacao pratica difere entre sprints. Na **Sprint 3** (PLD conhecido), a correlacao PLD-FC e irrelevante para a geracao de cenarios — o PLD ja e parametro fixo. Na **Sprint 4** (PLD incerto), a correlacao exige que cenarios preservem pares (PLD, FC) do mesmo dia. Sortear PLD e FC independentemente quebraria a correlacao sazonal positiva nas horas solares e produziria combinacoes de alta irradiancia com PLD baixo que nao existem no historico do periodo seco/transicao.

## 6. Sazonalidade e Valor do BESS

Conexao entre a estrutura sazonal dos dados e o valor do BESS calculado na Sprint 2 (informacao perfeita). A concentracao de valor em determinados meses e regimes orienta a estratificacao da amostragem nas Sprints 3 e 4.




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
      <th>dias</th>
      <th>pld_medio</th>
      <th>fc_medio</th>
      <th>spread_medio</th>
      <th>delta_medio</th>
      <th>delta_total</th>
      <th>dias_positivos</th>
      <th>fracao_dias_positivos</th>
      <th>fracao_valor_total</th>
    </tr>
    <tr>
      <th>regime</th>
      <th></th>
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
      <th>Chuvoso (dez-abr)</th>
      <td>423</td>
      <td>127.7</td>
      <td>0.3</td>
      <td>89.1</td>
      <td>10636.4</td>
      <td>4.499195e+06</td>
      <td>145</td>
      <td>34.3</td>
      <td>31.8</td>
    </tr>
    <tr>
      <th>Seco (mai-ago)</th>
      <td>284</td>
      <td>133.2</td>
      <td>0.2</td>
      <td>109.3</td>
      <td>12029.5</td>
      <td>3.416388e+06</td>
      <td>168</td>
      <td>59.2</td>
      <td>24.2</td>
    </tr>
    <tr>
      <th>Transicao (set-nov)</th>
      <td>273</td>
      <td>197.7</td>
      <td>0.2</td>
      <td>184.2</td>
      <td>22784.2</td>
      <td>6.220080e+06</td>
      <td>178</td>
      <td>65.2</td>
      <td>44.0</td>
    </tr>
  </tbody>
</table>
</div>




    
![png](notebook_files/notebook_82_0.png)
    



    
![png](notebook_files/notebook_83_0.png)
    


### Interpretacao — Sazonalidade e Valor do BESS

A tabela por regime quantifica a concentracao do valor do BESS. O regime de **transicao** (set-nov) gera 44,0% do valor total de arbitragem com apenas 28% dos dias do calendario (273 de 980). O delta medio diario na transicao (R$ 22.784) e mais que o dobro do chuvoso (R$ 10.636). A fracao de dias com delta positivo tambem e a mais alta: 65,2% contra 34,3% no chuvoso. A combinacao de PLD medio elevado (R$ 197,7/MWh), spread medio amplo (R$ 184,2/MWh) e FC moderado-alto cria as condicoes ideais para arbitragem.

O regime **seco** (mai-ago) contribui com 24,2% do valor, com 59,2% de dias positivos. O **chuvoso** (dez-abr) responde por 31,8% do valor total, mas com apenas 34,3% de dias ativos — a maioria dos 423 dias chuvosos tem spread nulo ou quase nulo, sem oportunidade de arbitragem.

O scatter spread vs. delta confirma a relacao quase deterministica entre spread intradiario do PLD e valor do BESS: Pearson = 0,918, Spearman = 0,968. O spread e o preditor mais forte da receita diaria de arbitragem. Os pontos vermelhos (transicao) concentram-se no quadrante de spreads medios a altos (100-400 R$/MWh), enquanto o chuvoso apresenta outliers extremos (spreads > 800 R$/MWh, eventos hidrologicos atipicos).

O heatmap ano x mes revela dois padroes. Primeiro, a concentracao set-out (R$ 37-40k/dia em 2024 e 2025) e robusta entre anos. Segundo, 2025 apresenta valores elevados tambem em jun-ago (R$ 23-40k/dia), sugerindo antecipacao do estresse hidrologico. Marco de 2026 registra o maior delta medio do historico (R$ 70.343/dia), provavelmente associado a um evento extremo de PLD.

A estratificacao mensal na geracao de cenarios e, portanto, obrigatoria. Uma amostragem uniforme diluiria os dias de transicao e subestimaria tanto a media quanto a cauda direita do valor do BESS.

## 7. Sintese — Implicacoes para Sprints 3 e 4

A tabela abaixo consolida os diagnosticos desta EDA e suas implicacoes para a geracao de cenarios, distinguindo o papel de cada variavel conforme o horizonte.

| Analise | Diagnostico | Sprint 3 (operacional, FC incerto) | Sprint 4 (investimento, PLD+FC incertos) |
|---|---|---|---|
| Perfis intradiarios | PLD cai ~R$ 70-170/MWh durante pico solar; assimetria maxima na transicao | Confirma fundamento economico do BESS | Idem |
| Duck curve | Diferencial PLD ponta vs. solar: ~R$ 70 (chuvoso) a ~R$ 170 (transicao) | Cenarios de FC devem preservar a forma do perfil solar por regime | Cenarios devem preservar tanto perfil solar quanto curva de PLD |
| FC — distribuicoes | FC no pico solar: mediana 0,59-0,62, desvio padrao 0,25-0,28; transicao e o regime mais disperso | Estratificacao por mes/regime obrigatoria para capturar heterogeneidade | N/A (FC vem junto com PLD no mesmo dia) |
| FC — variabilidade | CV de 0,4-0,5 no pico solar; horas de rampa (7h, 16h) com CV de 0,6-0,8; seco mais variavel | Incerteza maior na rampa — horas criticas para decisao de carga/descarga | N/A |
| FC — autocorrelacao | ACF diaria: lag 1 ~0,62, decaimento para ~0,15 no lag 60; PACF tipo AR(1) | Dias isolados (com estratificacao mensal) sao aceitaveis — autocorrelacao moderada | N/A |
| FC — estacionaridade | ADF rejeita raiz unitaria (p = 0,0009); KPSS borderline (p = 0,022); sazonalidade sem tendencia | Reamostragem do historico completo e valida com estratificacao mensal | N/A |
| PLD — distribuicoes | Bimodais (piso + patamar termico); caudas ate R$ 700+/MWh na ponta noturna | PLD e parametro fixo (D-1) — nao afeta geracao de cenarios | Reamostragem de dias inteiros preserva marginais por hora |
| PLD — autocorrelacao | ACF diaria: lag 1 ~0,85; significativa ate lag 60; decaimento lento (memoria longa) | N/A (PLD conhecido D-1) | Blocos de 5-7 dias contiguos necessarios para preservar persistencia |
| PLD — estacionaridade | Nao estacionario em nivel (ADF p = 0,061; KPSS p < 0,01); I(1) em primeira diferenca | N/A | Estratificacao por regime obrigatoria |
| Correlacao PLD x FC | Positiva horas solares (r ate 0,19); forte ago-out (r ate 0,70); negativa noturna | N/A (PLD e dado) | Pares (PLD, FC) devem vir do mesmo dia historico |
| Sazonalidade | Transicao gera 44% do valor com 28% dos dias; spread r = 0,97 (Spearman) com delta; set-out robusto entre anos | Estratificacao mensal obrigatoria | Idem |

### Recomendacoes para geracao de cenarios

**Sprint 3 (FC como unica incerteza)**:
1. Cenarios = perfis de FC de 24h, amostrados do historico com estratificacao mensal.
2. Dias isolados sao aceitaveis — a autocorrelacao inter-diaria do FC (~0,62) e moderada e a PACF tipo AR(1) indica que blocos contiguos nao sao necessarios.
3. PLD entra como parametro fixo (vetor de 24h do dia em questao, conhecido D-1).
4. A estratificacao por mes/regime e obrigatoria para preservar a heterogeneidade sazonal do FC.

**Sprint 4 (PLD e FC incertos)**:
1. Cenarios = dias historicos completos (PLD + FC como par), amostrados com estratificacao mensal.
2. Dias inteiros como unidade atomica — preserva autocorrelacao intradiaria, marginais por hora e correlacao cruzada PLD-FC.
3. Blocos de dias contiguos para capturar persistencia inter-diaria do PLD (ACF ~0,85 no lag 1).
4. Estratificacao mensal obrigatoria — respeita nao estacionaridade do PLD e concentracao de valor na transicao.
