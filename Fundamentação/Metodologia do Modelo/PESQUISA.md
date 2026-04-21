# Pesquisa -- Metodologia do Modelo

Bloco de fundamentacao teorica para o modelo estocastico BESS + UFV Belmonte (Sprint 3).
Pesquisa realizada em 2026-04-06.

---

## Q1 -- Geracao de Cenarios: Como Preservar Autocorrelacao Temporal?

**Resposta**:

A reamostragem de dias inteiros (blocos de 24 horas) e a abordagem mais direta e adequada ao problema. Cada "cenario" corresponde a um dia historico completo com 24 pares (PLD_t, FC_t), preservando integralmente a estrutura intra-diaria de autocorrelacao e a correlacao cruzada entre PLD e fator de capacidade. O bootstrap por hora independente (metodo B do Sprint 2) destruiu essa estrutura e inflou a receita em 4,6x -- evidencia empirica clara de que a dependencia temporal e critica.

Tres familias de metodos preservam autocorrelacao em series temporais:

1. **Reamostragem de dias inteiros (block = 24h fixo)**: cada dia historico e um bloco indivisivel. Com 980 dias disponiveis, sorteia-se com reposicao S dias para compor um cenario. Vantagem: simplicidade, nenhuma premissa parametrica, correlacao PLD-FC perfeitamente preservada dentro do dia. Limitacao: nao captura dependencia entre dias consecutivos (autocorrelacao inter-diaria).

2. **Moving Block Bootstrap (MBB)**: blocos de L dias consecutivos sobrepostos sao reamostrados. Preserva dependencia intra-bloco e parcialmente a inter-diaria. O tamanho L deve ser escolhido via metodos automaticos como Politis & White (2004) ou Hall, Horowitz & Jing (1995), que minimizam o erro quadratico medio do bootstrap. Para dados horarios de energia, blocos de 1-7 dias sao tipicos na literatura.

3. **Modelos parametricos (ARIMA sazonal, copulas)**: modelam explicitamente a estrutura de dependencia temporal e entre variaveis. Mais flexiveis, porem exigem estimacao e validacao cuidadosas. Com apenas 980 dias, o risco de sobreajuste e relevante.

**Recomendacao para o projeto**: reamostragem de dias inteiros com estratificacao por mes ou estacao. Sortear dias dentro de cada mes (ou bimestre) garante que a sazonalidade solar e de PLD seja respeitada sem necessidade de modelagem parametrica. Este metodo e robusto, simples de implementar e alinhado com a abordagem SAA da Aula 7.

**Questao derivada**: a autocorrelacao inter-diaria do PLD Nordeste e significativa? Se sim, blocos de 2-3 dias consecutivos podem ser mais adequados que dias isolados. Testar com a funcao de autocorrelacao dos dados consolidados.

**Fontes**:
- Politis, D. N. & White, H. -- "Automatic Block-Length Selection for the Dependent Bootstrap" -- https://public.econ.duke.edu/~ap172/Politis_White_2004.pdf -- 2004
- Arxiv 2502.08102 -- "Resampling Methods that Generate Time Series Data to Enable Sensitivity and Model Analysis in Energy Modeling" -- https://arxiv.org/html/2502.08102v1 -- 2025
- Springer -- "Time Series Bootstrap for Renewable Energy Analysis in Power Grid Optimization" -- https://link.springer.com/chapter/10.1007/978-3-031-95995-0_77 -- 2025
- Hyndman & Athanasopoulos -- "Forecasting: Principles and Practice, Sec. 11.4 Bootstrapping and bagging" -- https://otexts.com/fpp2/bootstrap.html

**Nivel de confianca**: Alto -- a falha do bootstrap B (horas independentes) ja confirmou empiricamente a necessidade de preservar blocos; a reamostragem de dias inteiros e a abordagem padrao na literatura de energia.

**Lacunas**: nao foi possivel quantificar a autocorrelacao inter-diaria especifica do PLD Nordeste sem analisar os dados. A escolha entre dias isolados e blocos multi-dia depende dessa analise.

---

## Q2 -- Quantos Cenarios Sao Necessarios?

**Resposta**:

A convergencia do SAA segue taxa O_p(N^{-1/2}), onde N e o numero de cenarios. A Aula 7 demonstra empiricamente no problema do fazendeiro que a solucao aproximada converge para a real, com 3 cenarios gerando erro de 2,5%, 10 cenarios gerando erro de 0,69%, e convergencia pratica em torno de 1000 cenarios.

Para o problema BESS diario: cada cenario tem 72 variaveis de segundo estagio (24 horas x 3 variaveis: carga, descarga, estado de energia) e aproximadamente 168 restricoes (24 de balanco de energia, 24 de capacidade de potencia, 24 de limites SoC, etc.). O problema extenso com S cenarios tem dimensao:

- Variaveis: n_1 + S * 72 (onde n_1 e o numero de variaveis de primeiro estagio)
- Restricoes: m_1 + S * ~168

Com S = 500: ~36.000 variaveis e ~84.000 restricoes -- perfeitamente tratavel pelo HiGHS em segundos. Com S = 980 (todos os dias historicos): ~70.560 variaveis -- ainda tratavel.

O limite superior de cenarios unicos e 980 (total de dias historicos). Com reamostragem com reposicao, pode-se gerar mais cenarios, mas cenarios repetidos nao adicionam informacao nova.

**Abordagem pratica recomendada**: comecar com S = 100, aumentar para 200, 500 e 980. Monitorar a convergencia do valor objetivo e da solucao otima. Criteiro de parada: variacao relativa do valor objetivo inferior a 1% entre incrementos de S. O grafico de convergencia da Aula 7 (lucro do fazendeiro vs. numero de cenarios) e o modelo a seguir.

**Fontes**:
- Kim, S. & Pasupathy, R. -- "A Guide to Sample-Average Approximation" -- https://people.orie.cornell.edu/shane/pubs/SAAGuide.pdf
- Shapiro, A. -- "Monte Carlo sampling approach to stochastic programming" -- https://www.esaim-proc.org/articles/proc/pdf/2003/01/Shapiro.pdf -- 2003
- Aula 7 ADR (PUC-Rio) -- convergencia SAA no problema do fazendeiro, grafico empirico
- Kleywegt, Shapiro & Homem-de-Mello -- "The Sample Average Approximation Method for Stochastic Discrete Optimization" -- https://epubs.siam.org/doi/10.1137/S1052623499363220 -- 2002

**Nivel de confianca**: Alto -- a taxa de convergencia O(N^{-1/2}) e resultado classico; a dimensao do problema e pequena o suficiente para resolver com todos os 980 cenarios.

**Lacunas**: a taxa O(N^{-1/2}) e para a funcao objetivo; a convergencia da solucao otima pode ser mais lenta. Testes de estabilidade (re-resolver com amostras diferentes) sao necessarios.

---

## Q3 -- Formulacao do Modelo Estocastico de Dois Estagios

**Resposta**:

A formulacao deve seguir a estrutura da Aula 5 (Definicao 2), adaptada ao contexto do BESS. Tres interpretacoes do primeiro estagio sao possiveis:

### Opcao A: Primeiro estagio = dimensionamento (P_max, E_max)
- x = (P_max, E_max): capacidade de potencia e energia da bateria
- y(omega) = despacho horario (carga_t, descarga_t, SoC_t) para cada cenario
- Funcao objetivo: min custo_investimento(x) - V(receita(x, xi))
- Interpretacao: decisao de investimento (aqui e agora) seguida de operacao sob incerteza

### Opcao B: Primeiro estagio = politica day-ahead
- x = compromisso de despacho antes de conhecer PLD/FC do dia
- y(omega) = ajustes em tempo real
- Menos natural para o problema: o operador BESS decide em tempo real, nao ha mercado day-ahead explicito no modelo

### Opcao C: Sem primeiro estagio explicito (so recurso)
- Todas as decisoes sao de segundo estagio (despacho hora a hora condicionado ao cenario)
- O primeiro estagio se reduz a parametros fixos (P_max, E_max dados)
- Equivale ao LP deterministico do Sprint 2, resolvido para cada cenario e ponderado

**Recomendacao**: a Opcao A e a mais aderente a Aula 5 e ao objetivo do projeto (avaliar viabilidade do investimento BESS). O custo de investimento e a decisao "aqui e agora" (c^T x), e a receita operacional e o valor esperado do segundo estagio (E[Q(x, xi)]). A Opcao C e valida se P_max e E_max forem tratados como parametros fixos numa analise de sensibilidade.

A formulacao segue o padrao da Definicao 2 (Aula 5):

```
max  -custo_anualizado(P_max, E_max) + (1/S) * sum_{s=1}^{S} receita_s(P_max, E_max)
s.a. P_max, E_max >= 0
     [restricoes operacionais por cenario s e hora t]
```

**Fontes**:
- Aula 5 ADR (PUC-Rio) -- Definicao 1 e 2, problema dois estagios linear com recurso
- Aula 7 ADR (PUC-Rio) -- SAA e formulacao extenso do problema do fazendeiro
- ScienceDirect -- "A two-stage stochastic programming approach for electric energy procurement of EV charging station integrated with BESS and PV" -- https://www.sciencedirect.com/science/article/abs/pii/S0378779624002992 -- 2024

**Nivel de confianca**: Alto -- a estrutura dois estagios esta bem definida nas aulas; a adaptacao ao BESS e direta.

**Lacunas**: a decisao entre tratar (P_max, E_max) como variaveis de primeiro estagio ou como parametros fixos depende do escopo do Sprint 3. Se o foco for apenas despacho otimo para uma bateria dada, a Opcao C basta.

---

## Q4 -- CVaR na Funcao Objetivo: Mecanica e Impacto

**Resposta**:

### Linearizacao de Rockafellar & Uryasev (2000)

O resultado central e que o CVaR pode ser computado como solucao de um problema de otimizacao convexo. Para uma variavel de perda L = -R (onde R e a receita):

```
CVaR_alpha(L) = min_z { z + (1/(1-alpha)) * E[ max(L - z, 0) ] }
```

A variavel auxiliar z* no otimo coincide com o VaR_alpha. Para distribuicoes discretas com S cenarios equiprovaveis, a formulacao se lineariza introduzindo variaveis auxiliares u_s >= 0:

```
min z + (1 / (S*(1-alpha))) * sum_{s=1}^{S} u_s
s.a. u_s >= L_s - z,  para todo s
     u_s >= 0,         para todo s
```

Isto transforma o problema em programacao linear, resolvivel pelo HiGHS sem custo adicional relevante.

### Funcao objetivo com ponderacao lambda

A funcao objetivo combinada E[R] - lambda * CVaR permite controlar a aversao a risco:

```
max (1-lambda) * E[R] + lambda * (-CVaR_alpha(-R))
```

equivalente a:

```
max (1-lambda) * (1/S) * sum_s R_s - lambda * [ z + (1/(S*(1-alpha))) * sum_s u_s ]
```

- lambda = 0: neutro a risco (maximiza receita esperada, equivale ao SAA puro da Aula 7)
- lambda = 1: maximiza o CVaR (foco total na cauda inferior)
- 0 < lambda < 1: tradeoff entre retorno esperado e risco de cauda

### Fronteira eficiente E[R] vs CVaR

Variando lambda de 0 a 1, obtem-se a fronteira eficiente media-CVaR, analoga a fronteira de Markowitz (Aula 8). Cada ponto da fronteira corresponde a uma politica de despacho otima para um nivel de aversao a risco.

### Nivel alpha

Valores tipicos: alpha = 0.90, 0.95, 0.99 (conforme Aula 11, Definicao 2). alpha = 0.95 significa que o CVaR captura a media dos 5% piores cenarios. Para o projeto BESS, alpha = 0.95 e o valor padrao recomendado.

**Conexao com a Aula 11**: a Definicao 4 da Aula 11 define formalmente o CVaR_alpha como:

```
CVaR_alpha(X) = -(z - E[(z - X)^+] / (1 - alpha))
```

onde z = -VaR_alpha(X). A aula demonstra que CVaR >= VaR (Proposicao 2), que o CVaR e continuo em alpha (ao contrario do VaR), e que e uma Medida Coerente de Risco (Definicao 3) -- satisfazendo subaditividade, ao contrario do VaR.

**Fontes**:
- Rockafellar, R. T. & Uryasev, S. -- "Optimization of Conditional Value-at-Risk" -- Journal of Risk, 2(3), 21-41 -- https://sites.math.washington.edu/~rtr/papers/rtr179-CVaR1.pdf -- 2000
- Aula 11 ADR (PUC-Rio) -- Definicoes 1-4, Proposicoes 1-3, Exemplos 1-9
- Krokhmal, Palmquist & Uryasev -- "Portfolio Optimization with CVaR Objective and Constraints" -- https://www.financerisks.com/filedati/WP/paper/CVaR%20Portfolio%20Optimization.pdf -- 2002
- Uryasev, S. -- "Conditional Value-at-Risk: Algorithms and Applications" -- https://www2.mathematik.hu-berlin.de/~romisch/SP01/Uryasev.pdf

**Nivel de confianca**: Alto -- a linearizacao de Rockafellar & Uryasev e resultado classico, amplamente validado; a Aula 11 cobre toda a teoria necessaria.

**Lacunas**: a escolha pratica de lambda para o projeto BESS requer analise da fronteira eficiente. Nao ha valor "correto" a priori -- depende da aversao a risco do investidor.

---

## Q5 -- VSS (Value of Stochastic Solution)

**Resposta**:

O VSS quantifica o custo de ignorar a incerteza. Conforme a Aula 7 (pagina 8):

```
VSS = [c^T x_bar + V(Q(x_bar, xi))] - [c^T x* + V(Q(x*, xi))]
```

onde:
- x_bar: solucao otima do problema deterministico com E[xi] (valor esperado da incerteza)
- x*: solucao otima do problema estocastico
- V = E (valor esperado) ou medida de risco

### Calculo para o projeto BESS

- **z_EV**: resolver o LP deterministico usando o "dia medio" (PLD medio por hora, FC medio por hora ao longo dos 980 dias). Obtem-se o despacho otimo x_bar para esse dia medio. Depois, avaliar x_bar sob todos os cenarios reais: z_EV = E[receita(x_bar, xi)].
- **z_SP**: resolver o problema SAA completo. z_SP = E[receita(x*, xi)].
- **VSS = z_SP - z_EV** (em termos de receita, positivo indica ganho do modelo estocastico).

### Expectativa de magnitude

A literatura de energy storage scheduling reporta que solucoes deterministicas podem perder ate 28% do valor objetivo quando testadas sob realizacoes reais de incerteza, enquanto solucoes estocasticas permanecem estaveis dentro de 4%. Para o problema do fazendeiro da Aula 7, o VSS foi R$ 1.157 (cerca de 1% do lucro otimo de R$ 111.237).

No projeto BESS, a alta variabilidade do PLD Nordeste (com picos extremos e muitas horas a R$ 69,04/MWh no piso) sugere VSS significativo. O dia medio "achata" os picos de preco que sao justamente a fonte de receita de arbitragem. Hipotese: VSS > 10% da receita anual esperada.

O Sprint 2 fornece evidencia indireta: o LP deterministico (upper bound) gerou R$ 5,04M/ano com informacao perfeita. A diferenca entre esse valor e a receita sob politica estocastica sera capturada pelo EVPI (Valor Esperado da Informacao Perfeita), que delimita superiormente o VSS.

**Fontes**:
- Aula 7 ADR (PUC-Rio) -- definicao formal de VSS, exemplo numerico (fazendeiro: VSS = R$ 1.157)
- Sioshansi, R. -- "Benefits of Stochastic Optimization for Scheduling Energy Storage in Wholesale Electricity Markets" -- https://www.cmu.edu/ceic/people/rsioshan/docs/storage_sp.pdf
- ScienceDirect -- "Optimal sizing of variable renewable energy systems using two-stage stochastic programming" -- https://www.sciencedirect.com/science/article/abs/pii/S0960148125026345 -- 2025
- MDPI Energies -- "A Stochastic Planning Model for Battery Energy Storage Systems Coupled with Utility-Scale Solar Photovoltaics" -- https://www.mdpi.com/1996-1073/14/5/1244 -- 2021

**Nivel de confianca**: Medio -- a definicao formal e precisa (Aula 7); a expectativa de magnitude e qualitativa, baseada em analogias com a literatura e nas caracteristicas do PLD Nordeste.

**Lacunas**: o valor exato do VSS so sera conhecido apos implementacao do Sprint 3. A definicao de "dia medio" para o z_EV precisa ser especificada (media por hora do ano? media por hora do mes?).

---

## Q6 -- Horizonte de Dados: 980 Dias Sao Suficientes?

**Resposta**:

Os 980 dias (~2,7 anos) de dados consolidados cobrem um periodo limitado. As principais preocupacoes sao:

### Ciclos hidrologicos e PLD

O PLD brasileiro e fortemente influenciado pela hidrologia, que possui ciclos de 5-7 anos. Com 2,7 anos, o dataset pode nao capturar um ciclo completo seco-umido. Se o periodo amostrado for predominantemente umido (PLD baixo) ou seco (PLD alto), as estimativas de receita do BESS serao enviesadas.

### Estacionariedade

Series de preco de eletricidade e fator de capacidade solar nao sao estacionarias em geral. O PLD sofre influencia de mudancas regulatorias (limites de preco, regras de formacao), expansao do parque gerador e mudancas climaticas. O FC pode apresentar tendencias por degradacao dos paineis ou mudancas no perfil de curtailment.

### Implicacao para SAA

O SAA assume que os cenarios sao representativos da distribuicao futura. Com 980 dias, essa premissa e fragil se o periodo amostrado nao contiver eventos extremos relevantes (secas prolongadas, picos de PLD por desligamento de usinas). A solucao otima pode ser excessivamente otimista ou pessimista.

### Mitigacoes possiveis

1. **Documentar o periodo amostral**: identificar se houve eventos hidrologicos extremos no periodo, comparar com a serie historica de PLD (disponiveis desde 2018 no formato horario, desde 2001 no formato semanal).
2. **Analise de sensibilidade**: testar a robustez da solucao otima sob cenarios sinteticos extremos (PLD no teto por periodos prolongados).
3. **Ressalva explicita**: reconhecer no relatorio que 2,7 anos nao capturam um ciclo hidrologico completo e que os resultados devem ser interpretados como condicionais ao periodo amostrado.
4. **Nao extrapolar**: evitar afirmacoes sobre receita "esperada ao longo da vida util da bateria" (15-20 anos) com base em 2,7 anos de dados.

### Comparacao com a literatura

A literatura de solar forecasting indica que nao ha diretrizes claras sobre quanto dado e "suficiente" para calibrar modelos estocasticos. Estudos tipicamente usam 1-5 anos de dados horarios. Para o escopo de um projeto academico, 980 dias sao aceitaveis com as ressalvas adequadas.

**Fontes**:
- ScienceDirect -- "A stochastic time-series model for solar irradiation" -- https://www.sciencedirect.com/science/article/pii/S0140988322005503 -- 2022
- MDPI Mathematics -- "Short-Scale Stochastic Solar Energy Models: A Datacenter Use Case" -- https://www.mdpi.com/2227-7390/8/12/2127 -- 2020
- Stanford -- "Robust and Practical Approaches for Solar PV and Storage Sizing" -- https://cs.stanford.edu/~fiodar/pubs/robust-practical-approaches-8.pdf

**Nivel de confianca**: Medio -- a limitacao dos 980 dias e real e relevante, mas aceitavel para o escopo academico do projeto com as devidas ressalvas.

**Lacunas**: nao foi possivel verificar quais anos especificos compoe o dataset (necessario checar no Consolidado.parquet). Tambem nao foi verificado se o PLD horario do CCEE oferece serie mais longa que poderia complementar o dataset.

---

## Q7 -- Alinhamento com os Materiais de Aula

**Resposta**:

O projeto se apoia em tres pilares teoricos das aulas de ADR. A tabela abaixo mapeia cada componente:

| Componente do Projeto | Aula | Conteudo da Aula | Alinhamento |
|---|---|---|---|
| Modelo dois estagios com recurso | Aula 5 | Definicoes 1-2, formulacao linear, exemplo do jornaleiro | Direto. A estrutura x -> xi -> y(omega, x) mapeia para: dimensionamento -> (PLD, FC) -> despacho |
| SAA (Sample Average Approximation) | Aula 7 | Discretizacao de Omega, formulacao extenso, convergencia, exemplo do fazendeiro | Direto. O projeto usa exatamente a abordagem SAA: amostrar S cenarios, resolver LP extenso |
| VSS (Value of Stochastic Solution) | Aula 7, p.8 | Definicao: VSS = z_EV - z_SP, exemplo numerico | Direto. VSS e metrica planejada para o Sprint 3 |
| CVaR como medida de risco | Aula 11 | Definicao 4 (CVaR_alpha), Proposicoes 1-3, propriedades de coerencia, exemplos 6-9 | Direto. CVaR substituira o VaR por suas propriedades superiores (continuidade, subaditividade) |
| Medidas Coerentes de Risco | Aula 11 | Definicao 3 (monotonicidade, invariancia a translacao, homogeneidade positiva, subaditividade) | Direto. Justifica a escolha do CVaR sobre o VaR |
| Fronteira eficiente | Aula 8 | Modelo media-variancia de Markowitz | Analogia. A fronteira E[R] vs CVaR e a contrapartida da fronteira media-variancia |
| Valor da Informacao Perfeita | Aula 5, pp.6-8 | VEIP = z* - z_PI para o problema do jornaleiro | Analogia. O LP deterministico do Sprint 2 (R$ 5,04M) funciona como upper bound analogo ao z_PI |

### Detalhamento por aula

**Aula 5**: A notacao e diretamente aplicavel. No projeto: x = (P_max, E_max) sao decisoes de primeiro estagio; xi = (PLD_t, FC_t) e a incerteza; y = (carga_t, descarga_t, SoC_t) sao decisoes de recurso. A formulacao linear (Definicao 2) se aplica porque o problema de despacho BESS e um LP.

**Aula 7**: O SAA e a tecnica central do Sprint 3. A aula demonstra: (i) como reescrever a esperanca como somatorio ponderado sobre cenarios (p.4); (ii) como formular o problema extenso com restricoes replicadas por cenario (pp.5-6); (iii) convergencia empirica com grafico (p.7); (iv) VSS (p.8). O projeto seguira exatamente esta receita.

**Aula 11**: O CVaR e introduzido como alternativa ao VaR apos demonstrar tres deficiencias do VaR: (i) viola subaditividade (Exemplo 3); (ii) nao captura severidade da cauda (Exemplo 4); (iii) descontinuidade em alpha (Exemplo 5). A Definicao 4 fornece a formula computacional usada na linearizacao de Rockafellar & Uryasev. A Proposicao 2 (CVaR >= VaR) e a Proposicao 3 (equivalencia com esperanca condicional para distribuicoes continuas) sao relevantes para interpretacao dos resultados.

**Correcao ao HANDOFF**: a Aula 7 nao trata especificamente de "Otimizacao sob Incerteza via SAA" como metodo separado -- ela apresenta SAA como a tecnica de solucao dentro do problema de dois estagios. A aula de simulacao e modelos probabilisticos e a outra Aula 7 ("Modelos Probabilisticos e Simulacao"), que trata de Monte Carlo para geracao de amostras. Ambas sao relevantes.

**Fontes**:
- Aula 5 ADR (PUC-Rio) -- "Decisao sob Incerteza com Recurso"
- Aula 7 ADR (PUC-Rio) -- "Otimizacao sob Incerteza"
- Aula 8 ADR (PUC-Rio) -- "O Modelo Media-Variancia"
- Aula 11 ADR (PUC-Rio) -- "Medidas de Risco"

**Nivel de confianca**: Alto -- o alinhamento foi verificado diretamente contra o conteudo das aulas (PDFs lidos integralmente).

**Lacunas**: a Aula 7 de "Modelos Probabilisticos e Simulacao" nao foi consultada nesta pesquisa; ela pode conter detalhes sobre geracao de numeros aleatorios e Monte Carlo relevantes para a implementacao da amostragem de cenarios.

---

## Resumo de Decisoes Pendentes

| Decisao | Opcoes | Dependencia |
|---|---|---|
| Metodo de geracao de cenarios | Dias inteiros vs. MBB vs. blocos multi-dia | Autocorrelacao inter-diaria do PLD (Q1) |
| Numero de cenarios S | 100 / 200 / 500 / 980 | Teste de convergencia empirica (Q2) |
| Natureza do primeiro estagio | Dimensionamento vs. parametros fixos | Escopo do Sprint 3 (Q3) |
| Valor de lambda | Varrer [0, 1] para fronteira eficiente | Preferencia do investidor (Q4) |
| Valor de alpha para CVaR | 0.90 / 0.95 / 0.99 | Convencao do setor (Q4) |
| Definicao do "dia medio" para z_EV | Media anual vs. media mensal | Impacto no VSS (Q5) |

---

## Achados da Auditoria Academica (2026-04-21)

Complementos derivados de revisao sistematica da literatura 2020-2026 realizada como auditoria externa ao projeto.

### A1 -- Calibracao do tamanho de bloco do bootstrap (Politis-White 2004)

O bootstrap por blocos de dias inteiros adotado na Sprint 2 esta direcionalmente correto mas nao calibra o comprimento otimo do bloco. Politis e White (2004) propoem metodo automatico baseado em estimadores espectrais (flat-top kernel sobre a ACF) para selecionar o tamanho otimo de bloco no stationary bootstrap de Politis e Romano (1994). A aplicacao e computacionalmente barata via `arch.bootstrap.optimal_block_length`.

Se a ACF do PLD decai lentamente (tipico por sazonalidade semanal e mensal), o bloco otimo pode ser de 3 a 7 dias, e usar bloco de 1 dia subestima o desvio-padrao da media. Se decai rapidamente (como pode ocorrer em FC solar com forte regime diario), 1 dia e adequado. A recomendacao e calcular o comprimento otimo de bloco para PLD e para delta diario separadamente e comparar ICs obtidos. Esta e a adicao de menor esforco com maior retorno metodologico identificada pela auditoria.

**Referencias**: POLITIS, D. N.; WHITE, H. Automatic Block-Length Selection for the Dependent Bootstrap. *Econometric Reviews*, v. 23, n. 1, p. 53-70, 2004; POLITIS, D. N.; ROMANO, J. P. The Stationary Bootstrap. *Journal of the American Statistical Association*, v. 89, n. 428, p. 1303-1313, 1994.

### A2 -- Validacao out-of-sample walk-forward

A pratica canonica de SAA na literatura e dividir a serie em janelas de treino (cenarios) e teste (realizacoes), ajustar a politica no treino e avaliar desempenho ex-post (SHAPIRO; DENTCHEVA; RUSZCZYNSKI, 2021). Sem isto, o VSS pode ser superestimado por overfitting ao conjunto de cenarios. Com 980 dias, uma divisao 70/30 ou walk-forward com janela deslizante e operacionalmente tratavel.

A Sprint 3, conforme especificada, nao inclui protocolo explicito de validacao out-of-sample. A auditoria classifica esta lacuna como *blocker* para defensibilidade academica. A literatura de Awad et al. (2021) e Krishnamurthy et al. (2018) usa walk-forward como padrao.

**Referencias**: SHAPIRO, A.; DENTCHEVA, D.; RUSZCZYNSKI, A. *Lectures on Stochastic Programming: Modeling and Theory*. 3. ed. Philadelphia: SIAM, 2021; AWAD, A. S. A. et al. A Stochastic Planning Model for Battery Energy Storage Systems Coupled with Utility-Scale Solar Photovoltaics. *Energies*, v. 14, n. 5, p. 1244, 2021.

### A3 -- Sensibilidade do CVaR ao nivel de confianca alpha

Niveis de confianca alpha tipicamente adotados na literatura de operacao de armazenamento ficam entre 0,90 e 0,99, com 0,95 sendo a escolha modal. Escolhas muito altas (alpha = 0,99) tornam o problema numericamente mal condicionado porque poucos cenarios ficam na cauda, com variancia alta nos duais associados. Escolhas muito baixas (alpha = 0,80) aproximam CVaR da media, perdendo poder de discriminacao de risco.

Recomendacao operacional: adotar alpha = 0,95 como ponto central e reportar fronteira eficiente para alpha em {0,90, 0,95, 0,99}, acompanhando pratica canonica e prevenindo critica de escolha arbitraria.

### A4 -- Dependencia conjunta PLD x FC na Sprint 4 (lacuna blocker)

Na Sprint 4, tratar PLD e FC como independentes sobrestima o valor do BESS. No Nordeste brasileiro ha correlacao negativa intradia conhecida entre geracao solar e PLD (sol reduz preco via merit order) e correlacao positiva sazonal (mes seco com PLD alto e mais horas de sol). Modelo ingenuo assume que a bateria pode carregar em PLD baixo justamente nas horas de FC alto, quando na pratica PLD baixo e FC alto ocorrem juntos por razao causal -- nao e oportunidade de arbitragem, e o efeito da fonte sobre o preco.

Solucao canonica: gerar cenarios conjuntos por copula sobre (PLD_h, FC_h) marginal condicional a hora do dia e ao mes. Alternativa mais simples: reamostragem por blocos de dias inteiros, que preserva a dependencia empirica sem modela-la. O projeto ja tem a infraestrutura de bootstrap A da Sprint 2, e estender para cenarios conjuntos e operacionalmente barato. A auditoria classifica como *blocker*.

### A5 -- Geracao de cenarios de FC: minimo defensavel

A especificacao atual da Sprint 3 nao declara explicitamente o metodo. A opcao minima defensavel e bootstrap por blocos de dias inteiros com comprimento selecionado por Politis-White, alinhado a A1. A recomendacao e declarar no notebook: "Cenarios gerados por reamostragem em blocos de L dias do historico observado jul/2023-mar/2026, com L selecionado por Politis e White (2004)". Opcoes mais sofisticadas (ARIMA-GARCH, copulas, GAN) sao legitimas mas nao necessarias para o escopo.
