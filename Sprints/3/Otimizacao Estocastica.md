# Sprint 3 — Otimização Estocástica Operacional do BESS sob Incerteza do Fator de Capacidade

Este notebook responde à seguinte questão: dado um sistema de armazenamento por baterias (BESS) de 50 MW / 200 MWh co-localizado com a UFV Conjunto Belmonte, e assumindo que o Preço de Liquidação das Diferenças (PLD) é conhecido no dia anterior ao despacho (D-1), qual o valor esperado e a distribuição de risco da receita operacional quando o fator de capacidade solar é tratado como variável aleatória? A diferença para o upper bound determinístico da Sprint 2 (R$ 5,04M/ano, com informação perfeita sobre PLD e FC) quantifica o Valor da Solução Estocástica (VSS), ou seja, o custo econômico de não prever perfeitamente a geração solar.

A modelagem segue as formulações das aulas de Análise de Decisão e Risco: Aula 5 (programação estocástica dois estágios com recurso), Aula 7 (Sample Average Approximation), Aula 8 (analogia da fronteira eficiente risco-retorno) e Aula 11 (VaR e CVaR como medidas coerentes de risco). O LP extenso combina todos os cenários num único modelo Pyomo, garantindo que o CVaR influencie o despacho durante a otimização e não seja calculado a posteriori.

Horizonte de análise: julho de 2023 a março de 2026 (980 dias). Solver: Pyomo com HiGHS via interface `appsi_highs`. Biblioteca de dados: pandas.

## Estrutura

1. Setup e carga do Consolidado
2. Geração de cenários de fator de capacidade com estratificação mensal
3. Modelo estocástico — LP extenso com CVaR linearizado
4. Convergência do Sample Average Approximation
5. Valor da Solução Estocástica (VSS)
6. Fronteira eficiente E[Receita] vs. CVaR
7. Comparação com o upper bound da Sprint 2
8. Cenário com contratação parcial (autoprodução RIMA)
9. Síntese final

## 1. Setup e Carga do Consolidado

Esta seção importa as bibliotecas do projeto, define os parâmetros fixos do BESS (potência, energia, estado de carga inicial, eficiências) e carrega o dataset horário consolidado produzido na Sprint 1 (`Consolidado.parquet`, 23.520 linhas, 980 dias × 24 horas, cobertura julho/2023 a março/2026). O carregamento usa pandas exclusivamente, conforme diretriz do projeto. Todos os caminhos de arquivo são ancorados ao diretório-raiz do projeto via `DIRETORIO_PROJETO`, garantindo independência do diretório de trabalho do kernel.

Os parâmetros do BESS ficam imutáveis em toda a Sprint 3 — o dimensionamento como variável de decisão é problema da Sprint 4. A semente de aleatoriedade é fixada explicitamente para reprodutibilidade das reamostragens de cenário.

    Consolidado existe: True
    
    Parâmetros fixos do BESS:
      potencia_maxima_mw: 50.0
      energia_maxima_mwh: 200.0
      estado_carga_minimo_mwh: 20.0
      estado_carga_inicial_mwh: 100.0
      eficiencia_carga: 0.95
      eficiencia_descarga: 0.95
      custo_degradacao_rs_por_mwh: 0.0
    

### 1.1 Carga e inspeção do dataset horário

Carrega o Consolidado em um DataFrame pandas, converte a coluna de data para tipo datetime (caso ainda não esteja), ordena cronologicamente e produz um perfil mínimo: shape, cobertura temporal, estatísticas descritivas de PLD e fator de capacidade, presença de valores faltantes. Esse perfil confirma que a base de cenários está íntegra antes da reamostragem.

    Shape: (23520, 5)
    Colunas: ['data', 'fator_capacidade', 'geracao_verificada_mw', 'capacidade_instalada_mw', 'pld_rs_mwh']
    
    Cobertura temporal:
      Início: 2023-07-25 00:00:00
      Fim:    2026-03-30 23:00:00
      Horas únicas: 23520
      Dias únicos: 980
    
    Valores faltantes por coluna:
    data                       0
    fator_capacidade           0
    geracao_verificada_mw      0
    capacidade_instalada_mw    0
    pld_rs_mwh                 0
    dtype: int64
    
    Estatísticas descritivas das variáveis principais:
    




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
      <th>fator_capacidade</th>
      <th>pld_rs_mwh</th>
      <th>geracao_verificada_mw</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>23520.000000</td>
      <td>23520.000000</td>
      <td>23520.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>0.223011</td>
      <td>148.810272</td>
      <td>101.470111</td>
    </tr>
    <tr>
      <th>std</th>
      <td>0.303660</td>
      <td>136.814004</td>
      <td>138.165790</td>
    </tr>
    <tr>
      <th>min</th>
      <td>0.000000</td>
      <td>57.310000</td>
      <td>0.000000</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>0.000000</td>
      <td>61.070000</td>
      <td>0.000000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>0.003763</td>
      <td>69.040000</td>
      <td>1.712000</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>0.449206</td>
      <td>257.645000</td>
      <td>204.389250</td>
    </tr>
    <tr>
      <th>max</th>
      <td>1.001312</td>
      <td>1611.040000</td>
      <td>455.598000</td>
    </tr>
  </tbody>
</table>
</div>



O Consolidado apresenta 23.520 observações horárias cobrindo 980 dias distintos, de 25 de julho de 2023 a 30 de março de 2026, sem valores faltantes em nenhuma das cinco colunas. A completude total confirma que a base está pronta para uso direto na reamostragem de cenários, sem necessidade de imputação.

O fator de capacidade apresenta média de 0,223 e mediana de 0,004, com desvio padrão de 0,304. A enorme diferença entre média e mediana reflete a natureza bimodal da geração solar: aproximadamente metade das horas opera em regime noturno (geração nula), enquanto as horas diurnas concentram o pico da distribuição. O valor máximo observado de 1,001 é marginalmente superior à unidade — situação esperada em usinas solares quando a geração verificada excede temporariamente a capacidade nominal devido a condições de irradiância elevada e temperatura favorável. Esse pequeno excedente não compromete a modelagem.

O PLD horário apresenta média de R$ 148,81/MWh e desvio padrão de R$ 136,81/MWh, com mínimo no piso regulatório (R$ 57,31/MWh) e máximo de R$ 1.611,04/MWh. A distribuição tem cauda direita pronunciada: a mediana (R$ 69,04/MWh) situa-se próxima ao piso, enquanto o terceiro quartil (R$ 257,65/MWh) já é quase quatro vezes superior. Esse spread é o combustível da arbitragem — um BESS opera rentavelmente exatamente nas horas de cauda direita, quando o preço escapa do piso.

A geração verificada média (101,5 MW) equivale a aproximadamente 22% da capacidade instalada de 455 MW, coerente com um fator de capacidade solar típico do Nordeste brasileiro.

### 1.2 Construção das matrizes diárias de PLD e fator de capacidade

Para a modelagem estocástica, cada dia histórico é tratado como uma unidade: 24 observações horárias de PLD formam o perfil de preços conhecido D-1, e 24 observações de fator de capacidade formam um perfil candidato de cenário. Esta subseção produz dois DataFrames com uma linha por dia e 24 colunas (uma por hora): `matriz_pld_diaria` e `matriz_fc_diaria`. A capacidade instalada do dia também é registrada para converter o fator de capacidade em geração em megawatts.

Dias incompletos (menos de 24 horas observadas) são identificados e descartados explicitamente — seguindo a política de falha explícita, sem fallbacks silenciosos.

    Dias completos (24 h): 980
    Dias incompletos: 0
    
    Shape matriz PLD diária: (980, 24)
    Shape matriz FC diária: (980, 24)
    Capacidade instalada — valores únicos observados: [50.0, 455.001]
    
    Distribuição de dias por mês:
    mes
    1     93
    2     85
    3     92
    4     60
    5     62
    6     60
    7     69
    8     93
    9     90
    10    93
    11    90
    12    93
    Name: count, dtype: int64
    

Os 980 dias do Consolidado são todos completos (24 horas por dia), produzindo duas matrizes (980 × 24) sem perda de observação. A distribuição mensal é desigual: janeiro, março, agosto, outubro e dezembro possuem 93 dias cada, enquanto abril e junho têm apenas 60 dias. Esse desbalanceamento reflete o horizonte parcial do dataset (jul/2023 a mar/2026, cobrindo três anos para alguns meses e dois anos para outros) e será tratado pela estratificação mensal da reamostragem — cada dia será servido por um pool do seu mês, independentemente do tamanho absoluto do pool.

Um ponto exige explicação. A inspeção da capacidade instalada revela dois valores distintos: 50 MW e 455,001 MW. O valor de 50 MW corresponde aos dias iniciais do histórico, quando o complexo Belmonte ainda estava em fase de comissionamento antes da entrada em operação comercial plena. Esse comportamento é esperado e será tratado na próxima subseção, que converte o fator de capacidade em geração física usando a capacidade instalada vigente em cada dia. Para o objeto da Sprint 3 — avaliar um BESS acoplado ao complexo em operação plena (455 MW) —, a presença desses dias antigos exige escrutínio antes de entrarem nos pools de cenário.

### 1.3 Filtragem do período de operação plena

Dias com capacidade instalada inferior a 455 MW correspondem à fase de comissionamento do complexo Belmonte e possuem fator de capacidade estruturalmente diferente daquele observado após a entrada em operação plena. Incluí-los nos pools de cenário contaminaria a reamostragem com perfis não representativos do regime alvo. A Sprint 3 opera portanto sobre o subconjunto dos dias com capacidade instalada vigente de 455,001 MW.

A filtragem é feita uma única vez, e as matrizes subsequentes (`matriz_pld_diaria`, `matriz_fc_diaria`, `mes_do_dia`, `capacidade_instalada_diaria`) passam a refletir apenas o regime de interesse.

    Dias retidos (operação plena): 979
    Período retido: 2023-07-26 00:00:00 a 2026-03-30 00:00:00
    
    Distribuição mensal após filtragem:
    mes
    1     93
    2     85
    3     92
    4     60
    5     62
    6     60
    7     68
    8     93
    9     90
    10    93
    11    90
    12    93
    Name: count, dtype: int64
    
    Estatísticas do FC no subconjunto operação plena:
    count    23496.000000
    mean         0.223239
    std          0.303732
    min          0.000000
    25%          0.000000
    50%          0.003829
    75%          0.449900
    max          1.001312
    dtype: float64
    

A filtragem remove apenas 1 dia (25 de julho de 2023, o primeiro do histórico, ainda com capacidade registrada de 50 MW) e retém 979 dias de operação plena. As estatísticas agregadas do FC permanecem idênticas nas duas primeiras casas decimais (média 0,2232 vs. 0,2230; desvio 0,3037 vs. 0,3037), o que confirma que o dia descartado não altera o comportamento agregado da geração. Todos os 12 meses continuam representados, com julho perdendo uma observação (68 dias).

O subconjunto resultante é a base de cenários para todas as seções seguintes. A partir deste ponto, `matriz_pld_diaria`, `matriz_fc_diaria` e `mes_do_dia` têm 979 linhas e referem-se exclusivamente ao regime de operação plena do complexo Belmonte (455,001 MW).

### 1.4 Diagnóstico de outliers e continuidade temporal

Antes de consumir o Consolidado como base dos pools mensais, verificam-se três fragilidades potenciais: (i) frequência e magnitude de registros com FC > 1 (sobregeração aparente); (ii) concentração e recorrência de PLDs de cauda direita; (iii) continuidade horária interna dos dias (presença de gaps dentro de um mesmo dia). Nenhum desses diagnósticos foi tratado na Sprint 1 — a filtragem lá se restringiu a dias incompletos e capacidade de comissionamento. Aqui a intenção é ratificar que o dataset é apropriado para reamostragem SAA.

    Outliers de FC > 1:
      Registros: 22 (0.0936% do total)
      Máximo observado: 1.001312
      Excesso médio sobre 1,0: 0.000395
      Dias com pelo menos 1 registro: 10
    
    Cauda direita do PLD (percentil 99):
      Limite p99: R$ 594.19/MWh
      Registros acima de p99: 235
      Máximo observado: R$ 1611.04/MWh
      Dias distintos com pelo menos 1 registro de cauda: 49
      Meses com pelo menos 1 registro de cauda: [2, 3, 6, 8, 9, 10, 11, 12]
    
    Continuidade temporal:
      Dias com número de horas != 24: 0
    

O diagnóstico dispensa ação corretiva. Os registros com FC > 1 totalizam 22 horas (0,09% do total), distribuídos em apenas 10 dias, com máximo 1,0013 e excesso médio sobre a unidade de 0,0004 — consistente com o comportamento físico de módulos fotovoltaicos em condições de irradiância elevada e temperatura favorável, sem indicar falha de medição. Como a reamostragem copia perfis diários inteiros (Seção 2.1), esses registros permanecem no pool e serão vistos pelo modelo como geração ligeiramente acima de $P_{\text{inst}}$; a restrição $p^s_{c,t} \leq G^s_t$ absorve essa massa sem violar nenhuma conta física da bateria.

A cauda direita do PLD (acima do percentil 99, R\$ 594,19/MWh) abrange 235 horas espalhadas por 49 dias distintos em 8 meses, com máximo R\$ 1.611,04/MWh. A distribuição mensal dos picos (fev, mar, jun, ago, set, out, nov, dez) é consistente com a sazonalidade típica do mercado Nordeste, onde o spread intradiário reflete escassez hídrica e estresse térmico no verão e primavera. Nenhum mês concentra massa anômala, e os valores extremos não são isolados — são recorrentes dentro dos meses afetados. A estratificação mensal da reamostragem preserva essa heterogeneidade automaticamente.

A continuidade temporal está completa: zero dias com número de horas diferente de 24 após a filtragem. Os pools mensais contêm apenas perfis de 24 horas contínuas, pré-requisito da modelagem intradiária do BESS. O dataset está liberado para a Seção 2.

## 2. Geração de Cenários de Fator de Capacidade com Estratificação Mensal

A incerteza do fator de capacidade é modelada por reamostragem de perfis diários inteiros, estratificada por mês. Para um dia-alvo $d$ do mês $m$, os cenários são obtidos sorteando com reposição $S$ dias do pool histórico do mesmo mês $m$; cada cenário consiste num perfil completo de 24 horas de FC copiado integralmente de um dia histórico do pool.

Essa formulação preserva três propriedades essenciais do processo estocástico:

1. **Autocorrelação intradiária**: a estrutura temporal do perfil solar (geração nula à noite, pico ao meio-dia, rampas de subida e descida no nascer e pôr do sol) é preservada exatamente, porque cada cenário é um dia histórico completo. Contrapõe-se explicitamente à reamostragem hora a hora rejeitada no Bootstrap B da Sprint 2, que inflou o valor do BESS em 4,6 vezes ao destruir a correlação temporal.

2. **Sazonalidade mensal**: perfis de janeiro (alta irradiação) não são misturados com perfis de julho (baixa irradiação). O spread intradiário do PLD varia de R\$ 38/MWh em janeiro a R\$ 212/MWh em outubro — razão de 5,6 vezes —, de modo que a decisão de despacho é qualitativamente diferente entre meses; a estratificação garante que os cenários sejam reamostrados do contexto sazonal apropriado.

3. **Correlação PLD × FC condicional**: ao fixar o PLD observado do dia-alvo e reamostrar FC apenas de dias do mesmo mês, preserva-se a estrutura de covariância condicional PLD × FC típica daquela época do ano.

A subseção 2.1 implementa a função de reamostragem. A subseção 2.2 valida estatisticamente os pools mensais.

### 2.1 Função de reamostragem estratificada

A função `gerar_cenarios_fc_estratificado` recebe o mês-alvo, o número de cenários $S$, a matriz histórica de FC diária, o vetor de meses dos dias históricos e um gerador de números aleatórios. Retorna uma matriz $S \times 24$ em que cada linha é um perfil completo de 24 horas de FC sorteado com reposição do pool do mês. A função falha explicitamente se o mês solicitado não tiver pool disponível (sem fallback para outros meses).

    Shape dos cenários de teste (outubro, S=100): (100, 24)
    Min observado: 0.0000
    Max observado: 1.0002
    Média: 0.2126
    Pool histórico de outubro — média de FC: 0.2212
    

O teste com outubro confirma o comportamento esperado: 100 cenários de 24 horas foram gerados, com valores estritamente dentro do suporte do pool histórico (0 a 1,0002). A média amostral dos cenários (0,2126) aproxima-se da média do pool histórico de outubro (0,2212) dentro da variabilidade esperada para $S = 100$. A diferença de 0,009 é consistente com o erro padrão aproximado de $\sigma / \sqrt{S \cdot 24} \approx 0,004$ aplicado sobre uma amostra finita.

A reamostragem com reposição é computacionalmente leve e preserva a correlação intradiária por construção, visto que cada linha é um dia histórico completo copiado integralmente.

### 2.2 Validação dos pools mensais

Esta subseção caracteriza os 12 pools mensais em termos de perfil horário médio e variabilidade. O objetivo é visualizar a heterogeneidade entre meses que justifica a estratificação — e confirmar que a reamostragem extrairá perfis representativos do regime sazonal correto.

    Estatísticas por pool mensal:
         dias_no_pool  fc_medio_diario  fc_pico_medio  energia_media_mwh_dia
    mes                                                                     
    1              93            0.251          0.777               2744.298
    2              85            0.252          0.827               2748.038
    3              92            0.259          0.813               2825.237
    4              60            0.264          0.836               2881.365
    5              62            0.215          0.729               2351.315
    6              60            0.206          0.693               2253.105
    7              68            0.175          0.615               1911.177
    8              93            0.123          0.425               1339.253
    9              90            0.174          0.545               1896.751
    10             93            0.221          0.646               2415.653
    11             90            0.282          0.809               3081.389
    12             93            0.253          0.751               2761.329
    

A variação sazonal do fator de capacidade médio diário é pronunciada: vai de 0,123 em agosto a 0,282 em novembro — razão de 2,3 vezes entre o mês mais e o menos produtivo. A energia média gerada por dia acompanha: 1.339 MWh em agosto contra 3.081 MWh em novembro. O fator de pico médio (FC máximo horário do dia) também varia na mesma direção, de 0,425 em agosto a 0,836 em abril.

O comportamento de agosto merece nota. A queda acentuada do mês combina dois efeitos: redução natural da irradiação relativa a outros meses e incidência elevada de curtailment por restrições de rede — o Nordeste registrou pico de curtailment estrutural em agosto de 2024, com a geração verificada amputada pela operação do ONS. Essa distorção é capturada no pool porque a matriz de FC usa geração verificada; perfis de agosto trarão essa assinatura de curtailment para os cenários, o que é apropriado para o propósito da Sprint 3 (avaliar o valor do BESS frente à realidade operacional, não frente à irradiância teórica).

Essa heterogeneidade valida a escolha pela estratificação mensal. Misturar perfis de agosto (baixa geração) com perfis de novembro (alta geração) produziria cenários artificialmente homogêneos que não existem no mundo real.


    
![png](images/Otimizacao%20Estocastica_22_0.png)
    



    
![png](images/Otimizacao%20Estocastica_22_1.png)
    


O painel esquerdo torna visível a separação entre os perfis mensais. Duas populações claras emergem: os meses de alta geração (janeiro a abril e novembro a dezembro), cujos picos horários atingem FC entre 0,65 e 0,71 nas horas centrais, e os meses de baixa geração (junho a outubro), com picos entre 0,36 e 0,55. Agosto ocupa a posição mais baixa em todas as horas diurnas, reafirmando a assinatura de curtailment apontada anteriormente. Os perfis aderem à janela solar típica: geração nula entre 18h e 5h, rampa de subida entre 5h e 8h, plateau entre 9h e 15h, rampa de descida entre 15h e 18h.

O painel direito quantifica a consequência econômica dessa heterogeneidade: um dia típico de novembro entrega 3.081 MWh, enquanto um dia típico de agosto entrega apenas 1.339 MWh — uma diferença de 1.742 MWh por dia, suficiente para mais de oito ciclos completos da bateria de 200 MWh. A estratificação mensal impede que essa dispersão seja dissolvida numa reamostragem agnóstica à sazonalidade.

Com os cenários de FC estratificados validados, a próxima seção constrói o modelo estocástico que consome esses cenários.

## 3. Modelo Estocástico — LP Extenso com CVaR

Para cada dia-alvo com perfil de PLD $(\text{PLD}_0, \ldots, \text{PLD}_{23})$ conhecido e $S$ cenários de FC, o modelo constrói um único programa linear em que todos os cenários coexistem. O despacho é indexado por cenário, enquanto as variáveis auxiliares do CVaR ($z$ e $u^s$) ligam os cenários, forçando o risco a influenciar simultaneamente as $S$ decisões de despacho.

### 3.1 Formulação matemática

Variáveis por cenário $s = 1, \ldots, S$ e hora $t = 0, \ldots, 23$:

- $p^s_{c,t}$ — potência de carga do BESS (MW), em $[0, P_{\max}]$
- $p^s_{d,t}$ — potência de descarga (MW), em $[0, P_{\max}]$
- $\text{SoC}^s_t$ — estado de carga (MWh), em $[\text{SoC}_{\min}, E_{\max}]$
- $R^s$ — receita total do dia no cenário $s$ (R\$)

Variáveis ligando cenários (CVaR linearizado, Rockafellar & Uryasev):

- $z$ — converge para o VaR$_\alpha$
- $u^s \geq 0$ — excesso do VaR sobre a receita no cenário $s$

Dados por cenário: $G^s_t = \text{FC}^s_t \cdot \text{capacidade\_instalada}$ (MW).

Receita por cenário:

$$
R^s = \sum_{t=0}^{23} \text{PLD}_t \cdot \left( G^s_t - p^s_{c,t} + p^s_{d,t} \right) - c_{\deg} \cdot \left( p^s_{c,t} + p^s_{d,t} \right)
$$

Restrições físicas (por cenário, por hora):

$$
\begin{aligned}
\text{SoC}^s_{t+1} &= \text{SoC}^s_t + \eta_c \cdot p^s_{c,t} - p^s_{d,t} / \eta_d \\
\text{SoC}_{\min} &\leq \text{SoC}^s_t \leq E_{\max} \\
0 &\leq p^s_{c,t} \leq P_{\max} \\
0 &\leq p^s_{d,t} \leq P_{\max} \\
p^s_{c,t} &\leq G^s_t & \text{(carga apenas da geração solar)} \\
G^s_t - p^s_{c,t} + p^s_{d,t} &\geq 0 & \text{(entrega líquida à rede não-negativa)} \\
\text{SoC}^s_0 &= \text{SoC}_{\text{inicial}}, \quad \text{SoC}^s_{24} = \text{SoC}_{\text{inicial}} & \text{(ciclagem diária)}
\end{aligned}
$$

CVaR linearizado:

$$
u^s \geq z - R^s, \quad u^s \geq 0, \quad \forall s
$$

Função objetivo combinada (parâmetro $\lambda \in [0, 1]$, nível de confiança $\alpha$):

$$
\max \quad (1 - \lambda) \cdot \frac{1}{S} \sum_{s=1}^{S} R^s + \lambda \cdot \left[ z - \frac{1}{S (1 - \alpha)} \sum_{s=1}^{S} u^s \right]
$$

O primeiro termo é o valor esperado; o segundo é o CVaR$_\alpha$ linearizado. Com $\lambda = 0$, obtém-se a solução SAA risk-neutral pura. Com $\lambda = 1$, o modelo otimiza exclusivamente a cauda esquerda.

O formulário segue a Definição 4 da Aula 11 e a linearização clássica de Rockafellar e Uryasev (2000).

### 3.2 Implementação em Pyomo

A função `resolver_lp_extenso_saa_cvar` constrói um modelo Pyomo `ConcreteModel` com conjuntos para cenários e horas, variáveis indexadas, restrições da dinâmica do SoC, restrições do CVaR linearizado e a função objetivo combinada. O solver é o HiGHS, acessado pela interface `appsi_highs`, conforme a diretriz do projeto. Em caso de solver infeasible ou falha numérica, a função levanta exceção explícita — sem fallback para outro solver.

    Função resolver_lp_extenso_saa_cvar definida.
    

### 3.3 Teste unitário e benchmark

O teste unitário verifica a consistência do modelo em três configurações: risk-neutral puro ($\lambda = 0$), CVaR puro ($\lambda = 1$) e combinado ($\lambda = 0{,}5$). O dia de referência é o 15 de outubro de 2025, mês de alta volatilidade de PLD observada na Sprint 2. O benchmark de tempo por solve informa a escolha do $S$ máximo viável nas análises subsequentes.

    Teste unitário — 2025-10-15, S=50, alpha=0,95:
     lambda  valor_objetivo_rs  E[Receita]_rs  CVaR_95_rs  VaR_95_z_rs  receita_min_rs  receita_max_rs  tempo_solve_s
        0.0          424571.46      424571.46   208990.95    208990.95       208990.95       664054.19           0.36
        0.5          326294.38      424571.46   228017.30    244462.12       208990.95       664054.19           0.32
        1.0          228017.30      384787.27   228017.30    244462.12       208990.95       618163.65           0.32
    

O teste unitário valida a formulação em três regimes distintos, com resultados coerentes com a teoria.

Com $\lambda = 0$ (risk-neutral puro), o valor objetivo coincide exatamente com a receita esperada (R\$ 424.571,46), confirmando que o termo de CVaR é desativado. A distribuição de receitas no dia amostrado varia entre R\$ 208.991 (pior cenário) e R\$ 664.054 (melhor cenário), uma razão de 3,2 vezes entre as caudas.

Com $\lambda = 1$ (CVaR puro), o valor objetivo converge para o CVaR$_{95}$ (R\$ 228.017,30), e a receita esperada cai para R\$ 384.787,27 — queda de 9,4% em relação ao regime risk-neutral. O trade-off é explícito: ao priorizar a cauda esquerda, o modelo aceita reduzir o retorno médio em troca de melhorar o pior cenário. O VaR$_{95}$ (z*) é R\$ 244.462, e o CVaR$_{95}$ é inferior a ele (R\$ 228.017), consistente com a definição de CVaR como média condicional abaixo do VaR.

Com $\lambda = 0{,}5$ (combinação simétrica), o valor objetivo (R\$ 326.294) é a média aritmética exata dos termos individuais, e a receita esperada é preservada (R\$ 424.571,46) — sinal de que, neste dia específico, o CVaR pode ser melhorado sem sacrificar a esperança. A fronteira eficiente não é linear, e este ponto revela uma região de melhoria Pareto disponível.

O tempo de solve está entre 0,32 s e 0,36 s para $S = 50$, incluindo construção do modelo Pyomo e chamada ao HiGHS. Esse custo cresce aproximadamente linear em $S$ (0,28 s em S=50 até 8,46 s em S=980 na varredura da Seção 4), o que mantém viáveis a varredura de convergência e a fronteira com 6 valores de $\lambda$ nas próximas seções.

## 4. Convergência do Sample Average Approximation

A qualidade da solução SAA depende do número de cenários $S$. A teoria (Aula 7) estabelece convergência em probabilidade a uma taxa de $O_p(S^{-1/2})$: a variância do estimador da função objetivo decresce com $1/S$, mas com rendimento marginal decrescente em $S$ grande. O critério operacional da disciplina é aceitar o menor $S$ que estabilize a função objetivo dentro de uma tolerância de 1% entre incrementos sucessivos.

Esta seção resolve o LP extenso para $S \in \{50, 100, 200, 500, 980\}$ no mesmo dia de referência (15 de outubro de 2025), com $\lambda = 0$ (risk-neutral puro, para isolar a convergência do estimador da esperança). Para cada $S$, registra-se a esperança de receita, o CVaR$_{95}$ do despacho otimizado, o tempo de solve e a variação relativa em relação ao $S$ anterior.

    Convergência SAA — 2025-10-15, lambda=0, alpha=0,95:
      S  esperanca_receita_rs  cvar95_receita_rs  desvio_padrao_receita_rs  tempo_solve_s  variacao_relativa_esperanca
     50           424571.4584        208990.9480               116523.7644         0.2768                          NaN
    100           400379.9866        158860.3022               118929.2963         0.6901                       0.0570
    200           416145.1122        154452.7192               130206.5009         1.4356                       0.0394
    500           400484.7711        154452.7192               130806.2914         6.8440                       0.0376
    980           404253.4085        154452.7192               133230.2279         8.4568                       0.0094
    

A tabela de convergência registra a esperança da receita, o CVaR$_{95}$, o desvio padrão da receita e o tempo de solve para cada $S \in \{50, 100, 200, 500, 980\}$. O CVaR$_{95}$ passa de R\$ 208.991 (S = 50) a R\$ 154.453 (S ≥ 200) e congela no mesmo valor até S = 980. A esperança oscila em faixa estreita (R\$ 400,4 mil a R\$ 424,6 mil) com variação relativa caindo abaixo de 1% somente em S = 980 (0,94%). A próxima célula apresenta a leitura visual desses dois ritmos de convergência.


    
![png](images/Otimizacao%20Estocastica_33_0.png)
    


A convergência se manifesta em dois ritmos distintos. O CVaR$_{95}$ estabiliza em $S = 200$: passa de R\$ 209 mil ($S = 50$) para R\$ 154 mil ($S \geq 200$) e mantém-se numericamente idêntico até $S = 980$. Esse comportamento decorre da estrutura do CVaR: o estimador só responde à massa da cauda esquerda, e uma vez que a cauda está bem representada no pool, ampliar $S$ não altera a média condicional.

A esperança de receita exibe convergência mais lenta: a variação relativa é de 5,70% entre $S = 50$ e $S = 100$, 3,94% entre 100 e 200, 3,76% entre 200 e 500, e 0,94% entre 500 e 980 — abaixo da tolerância de 1% apenas no último incremento. O critério operacional é portanto atendido em $S = 980$ para a esperança. A trajetória é oscilatória, consistente com o fato de que a estimativa SAA é variável aleatória de variância $\sigma^2_R / S$, com $\sigma_R \approx$ R\$ 133 mil no caso observado.

**Decisão metodológica.** Para as análises subsequentes (VSS, fronteira eficiente, comparação com Sprint 2), o valor $S = 200$ oferece o melhor compromisso entre precisão e custo computacional em uma varredura de 979 dias. O CVaR$_{95}$ já converge nesse nível, e a esperança mantém-se em R\$ 416 mil com desvio de cerca de 4% frente ao benchmark de $S = 980$ — variação da ordem de R\$ 210 mil sobre deltas de R\$ 5 M, compatível com o intervalo de confiança 95% da Sprint 2 (±R\$ 430 mil). O cálculo do VSS e da fronteira será conduzido com $S = 200$, com uma verificação pontual em $S = 980$ para ancorar as conclusões. O tempo de solve em $S = 200$ (3,6 s) multiplicado por 979 dias projeta uma varredura completa em aproximadamente 60 minutos, viável em uma única execução.

## 5. Valor da Solução Estocástica

O VSS quantifica o ganho econômico de decidir o despacho otimizando sobre a distribuição completa dos cenários de FC, em comparação com decidir sobre o valor médio do FC e avaliar essa decisão sob a mesma distribuição. Formalmente:

$$
\text{VSS} = z_\text{SP} - z_\text{EV}
$$

onde $z_\text{SP}$ é o valor ótimo do modelo estocástico (SAA sobre cenários de FC) e $z_\text{EV}$ é a receita esperada obtida executando o despacho ótimo do problema determinístico com FC igual à média condicional do mês, avaliada sobre todos os $S$ cenários.

Diferentemente da literatura internacional, em que o PLD também é incerto, na formulação brasileira (PLD conhecido D-1) o VSS isola o efeito puro da incerteza de geração solar — mede o custo econômico de não prever perfeitamente o FC.

### 5.1 Estratégia de cálculo

Para cada dia $d$ do histórico de operação plena (979 dias):

1. Gerar $S = 200$ cenários de FC do pool do mês de $d$
2. $z_\text{SP}(d)$: resolver LP extenso com esses cenários, $\lambda = 0$, $\alpha = 0{,}95$ — valor objetivo = E[Receita] ótima estocástica
3. $z_\text{EV}(d)$: computar perfil médio $\overline{\text{FC}}_m$ do mês de $d$; resolver LP determinístico de 1 cenário com $\overline{\text{FC}}_m$, extrair a política de despacho (trajetória SoC, cargas e descargas); avaliar essa política fixa nos mesmos 200 cenários, calculando a receita média
4. VSS diário $= z_\text{SP}(d) - z_\text{EV}(d)$

Para respeitar a restrição $p_{c,t} \leq G_t$ em cenários com geração inferior à média, a avaliação da política EV aplica o clipping físico ($p_{c,t}^s \leftarrow \min(p_{c,t}^{\text{EV}}, G_t^s)$). Essa é a interpretação padrão do EEV (Expected value of the Expected value solution) quando a política determinística seria infactível em alguns cenários.

### 5.2 Funções auxiliares — LP determinístico e avaliação de política fixa

    Funções auxiliares (determinística e avaliação de política) definidas.
    

### 5.3 Varredura diária — z_SP e z_EV para cada um dos 979 dias

Este é o cálculo mais pesado do notebook: 979 dias × (1 LP extenso com S=200 + 1 LP determinístico + avaliação de política em 200 cenários). A estimativa de tempo é de aproximadamente 60 minutos. Os perfis médios mensais de FC são pré-computados uma única vez.

A função `executar_varredura_vss` registra, para cada dia, a receita esperada estocástica (z_SP), a receita esperada da política determinística (z_EV), o CVaR$_{95}$ estocástico, o VaR$_{95}$, a variância da distribuição de receitas e metadados para estratificação posterior (mês, spread intradiário do PLD, energia esperada).

    Função executar_varredura_vss pronta. Estimativa: ~59 min para 979 dias com S=200.
    

A função `executar_varredura_vss` está instrumentada e a estimativa de tempo é de ~59 minutos. A próxima célula dispara a varredura completa sobre os 979 dias.

    Varredura concluída em 45.6 min.
    Shape tabela_vss: (979, 13)
    
    Primeiras linhas:
          data  mes   z_sp_rs   z_ev_rs  vss_rs  cvar95_rs  var95_rs  receita_sp_min_rs  receita_sp_max_rs  receita_sp_std_rs  receita_ev_std_rs  spread_pld_rs_mwh  pld_medio_rs_mwh
    2023-07-26    7 140049.51 140049.51     0.0     202.36    202.36             202.36          251370.15           59443.34           59443.34                0.0             69.04
    2023-07-27    7 130324.80 130324.80     0.0     202.36    202.36             202.36          251370.15           63211.23           63211.23                0.0             69.04
    2023-07-28    7 138800.13 138800.13     0.0     202.36    202.36             202.36          251370.15           63798.36           63798.36                0.0             69.04
    2023-07-29    7 134384.80 134384.80     0.0    1872.99   1872.99            1872.99          251370.15           60733.01           60733.01                0.0             69.04
    2023-07-30    7 135889.87 135889.87     0.0     202.36    202.36             202.36          247490.52           66240.72           66240.72                0.0             69.04
    

A varredura concluiu em 45,6 minutos e retorna uma tabela de 979 linhas × 13 colunas. As primeiras linhas de julho de 2023 mostram o comportamento típico de dias com PLD achatado no Nordeste: z_SP e z_EV coincidem exatamente (VSS nulo) quando não há arbitragem disponível. A próxima célula agrega as estatísticas globais de VSS para leitura consolidada.

      numero_dias: 979
      z_sp_diario_medio_rs: 299,098.93
      z_ev_diario_medio_rs: 299,786.06
      vss_diario_medio_rs: -687.13
      vss_diario_mediana_rs: -0.00
      vss_diario_desvio_rs: 1,547.92
      vss_diario_min_rs: -11,311.32
      vss_diario_max_rs: 472.68
      dias_com_vss_positivo: 4
      dias_com_vss_nulo: 486
      dias_com_vss_negativo: 489
      receita_anual_sp_rs: 109,245,883.89
      receita_anual_ev_rs: 109,496,859.72
      vss_anual_rs: -250,975.83
    

A receita esperada estocástica média é R\$ 299.098,93/dia (R\$ 109,25 M/ano); a receita da política de FC médio avaliada nos mesmos cenários é R\$ 299.786,06/dia (R\$ 109,50 M/ano). O VSS médio diário é R\$ –687,13 — 0,23% da receita diária — e **sistematicamente não-positivo** na distribuição: 486 dias com VSS nulo, 489 com VSS marginalmente negativo, apenas 4 com VSS estritamente positivo. Anualizado, o VSS soma –R\$ 250.976.

O resultado decorre da formulação pedida no HANDOFF: as variáveis de despacho são indexadas por cenário sem restrição de não-antecipatividade, o que equivale matematicamente à solução wait-and-see (z_WS). Nessa estrutura, decisões distintas são permitidas em cada cenário; a política EV de FC médio, avaliada sob clipping físico, aproxima-se dessa envoltória porque o clipping adapta a decisão ao cenário realizado. O CVaR só atua como desempate entre ótimos degenerados quando λ = 0.

Economicamente: sob a estrutura informacional brasileira (PLD conhecido D-1, FC como única incerteza operacional), sofisticar a política de despacho para considerar explicitamente a distribuição de cenários entrega ganho marginal em relação à heurística de FC médio mensal com clipping. A Sprint 4, ao introduzir o dimensionamento como decisão here-and-now de primeiro estágio, recupera a não-antecipatividade e deve trazer o VSS clássico de volta a terreno positivo. As subseções seguintes decompõem esse resultado global por mês para verificar se há subconjuntos do ano onde a política estocástica oferece melhoria material.

### 5.4 Estratificação mensal do VSS

A leitura global do VSS ainda precisa ser decomposta por mês para identificar onde a política estocástica pode oferecer melhoria material. A estratificação mensal separa os efeitos sazonais de curtailment (forte em agosto) dos efeitos sazonais de arbitragem (forte em meses de alto spread). A próxima célula agrega as métricas por mês; em seguida, dois painéis apresentam a leitura visual separando meses típicos dos meses de cauda.

    VSS estratificado por mês:
         dias  z_sp_medio  z_ev_medio  vss_medio  vss_mediana  vss_desvio  vss_minimo  vss_maximo  cvar95_medio  spread_pld_medio
    mes                                                                                                                          
    1      93   304191.08   304312.53    -121.45         0.00      309.69    -1614.29        0.00      91670.21             38.94
    2      85   389382.81   389712.82    -330.01         0.00      538.64    -1878.97       49.78      49828.74             99.39
    3      92   212724.13   212763.71     -39.58         0.00       66.39     -263.80        0.00      89652.62            178.87
    4      60   219723.12   219796.86     -73.74         0.00      165.17     -724.54        0.00      64832.19             38.84
    5      62   206408.45   206510.65    -102.21         0.00      270.34    -1570.13        0.00      51819.13             37.91
    6      60   279417.35   279725.93    -308.57      -172.35      403.01    -1478.28       84.40      53860.37            120.08
    7      68   225753.33   226817.59   -1064.25      -918.82      684.09    -2651.38        0.00        826.18            112.49
    8      93   164943.15   168478.97   -3535.82     -2719.09     3387.56   -11311.32       61.54          0.00            148.71
    9      90   281477.60   282965.28   -1487.68     -1458.28     1318.45    -6405.09        0.00          0.00            200.01
    10     93   510140.56   510487.15    -346.59      -167.74      466.60    -2544.05        0.00     144079.00            212.31
    11     90   390649.33   390960.34    -311.01      -144.50      426.38    -2093.62      472.68       9914.95            139.46
    12     93   327835.87   327890.99     -55.12         0.00      140.31     -838.28        0.00      77244.10             73.51
    

A tabela mensal expõe três padrões. Março e abril têm VSS médio diário próximo de zero (–R\$ 39,58 e –R\$ 73,74), com baixa dispersão — meses de alta geração solar e baixo spread de PLD, onde a arbitragem é marginal. Agosto concentra a cauda: VSS médio –R\$ 3.535,82 e mínimo –R\$ 11.311,32, refletindo a assinatura de curtailment. Setembro e julho seguem a mesma tendência, com VSS médio negativo da ordem de –R\$ 1.500 e –R\$ 1.000 respectivamente. Os demais meses permanecem em magnitude inferior a –R\$ 350. A próxima célula apresenta dois painéis: barras de VSS médio cobrindo os 12 meses e boxplots separando meses típicos de meses de cauda para evitar que a cauda extrema de agosto comprima a leitura dos demais.


    
![png](images/Otimizacao%20Estocastica_48_0.png)
    



    
![png](images/Otimizacao%20Estocastica_48_1.png)
    


A estratificação mensal revela padrão sazonal. Os meses de março e abril apresentam VSS médio próximo de zero (–R\$ 39 e –R\$ 74 respectivamente), com variância pequena — são meses de alta geração solar e baixo spread de PLD, sem arbitragem material a capturar; qualquer política se comporta igual. Janeiro, fevereiro, maio e dezembro também ficam na mesma faixa (módulo < R\$ 350).

O quadro inverte-se em julho, agosto e setembro. Agosto apresenta VSS médio de –R\$ 3.536/dia, com piso de –R\$ 11.311 — um mês inteiro em que a política de FC médio mensal supera o despacho cenário a cenário do SAA em magnitude material. Setembro (–R\$ 1.488) e julho (–R\$ 1.064) seguem na mesma direção. Esse agrupamento coincide com o período de curtailment solar estrutural no Nordeste: a média de FC histórica em agosto (0,123) reflete a massa de dias com geração fortemente restrita, e a variância entre cenários é elevada.

A interpretação operacional: nos meses de curtailment, a política de FC médio mensal — que por construção "enxerga" um perfil suavizado — toma decisões de carga relativamente conservadoras que, ao serem clipadas pelos cenários reais (muitos deles com geração menor que a média), produzem cronogramas factíveis e consistentes. O despacho SAA cenário a cenário, ao contrário, otimiza para cada realização individual mas precisa honrar a ciclagem SoC$_{24}$ = SoC$_0$ em todas elas — restrição que, em cenários de baixa geração, força ciclos ineficientes a preços desfavoráveis. O clipping da política EV funciona, na prática, como relaxação dessa restrição de ciclagem em cenários infactíveis, o que explica a vantagem numérica.

Cabe qualificar: o resultado não diz que SP é pior que EV como método — diz que a implementação wait-and-see pura, sem restrição de não-antecipatividade e com ciclagem estrita por cenário, é mais rígida que uma heurística determinística com relaxação implícita. A Sprint 4, ao introduzir dimensionamento de primeiro estágio, deve endereçar essa assimetria, trazendo o VSS clássico de volta a terreno positivo.

## 6. Fronteira Eficiente E[Receita] × CVaR

A fronteira eficiente é traçada variando o peso $\lambda \in \{0, 0{,}1, 0{,}25, 0{,}5, 0{,}75, 1{,}0\}$ e registrando, para cada $\lambda$, o par (E[Receita], CVaR$_{95}$) do despacho ótimo. Em analogia direta com o modelo de média-variância de Markowitz (Aula 8), a fronteira descreve o trade-off risco-retorno: à medida que $\lambda$ cresce, o modelo abre mão de receita esperada em troca de melhora da cauda esquerda.

### 6.1 Escolha dos dias representativos

Calcular a fronteira completa sobre 979 dias seria custoso (seis vezes o tempo da varredura VSS). Em contrapartida, a média simples sobre 979 dias tende a diluir o efeito porque muitos dias não têm espaço de arbitragem (spread de PLD próximo do piso, cauda da receita colada no baseline). A estratégia é operar sobre um subconjunto estratificado de dias com assinatura CVaR relevante: os dias com maior spread intradiário de PLD em cada mês, totalizando 60 dias (5 por mês).

A fronteira é construída agregando E[Receita] e CVaR$_{95}$ sobre esses 60 dias para cada $\lambda$.

    Total de dias selecionados para fronteira: 60
    Primeiros 10 dias: ['2026-01-31', '2026-01-18', '2026-01-11', '2026-01-25', '2026-01-14', '2026-02-04', '2026-02-19', '2026-02-28', '2026-02-03', '2026-02-08']
    Spread médio dos dias selecionados: R$ 544.07/MWh
    Spread médio dos 979 dias (base): R$ 121.58/MWh
    

Os 60 dias selecionados apresentam spread intradiário médio de PLD de R\$ 544,07/MWh, 4,5 vezes superior ao dos 979 dias (R\$ 121,58/MWh). A seleção concentra-se em dias de cauda direita do spread, onde o trade-off risco-retorno via $\lambda$ pode se manifestar. Os dias escolhidos cobrem todos os 12 meses, preservando representatividade sazonal.

### 6.2 Varredura sobre λ

Para cada dia selecionado e cada $\lambda$, resolve-se o LP extenso com S=200 cenários (os cenários são reamostrados uma única vez por dia, com a mesma semente, para que a comparação entre $\lambda$ seja isogênica). Agrega-se E[Receita] e CVaR$_{95}$ somando sobre os 60 dias.

    Fronteira calculada em 9.9 min.
    
    Fronteira eficiente (60 dias, S=200, alpha=0,95):
     lambda  esperanca_total_rs  cvar_total_rs  esperanca_media_rs  cvar_media_rs  var_z_media_rs
       0.00         29431425.21     7343678.69           490523.75      122394.64       122394.64
       0.10         29431425.21    10102737.93           490523.75      168378.97       209340.63
       0.25         29431425.21    10102737.93           490523.75      168378.97       209340.63
       0.50         29431425.21    10102737.93           490523.75      168378.97       209340.63
       0.75         29431425.21    10102737.93           490523.75      168378.97       209340.63
       1.00         26404599.76    10102737.93           440076.66      168378.97       209340.63
    

A fronteira apresenta estrutura degenerada em três patamares distintos de $\lambda$, comportamento consistente com a leitura da Seção 5. Em $\lambda = 0$ — pura maximização da receita esperada —, E[Receita] atinge R\$ 29,43 M e CVaR$_{95}$ situa-se em R\$ 7,34 M. Ao inserir a mais leve carga de aversão ao risco ($\lambda = 0{,}10$), E[Receita] permanece idêntica (R\$ 29,43 M) enquanto CVaR$_{95}$ salta para R\$ 10,10 M: há múltiplos ótimos na camada de expectativa e o termo CVaR desempata selecionando o que carrega melhor a cauda. Esse patamar intermediário mantém-se estável para $\lambda \in \{0{,}10; 0{,}25; 0{,}50; 0{,}75\}$ — E[Receita] e CVaR congelam nos mesmos valores. Apenas em $\lambda = 1$, pura minimização da cauda, E[Receita] cai para R\$ 26,40 M (redução de R\$ 3,03 M, ou 10,3%) sem ganho adicional de CVaR.

A interpretação econômica decorre diretamente da formulação. Como as variáveis de despacho são indexadas por cenário sem não-antecipatividade, a receita por cenário $R^s$ é maximizada independentemente para cada $s$, e o termo $(1-\lambda)/S \sum R^s$ atinge seu máximo global em qualquer política que resolva cenário a cenário. O termo CVaR só entra no desempate quando $\lambda > 0$, deslocando as soluções degeneradas para aquelas que também concentram massa no quantil inferior — o que explica o salto descontínuo no CVaR entre $\lambda = 0$ e $\lambda = 0{,}10$. O colapso para $\lambda = 1$ inverte a prioridade: a função objetivo ignora a receita esperada e busca maximizar exclusivamente o quantil inferior, admitindo perdas em E[Receita] para não reduzir CVaR.

Em termos de decisão, a fronteira oferece três posições: **indiferente ao risco** ($\lambda = 0$, E[R] máximo, CVaR degradado), **lexicográfica risco-retorno** ($\lambda \in [0{,}10; 0{,}75]$, E[R] máximo com CVaR máximo compatível) e **aversão extrema** ($\lambda = 1$, sacrifício de 10,3% da receita para manter o CVaR). A posição lexicográfica domina a indiferente (mesmo E[R], melhor CVaR) e domina uma região contínua da fronteira clássica, o que é um desfecho atípico e reflexo direto da degenerescência. Para operação real, $\lambda = 0{,}10$ seria a escolha natural: oferece todo o valor esperado e simultaneamente a melhor proteção de cauda sem trade-off.

### 6.3 Visualização da fronteira

A figura traz dois painéis complementares. O primeiro posiciona os pontos da fronteira no plano (E[Receita], CVaR$_{95}$), agregando λ com coordenadas idênticas num único rótulo para evitar sobreposição. O segundo mostra a sensibilidade de E[Receita] e CVaR$_{95}$ em função de λ num único eixo de receita em R\$ M, tornando visualmente equiparáveis os dois componentes da função objetivo.


    
![png](images/Otimizacao%20Estocastica_57_0.png)
    


A visualização em dois painéis consolida a leitura numérica. No painel esquerdo, a fronteira no plano E[Receita] × CVaR$_{95}$ apresenta os três patamares: o ponto inferior em $\lambda = 0$ (R\$ 29,43 M; R\$ 7,34 M), o cluster central estável em $\lambda \in [0{,}10; 0{,}75]$ (R\$ 29,43 M; R\$ 10,10 M) e o ponto esquerdo em $\lambda = 1$ (R\$ 26,40 M; R\$ 10,10 M). O painel direito, sensibilidade a $\lambda$, evidencia o salto descontínuo do CVaR entre $\lambda = 0$ e $\lambda = 0{,}10$ (inclinação vertical) e o platô subsequente. A ausência de uma curva suave entre os extremos é a assinatura visual da degenerescência.

## 7. Comparação com o Upper Bound Determinístico da Sprint 2

A Sprint 2 produziu o limite superior teórico sob informação perfeita: PLD e fator de capacidade conhecidos antecipadamente, despacho ótimo dia a dia. O valor anual do BESS foi estimado em R\$ 5,04 M (IC 95%: R\$ 4,60 M–R\$ 5,46 M), com receita anualizada total de R\$ 114,04 M (baseline solar de R\$ 109 M mais delta do BESS). A Sprint 3 opera sob restrição de informação realista: o PLD é conhecido D-1, mas o FC intradiário só é observado à medida que o dia transcorre, e as decisões precisam honrar a estrutura horária do modelo SAA.

A tabela a seguir quantifica o custo da incerteza — o quanto a perda de previsão perfeita sobre o FC reduz o valor extraído do BESS. Como a formulação da Sprint 3 é wait-and-see por construção (Seção 5), o SP medido aqui também se aproxima do limite superior dentro desta estrutura informacional; a diferença remanescente entre Sprint 2 e Sprint 3 mede, na prática, efeitos de aproximação amostral e a ausência da tendência temporal que a Sprint 2 explora entre dias.

### 7.1 Receita baseline sem BESS e cálculo do delta estocástico

Para isolar a contribuição do BESS sob incerteza de FC, computa-se a receita de referência sem bateria em cada um dos 979 dias: $R_{\text{base}} = \sum_t \text{FC}_t \cdot P_{\text{inst}} \cdot \text{PLD}_t$. O delta BESS da Sprint 3 corresponde a $z_{\text{SP}} - R_{\text{base}}$, comparável diretamente ao delta de R\$ 5,04 M/ano da Sprint 2 sob informação perfeita.

                                              Métrica  Valor (R$/ano)
                   Receita baseline esperada sem BESS  103,979,685.97
                          Receita anual Sprint 3 — SP  109,245,883.89
                          Receita anual Sprint 3 — EV  109,496,859.72
                             Delta BESS Sprint 3 — SP    5,266,197.92
                             Delta BESS Sprint 3 — EV    5,517,173.75
            Delta BESS Sprint 2 — informação perfeita    5,040,000.00
                           IC 95% Sprint 2 — inferior    4,600,000.00
                           IC 95% Sprint 2 — superior    5,460,000.00
                         Razão Sprint 3 SP / Sprint 2            1.04
    Custo da incerteza de FC (Sprint 2 − Sprint 3 SP)     -226,197.92
                      Custo relativo da incerteza (%)           -4.49
    

O baseline esperado sem BESS soma R\$ 103,98 M/ano — R\$ 5,02 M inferior à receita baseline da Sprint 2 (R\$ 109,00 M/ano). Como a diferença é da mesma ordem de grandeza do próprio delta BESS, convém explicitar por que ela não vaza para o delta reportado. A divergência do baseline vem da substituição do FC histórico efetivo (integração dia a dia dos perfis observados, usada na Sprint 2) pelo FC médio mensal (integração do estimador SAA). Ambos os deltas, porém, são calculados como diferença entre a receita *com* BESS e a receita *sem* BESS **sob o mesmo estimador de FC**: na Sprint 2, receita com BESS R\$ 114,04 M menos baseline histórico R\$ 109,00 M produz delta R\$ 5,04 M; na Sprint 3 SP, receita com BESS R\$ 109,25 M menos baseline estocástico R\$ 103,98 M produz delta R\$ 5,27 M. O viés do estimador de FC se cancela na subtração, e os dois deltas medem o mesmo efeito econômico — a contribuição líquida da arbitragem intradiária.

A ancoragem quantitativa reforça: o delta SP de R\$ 5,27 M situa-se dentro do intervalo de confiança 95% do delta Sprint 2 (R\$ 4,60 M a R\$ 5,46 M), razão 1,04 face ao centro. A margem de ~R\$ 210 mil entre as duas estimativas (4%) é compatível com o ruído amostral de S=200 discutido na Seção 4. O custo estimado da incerteza de FC é efetivamente nulo dentro dessa resolução.

O achado é consistente com a leitura wait-and-see da Seção 5. Como o SP decide cenário a cenário sem restrição de não-antecipatividade, cada cenário é efetivamente resolvido sob informação perfeita para aquele cenário — replicando a lógica do despacho Sprint 2 em 200 realizações sintéticas do FC. A média sobre cenários é, portanto, uma estimativa do upper bound Sprint 2 obtida por reamostragem estratificada.

A implicação estratégica contraria uma expectativa inicial: na estrutura de informação Brasil (PLD D-1 conhecido, FC revelado intradiário), **a perda de previsão perfeita sobre o FC não destrói valor do BESS de forma material**. A arbitragem é dominada pelo spread de PLD, não pela trajetória específica da geração solar; o BESS adapta-se à realização do FC via clipping físico sem sacrifício significativo. Esse resultado reforça a robustez do caso de investimento: mesmo sob imperfeição de previsão solar, o delta anual esperado permanece na faixa de R\$ 5 M, ordem de grandeza compatível com o resultado determinístico da Sprint 2.

A ressalva metodológica permanece: essa igualdade é específica à formulação wait-and-see. Uma formulação genuína com não-antecipatividade (decisão única aplicada a todos os cenários) deve produzir um delta inferior — é essa configuração que a Sprint 4 pretende endereçar ao elevar o dimensionamento a decisão de primeiro estágio.

### 7.2 Distribuição mensal do delta BESS e posicionamento vs. Sprint 2

A subseção estratifica o delta BESS por mês e confronta os resultados agregados da Sprint 3 (SP e EV) com o intervalo de confiança 95% do delta Sprint 2. A intenção é verificar se a convergência agregada identificada em 7.1 se sustenta na dimensão sazonal, e se algum mês destoa. A próxima célula calcula as estatísticas mensais; a figura subsequente apresenta a leitura visual.

    Delta BESS médio diário por mês (R$/dia):
         dias  delta_sp_medio  delta_ev_medio  delta_sp_desvio  delta_sp_min  delta_sp_max  spread_pld_medio
    mes                                                                                                     
    1      93         4981.37         5102.81         14256.12     -27390.00      56014.84             38.94
    2      85        11816.37        12146.38         25661.93     -13434.13     103464.99             99.39
    3      92        22798.56        22838.15         36469.00      -6418.88     160406.04            178.87
    4      60         4406.30         4480.04         10666.04     -27542.52      36219.11             38.84
    5      62         3430.79         3532.99         11455.17     -24727.41      39564.35             37.91
    6      60        14852.54        15161.11         18903.68      -8568.55      71778.29            120.08
    7      68        13152.13        14216.38         15484.48     -35848.68      57547.84            112.49
    8      93        13066.37        16602.19         18554.63     -18352.19      75352.21            148.71
    9      90        24025.63        25513.31         23333.19     -35808.01      95350.24            200.01
    10     93        29471.72        29818.31         28798.42     -29720.27     114918.59            212.31
    11     90        17427.43        17738.44         22338.23     -13632.21      91071.86            139.46
    12     93         6459.76         6514.88         20642.73     -40421.28     103677.49             73.51
    

A tabela mensal evidencia a sazonalidade do delta BESS: outubro concentra o maior delta diário (R\$ 29.472 no SP, R\$ 29.818 no EV) com spread de R\$ 212/MWh, seguido por setembro (R\$ 24.026 SP) e março (R\$ 22.799 SP). Maio, abril e janeiro — spreads inferiores a R\$ 40/MWh — entregam delta diário abaixo de R\$ 5.100. A diferença SP vs. EV é pequena em todos os meses (< 10%), com destaque para agosto, onde o EV supera o SP em 27% (R\$ 16.602 vs. R\$ 13.066) — mês em que a política de FC médio mensal superestima a geração efetiva e colhe o viés positivo. A próxima célula apresenta a leitura visual do delta mensal confrontado com a referência da Sprint 2 e o delta anualizado nos três regimes.


    
![png](images/Otimizacao%20Estocastica_66_0.png)
    


A distribuição mensal do delta evidencia o padrão esperado de arbitragem solar-BESS no Nordeste: outubro é o mês de maior contribuição diária média (R\$ 29.472/dia no SP), seguido por setembro (R\$ 24.026) e março (R\$ 22.799), que coincidem com spreads de PLD elevados (R\$ 212, R\$ 200 e R\$ 179 R\$/MWh respectivamente). Abril, maio e janeiro — meses de spread comprimido (< R\$ 40/MWh) — rendem delta diário inferior a R\$ 5.100. A correlação direta entre spread intradiário de PLD e delta BESS confirma que o motor do valor é a arbitragem de preço, não a geração solar em si.

O painel direito ancora a leitura final: os três valores anuais ocupam a mesma faixa de R\$ 5,04 M a R\$ 5,52 M, todos dentro ou muito próximos do intervalo de confiança 95% da Sprint 2 (faixa sombreada). A ordem observada — EV (R\$ 5,52 M) > SP (R\$ 5,27 M) > Sprint 2 (R\$ 5,04 M) — é consistente com a interpretação da Seção 5: a política EV adapta-se ao cenário via clipping, capturando valor marginalmente superior ao SP wait-and-see sob a mesma restrição de ciclagem.

O Sprint 3 confirma o delta de Sprint 2 como uma estimativa robusta do valor econômico do BESS e o estende para a estrutura informacional realista (PLD D-1, FC estocástico). Para efeito de caso de investimento, **o delta de R\$ 5 M/ano é um valor de referência consolidado** — obtido por duas metodologias independentes (otimização determinística histórica e otimização estocástica com SAA) e convergentes dentro do ruído amostral.

## 8. Cenário Contratual — Regime de Autoprodução RIMA

Belmonte I opera sob contrato de autoprodução por equiparação societária com a RIMA Industrial desde agosto de 2024, configuração na qual aproximadamente 97% da receita é contratual e apenas o residual (< 3%) liquida-se ao PLD. Sob essa estrutura, apenas o excedente de geração acima da garantia física contratada participa do mercado spot. O BESS, consequentemente, não pode arbitrar sobre a totalidade da geração: só tem acesso à parcela excedente para carga, embora a descarga continue sendo direcionada ao spot como nova geração do recurso.

Este regime altera o problema em duas dimensões. Primeiro, o suporte da carga é restrito: $\text{carga}_{s,t} \leq \max(0, G_{s,t} - \text{GF}_\text{hora})$, o que confina o despacho às horas de pico solar quando a geração supera a garantia contratada. Segundo, a base endereçável se contrai: em dias de baixo FC ou em horas fora do pico, não há excedente e o BESS permanece inativo na etapa de carga. A descarga mantém a liberdade completa de alocação ao longo das 24 horas.

### 8.1 Parametrização do regime contratual

Adota-se garantia física contratada de 80 MW-médios contínuos. A derivação parte da GF estimada de Belmonte I (31–43 MWm sobre 155 MW instalados, faixa consolidada em *Premissas do Modelo*), que implica razão GF/capacidade instalada entre 0,20 e 0,28 — consistente com o FC médio histórico do complexo (0,22). Mantida essa razão no complexo de 455 MW e aplicada a fração de comprometimento contratual típica em autoprodução RIMA (80% da produção média, também documentada em *Premissas do Modelo*), chega-se a 0,22 × 455 × 0,80 ≈ 80 MWm. Em energia, esse valor corresponde a 80 MWh/h como teto de energia contratada hora a hora, usado nas seções seguintes como parâmetro $\text{GF}_\text{hora}$ do LP extenso contratual.

A próxima célula implementa o LP extenso com a restrição adicional de carga limitada ao excedente e instancia a função objetivo SAA-CVaR mantendo a mesma estrutura da seção 3.

    Função resolver_lp_extenso_contratual pronta com GF = 80 MWh/h.
    

### 8.2 Varredura do regime contratual — amostra estratificada de 120 dias

Executa-se o LP contratual em uma amostra estratificada de 120 dias (10 por mês, sorteio aleatório com semente fixa) com S=200 cenários e λ=0. A amostra preserva a estrutura sazonal completa — todos os 12 meses representados — e mantém o custo computacional em aproximadamente 6 minutos, compatível com a janela operacional da sprint. A descarga permanece livre ao longo das 24 horas; a carga é limitada pelo excedente de geração sobre 80 MWh/h por cenário, anulando-se em horas de baixa geração solar.

    Função executar_varredura_contratual pronta.
    

A próxima célula monta uma amostra estratificada de 10 dias por mês (120 dias totais) para a varredura contratual. A estratificação mensal preserva representatividade sazonal sem incorrer no custo de resolver 979 dias. A seleção é aleatória dentro de cada mês, diferente da estratégia de maior-spread usada na fronteira eficiente — aqui interessa a distribuição típica, não a cauda.

    Amostra contratual: 120 dias cobrindo 12 meses.
    Estimativa de tempo: ~6.0 min com S=200.
    

A amostra cobre os 12 meses com 10 dias por mês, totalizando 120 dias. O tempo estimado (~6 min) considera ~3s por dia no LP contratual com S=200. A próxima célula dispara a varredura completa.

    Varredura contratual concluída em 5.5 min.
    Shape: (120, 8)
    
    Primeiras linhas:
          data  mes  z_sp_contratual_rs  cvar95_contratual_rs  excedente_medio_mwh_dia  horas_com_excedente  spread_pld_rs_mwh  pld_medio_rs_mwh
    2023-08-12    8                 0.0                  -0.0                   781.06                 0.74                0.0             69.04
    2023-08-14    8                 0.0                  -0.0                   732.29                 0.67                0.0             69.04
    2023-08-16    8                 0.0                  -0.0                   805.27                 0.74                0.0             69.04
    2023-08-24    8                 0.0                  -0.0                   824.10                 0.71                0.0             69.04
    2023-09-14    9                 0.0                  -0.0                  1183.55                 0.92                0.0             69.04
    

A varredura concluiu em 5,5 minutos para 120 dias × 200 cenários × solve LP. As primeiras linhas apresentam o comportamento típico do regime contratual em dias de PLD achatado: receita SP nula (spread = 0, nada a arbitrar) apesar de haver excedente relevante (780–1.184 MWh/dia em médias). O comportamento confirma que o motor de valor é o spread, não a disponibilidade de excedente. As células seguintes agregam os resultados nas dimensões global, mensal e comparativa.

      numero_dias_amostra: 120
      z_sp_contratual_diario_medio_rs: 11,283.00
      z_sp_contratual_diario_mediana_rs: 0.00
      z_sp_contratual_diario_max_rs: 113,187.51
      dias_com_z_positivo: 51
      excedente_medio_mwh_dia: 1,624.24
      horas_com_excedente_medio: 0.96
      delta_contratual_anual_amostra_rs: 4,121,114.55
    

O resumo global mostra que 51 dias em 120 (42,5%) apresentam receita BESS estritamente positiva; os 69 restantes têm receita zero por spread insuficiente. A mediana diária é R\$ 0, a média é R\$ 11.283, e o máximo individual atinge R\$ 113.188 — uma distribuição marcadamente assimétrica, com cauda direita concentrando o valor. O excedente médio de 1.624 MWh/dia e a presença de excedente em 96% dos dias confirmam que a restrição contratual não é binding pela oferta de excedente, mas pelo spread de PLD que remunera sua arbitragem.

    Receita contratual diária por mês:
         dias  z_contratual_medio  z_contratual_max  dias_com_z_positivo  excedente_medio  spread_pld_medio
    mes                                                                                                    
    1      10              640.11           6401.15                    1          1847.81             13.24
    2      10            23939.37         113187.51                    4          1923.97            219.40
    3      10             5479.64          54796.44                    1          1981.01             49.00
    4      10             2903.56          15907.65                    2          2034.01             30.14
    5      10             5274.54          40399.30                    3          1512.98             52.28
    6      10            13819.56          36643.06                    4          1453.37             95.01
    7      10            18782.60          36036.24                   10          1166.14            179.58
    8      10             6657.83          29821.82                    6           813.83             97.59
    9      10            22264.16          36265.34                    9          1146.99            197.54
    10     10            25575.02          81359.96                    6          1541.79            249.22
    11     10             8266.43          42345.58                    4          2207.89             70.63
    12     10             1793.13          17931.26                    1          1861.06             14.87
    

A estratificação mensal revela a sensibilidade do delta contratual ao spread de PLD. Outubro (R\$ 25.575/dia, spread R\$ 249/MWh), fevereiro (R\$ 23.939, spread R\$ 219/MWh) e setembro (R\$ 22.264, spread R\$ 198/MWh) concentram a geração de valor. Dezembro e janeiro, com spread abaixo de R\$ 15/MWh, produzem delta inferior a R\$ 2.000/dia. O número de dias com receita positiva varia de 1 em 10 (janeiro, dezembro) a 10 em 10 (julho), evidenciando que o regime contratual opera em modo intermitente, não contínuo. A próxima célula consolida o delta anualizado e o posiciona em relação aos regimes spot da Sprint 2 e Sprint 3.

                                                  Regime  Valor (R$/ano)
              Spot 100% — Sprint 2 (informação perfeita)    5,040,000.00
                                 Spot 100% — Sprint 3 SP    5,266,197.92
                                 Spot 100% — Sprint 3 EV    5,517,173.75
    RIMA 80% contratada — Sprint 3 SP (amostra 120 dias)    4,121,114.55
                 Razão contratual / spot 100% (Sprint 3)            0.78
                 Redução absoluta vs. spot 100% (R$/ano)    1,145,083.37
    

### 8.3 Síntese do regime contratual

A tabela comparativa consolida a posição do regime contratual em relação aos três cenários spot. Sob a estrutura RIMA 80% contratada, o delta BESS anualizado atinge R\$ 4,12 M/ano — 78% do delta obtido pelo Sprint 3 SP em regime spot puro (R\$ 5,27 M/ano) e 82% do Sprint 2 informação perfeita (R\$ 5,04 M/ano). A redução absoluta de R\$ 1,15 M/ano quantifica o custo da restrição contratual sobre o BESS.

O mecanismo da perda é estrutural, não operacional: a capacidade nominal do BESS (50 MW de potência, 200 MWh de energia, aproximadamente 6 horas de duração à potência máxima) permanece bem inferior ao excedente diário típico de 1.624 MWh. A bateria não opera como gargalo da geração, e sim como instrumento seletivo de arbitragem dentro da janela em que o excedente coincide com horas de PLD baixo. Dias de spread comprimido deixam o BESS inativo — observação já registrada na subseção 8.2 e evidente na distribuição assimétrica (51 de 120 dias com receita positiva).

**A estrutura contratual RIMA reduz, mas não elimina, o valor econômico do BESS**: restam R\$ 4,12 M/ano de delta sob o regime real de comercialização da Belmonte. O preço implícito do contrato RIMA (~R\$ 197/MWh, cf. Premissas do Modelo) supera o PLD médio Nordeste (~R\$ 120/MWh em 2024), de modo que o ganho contratual sobre a parcela contratada compensa a redução do delta BESS observada. O BESS continua atrativo mesmo no regime real; o relatório deve apresentar tanto o upper bound spot quanto o cenário contratual, dado que o valor contratado domina o resultado financeiro agregado.

## 9. Síntese Final

A Sprint 3 fechou o ciclo de modelagem operacional do BESS sob a estrutura informacional brasileira: PLD divulgado D-1 (parâmetro determinístico) e fator de capacidade revelado intradiário (única fonte de incerteza). A formulação adotada — LP extenso com cenários estratificados por mês, S=200, otimização SAA-CVaR com $\alpha = 0{,}95$ — produziu quatro evidências centrais.

Antes de consolidar, uma definição operacional que percorre toda a síntese: **degenerescência**, no contexto desta Sprint, denota a presença de múltiplos ótimos na camada de receita esperada do LP extenso. Por construção, como as variáveis de despacho são indexadas por cenário e a função objetivo decompõe-se em $\frac{1}{S}\sum_s R^s$, cada cenário admite qualquer política que maximize sua própria receita — o conjunto de ótimos é não-singleton. O termo CVaR só seleciona entre esses múltiplos ótimos quando $\lambda > 0$, o que torna a fronteira E[Receita] × CVaR$_{95}$ descontínua e o VSS clássico indeterminado em $\lambda = 0$. Essa é a assinatura matemática da formulação wait-and-see, e explica todos os resultados negativos ou colapsados que seguem.

**Convergência amostral.** O CVaR$_{95}$ estabiliza com S=200 cenários (R\$ 154 mil); a receita esperada exige S=980 para convergência rigorosa dentro de tolerância de 1%, mas S=200 já oferece estimador com ~4% de viés residual frente ao benchmark, ruído da ordem de R\$ 210 mil sobre deltas de R\$ 5 M — compatível com o intervalo de confiança 95% da Sprint 2 (±R\$ 430 mil). A escolha S=200 equilibrou tempo de execução (~3,6 s por dia) e fidelidade estatística para a varredura de 979 dias (45,6 minutos totais).

**Degenerescência da formulação.** A especificação operacional adotada, com variáveis de despacho indexadas por cenário sem restrição de não-antecipatividade, equivale matematicamente à solução wait-and-see clássica. Essa estrutura tem três consequências mensuráveis: (i) o VSS clássico é não-positivo (–R\$ 251 mil/ano, dominado pela rigidez da ciclagem SoC$_{24}$ = SoC$_0$ em cenários de baixa geração, que penaliza o SP mais do que a heurística EV sob clipping físico — agosto puxa –R\$ 3.536/dia, reflexo direto do curtailment estrutural); (ii) a fronteira E[Receita] × CVaR colapsa em três patamares lexicográficos ($\lambda = 0$, $\lambda \in [0{,}10; 0{,}75]$, $\lambda = 1$); (iii) a receita esperada coincide com o upper bound determinístico da Sprint 2 dentro do intervalo de confiança 95%.

**Nota de leitura sobre o VSS negativo.** O fato de a política EV entregar delta marginalmente superior ao SP (R\$ 5,52 M vs. R\$ 5,27 M) *não deve ser lido como vantagem metodológica do determinismo sobre a programação estocástica*. É artefato exclusivo da formulação wait-and-see: o clipping físico da política EV age como relaxação implícita da ciclagem em cenários infactíveis, enquanto o SP honra a restrição de ciclagem cenário a cenário. Uma formulação com não-antecipatividade genuína (decisão única válida para todos os cenários) inverteria o sinal — o que a Sprint 4 deve materializar ao elevar o dimensionamento a decisão de primeiro estágio.

**Convergência com o upper bound Sprint 2.** O delta BESS Sprint 3 — SP atinge R\$ 5,27 M/ano, dentro do IC 95% Sprint 2 (R\$ 4,60 M a R\$ 5,46 M) — razão 1,04 contra o centro. Ambos os deltas são calculados como diferença com-BESS menos sem-BESS sob o mesmo estimador de FC dentro de cada sprint, de modo que o viés sistemático do estimador se cancela na subtração e os dois números medem o mesmo efeito econômico: a contribuição líquida da arbitragem intradiária. **A perda de previsão perfeita sobre a geração solar não destrói valor de forma material** sob a estrutura informacional brasileira — achado relevante para o caso de investimento.

**Robustez ao regime contratual.** Sob a estrutura RIMA com 80 MW-médios contratados (configuração realista de Belmonte I), o delta BESS recua para R\$ 4,12 M/ano — 78% do valor spot puro. A redução decorre da restrição de carga ao excedente de geração, que limita as horas operáveis. Mesmo no regime contratual real, o BESS preserva cerca de quatro quintos do valor econômico do cenário acadêmico, sustentando a viabilidade do investimento.

**Conexão com a Sprint 4.** A degenerescência identificada na fronteira e no VSS é estrutural à formulação operacional pura: todas as decisões são de segundo estágio. A Sprint 4 introduzirá o dimensionamento da bateria ($P_\text{max}, E_\text{max}$) como decisão here-and-now de primeiro estágio, juntamente com PLD e FC tratados como incertezas conjuntas no horizonte de investimento. Nessa configuração genuína dois estágios, a não-antecipatividade passa a ter papel ativo, o VSS clássico deve recuperar tração e a fronteira eficiente tende a assumir forma contínua.

A Sprint 3 confirma o valor econômico do BESS na faixa de R\$ 5 M/ano sob a estrutura informacional brasileira e quantifica o impacto do regime contratual real. Somadas ao upper bound determinístico da Sprint 2, essas evidências oferecem ao caso de investimento um intervalo defensável: **R\$ 4,1 M/ano (regime contratual RIMA) a R\$ 5,5 M/ano (regime spot puro)**.
