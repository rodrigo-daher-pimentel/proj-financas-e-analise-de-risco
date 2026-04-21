# Pesquisa — Preco Capturado e Canibalizacao Solar

Data da pesquisa: 2026-04-06

---

### Q1 — Qual e o Capture Rate Atual de Belmonte?

**Resposta**: Nao ha dados publicados de capture rate especificamente para o Conjunto Belmonte. O calculo exato exige os dados do Consolidado (PLD horario x geracao horaria). Para referencia de mercado no Nordeste brasileiro, os indicadores disponiveis sao indiretos:

- O curtailment solar no Nordeste atingiu 27% em 2025 (Bahia acima de 30%), contra ~14% em 2024 (pv magazine). Curtailment elevado comprime o capture rate, pois a geracao e cortada em horas que poderiam ter PLD positivo.
- O PLD horario no Nordeste tende a ser mais baixo nas horas de pico solar (10h-15h) devido a oferta abundante de renovaveis, especialmente apos 2021 com o PLD horario. O submercado Nordeste apresenta as variacoes mais pronunciadas entre submercados.
- Nao existe publicacao brasileira equivalente ao "capture rate" europeu. A CCEE e o ONS divulgam PLD medio e geracao verificada, mas nao calculam explicitamente a razao preco capturado / preco medio (baseload).

Com base na analogia europeia (mercados com penetracao solar similar ao NE brasileiro apresentam capture rates entre 58-70%), e plausivel que o capture rate solar no Nordeste esteja na faixa de 60-80%, mas essa estimativa depende do perfil horario real do PLD, que varia fortemente entre periodos umidos e secos.

**Fontes**:
- pv magazine — https://www.pv-magazine.com/2025/09/12/brazilian-solar-sector-faces-rising-curtailment-grid-limits/ — set/2025
- OilPrice / ONS — https://oilprice.com/Energy/Energy-General/Brazils-Renewable-Energy-Faces-Crippling-Curtailment-Challenges.html — 2025
- 2W Ecobank (PLD horario) — https://2wecobank.com.br/entendendo-o-pld-e-o-pld-horario/ — 2024
- CCEE — https://www.ccee.org.br/en/ — consulta continua

**Nivel de confianca**: Baixo — Nao existe metrica publicada de capture rate solar para o Nordeste brasileiro. A estimativa de 60-80% e derivada por analogia com mercados europeus de penetracao solar comparavel, sem validacao com dados brasileiros especificos.

**Lacunas**: O calculo preciso requer cruzamento dos dados horarios de PLD Nordeste com a geracao horaria de Belmonte, disponiveis no Consolidado.parquet do Sprint 1. Nenhuma instituicao brasileira (CCEE, ONS, EPE) publica capture rate como metrica padrao.

---

### Q2 — Como o BESS Altera o Preco Capturado?

**Resposta**: O BESS desloca energia de horas de baixo preco (pico solar, meio-dia) para horas de alto preco (pico de demanda, final de tarde/noite), elevando o preco medio capturado por MWh gerado. A formula proposta no HANDOFF e:

$$\text{Preco Capturado}_{BESS} = \frac{\sum_{h} (G_h - p_{c,h} + p_{d,h}) \times PLD_h}{\sum_{h} G_h}$$

onde $G_h$ e a geracao solar na hora h, $p_{c,h}$ e a potencia de carga do BESS, e $p_{d,h}$ e a potencia de descarga.

**O capture rate com BESS pode ultrapassar 1 (100%)?** Sim. O capture rate e definido como preco capturado / preco medio baseload. Se o BESS descarrega sistematicamente nas horas mais caras (acima do preco medio), a media ponderada pela geracao liquida (geracao - carga + descarga) pode superar o preco baseload. Na pratica:

- Timera Energy estima uplift de ate ~30% no capture price com co-localizacao de BESS versus PV-only na Europa.
- Na Australia (NEM), a Gridcog modelou que co-localizacao com BESS de 2h poderia aumentar receitas entre 100% e 400% em condicoes ideais (com capture rate operacional real proximo de 60% do perfeito).
- Na California (CAISO), baterias absorvem energia solar no meio-dia e descarregam >6 GW no pico noturno, reduzindo o ramp em quase 50%.

Portanto, um capture rate BESS acima de 100% e teoricamente possivel e empiricamente observado em mercados com spreads intra-diarios amplos. No Nordeste brasileiro, com PLD potencialmente muito baixo no meio-dia e elevado no pico, o efeito tende a ser significativo.

**Fontes**:
- Timera Energy — https://timera-energy.com/blog/focus-shifts-to-hybrid-ppas-as-solar-capture-prices-plunge/ — 2025
- Gridcog (Australia NEM) — https://www.gridcog.com/blog/how-much-better-could-nem-solar-farms-perform-with-storage — 2025
- Grid Status (CAISO batteries) — https://blog.gridstatus.io/caiso-solar-storage-spring-2025/ — 2025
- Flex Power (definicao market value) — https://flex-power.energy/school-of-flex/market-value-of-renewables/ — 2024

**Nivel de confianca**: Alto — A formula esta alinhada com a literatura. O uplift de 30% (Timera) e a possibilidade de capture rate >100% sao bem documentados.

**Lacunas**: O uplift exato depende do spread intra-diario do PLD no Nordeste, da capacidade/duracao do BESS e das perdas de round-trip. Nao ha estudos publicados com dados brasileiros (PLD horario + BESS) que quantifiquem o efeito especifico para o NE.

---

### Q3 — Canibalizacao Solar no Nordeste — Evidencia Empirica

**Resposta**: O Nordeste brasileiro concentra ~85% da capacidade solar utility-scale do pais e apresenta sinais claros de canibalizacao, embora o termo nao seja usado explicitamente no mercado brasileiro. As evidencias:

**Curtailment como proxy de canibalizacao:**
- Em 2024, o curtailment solar no NE atingiu 14%; em 2025, chegou a 27% (solar) e 20% agregado (pv magazine, ONS).
- Bahia (estado com maior concentracao solar) superou 30% de curtailment em 2025.
- Perdas financeiras acumuladas: >R$ 2 bilhoes entre jan/2024 e jan/2025; USD 370 milhoes estimados em 2025.
- O ONS projeta que ate 2029, 96% do curtailment sera estrutural (excesso oferta-demanda), nao por restricoes de transmissao.

**Duck curve no Nordeste:**
- O perfil do PLD horario no Nordeste ja apresenta depressao nas horas centrais do dia, analogamente a duck curve californiana, embora com menor documentacao formal.
- A capacidade de exportacao do NE para o SE era de 11,6 GW em set/2024, expandida para 13 GW em out/2024 — ainda insuficiente para escoar toda a geracao renovavel.

**Projecao de crescimento:**
- A capacidade solar centralizada no Brasil era de ~17,6 GW em 2024. O PDE (Plano Decenal de Expansao de Energia) da EPE projeta adicao de ~6 GW em solar centralizada ate 2030 (dados do PDE 2030).
- A geracao distribuida pode mais que dobrar dos 30 GW atuais (EPE, 2025), atingindo potencialmente 70 GW em 10 anos.
- Com essa expansao, a canibalizacao tende a se intensificar consideravelmente, especialmente no NE.

**Fontes**:
- pv magazine — https://www.pv-magazine.com/2025/09/12/brazilian-solar-sector-faces-rising-curtailment-grid-limits/ — set/2025
- Energy Channel (curtailment estrutural) — https://www.energychannel.co/post/o-curtailment-no-setor-el%C3%A9trico-brasileiro-entendendo-as-limita%C3%A7%C3%B5es-estruturais — 2025
- ONS (relatorio GT Curtailment) — https://www.ons.org.br/AcervoDigitalDocumentosEPublicacoes/RT%20DGL-ONS%200189-2025%20-%20GT%20Curtailment%20rev1.pdf — 2025
- Moody's Local (curtailment financeiro) — https://moodyslocal.com.br/wp-content/uploads/2024/10/Research-Curtailment-30.10.2024.pdf — out/2024
- EPE (PDE) — https://www.epe.gov.br/pt/publicacoes-dados-abertos/publicacoes/plano-decenal-de-expansao-de-energia-pde — 2024
- Canal Solar (GD 70 GW) — https://canalsolar.com.br/geracao-distribuida-potencia-instalada-epe/ — 2025
- Rysta Energy — https://www.rystadenergy.com/insights/latam-energy-corner-curtailment-poses-a-new-risk-for-renewables-in-brazil — 2025

**Nivel de confianca**: Alto — O curtailment crescente e bem documentado pelo ONS e por analistas independentes. A projecao de piora com expansao solar e consenso entre ONS, EPE e mercado.

**Lacunas**: Faltam series historicas longas de PLD horario no NE para quantificar a depressao de preco nas horas solares (duck curve) com rigor estatistico. O PDE nao projeta explicitamente capture rate ou canibalizacao como metrica.

**Questao derivada**: Seria util calcular, com os dados do Consolidado, a correlacao entre geracao solar horaria de Belmonte e PLD horario no NE, para quantificar empiricamente a duck curve local.

---

### Q4 — Preco Capturado vs. Receita Absoluta — Qual Metrica Importa?

**Resposta**: Sao metricas complementares que respondem perguntas distintas:

| Metrica | Definicao | O que revela |
|---|---|---|
| Preco Capturado (Capture Price) | Media ponderada do preco de mercado pela geracao: $\frac{\sum G_h \times PLD_h}{\sum G_h}$ (EUR ou R$/MWh) | Qualidade do perfil de geracao — quanto cada MWh gerado vale no mercado |
| Capture Rate (Value Factor) | Preco Capturado / Preco Medio Baseload (%) | Posicao relativa ao mercado — se a tecnologia gera nas horas certas ou erradas |
| Receita Absoluta | $\sum G_h \times PLD_h$ (R$ total) | Volume financeiro total — depende de preco E quantidade |

**Qual o investidor olha?**

O investidor olha ambas, mas com enfases diferentes conforme o estagio:

1. **Avaliacao de projeto (pre-investimento)**: O capture rate e a metrica de risco. Ele indica a exposicao da tecnologia a canibalizacao futura. Um capture rate em declinio sinaliza erosao estrutural de receita — mesmo que a receita absoluta ainda cresca por expansao de capacidade. Consultorias como AFRY, Pexapark e Timera projetam capture curves de longo prazo como insumo central para valuation de PPAs.

2. **Operacao (pos-investimento)**: A receita absoluta e o que paga divida e gera retorno. Um capture rate de 60% com PLD medio alto pode gerar mais receita absoluta que um capture rate de 90% com PLD medio baixo.

3. **Com BESS**: O BESS atua diretamente sobre o capture rate (desloca energia para horas mais caras), mas o objetivo final e maximizar a receita absoluta (ou, no modelo com risco, a receita ajustada ao risco via CVaR).

A relacao e: $\text{Receita} = \text{Capture Price} \times \text{Geracao Total}$. O BESS melhora o Capture Price sem alterar a Geracao Total (exceto por perdas de round-trip), gerando ganho liquido de receita.

**Fontes**:
- Enlitia (definicao capture price) — https://www.enlitia.com/resources-blog-post/capture-price-definition — 2024
- Flex Power (market value renewables) — https://flex-power.energy/school-of-flex/market-value-of-renewables/ — 2024
- Pexapark (capture curves ERCOT/PJM) — https://pexapark.com/blog/introducing-capture-curves-for-ercot-and-pjm/ — 2025
- AFRY (capture analysis) — https://afry.com/en/service/afry-analytics-capture — 2024
- KYOS (capture rates Europa) — https://power.kyos.com/capture-rates — 2024

**Nivel de confianca**: Alto — A distincao entre capture rate e receita absoluta e padrao na literatura de mercados de energia renovavel.

**Lacunas**: Nenhuma lacuna material. A aplicacao ao contexto brasileiro (PLD horario no NE) e direta.

---

### Q5 — Comparacao com Outros Mercados

**Resposta**: A tabela abaixo sintetiza os capture rates solares em mercados relevantes:

| Mercado | Capture Rate Solar (2024) | Tendencia | Penetracao Solar | Estagio de Canibalizacao |
|---|---|---|---|---|
| **Alemanha** | ~60% (media anual); meses de verao <50% | Queda acentuada (era >80% em 2021-2022) | ~12% da geracao | Avancado — 20% da geracao PV em horas de preco negativo |
| **Espanha** | ~58% (primavera); abril/2024 = 41% | Queda dramatica (0,70 para 0,36 entre 2023-2024) | ~17% da geracao | Avancado — primeiros precos negativos registrados em 2024 |
| **Franca** | ~65% (abr-set) | Em declinio | ~5% da geracao | Intermediario |
| **Australia (NEM)** | Dados exatos nao publicados como metrica unica; precos negativos em 23-26% das horas (Q4/2024) em Victoria/SA | Erosao rapida | ~18% da geracao | Avancado — precos negativos 4x mais frequentes que na Europa |
| **California (CAISO)** | Nao publicado como "capture rate"; duck curve extrema; >6 GW de baterias ja absorvem excesso solar | Baterias mitigando ativamente | ~25% da geracao | Avancado, porem mitigado por 10+ GW de BESS |
| **NE Brasil** | Nao publicado; estimativa 60-80% (por analogia) | Curtailment crescente (14% em 2024, 27% em 2025) indica piora | ~85% do solar utility-scale nacional concentrado no NE | Intermediario a avancado — curtailment estrutural crescente |

**Quanto o BESS melhora o capture rate?**
- Europa (Timera): uplift de ate ~30% no capture price com co-localizacao BESS.
- Australia (Gridcog): receitas 100-400% maiores com BESS co-localizado (2h de duracao), capture operacional ~60% do otimo.
- California: baterias reduziram o ramp noturno em ~50% e absorvem >6 GW de excesso solar diario.

**Posicao do NE brasileiro:**
O Nordeste esta em estagio intermediario-avancado de canibalizacao. O curtailment (27% solar) supera os niveis europeus, mas o mercado brasileiro tem particularidades: (i) PLD com piso regulatorio (atualmente ~R$ 69/MWh em 2024) que limita a queda de preco; (ii) ausencia de precos negativos formais no PLD; (iii) predominancia de contratos bilaterais com exposicao parcial ao spot. A ausencia de precos negativos no PLD suaviza parcialmente o efeito de canibalizacao vis-a-vis a Europa.

**Fontes**:
- S&P Global — https://www.spglobal.com/energy/en/news-research/latest-news/electric-power/013125-deflating-capture-prices-pull-solar-wind-market-values-down-across-europe-in-2024 — jan/2025
- GEM Energy Analytics (capture rates 2024) — https://gemenergyanalytics.substack.com/p/solar-capture-rates-in-2024 — nov/2024
- Corrie Energy (canibalizacao) — https://corrieenergy.com/2025/04/09/solars-biggest-challenge-is-not-cost-it-is-price-cannibalization/ — abr/2025
- Gridcog (NEM + BESS) — https://www.gridcog.com/blog/how-much-better-could-nem-solar-farms-perform-with-storage — 2025
- Grid Status (CAISO baterias) — https://blog.gridstatus.io/caiso-solar-storage-spring-2025/ — 2025
- Timera Energy (hybrid PPA uplift) — https://timera-energy.com/blog/focus-shifts-to-hybrid-ppas-as-solar-capture-prices-plunge/ — 2025
- WattClarity (Australia precos negativos) — https://wattclarity.com.au/articles/2026/04/is-a-battery-correlation-penalty-looming/ — abr/2026
- Why Solar (Australia arbitragem) — https://www.whysolar.com.au/blog/battery-arbitrage-australia — 2025
- pv magazine (cross-border canibalizacao) — https://www.pv-magazine.com/2025/02/28/solar-growth-drives-cross-border-cannibalization-in-europe-says-enervis/ — fev/2025

**Nivel de confianca**: Alto para Europa e Australia (dados publicados por S&P, GEM Analytics). Medio para o NE brasileiro (estimativa por analogia). Medio para California (capture rate nao e metrica padrao no CAISO; evidencia indireta via duck curve e despacho de baterias).

**Lacunas**: Capture rates para CAISO e NEM nao sao publicados como metrica padronizada como na Europa. Para o NE brasileiro, a comparacao depende do calculo com dados reais do PLD horario.

---

### Q6 — Preco Capturado e Contrato

**Resposta**: A interacao entre preco capturado e tipo de contrato define a proposicao de valor do BESS:

**Cenario 1 — Contrato flat (preco fixo, volume fixo):**
- O gerador solar vende um volume contratado a preco fixo (ex: R$ 200/MWh).
- Se a geracao horaria difere do perfil contratado, a diferenca e liquidada na CCEE ao PLD horario.
- Nas horas de pico solar (PLD baixo), a usina gera mais que o contratado pro-rata horario: vende o excedente ao PLD baixo.
- Nas horas de pico de demanda (PLD alto), a usina gera pouco ou nada: compra a diferenca ao PLD alto.
- O **custo de liquidacao** (settlement cost) e a penalidade por descasamento entre perfil de geracao e perfil contratado.
- O BESS reduz esse custo: armazena excedente solar (evitando venda a PLD baixo) e descarrega no pico (evitando compra a PLD alto). O valor do BESS nesse cenario e essencialmente a reducao do custo de liquidacao.

**Cenario 2 — 100% spot (sem contrato, toda geracao liquidada ao PLD):**
- Toda a receita depende do PLD horario: $\text{Receita} = \sum G_h \times PLD_h$.
- O capture rate e diretamente observavel e determina a receita.
- O BESS atua como instrumento de arbitragem temporal pura: compra energia (carga) quando PLD e baixo, vende (descarga) quando PLD e alto.
- O valor do BESS nesse cenario e o spread intra-diario capturado, descontadas perdas de round-trip.
- Este e o cenario modelado no projeto (100% spot), o que simplifica a formulacao e isola o efeito do BESS sobre a receita de forma transparente.

**Por que modelar 100% spot?**
- Isola o efeito puro da arbitragem temporal do BESS.
- Evita complexidade de modelar termos contratuais (volume, sazonalizacao, flexibilidade).
- Representa o worst-case de exposicao a volatilidade — se o BESS agrega valor sob 100% spot, tambem agregara com contrato (onde reduz custo de liquidacao).
- O resultado pode ser reinterpretado para cenarios com contrato: a receita incremental do BESS no spot equivale aproximadamente a reducao do custo de liquidacao no cenario contratado.

**Fontes**:
- CCEE (mecanismo de liquidacao) — https://www.ccee.org.br/en/ — consulta continua
- Mercado Livre de Energia (PLD e liquidacao) — https://www.mercadolivredeenergia.com.br/pld/ — 2024
- Pexapark (PPA structures) — https://pexapark.com/solar-power-purchase-agreement-ppa/ — 2025
- Timera Energy (hybrid PPA e BESS) — https://timera-energy.com/blog/focus-shifts-to-hybrid-ppas-as-solar-capture-prices-plunge/ — 2025
- DNV (fair PPA price) — https://www.dnv.com/article/what-is-a-fair-price-for-a-ppa--186034/ — 2024

**Nivel de confianca**: Alto — O mecanismo de liquidacao da CCEE e bem documentado. A logica de valor do BESS sob contrato flat versus spot e padrao na literatura.

**Lacunas**: O piso do PLD (~R$ 69/MWh em 2024) limita o downside nas horas solares, reduzindo potencialmente o spread intra-diario disponivel para arbitragem comparado a mercados europeus com precos negativos. A magnitude exata do custo de liquidacao para uma usina solar no NE depende dos dados horarios do Consolidado.

---

## Sintese e Conexoes entre Questoes

O bloco de pesquisa revela um argumento coerente para o papel do BESS:

1. A canibalizacao solar no NE brasileiro e real e crescente (Q3), com curtailment atingindo 27% em 2025.
2. O capture rate solar, embora nao medido formalmente no Brasil, esta provavelmente na faixa de 60-80% e em declinio (Q1, Q5).
3. Mercados mais maduros (Alemanha, Espanha, Australia) ja experimentam capture rates de 41-60%, confirmando a trajetoria provavel do NE (Q5).
4. O BESS eleva o capture rate em ate ~30% e pode leva-lo acima de 100% via arbitragem temporal (Q2).
5. O investidor avalia tanto o capture rate (risco de canibalizacao) quanto a receita absoluta (retorno financeiro); o BESS melhora ambos (Q4).
6. A modelagem 100% spot e valida como caso-base e fornece um upper bound do valor do BESS em termos de arbitragem pura (Q6).

Essa cadeia fundamenta a motivacao do modelo de otimizacao estocastica: o BESS transforma o perfil de receita da usina solar, mitigando a canibalizacao e capturando spreads intra-diarios que, de outra forma, seriam perdidos.

---

## Achados da Auditoria Academica (2026-04-21)

### A1 -- Dependencia conjunta PLD x FC no Nordeste: vies direcional, nao aleatorio

A correlacao negativa intradia entre geracao solar e PLD documentada neste bloco (canibalizacao via merit order) tem implicacao direta para a Sprint 4. Tratar PLD e FC como independentes na geracao de cenarios sobrestima sistematicamente o valor do BESS: o modelo passa a amostrar estados (PLD baixo, FC alto) e (PLD alto, FC baixo) em proporcoes que nao correspondem a realidade empirica, onde ambos caminham juntos por razao causal.

Esse vies e direcional, nao aleatorio -- nao desaparece com aumento de cenarios. A correcao canonica e gerar cenarios conjuntos por copula sobre (PLD_h, FC_h) marginal condicional a hora do dia e ao mes. Alternativa mais simples: reamostragem por blocos de dias inteiros, que preserva a dependencia empirica sem impor estrutura parametrica. A infraestrutura de bootstrap A da Sprint 2 ja permite a extensao para cenarios conjuntos.

A auditoria classifica esta lacuna como *blocker* da Sprint 4. Prioridade 5, esforco 8-12 celulas.

### A2 -- Quantificacao empirica do capture rate de Belmonte: acao prioritaria

O capture rate solar especifico de Belmonte nao e publicado e permanece lacuna material da Sprint 3/4. Com os dados do Consolidado.parquet (PLD horario Nordeste x geracao horaria Belmonte), o calculo e direto:

$$\text{Capture Rate}_{Belmonte} = \frac{\sum_h G_h \cdot PLD_h / \sum_h G_h}{\sum_h PLD_h / 24 \cdot N_{dias}}$$

A estimativa de 60-80% por analogia europeia deve ser substituida pelo valor empirico real como parte da EDA da Sprint 3. Alem da serie anual, reportar capture rate mensal captura o efeito sazonal do curtailment e do PLD.

### A3 -- Canibalizacao como contexto, nao como variavel do modelo

A canibalizacao solar e bem documentada como tendencia estrutural (curtailment 13% em 2024, projetado 23,5% em 2026 pelo ONS), mas o modelo do projeto nao projeta o capture rate futuro -- trabalha com a amostra historica jul/2023-mar/2026. Essa escolha e defensavel, mas a secao de limitacoes deve explicitar que os resultados sao condicionais ao regime observado e nao capturam potencial aceleracao da canibalizacao com expansao solar futura (6 GW adicionais no PDE 2030, ate 70 GW em GD).
