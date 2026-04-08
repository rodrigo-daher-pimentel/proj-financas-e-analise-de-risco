# Pesquisa -- Conjunto Belmonte (Dados Especificos da Usina)

Pesquisa conduzida em 06/04/2026 para fundamentar as questoes levantadas no `HANDOFF.md`. Resultados baseados em fontes publicas (ANEEL, ONS, CCEE, imprensa especializada, plataformas de mercado) e nas demonstracoes financeiras auditadas ja resumidas no `RESUMO.md`.

---

## Q1 -- Capacidade Instalada: 155 MW ou 50 MW?

**Resposta**: O "Conj. Belmonte" (`CJU_PEBELM`) no ONS corresponde ao conjunto completo de 4 centrais (Belmonte 1-1 a 1-4), com capacidade instalada total de ~155 MW (155.001 kW conforme DF auditada). Cada central individual tem aproximadamente 49 MW de capacidade liquida (a Belmonte 1-3, por exemplo, registra 49.110 kW instalados e 47.956 kW liquidos conforme a REA ANEEL n. 7.929/2019).

A ANEEL liberou a operacao comercial de 153,8 MW da UFV Belmonte em dezembro de 2023 (Despachos 4.733 a 4.736), referentes as unidades UG1 a UG16 das 4 centrais. Portanto, o dado de FC do ONS para `CJU_PEBELM` reflete o conjunto de ~155 MW, nao uma central individual de 50 MW.

A coluna `capacidade_instalada_mw` no Consolidado do projeto deve ser verificada empiricamente no dataset. Se exibir ~50 MW, trata-se de uma central individual reportada pelo ONS; se exibir ~155 MW, corresponde ao conjunto. Dado que o ONS agrupa as 4 centrais sob um unico codigo de conjunto (`CJU_PEBELM`), o valor esperado e ~155 MW.

Quanto ao BESS de 50 MW: se o modelo dimensiona o BESS para 50 MW, isso equivale a ~32% da capacidade do conjunto (155 MW). Para uma central individual (~49 MW), o BESS seria de escala 1:1. A escolha depende do escopo: se o exercicio modela o conjunto, 50 MW e conservador; se modela uma central, e proporcional.

**Fontes**:
- Aneel libera operacao de 153,8 MW da UFV Belmonte -- CanalEnergia -- https://www.canalenergia.com.br/noticias/53264899/aneel-libera-operacao-de-1538-mw-da-ufv-belmonte
- ANEEL REA n. 7.929/2019 -- https://www2.aneel.gov.br/cedoc/rea20197929ti.pdf
- Parque Solar Belmonte 1-4: O Mais Eficiente de Novembro de 2024 -- ePowerBay -- https://www.epowerbay.com/single-post/parque-solar-belmonte-1-4-o-mais-eficiente-de-novembro-de-2024
- Belmonte Solar Project -- Global Energy Monitor -- https://www.gem.wiki/Belmonte_Solar_Project

**Nivel de confianca**: Alto -- confirmado por REA ANEEL, Despachos de operacao comercial e DF auditada.

**Lacunas**: Nao foi possivel confirmar diretamente o valor exato da coluna `capacidade_instalada_mw` no Consolidado sem executar o notebook. Recomenda-se verificar com `pd.read_parquet("Consolidado.parquet")["capacidade_instalada_mw"].unique()`.

---

## Q2 -- Contrato de Autoproducao vs. Exposicao ao Spot

**Resposta**:

**Antes do contrato RIMA (dez/2023 a ago/2024)**: A operacao comercial iniciou em dezembro de 2023. A RIMA adquiriu 90% das acoes ordinarias em maio de 2024, com fechamento em 20/08/2024. Nos primeiros ~8 meses, a usina provavelmente operou como Produtora Independente de Energia (PIE) sem contrato de autoproducao, vendendo energia no mercado (ACL ou spot). A DF de 2024 ja registra R$ 55,3M como "Fornecimento de energia" (contrato de autoproducao), indicando que o contrato retroagiu ou que houve algum arranjo contratual provisorio. A receita CCEE de R$ 1,6M sugere liquidacao residual no mercado de curto prazo.

**Exposicao residual sob autoproducao por equiparacao**: Sob esse regime, a RIMA consome a energia gerada como autoprodutora. A exposicao ao PLD ocorre nos desvios horarios: quando a geracao excede o consumo contratado, o excedente e liquidado na CCEE ao PLD; quando ha deficit (noite, dias nublados), a usina compra energia no curto prazo ao PLD. Os R$ 4,7M pagos a CCEE refletem predominantemente esses ajustes de curto prazo -- uma combinacao de compras noturnas para cobrir a obrigacao contratual e encargos setoriais (ESS, EER).

**Perfil do contrato**: A DF nao detalha se o contrato com a RIMA e flat ou segue perfil industrial. Contudo, a RIMA e uma siderurgica (producao de ferroligas), com demanda industrial relativamente constante (operacao 24h). Sob contrato flat, a usina precisa comprar energia noturna no spot para entregar a cota contratada, o que explica os R$ 0,9M de "compra de energia" e parte dos R$ 4,7M de custos CCEE.

**Justificativa para premissa 100% spot**: O modelo do projeto pode ser enquadrado como: "avaliacao do valor de um BESS para um gerador solar hipotetico no Nordeste com exposicao total ao PLD." Essa premissa e uma simplificacao declarada. A operacao real de Belmonte sob autoproducao tem exposicao parcial ao PLD (apenas desvios). Tratar como 100% spot maximiza o valor da arbitragem e representa o upper bound do beneficio do BESS.

**Fontes**:
- Veirano act on transaction between Belmont and Rima Industrial -- https://thelatinamericanlawyer.com/veirano-act-on-transaction-between-belmont-and-rima-industrial/
- RIMA Industrial -- Energia -- https://www.rima.com.br/services/energia/
- MegaWhat -- Autoprodutor de Energia -- https://megawhat.energy/verbetes/69702/autoprodutor-de-energia
- RESUMO.md (Decomposicao de Receita, Nota 14)

**Nivel de confianca**: Medio -- a transacao RIMA e confirmada, mas os detalhes do contrato (perfil flat vs. modulado, cobertura retroativa) nao sao publicos.

**Lacunas**: (1) Nao foi possivel confirmar se o contrato retroagiu a dez/2023 ou se houve regime de venda diferente nos primeiros meses. (2) Nao ha detalhamento publico da decomposicao dos R$ 4,7M CCEE entre compras de energia e encargos setoriais. (3) Perfil horario do contrato (flat vs. industrial) nao disponivel.

**Questao derivada**: Qual parcela dos R$ 4,7M de custos CCEE corresponde a encargos setoriais (ESS, EER, CDE, PROINFA) vs. compras liquidas de energia? Essa decomposicao informaria o beneficio real do BESS em reduzir custos CCEE.

---

## Q3 -- TUST e Encargos: Impacto no Valor do BESS

**Resposta**:

**TUST do BESS co-localizado**: A TUST incide sobre o Montante de Uso do Sistema de Transmissao (MUST) contratado no ponto de conexao. Se o BESS opera behind-the-meter (co-localizado, antes do ponto de medicao com o SIN), a potencia maxima injetada no ponto de conexao nao aumenta -- o BESS desloca a geracao solar no tempo, mas respeita o MUST existente. Nesse cenario, a TUST nao aumentaria. O valor atual de R$ 10,2M/ano (R$ 65.819/MW-ano) permaneceria inalterado.

**Desconto de 50% na TUST**: Belmonte, como fonte solar incentivada com potencia entre 30 MW e 300 MW, faz jus ao desconto de 50% na TUST/TUSD (art. 26, Lei 9.427/1996). O R$ 10,2M/ano ja deve refletir esse desconto (TUST cheia seria ~R$ 20,4M). A regulacao atual (ANEEL Consulta Publica 2024) debate a extincao desses descontos para novas outorgas a partir de 2026, mas Belmonte (outorgada em 2019) manteria o beneficio.

**Dupla cobranca para BESS**: O principal debate regulatorio vigente e a "dupla cobranca" de TUST: pagar como consumidor ao carregar e como gerador ao injetar. A proposta da area tecnica da ANEEL previa essa dupla incidencia, mas o voto do diretor Fernando Mosna recomendou nao cobrar TUST no momento do consumo (carregamento). Em abril de 2026, a ANEEL autorizou o primeiro SAE co-localizado a uma usina solar (UFV Sol de Brotas 7, Bahia), indicando evolucao regulatoria favoravel. Porem, a regulamentacao definitiva ainda nao foi publicada.

**TUSD se carregar da rede**: Se o BESS carregar energia da rede (cenario de arbitragem pura, nao co-localizado), incidiria TUSD sobre a energia consumida, alem de encargos setoriais sobre o consumo. No cenario co-localizado proposto pelo projeto (carregar da geracao solar propria), isso nao se aplica.

**Encargos setoriais**: Para autoprodutores, ha nao-incidencia de CDE e PROINFA nas porcoes TUSD/TUST, conforme regras da CCEE. Entretanto, o EER (Encargo de Energia de Reserva) e o ESS-SE (Encargo de Servicos do Sistema -- Seguranca Energetica) sao cobrados pela CCEE separadamente. O BESS co-localizado, operando como extensao da usina, nao deveria gerar encargos adicionais sobre a energia armazenada (nao ha novo consumo do SIN). Contudo, a regulamentacao especifica para armazenamento ainda esta em definicao.

**R$ 4,7M CCEE e BESS**: Parte desse custo representa compras de energia no curto prazo para cobrir deficits (noturno, dias de baixa irradiancia). O BESS reduziria esse deficit ao armazenar energia solar diurna para entrega noturna, diminuindo o volume de compra no spot. Esse beneficio e adicional a receita de arbitragem.

**Fontes**:
- A regulacao do armazenamento de energia no Brasil -- Canal Solar -- https://canalsolar.com.br/regulacao-do-armazenamento-energia-brasil/
- Regulamentacao para o Armazenamento de Energia -- ANEEL -- https://www2.aneel.gov.br/cedoc/air2023001sgm.pdf
- Lei 15.269/2025 e BESS -- Lux Energia -- https://www.luxenergia.com.br/post/lei-15269-bess-armazenamento-energia
- ANEEL autoriza primeira unidade armazenadora vinculada a usina -- https://www.gov.br/aneel/pt-br/assuntos/noticias/2026/sistema-de-armazenamento-de-energia-aneel-autoriza-primeira-unidade-armazenadora-vinculada-a-usina
- Descontos na TUST e na TUSD para fontes incentivadas -- Senado -- https://www12.senado.leg.br/publicacoes/estudos-legislativos/tipos-de-estudos/textos-para-discussao/td165
- Tarifa de transmissao tera reducao media de ate 30% no Norte e Nordeste -- Canal Solar -- https://canalsolar.com.br/tarifa-de-transmissao-tera-reducao-media-de-ate-30-no-norte-e-nordeste/

**Nivel de confianca**: Medio -- a logica regulatoria e consistente, mas a regulamentacao especifica de TUST/TUSD para BESS co-localizado ainda nao foi consolidada pela ANEEL.

**Lacunas**: (1) Regulamentacao definitiva da ANEEL para tarifacao de armazenamento (dupla cobranca) pendente. (2) Decomposicao dos R$ 4,7M CCEE entre encargos e compras de energia nao disponivel publicamente. (3) Tratamento do desconto de 50% TUST para a parcela BESS nao definido.

**Correcao ao HANDOFF**: O HANDOFF nao menciona o desconto de 50% na TUST/TUSD que Belmonte ja usufrui como fonte incentivada. Os R$ 10,2M/ano provavelmente ja refletem esse desconto, o que implica TUST cheia de ~R$ 20,4M.

---

## Q4 -- Custos Reais como Referencia para Modelagem do BESS

**Resposta**:

**O&M do BESS**: Segundo o NREL ATB 2024, o custo fixo de O&M (FOM) para BESS utility-scale e estimado em 2,5% do CAPEX em US$/kW-ano. Para um BESS de 50 MW / 200 MWh (4h de duracao), com CAPEX de referencia EPE de R$ 6.000-7.000/kW, o FOM seria:
- 2,5% x R$ 6.500/kW = R$ 162,50/kW-ano = **R$ 8,1M/ano** para 50 MW.
- Em termos absolutos: US$ 5-15/kW-ano (faixa NREL/BNEF) equivale a R$ 29-87/kW-ano (cambio R$ 5,80), ou **R$ 1,5M a R$ 4,3M/ano** para 50 MW.
- Comparacao: o O&M solar de Belmonte e R$ 0,8M/ano (R$ 5.148/MW-ano), extremamente baixo. O BESS adicionaria um custo de O&M 2x a 10x superior ao solar existente.

**Seguros do BESS**: Baterias LFP (litio-ferro-fosfato) apresentam risco de thermal runaway, exigindo seguros especificos. O premio de seguro para BESS e tipicamente 0,5-1,5% do CAPEX por ano. Para CAPEX de R$ 325M (50 MW x R$ 6.500/kW):
- 0,5% = R$ 1,6M/ano
- 1,5% = R$ 4,9M/ano
- Para referencia, o seguro solar de Belmonte e R$ 3,4M/ano para R$ 735M de ativos (0,46% do CAPEX). O BESS teria taxa de seguro proporcionalmente mais alta.

**BESS e reducao de custos CCEE**: O BESS reduziria a necessidade de compra de energia no curto prazo (R$ 0,9M de "compra de energia" + parcela dos R$ 4,7M CCEE). Ao armazenar energia solar diurna para entrega noturna, o deficit horario diminui, reduzindo a exposicao negativa ao PLD. Esse beneficio nao foi contabilizado no modelo de arbitragem e representa receita incremental.

| Custo | Solar (real, R$ mil/ano) | BESS (estimado, R$ mil/ano) | Observacao |
|---|---|---|---|
| O&M | 798 | 1.500 -- 8.100 | Faixa ampla conforme referencia |
| Seguros | 3.410 | 1.600 -- 4.900 | 0,5-1,5% do CAPEX BESS |
| TUST adicional | 0 | 0 (co-localizado) | Sem aumento de MUST |
| Reducao CCEE | -- | (500) -- (2.000) | Beneficio (custo evitado) |

**Fontes**:
- NREL ATB 2024 -- Utility-Scale Battery Storage -- https://atb.nrel.gov/electricity/2024/utility-scale_battery_storage
- NREL ATB 2024 -- PV-Plus-Battery -- https://atb.nrel.gov/electricity/2024/utility-scale_pv-plus-battery
- EPE -- Referencia de CAPEX BESS (ago/2024): R$ 6.000-7.000/kW
- ABSAE -- Custo dos sistemas de armazenamento em baterias -- https://www.absae.org.br/post/custo-dos-sistemas-de-armazenamento-em-baterias-segue-em-queda-e-amplia-viabilidade-no-brasil
- RESUMO.md (custos operacionais Nota 15)

**Nivel de confianca**: Medio -- os parametros de O&M e seguro sao baseados em benchmarks internacionais (NREL) e nacionais (EPE). A aplicabilidade direta ao contexto de Belmonte depende do dimensionamento e tecnologia especificos.

**Lacunas**: (1) O custo de O&M BESS no Brasil pode diferir do benchmark NREL por condicoes locais (mao de obra, importacao de pecas). (2) Premio de seguro especifico para BESS no Brasil nao foi encontrado em fonte publica consolidada. (3) A reducao de custos CCEE depende da decomposicao horaria dos deficits, nao modelada.

---

## Q5 -- Perfil Financeiro: A Usina e Rentavel Sem BESS?

**Resposta**:

**EBITDA e margem**: O EBITDA aproximado de Belmonte em 2024 e ~R$ 24,7M, com margem EBITDA de ~48% sobre a receita liquida (R$ 50,9M). Para UFVs utility-scale no Brasil, margens EBITDA entre 40-60% sao tipicas. Usinas com contratos de longo prazo (ACR) tendem a margens mais estaveis (~50-65%); usinas no ACL ou spot tem maior variabilidade. Os 48% de Belmonte estao dentro da faixa competitiva, embora no limite inferior, pressionados pelos custos elevados de TUST (R$ 10,2M) e CCEE (R$ 4,7M).

**Impacto do BESS**: O incremento de R$ 5,3M/ano (valor estimado na Sprint 2) representaria ~21% de aumento no EBITDA (de R$ 24,7M para R$ 30,0M). Relevante em termos operacionais, mas insuficiente para um payback rapido do CAPEX do BESS. Se o BESS custa R$ 325M (50 MW x R$ 6.500/kW), o payback simples seria ~61 anos, inviavel. Para viabilidade, o BESS precisaria de: (a) CAPEX significativamente menor (tendencia de queda de 45-57% ate 2035, segundo EPE), (b) receitas adicionais (servicos ancilares, recuperacao de curtailment), ou (c) dimensionamento menor e otimizado.

**Divida e financiamento**: Belmonte tem debentures de R$ 158,1M e divida intercompany expressiva com a holding BSH. O capital circulante liquido e negativo em R$ 34,3M. A empresa depende de aportes do grupo controlador. Financiar um BESS exigiria estrutura de project finance separada ou nova emissao de divida, ambos dificultados pelo perfil financeiro apertado. A alternativa seria o BESS ser financiado diretamente pela RIMA ou por um terceiro (IPP de armazenamento).

**Rentabilidade operacional**: A usina gera caixa operacional (EBITDA positivo), mas o servico da divida (R$ 17,9M de despesas financeiras) consome a totalidade. O prejuizo de R$ 19,3M e contabil (dominado por despesas financeiras e depreciacao). A operacao em si e viavel; a estrutura de capital e o gargalo.

**Fontes**:
- RESUMO.md (DRE e Notas 15, 16, 17)
- Greener -- 2025 Strategic Report: Utility Scale in Brazil -- https://conteudos.greener.com.br/utility-scale-report-2025
- ABSAE -- Custo BESS -- https://www.absae.org.br/post/custo-dos-sistemas-de-armazenamento-em-baterias-segue-em-queda-e-amplia-viabilidade-no-brasil

**Nivel de confianca**: Alto para dados contabeis (DF auditada). Medio para benchmark de margem EBITDA (baseado em conhecimento setorial, nao em amostra publica de comparaveis).

**Lacunas**: (1) Nao foi possivel obter benchmark publico consolidado de margens EBITDA para UFVs utility-scale no Brasil. (2) O valor de R$ 5,3M/ano do BESS e da Sprint 2 e pode estar subestimado ou superestimado dependendo das premissas de preco e operacao. (3) Capacidade de endividamento adicional nao avaliada sem acesso a covenants das debentures.

**Questao derivada**: Se o BESS gera R$ 5,3M/ano de receita incremental, mas adiciona R$ 3-13M/ano em custos (O&M + seguros), o beneficio liquido pode ser negativo. A viabilidade depende de receitas adicionais nao capturadas no modelo atual (curtailment, servicos ancilares, regulacao de tensao).

---

## Q6 -- Garantia Fisica e Lastro de Belmonte

**Resposta**:

**Garantia fisica de Belmonte**: A GF e calculada pela EPE conforme Portaria MME n. 101/2016, com base na producao anual de energia certificada, taxas de indisponibilidade (TEIF, IP) e perdas internas. Para solar fotovoltaica no Nordeste, a GF tipica situa-se entre 20-28% da capacidade instalada.

Dado concreto encontrado: a central Belmonte 1-4 (uma das 4 centrais, ~49 MW) possui GF de **1,8 MWm** (MW medio), conforme reportado pela plataforma ePowerBay. Isso equivale a um fator de capacidade implicito de ~3,7% da capacidade instalada (~49 MW), o que parece muito baixo. Contudo, esse valor pode referir-se a apenas uma fracao das unidades geradoras dessa central (UG1-UG16 sao distribuidas entre as 4 centrais). A GF total do conjunto de 155 MW, estimada pela faixa tipica de 20-28%, seria:
- 20% x 155 MW = **31 MWm**
- 28% x 155 MW = **43,4 MWm**

Na pratica, a geracao media observada da Belmonte 1-4 foi de 1,4 MWm (dez/2023 a nov/2024), ficando 0,4 MWm abaixo da GF de 1,8 MWm. Extrapolando para o conjunto: se cada central tem GF proporcional, a GF total seria ~7,2 MWm (4 x 1,8), implicando fator de ~4,6%. Esse valor e inconsistente com tipicos 20-28% para solar NE, sugerindo que a GF de 1,8 MWm aplica-se a uma parcela menor de unidades geradoras, nao a central inteira.

**BESS e GF**: Ate o momento, a ANEEL nao regulamentou a atribuicao de GF a sistemas de armazenamento. A Lei 15.269/2025 reconhece o armazenamento como infraestrutura do sistema eletrico, mas nao altera a metodologia de calculo de GF. Portanto, a adicao de BESS a Belmonte nao alteraria sua GF atribuida pelo MME. O BESS nao gera energia nova; apenas desloca temporalmente a energia solar existente.

**Contrato RIMA e GF**: O contrato de autoproducao por equiparacao com a RIMA esta limitado a GF da usina, pois o agente so pode vender/alocar energia ate o limite de sua garantia fisica. Excedentes acima da GF sao liquidados na CCEE ao PLD, gerando receita ou custo conforme o preco.

**Fontes**:
- Parque Solar Belmonte 1-4 -- ePowerBay -- https://www.epowerbay.com/single-post/parque-solar-belmonte-1-4-o-mais-eficiente-de-novembro-de-2024
- Garantia Fisica -- MegaWhat -- https://megawhat.energy/verbetes/330/garantia-fisica
- Portaria MME n. 101/2016 -- https://www.legisweb.com.br/legislacao/?id=317807
- Lei 15.269/2025 -- https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15269.htm

**Nivel de confianca**: Baixo para valor exato da GF (dado de 1,8 MWm para Belmonte 1-4 pode referir-se a subconjunto de UGs). Medio para faixa tipica de 20-28%. Alto para a afirmacao de que BESS nao altera GF.

**Lacunas**: (1) GF total do conjunto Belmonte (CJU_PEBELM) nao encontrada em fonte publica. A portaria do MME que define a GF especifica de cada central nao foi localizada. (2) Incerteza sobre a qual escopo exato se aplica o dado de 1,8 MWm. (3) Valor contratual com a RIMA (volume de energia) nao disponivel publicamente.

**Questao derivada**: Para obter a GF oficial de Belmonte, consultar o SIGA (Sistema de Informacoes de Geracao da ANEEL) ou as portarias do MME/SPE que definem GFs individuais. A GF e essencial para calcular o limite de venda contratada e a exposicao residual ao spot.

---

## Q7 -- Comparacao com Premissas do Modelo

**Resposta**: Tabela de reconciliacao atualizada com base na pesquisa:

| Parametro | Modelo do projeto | Dado real (DF + pesquisa) | Divergencia | Recomendacao |
|---|---|---|---|---|
| Capacidade | 50 MW (verificar dataset) | 155 MW (4 centrais); cada central ~49 MW | Se dataset ONS mostra 155 MW, modelo opera sobre o conjunto. Se mostra ~49 MW, opera sobre 1 central | Verificar `capacidade_instalada_mw` no Consolidado |
| Regime de venda | 100% spot (PLD) | Autoproducao por equiparacao com RIMA (97,3% receita contratual, 2,7% CCEE) | Alta -- simplificacao deliberada | Declarar como premissa; modelo avalia valor hipotetico do BESS para gerador 100% exposto ao spot |
| TUST | Nao modelado | R$ 10,2M/ano (~R$ 65.819/MW-ano), ja com desconto de 50% como fonte incentivada | Custo omitido; BESS co-localizado nao adicionaria TUST | Incluir como custo fixo ou declarar omissao; nao impacta receita incremental do BESS |
| Seguros | Nao modelado | R$ 3,4M/ano (solar); BESS adicionaria R$ 1,6-4,9M/ano | Custo omitido | Incluir estimativa de seguro BESS no calculo de viabilidade |
| O&M BESS | Nao modelado | Estimado R$ 1,5-8,1M/ano (50 MW) | Custo omitido | Incluir referencia NREL (2,5% CAPEX ou US$ 5-15/kW-ano) |
| Compra de energia (deficit) | Nao modelado | R$ 0,9M/ano (compra direta) + parcela dos R$ 4,7M CCEE | BESS reduziria esse custo; beneficio nao capturado | Estimar reducao como receita incremental do BESS |
| Depreciacao solar | Nao modelado | R$ 24,3M/ano (3,28% a.a.) | Relevante para VPL e fluxo de caixa | Considerar em analise de viabilidade do projeto integrado |
| Carga tributaria | Nao modelada | ~13,7% da receita bruta (ICMS + PIS/COFINS + IR/CSLL) | Custo omitido | Incluir em analise de sensibilidade |
| Garantia fisica | Nao considerada | Estimada 31-43 MWm para o conjunto (20-28% de 155 MW) | Limita volume de contratos; nao alterada pelo BESS | Declarar como premissa que o modelo opera dentro da GF |
| CAPEX solar (referencia) | Nao modelado | R$ 735,3M (R$ 4,74M/MW, ~US$ 820/kW) | Util como referencia para proporcionalidade do BESS | Comparar CAPEX BESS/CAPEX solar como metrica de escala |
| Perfil financeiro | Nao modelado | Prejuizo R$ 19,3M; EBITDA R$ 24,7M; divida alta | Financiamento do BESS e restritivo na estrutura atual | Reconhecer como limitacao pratica |

**Avaliacao geral**: As divergencias se classificam em tres categorias:

1. **Simplificacoes declaraveis** (nao invalidam o modelo, mas devem ser explicitadas): regime de venda 100% spot, ausencia de garantia fisica como restricao, ausencia de custos tributarios.

2. **Custos omitidos que afetam a viabilidade do BESS**: O&M do BESS, seguros do BESS, e potencialmente TUST (se a regulacao impuser dupla cobranca no futuro). Esses custos podem reduzir ou eliminar o beneficio liquido do BESS.

3. **Beneficios nao capturados**: reducao de compra de energia no curto prazo, potencial recuperacao de curtailment, servicos ancilares. Esses poderiam aumentar o valor do BESS.

**Fontes**: Consolidacao das fontes citadas nas questoes Q1-Q6.

**Nivel de confianca**: Alto para a identificacao das divergencias. Medio para as estimativas quantitativas (dependem de premissas de custo e regulacao).

---

## Observacoes Finais

### Questoes Derivadas Identificadas

1. **Decomposicao dos R$ 4,7M CCEE**: Qual parcela e encargo setorial vs. compra de energia? Impacta diretamente o beneficio do BESS.
2. **GF oficial de Belmonte**: Consultar SIGA/ANEEL ou portarias MME/SPE para o valor exato de GF por central e para o conjunto.
3. **Viabilidade liquida do BESS**: Receita de arbitragem (R$ 5,3M) menos custos adicionais (O&M + seguros = R$ 3-13M) pode resultar em destruicao de valor. Receitas complementares (curtailment, ancilares) sao essenciais.
4. **Capacidade no dataset ONS**: Verificar empiricamente o valor em `capacidade_instalada_mw` no Consolidado para resolver ambiguidade 50 MW vs. 155 MW.

### Correcoes ao HANDOFF

1. **Q3**: O HANDOFF nao menciona que Belmonte ja possui desconto de 50% na TUST como fonte incentivada solar (art. 26, Lei 9.427/1996). Os R$ 10,2M/ano ja refletem esse desconto.
2. **Q1**: A ANEEL liberou 153,8 MW (nao 155 MW exatos) em operacao comercial. A DF registra 155.001 kW de capacidade instalada. A diferenca (~1,2 MW) pode ser por arredondamento ou capacidade autorizada vs. instalada.
3. **Q6**: A GF de 1,8 MWm reportada para Belmonte 1-4 pela ePowerBay provavelmente refere-se a um subconjunto de unidades geradoras, nao a central inteira de ~49 MW. Requer validacao no SIGA.

---

*Pesquisa concluida em 06/04/2026. Fontes: ANEEL, ONS, CCEE, ePowerBay, Global Energy Monitor, Canal Solar, CanalEnergia, MegaWhat, NREL ATB 2024, Veirano Advogados, RIMA Industrial, Grupo Cobra, EPE, Senado Federal.*
