# Competition vs. Coordination: Optimising Wind, Solar and Batteries in Renewable Energy Zones

**Autores:** Paul Simshauser (Griffith University; University of Cambridge)
**Publicacao:** Centre for Applied Energy Economics & Policy Research, Working Paper Series 2024-06
**Ano:** Outubro 2024

---

## Sintese do Paper

O paper investiga o mix otimo de eolica, solar fotovoltaica e baterias dentro de Renewable Energy Zones (REZs) na Australia, comparando dois regimes de acesso a transmissao (open access vs. priority access) e duas formas de organizacao industrial de baterias (portfolio coordenado vs. rival competitivo). O modelo utiliza dados horarios de vento, irradiacao solar e precos spot do NEM (National Electricity Market) australiano para a regiao de Western Downs, Queensland, ao longo de cinco anos (2017-2021).

A metodologia combina um modelo de project finance (para derivar custos nivelados de entrada de cada tecnologia) com um modelo de otimizacao de REZ estruturado como um jogo de Stackelberg. O transmission planner (lider) maximiza o bem-estar, enquanto geradores renovaveis competem via Nash-Cournot nos niveis de investimento e despacho. Precos spot sao ajustados dinamicamente para capturar efeitos de merit order conforme a capacidade VRE varia. Cerca de 300 iteracoes por cenario produzem resultados de equilibrio.

Os resultados centrais sao: (i) open access gera 23% mais energia que priority access para a mesma infraestrutura de transmissao; (ii) baterias coordenadas (portfolio) aumentam a produtividade da REZ, enquanto baterias rivais a reduzem ao competir por capacidade de transmissao escassa; (iii) baterias entrantes precoces tendem a se superdimensionar em MW e subdimensionar em duracao, prejudicando a entrada futura de VRE.

## Metodologia e Modelo

O REZ Optimisation Model opera em dois niveis temporais. No horizonte de planejamento, decide a capacidade instalada de eolica, solar e bateria. No horizonte operacional, despacha esses ativos hora a hora ao longo de cinco anos, respeitando limites sazonais de transferencia da linha de transmissao (275 kV duplo circuito, com ratings de 1.536 MW no verao a 1.916 MW no inverno).

**Funcao objetivo:** maximizar producao total (proxy de welfare) ou lucro, conforme o regime de acesso.

**Restricoes principais:**
- Despacho limitado pela capacidade instalada e disponibilidade do recurso (Eq. 2)
- Fluxo agregado na linha de transmissao nao excede o rating sazonal (Eq. 3)
- Curtailment medio da frota nao ultrapassa limites de "bankability" — 5% para eolica, 8% para solar (Eq. 4)
- Todos os projetos devem atingir retorno normal sobre o capital (Eq. 5)

**Baterias rival (Eq. 7):** maximizam arbitragem comprando no preco minimo diario e vendendo no maximo, limitadas a 1 ciclo/dia.

**Baterias portfolio (Eq. 8):** durante congestao na REZ, tratam o preco local como zero e carregam com energia que seria curtailed, alem de suspender despacho para nao agravar congestao.

**Custos de entrada usados:**
- Eolica: $93/MWh (ACF = 35%)
- Solar PV: $68/MWh (ACF = 26,5%)
- Bateria: $11,0/MW/h para a 1a hora + $4,5/MW/h por hora adicional

O modelo internaliza coeficientes de regressao horaria de Goncalves e Menezes (2022) para ajustar precos spot conforme a capacidade VRE muda — capturando canibalizacao de precos e efeitos de merit order.

## Resultados Principais

- **Open access vs. priority access (sem bateria):** open access produz ~8.700 GWh/a com ~2.050 MW eolica + ~1.400 MW solar; priority access produz ~7.100 GWh/a com ~1.750 MW eolica + ~950 MW solar. Diferenca de 23% na producao.
- **Welfare:** open access gera +$134M/a em excedente do consumidor e +$70M/a liquidos em excedente do produtor vs. priority access (Tab. 6).
- **Curtailment marginal vs. medio:** a taxa marginal de curtailment cresce 3-4x mais rapido que a media. Com 2.200 MW de eolica, o ACF medio cai de 35% para 33,2% (5% de curtailment medio), mas o MW marginal opera com ACF de apenas 24,3% (~30% de curtailment marginal).
- **Bateria portfolio (open access):** 260 MW, 4 horas. Eleva a producao de 8.700 para 8.950 GWh/a (+250 GWh). Induz +100 MW de eolica e -50 MW de solar adicionais.
- **Bateria rival (open access):** 150 MW, 4 horas. Reduz a producao de 8.700 para 8.400 GWh/a (-300 GWh). Canibaliza ~200-250 MW de capacidade renovavel ao competir por linha de transmissao.
- **Bateria early entrant:** em REZ sub-congestionada (1.400 MW eolica + 520 MW solar), o tamanho otimo da bateria e 585 MW, 3 horas — muito maior que os 260 MW otimos quando co-otimizada com VRE. A early entrant se superdimensiona em MW e subdimensiona em duracao.
- **Lucro maximo da bateria portfolio:** atingido em ~180 MW; acima de 260 MW, a bateria passa a agravar congestao (Fig. 9).
- **REZ utilisation:** open access atinge 65-66% de utilizacao da linha; priority access fica em 50-54%. Custos unitarios de VRE sao similares (~$90-95/MWh) entre regimes, mas priority access implica custos de conexao mais altos.
- **CIS battery (600 MW, 6h, governo):** reduz produtividade da REZ e gera prejuizo de ~$22-33M/a, exigindo subsidio do contribuinte. Pior que baterias menores de mercado.

## Insights Relevantes para o Projeto BESS Belmonte

### Dimensionamento do BESS

O paper demonstra que o tamanho otimo da bateria depende criticamente do nivel de congestao da rede. Na REZ de Western Downs (~1.500 MW de capacidade de transmissao), a bateria portfolio otima e de 260 MW / 4 horas — cerca de 7,5% da capacidade VRE instalada (3.450 MW) e 17% da capacidade da linha. O BESS de Belmonte (50 MW / 200 MWh, 4 horas) representa ~11% dos 455 MW da UFV, uma proporcao coerente com os achados do paper.

Um resultado particularmente relevante: o lucro economico da bateria portfolio e maximizado em ~180 MW (Fig. 9), bem antes do ponto de congestao minima (~260 MW). Alem do ponto de lucro maximo, a bateria ainda reduz congestao, mas o retorno marginal decai. Para o projeto Belmonte, isso sugere que a curva de retorno da bateria pode ter um pico pronunciado — dimensionar alem do otimo traz beneficios decrescentes rapidos.

A bateria early entrant (585 MW, 3h) tende a se superdimensionar em potencia e subdimensionar em duracao. Se Belmonte opera em rede com folga de transmissao, a tentacao de maximizar MW em detrimento de MWh pode ser contraproducente a longo prazo.

### Curtailment e Valor do Storage

O paper quantifica duas fontes distintas de curtailment: (i) curtailment de producao por congestao de rede, e (ii) curtailment economico por precos negativos. A bateria portfolio captura valor de ambas: absorve energia durante congestao (preco local efetivo zero) e desloca despacho para periodos de preco alto.

O mecanismo central e: durante congestao, a bateria portfolio trata o preco de carga como zero e suspende despacho para nao competir por linha. Isso se traduz diretamente para o caso Belmonte — quando o FC verificado do ONS esta deprimido por curtailment de rede, o BESS poderia carregar a custo zero de energia.

O paper estima que a bateria portfolio adiciona ~250 GWh/a de producao a uma REZ de ~8.700 GWh/a — um incremento de ~2,9%. Para Belmonte, com curtailment solar de 13-23% no Nordeste, o potencial de recuperacao pode ser proporcionalmente maior, dado que as restricoes de escoamento sao mais severas que em Queensland.

### Dinamica de Mercado e Precos

O NEM australiano apresenta spreads intradiarios muito elevados — precos negativos frequentes durante o dia solar (996 eventos em 5 anos, Tab. 4) e picos noturnos. O despacho solar ponderado capta apenas 93% do preco medio spot, refletindo canibalizacao solar. A eolica captura ~101% do preco medio.

O PLD brasileiro no Nordeste exibe dinamica similar: precos deprimidos durante picos solares e valores mais altos no final da tarde/noite. Os spreads intradiarios do NEM (com minimos de -$1.000/MWh e maximos de $16.600/MWh) sao, contudo, ordens de grandeza maiores que os do PLD, que tem piso regulatorio e teto de ~R$700/MWh. Isso implica que a receita de arbitragem pura no Brasil e substancialmente menor por MWh de capacidade instalada.

O paper usa coeficientes de regressao (Goncalves e Menezes, 2022) para ajustar precos spot conforme a capacidade VRE muda. Este efeito de merit order — mais solar deprime precos diurnos, menos solar os eleva — e diretamente analogo ao comportamento do PLD no submercado Nordeste.

### Limitacoes e Diferencas de Contexto

**Estrutura de mercado:** o NEM e um mercado desregulado energy-only com precos nodais (por zona) e teto de $17.500/MWh. O mercado brasileiro opera com PLD unico por submercado, piso e teto regulados, e contratos no ACL. A amplitude de precos do NEM amplifica drasticamente o valor da arbitragem — as conclusoes quantitativas de receita da bateria nao se transferem.

**Regime de acesso:** o paper compara open access vs. priority access. O Brasil nao possui REZs formais nem regimes de acesso comparaveis. O curtailment no Nordeste brasileiro e determinado pelo ONS via COFF, com criterios de seguranca eletroenergica — nao por competicao entre geradores pelo uso da linha. A dinamica de crowding-out entre bateria e VRE pela linha de transmissao, central ao paper, tem aplicabilidade limitada ao caso brasileiro.

**Complementaridade eolica-solar:** o modelo de Simshauser explora a complementaridade eolica-solar (correlacao sazonal de -0,69 a -0,75 em Queensland). O projeto Belmonte considera apenas solar, sem eolica co-localizada. Os resultados sobre mix otimo eolica-solar e diversificacao de portfolio nao se aplicam diretamente.

**Bankability e financiamento:** o paper define limites de bankability exogenos (5% curtailment eolica, 8% solar) como restricao de entrada de capital. No Brasil, o BESS de Belmonte nao depende de bankability de curtailment para viabilizar project finance — o modelo do projeto PUC-Rio otimiza receita de arbitragem diretamente.

**Modelo de otimizacao:** Simshauser usa LP deterministico com iteracoes de equilibrio (Stackelberg/Nash-Cournot). O projeto Belmonte usa otimizacao estocastica em dois estagios com SAA + CVaR — uma abordagem que incorpora incerteza explicitamente e gerencia risco de cauda, dimensoes ausentes no modelo de Simshauser.

## Citacoes Uteis

1. "The marginal rate of curtailment arising from transmission line congestion will rise at 3-4 times the average rate of curtailment." (p. 2) — Fundamenta a nao-linearidade do curtailment e justifica modelagem detalhada.

2. "High peak-to-average output ratios makes unconstrained network access for renewables particularly inefficient. To generalise, minimum system cost necessitates that REZs be purposefully oversubscribed with wind and solar PV plant capacity — meaning some level of curtailment is inevitable, efficient and therefore desirable." (p. 2) — Argumento de que curtailment otimo nao e zero.

3. "When a battery charges during REZ network congestion events (i.e. creating local demand for spilled VRE output), it may enable more wind and solar PV plant capacity to enter profitably since curtailment rates in the post-battery environment will have reduced back below the 'bankability threshold'." (p. 16) — Mecanismo pelo qual o BESS viabiliza mais VRE.

4. "Rival batteries within a REZ approaching its capacity limits competes with, and therefore may potentially crowd-out, new entrant VRE capacity." (p. 20) — Alerta sobre baterias competitivas em redes congestionadas.

5. "An early entrant battery finds it profitable to 'oversizes itself' in capacity (MW) compared to optimality, since there is unconstrained REZ line transfer capacity available. Furthermore, it under-sizes itself in storage (MWh) compared to optimality because there is no spilled energy to arbitrage." (p. 21) — Evidencia do vies de superdimensionamento em MW quando a rede ainda tem folga.

## Referencias Cruzadas

- **Newbery e Biggar (2024)** — "Marginal curtailment of wind and solar PV: Transmission constraints, pricing and access regimes for efficient investment", *Energy Policy*. Formaliza a relacao 3-4x entre curtailment marginal e medio; relevante para modelar a curva de curtailment de Belmonte.

- **Goncalves e Menezes (2022)** — "Market-Wide Impact of Renewables on Electricity Prices in Australia", *Economic Record*. Coeficientes de regressao horaria para efeitos de merit order de VRE sobre precos spot; metodologia transferivel para estimar impacto da geracao solar sobre o PLD.

- **Simshauser e Newbery (2024)** — "Non-firm vs priority access: On the long run average and marginal costs of renewables in Australia", *Energy Economics*. Detalha o modelo de otimizacao de REZ que este paper estende; util para entender a formulacao base.

- **Billimoria e Simshauser (2023)** — "Contract design for storage in hybrid electricity markets", *Joule*. Discute desenho de contratos para storage em mercados hibridos; relevante para modelar o regime contratual do BESS no ACL brasileiro.

- **Gohdes (2023)** — "Unhedged risk in hybrid energy markets: Optimising the revenue mix of Australian solar", *Economic Analysis and Policy*. Analisa risco de receita de solar em mercados hibridos e limites de bankability por curtailment; conecta diretamente com a questao de viabilidade financeira sob curtailment crescente.

- **Newbery (2018)** — "Shifting demand and supply over time and space to manage intermittent generation: The economics of electrical storage", *Energy Policy*. Referencia teorica sobre a economia de storage como deslocador temporal de energia; base conceitual para arbitragem.
