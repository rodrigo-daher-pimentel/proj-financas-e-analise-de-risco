# Unlocking Curtailed Solar Energy on the NEM through Storage

**Autores/Organizacao:** Ekistica, com apoio de ARENA (Australian Renewable Energy Agency) e CEFC (Clean Energy Finance Corporation)
**Publicacao:** The Generator Operations Series, Report Six
**Ano:** Novembro de 2022

---

## Sintese do Relatorio

O relatorio quantifica o curtailment solar em 44 usinas fotovoltaicas de grande porte conectadas ao National Electricity Market (NEM) da Australia, no periodo de junho de 2019 a maio de 2022. A geracao disponivel (sem restricoes) foi modelada por regressao a partir de dados de irradiancia satelital (Solcast) e comparada com o despacho real registrado no banco NEMWEB do operador australiano (AEMO). A diferenca entre geracao modelada e observada constitui o curtailment estimado.

O valor economico do curtailment foi calculado assumindo que toda a energia cortada seria armazenada por um BESS co-localizado e vendida ao preco spot medio do horario de pico noturno (17h-21h). O estudo estima uma receita potencial agregada de AUD 119 milhoes por ano para as 44 usinas, equivalente a 36% da receita anual total no mercado spot dessas fazendas. O curtailment medio foi de 13,7% da geracao disponivel modelada, com volume total de aproximadamente 980 GWh por ano.

O relatorio analisa tambem as mudancas regulatorias do NEM -- especificamente a criacao da categoria Integrated Resource Provider (IRP) -- que remove barreiras a co-localizacao de solar e armazenamento, permitindo conformidade agregada no ponto de conexao. A analise nao inclui receitas de FCAS (servicos ancilares), arbitragem com carga da rede ou mercados de capacidade, focando exclusivamente no valor do curtailment deslocado para o pico noturno.

## Metodologia

O pipeline de modelagem segue sete etapas:

1. **Coleta de dados**: irradiancia satelital (Solcast) e dados de geracao/preco do NEMWEB (AEMO) para cada usina, em resolucao de 5 minutos.
2. **Identificacao de limites locais**: periodos em que a variacao de saida entre intervalos consecutivos era inferior a 1% da capacidade AC por tres ou mais intervalos seguidos foram classificados como potenciais periodos de limite local (perfil "achatado").
3. **Deteccao de inclinacao (tilt)**: comparacao com perfis teoricos gerados pela biblioteca pvlib (Python) para determinar se o arranjo e tracking ou fixo.
4. **Irradiancia no plano do arranjo e temperatura celular**: calculadas via pvlib, com perdas tipicas aplicadas pelo metodo PVWatts (1,5% soiling, 1,0% mismatch, 2,0% fiacao, 0,5% conexoes, 1,5% degradacao por luz).
5. **Modelo de regressao por usina**: regressao com termos de Fourier (ciclos diario e anual) sobre irradiancia e temperatura. Dados de treinamento excluem dias com limite local e intervalos com performance ratio fora da faixa 0,7-1,0.
6. **Validacao**: 10-fold cross-validation repetida 10 vezes. O menor R2 ajustado foi 0,94; o erro medio maximo de vies relativo foi 0,37%; o RMSE maximo foi 11,5%.
7. **Calculo de curtailment**: diferenca entre saida modelada e despacho observado, classificada em quatro categorias:
   - **Curtailment economico**: periodos com preco spot <= 0 AUD/MWh.
   - **Curtailment por restricao de rede (network constraint)**: semi-dispatch cap ativo e sem curtailment economico.
   - **Curtailment por limite local**: nenhuma das categorias anteriores, mas periodo de limite local identificado *e* diferenca entre modelo e observado superior ao percentil 75 dos erros positivos do modelo.
   - **Diferenca remanescente**: residuo nao classificavel com confianca (tratado conservadoramente como nao-curtailment).

A valoracao assume estrategia simplificada: toda energia curtailed de um dia e vendida ao preco medio spot do pico noturno (17h-21h) daquele dia. Nao ha modelagem de capacidade ou eficiencia da bateria, nem otimizacao de despacho.

## Dados de Curtailment Solar

| Metrica | Valor |
|---|---|
| Curtailment medio (44 usinas, 3 anos) | 13,7% da geracao disponivel modelada |
| Volume total curtailed | ~980 GWh/ano |
| Equivalente em usinas medias | geracao anual de 7 usinas solares de grande porte |
| Curtailment minimo por usina | 3,6% |
| Usinas com curtailment >= 20% | 10 de 44 |

**Por tipo de curtailment (media, % da geracao disponivel):**

| Tipo | Media |
|---|---|
| Economico (preco negativo) | 4,2% |
| Restricao de rede (semi-dispatch cap) | 5,3% |
| Limite local | 4,2% |

**Por estado australiano:**

| Estado | N. usinas | Economico | Rede | Local | Total |
|---|---|---|---|---|---|
| QLD | 20 | 4,5% | 3,7% | 3,5% | 11,8% |
| NSW | 15 | 0,9% | 7,7% | 4,1% | 12,7% |
| VIC | 5 | 6,4% | 6,9% | 7,9% | 21,3% |
| SA | 4 | 11,7% | 2,6% | 3,1% | 17,4% |

**Por ano:**

| Ano | Economico | Rede | Local | Total |
|---|---|---|---|---|
| 2019* | 2,2% | 5,6% | 5,4% | 13,1% |
| 2020 | 3,2% | 3,3% | 5,8% | 12,3% |
| 2021 | 6,8% | 5,5% | 3,1% | 15,4% |
| 2022* | 1,9% | 7,2% | 1,9% | 11,0% |

*Dados incompletos para 2019 e 2022.

**Volume por estado:** QLD ~428 GWh, NSW ~238 GWh, VIC ~223 GWh, SA ~93 GWh.

**Precos spot -- diferencial solar vs. pico noturno:** o preco medio no horario de pico noturno (17h-21h) superou o preco medio no horario solar (10h-14h) por fator de 2,1x a 5,3x, dependendo do estado. Em SA no ano de 2021, o pico noturno chegou a 14x o preco solar.

## Resultados Principais

- A receita potencial agregada da venda de curtailment ao preco de pico noturno e de AUD 119 milhoes/ano para as 44 usinas, distribuida: QLD AUD 61,2M, NSW AUD 27,1M, VIC AUD 22,8M, SA AUD 7,5M.
- A receita media por usina e de AUD 2,7 milhoes/ano, com maximo de AUD 7,4M.
- Essa receita equivale a 36% da receita anual total no mercado spot (ignorando marginal loss factors) das usinas estudadas.
- O curtailment diario medio por usina e de 68 MWh. Em intervalos de 5 minutos com curtailment ativo, a magnitude tipica e 20-30% da capacidade AC da usina.
- Para capturar o curtailment diario medio, uma bateria com ~3 horas de armazenamento seria suficiente. Para uma usina de 50 MW_AC, isso implica BESS de 10-15 MW / 30-45 MWh.
- A projecao do AEMO (ISP 2022) indica curtailment de VRE atingindo ~20% da geracao disponivel ate 2050, o que torna as estimativas atuais conservadoras.
- A reducao de emissoes estimada, caso toda energia curtailed fosse despachada, seria de 606 kt CO2-e por ano.

## Insights Relevantes para o Projeto BESS Belmonte

### Configuracoes de Solar + Storage Co-localizado

O relatorio detalha quatro configuracoes possiveis sob as novas regras do NEM (Figura 2, p. 11):

1. **DC-coupled com BDU agendado (scheduled)**: solar e bateria compartilham inversor, registrados como uma unica unidade bidirecional (BDU). Um unico DUID. A bateria pode consumir da rede, ofertar em ate 20 bandas de preco bidirecionais. O AEMO nao gera previsao solar separada (UIGF).
2. **DC-coupled com GU semi-agendada (semi-scheduled)**: mesmo arranjo fisico, mas a bateria e classificada como geradora semi-agendada. AEMO produz UIGF para o recurso solar. A bateria nao pode consumir da rede alem de carga auxiliar.
3. **Hibrido AC-coupled (scheduled BDU + semi-scheduled GU)**: bateria e solar com inversores separados, compartilhando ponto de conexao. Dois DUIDs. Cada recurso e classificado independentemente. Conformidade agregada no ponto de conexao.
4. **Hibrido PV-BESS**: similar ao anterior, com dois DUIDs.

Para Belmonte, a configuracao mais provavel e a **hibrida AC-coupled** (opcao 3 ou 4), dado que a UFV ja existe e o BESS seria retrofit. O ponto critico e a **conformidade agregada**: sob as regras IRP do NEM, se a usina solar recebe instrucao de despacho limitada (cap), a bateria pode absorver a energia excedente desde que a soma no ponto de conexao respeite o limite. Antes dessa regra, a restricao era aplicada por unidade geradora, impedindo a bateria de absorver curtailment mesmo que houvesse capacidade de linha disponivel.

No contexto brasileiro, essa distincao regulatoria e relevante. A ANEEL ainda nao possui categoria equivalente ao IRP. A viabilidade da configuracao depende do tratamento regulatorio da medicao no ponto de conexao e dos contratos de uso do sistema de transmissao (CUST/MUST).

### Quantificacao e Valoracao do Curtailment

O metodo do relatorio -- regressao de geracao potencial via irradiancia satelital vs. despacho observado -- e diretamente analogo ao problema enfrentado com os dados do ONS. O FC verificado do ONS (geracao verificada / capacidade instalada) ja embute curtailment, assim como o despacho observado no NEMWEB embute curtailment no NEM.

A diferenca fundamental: no NEM, o estudo usa dados de irradiancia satelital (Solcast) para modelar a geracao potencial. No projeto Belmonte, o caminho equivalente seria usar dados de COFF (Constrained-Off Generation) publicados pelo ONS, que registram diretamente os volumes cortados por usina. Isso evita a necessidade de modelar a geracao potencial por regressao, mas limita a analise ao curtailment fisico (restricao de rede), sem capturar o curtailment economico (que no Brasil ocorre quando o PLD atinge o piso).

A valoracao adotada pelo relatorio e conservadora e simplificada: toda energia curtailed do dia e multiplicada pelo preco spot medio do pico noturno. O projeto Belmonte pode adotar abordagem mais sofisticada, ja que dispoe de PLD horario e pode simular despacho otimo do BESS por programacao linear.

### Dimensionamento do BESS para Recuperacao de Curtailment

O relatorio fornece uma heuristica util (p. 16): durante intervalos de 5 minutos com curtailment ativo, a magnitude mediana e ~20% e a media e ~30% da capacidade AC da usina. Para capturar o curtailment diario medio (68 MWh para uma usina media), uma bateria com 3 horas de armazenamento basta.

Aplicando essa heuristica a Belmonte (455 MW):
- Potencia do BESS para capturar curtailment: 20-30% de 455 MW = 91-137 MW.
- O BESS projetado de 50 MW cobre 11% da capacidade, abaixo da faixa sugerida.
- Com 50 MW e 4 horas (200 MWh), o BESS capturaria apenas uma fracao do curtailment total de Belmonte.

Essa limitacao e esperada: o BESS de 50 MW no projeto Belmonte nao foi dimensionado para capturar todo o curtailment, mas para otimizar receita via arbitragem de PLD. A recuperacao de curtailment seria um beneficio incremental -- a bateria carrega com energia curtailed (custo zero) nos periodos de restricao e vende no pico, em vez de comprar energia ao PLD vigente.

### Modelo de Receita do BESS

O relatorio identifica tres pilares de receita para BESS co-localizado (p. 11):

1. **Time-shifting de energia curtailed**: deslocar geracao cortada para horarios de preco alto. E o unico pilar quantificado no estudo.
2. **Arbitragem e servicos ancilares (FCAS)**: carregar da rede em precos baixos e participar de mercados de frequencia. O relatorio reconhece explicitamente que essa receita pode ser *maior* que a do curtailment (p. 4, p. 18).
3. **Mercados futuros**: capacidade, inercia e outros servicos regulados em desenvolvimento.

O projeto Belmonte ja modela o pilar 2 (arbitragem via PLD horario). O pilar 1 (curtailment) seria um beneficio adicional: nos periodos em que o curtailment coincide com PLD baixo, a bateria carregaria a custo zero em vez de ao PLD vigente, aumentando a margem da arbitragem.

### Limitacoes e Diferencas de Contexto

**Diferencas que invalidam transferencia direta de resultados:**

- **Estrutura de mercado**: o NEM opera com preco spot de 5 minutos (30 minutos antes de outubro de 2021) por regiao. O mercado brasileiro usa PLD horario por submercado com piso e teto regulados. A volatilidade e os spreads sao estruturalmente diferentes.
- **Precos negativos**: no NEM, precos spot negativos sao frequentes e causam curtailment economico (geradores se retiram para evitar pagar para gerar). No Brasil, o PLD tem piso positivo (embora baixo), e o curtailment economico se manifesta de forma diferente.
- **Regulacao de co-localizacao**: a categoria IRP do NEM (vigente a partir de junho de 2024) permite conformidade agregada e registro simplificado. O Brasil nao possui mecanismo equivalente ainda. A Lei 15.269/2025 e resolucoes ANEEL em desenvolvimento abordam hibridos, mas com regras distintas.
- **Dados de curtailment**: o NEM nao publica diretamente volumes de curtailment -- o estudo precisou modela-los. O ONS brasileiro publica dados de COFF por usina, o que e uma vantagem para o projeto Belmonte.
- **Escala das usinas**: as 44 usinas do NEM sao menores que Belmonte (455 MW). A usina media no estudo tem geracao anual equivalente a ~140 GWh. Belmonte, com curtailment de 13-23% sobre uma base maior, teria volumes absolutos de curtailment proporcionalmente maiores.

**Conclusoes que se transferem com cautela:**

- A ordem de grandeza do curtailment (10-20% da geracao disponivel) e consistente com os numeros do Nordeste brasileiro.
- O diferencial de preco entre horario solar e pico noturno existe em ambos os mercados, embora com magnitudes diferentes.
- A heuristica de dimensionamento (BESS = 20-30% da capacidade AC para captura total de curtailment) e util como referencia, mesmo que o BESS de Belmonte cubra apenas 11%.

## Citacoes Uteis

1. "The total volume of curtailed energy across all the solar farms studied is approximately 980 GWh per year, which is 16 per cent of the total annual generation across the solar farms in the study -- or the equivalent of the annual generation of 7 average large-scale solar farms." (p. 17)

2. "The average potential annual revenue from stored and shifted curtailment (arbitraged) is $2.7M, with the highest revenue being $7.4M. The revenues available are relatively well-distributed across the different regions, indicating that the potential benefit of a co-located storage asset is more associated with the volume of curtailment than the region." (p. 16)

3. "Across all farms, the typical magnitude of curtailment in MW for a given five-minute interval where curtailment occurs is approximately 20-30 per cent of the AC capacity of the farm, which could be used as a rough guide for the maximum power output of a battery to be installed to capture curtailed energy." (p. 16)

4. "By contrast, the revenue from arbitrage of curtailed energy may be relatively small compared to the potential revenues from a more sophisticated arbitrage strategy allowing charging from the grid and participation in FCAS markets and further ancillary, inertia or capacity markets that may be created in the future." (p. 4)

5. "The introduction of aggregate conformance removes a key barrier for the use of co-located batteries to manage the curtailment of variable renewable energy (VRE) generators." (p. 10)

## Referencias Cruzadas

- **ARENA, "Benchmarking Large-scale Solar PV performance in Australia using satellite weather data," 2022 [9]** -- Detalha a metodologia de modelagem de geracao solar via satelite usada neste estudo. Referencia para quem quiser replicar o modelo de geracao potencial com dados de irradiancia.

- **ARENA, "Large-Scale Solar Operations," 2021 [18]** -- Report anterior da serie Generator Operations que analisa o desempenho operacional de usinas solares no NEM. Contexto para as metricas de performance ratio e perdas.

- **ARENA, "Negative pricing and bidding behaviour on the NEM," 2021 [21]** -- Analise do curtailment economico e comportamento de oferta dos geradores VRE em periodos de preco negativo. Relevante para entender a dinamica de curtailment economico (analogia com PLD no piso no Brasil).

- **AEMO, "Draft 2022 Integrated System Plan," 2021 [2]** -- Projecao de curtailment de VRE atingindo ~20% ate 2050. Referencia para justificar a tendencia crescente do curtailment e a relevancia do BESS como mitigador.

- **AEMC, "National Electricity Amendment (Integrating Energy Storage Systems Into the NEM) Rule 2021: Rule Determination," 2021 [5]** -- Documento regulatorio que criou a categoria IRP. Referencia para comparacao com o framework regulatorio brasileiro para hibridos (Lei 15.269/2025, resolucoes ANEEL).

- **Edify Energy, "Gannawarra Energy Storage System: Learnings and their application in a future power system," 2019 [6]** -- Estudo de caso de BESS co-localizado com solar (Gannawarra). Documenta barreiras praticas encontradas na operacao, incluindo a impossibilidade de capturar curtailment sob as regras anteriores ao IRP.
