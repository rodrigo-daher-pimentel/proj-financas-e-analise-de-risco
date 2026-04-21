# Pesquisa -- Mecanica do Mercado

Pesquisa realizada em 06/04/2026 para fundamentar o bloco "Mecanica do Mercado" do projeto BESS + UFV Belmonte.

---

## Q1 -- Cadeia de Modelos: NEWAVE -> DECOMP -> DESSEM

**Resposta**:

O preco horario da energia no Brasil (PLD) resulta de uma cadeia hierarquica de tres modelos computacionais desenvolvidos pelo CEPEL, cada um refinando a solucao do anterior por meio de funcoes de custo futuro (FCF).

**NEWAVE (medio prazo)**
- Horizonte: 5 a 15 anos, discretizacao mensal.
- Metodo: Programacao Dinamica Dual Estocastica (PDDE). Resolve o trade-off entre usar agua agora (custo zero de geracao hidraulica) versus armazena-la para o futuro (evitando despacho termico caro). A cada iteracao, constroi cortes de Benders que aproximam a FCF -- a relacao entre volumes armazenados nos reservatorios, tendencia hidrologica e o custo esperado de operacao do periodo seguinte ate o fim do horizonte.
- Saida principal: FCF multivariada que codifica o "valor da agua" em cada reservatorio. Essa funcao e transmitida ao DECOMP.
- Fontes renovaveis: desde a versao hibrida, cenarios de geracao eolica sao gerados conjuntamente com afluencias hidrologicas pelo modulo GEVAZP e inseridos na otimizacao. Solar fotovoltaico entra como geracao nao despachavel (inflexivel, CVU zero).

**DECOMP (curto prazo)**
- Horizonte: ate 12 meses (1 ano), com discretizacao semanal no primeiro mes e mensal nos demais.
- Metodo: Programacao Linear com decomposicao de Benders. Recebe a FCF do NEWAVE como condicao de contorno no ultimo estagio, o que garante que decisoes de curto prazo respeitem o valor da agua calculado no medio prazo.
- Saida principal: politica operativa semanal e FCF semanal transmitida ao DESSEM.

**DESSEM (curtissimo prazo)**
- Horizonte: ate 14 dias, discretizacao semi-horaria (30 min).
- Metodo: Programacao Linear Inteira Mista (PLIM). Resolve o unit commitment termico (custos de partida/parada, trajetorias de tomada/reducao de carga, tempos minimos ligado/desligado, rampas horarias) com representacao da rede de transmissao via fluxo de potencia DC linearizado, incluindo limites de fluxo por linha e restricoes de seguranca eletrica.
- Recebe a FCF do DECOMP como condicao de contorno.
- Saida principal: Custo Marginal de Operacao (CMO) por submercado em base semi-horaria. O PLD horario publicado pela CCEE e derivado da media dos CMOs semi-horarios de cada hora, limitado pelos pisos e tetos regulatorios.
- Fontes renovaveis: previsao de geracao eolica (cenarios diarios do Sintegre/ONS) e solar fotovoltaica (modelo SVM com variaveis meteorologicas -- irradiancia, temperatura, cobertura de nuvens) entram como geracao inflexivel, com possibilidade de corte (constrained-off) quando a rede nao comporta.

**Propagacao do valor da agua ate o PLD horario**

NEWAVE -> (FCF mensal) -> DECOMP -> (FCF semanal) -> DESSEM -> CMO semi-horario -> PLD horario

O valor da agua calculado pelo NEWAVE propaga-se como um custo de oportunidade embutido na FCF. Quando o DESSEM decide despachar uma hidreletrica em determinada meia hora, o custo futuro associado a reducao do volume do reservatorio ja incorpora o valor que aquela agua teria nos meses seguintes. Assim, o preco horario reflete tanto as condicoes imediatas (carga, geracao renovavel, restricoes de rede) quanto o sinal de medio prazo sobre escassez hidrologica.

**Relevancia para o Nordeste**: o submercado Nordeste apresenta alta penetracao solar e eolica. Quando a geracao renovavel e elevada e os limites de intercambio NE->SE estao saturados, o CMO do Nordeste cai ao piso (PLD minimo), enquanto o Sudeste pode ter precos altos. A modelagem de rede no DESSEM captura esse descolamento de precos entre submercados.

**Fontes**:
- [CEPEL -- Modelo NEWAVE (Saiba Mais)](https://www.cepel.br/linhas-de-pesquisa/newave-saiba-mais/) -- acessado em 06/04/2026
- [CEPEL -- Modelo DESSEM (Saiba Mais)](https://www.cepel.br/linhas-de-pesquisa/dessem-saibamais/) -- acessado em 06/04/2026
- [CEPEL Libs -- Acoplamento DECOMP/DESSEM](https://see.cepel.br/manual/libs/latest/acoplamento_modelos/acoplamento_decomp_dessem.html) -- acessado em 06/04/2026
- [CEPEL Libs -- Modelos de Otimizacao Energetica](https://see.cepel.br/manual/libs/latest/modelos_otimizacao_energetica/modelos_otimizacao_energetica.html) -- acessado em 06/04/2026
- [CEPEL Libs -- Unit Commitment Termico](https://see.cepel.br/manual/libs/latest/usinas_termicas/unit_commitment_termico.html) -- acessado em 06/04/2026
- [CEPEL -- DESSEM Manual de Metodologia (GOV.BR)](https://www.gov.br/mme/pt-br/arquivos/dessem-manual-de-metodologia.pdf) -- acessado em 06/04/2026
- [CEPEL Libs -- Planejamento Hidrotermo-eolico](https://see.cepel.br/manual/libs/latest/planejamento_hidrotermoeolico/planejamento_hidrotermoeolico.html) -- acessado em 06/04/2026
- [Maxwell PUC-Rio -- Modelo Computacional NEWAVE](https://www.maxwell.vrac.puc-rio.br/12961/12961_4.PDF) -- acessado em 06/04/2026

**Nivel de confianca**: Alto -- informacoes obtidas de documentacao oficial do CEPEL e manuais tecnicos dos modelos.

**Lacunas**:
- O tratamento exato da geracao solar fotovoltaica no NEWAVE (se usa cenarios estocasticos como a eolica ou apenas previsao deterministica) nao ficou inteiramente claro. A documentacao recente menciona "hidrotermo-eolico" mas solar parece tratado como geracao inflexivel.
- A conversao exata de CMO semi-horario para PLD horario (media simples ou ponderada) nao foi confirmada em fonte primaria.

---

## Q2 -- Pisos e Tetos do PLD

**Resposta**:

A ANEEL define anualmente os limites minimo (PLDmin) e maximo do PLD, conforme Resolucao Normativa no 1.032/2022. O reajuste e pelo IPCA acumulado de dezembro do ano anterior a novembro do ano corrente. A partir de 2021, com o PLD horario via DESSEM, existem dois tetos: o PLD Maximo Estrutural e o PLD Maximo Horario.

| Ano  | PLDmin (R$/MWh) | PLDmax Estrutural (R$/MWh) | PLDmax Horario (R$/MWh) |
|------|-----------------|---------------------------|------------------------|
| 2023 | 69,04           | 684,73 (retificado)       | 1.404,77 (retificado)  |
| 2024 | 61,07           | 716,80                    | 1.470,57               |
| 2025 | 58,60           | 751,73                    | 1.542,23               |
| 2026 | 57,31           | 785,27                    | 1.611,04               |

**Observacoes relevantes**:
- O PLDmin caiu de R$ 69,04 em 2023 para R$ 57,31 em 2026, refletindo a crescente oferta renovavel que empurra o preco de piso para baixo.
- O PLDmax Horario e aproximadamente o dobro do PLDmax Estrutural, permitindo picos de preco mais acentuados em horas de stress do sistema.
- Para arbitragem com BESS, o range teorico maximo e de R$ 57,31 a R$ 1.611,04/MWh (2026), mas na pratica o PLD raramente atinge os extremos. O teto horario limita o upside da descarga, enquanto o piso limita o custo da carga.

**Impacto na distribuicao do PLD para arbitragem**: os pisos e tetos truncam a distribuicao do PLD. O piso cria uma concentracao de massa no limite inferior (especialmente no Nordeste solar, onde horas diurnas frequentemente atingem o minimo). O teto limita ganhos extremos. Modelar a arbitragem sem considerar esses limites superestima a variancia e potencialmente o valor do BESS.

**Fontes**:
- [ANEEL -- Tarifas e PLD para 2024](https://www.gov.br/aneel/pt-br/assuntos/noticias/2023/agencia-define-tarifas-de-energia-de-otimizacao-de-servicos-ancilares-e-pld-para-2024) -- acessado em 06/04/2026
- [ANEEL -- Tarifas e PLD para 2025](https://www.gov.br/aneel/pt-br/assuntos/noticias/2024/aneel-define-tarifas-de-energia-de-otimizacao-de-servicos-ancilares-e-pld-para-2025) -- acessado em 06/04/2026
- [ANEEL -- Tarifas e PLD para 2026](https://www.gov.br/aneel/pt-br/assuntos/noticias/2025/aneel-define-tarifas-de-energia-de-otimizacao-de-servicos-ancilares-e-pld-para-2026) -- acessado em 06/04/2026
- [Canal Solar -- ANEEL define limites PLD 2026](https://canalsolar.com.br/aneel-define-limite-pld-2026/) -- acessado em 06/04/2026
- [ABRACEEL -- PLDmin 2024](https://abraceel.com.br/blog/2024/01/com-pldmin-de-r-6107-mwh-aneel-atualiza-valores-dos-limites-do-pld-para-2024/) -- acessado em 06/04/2026
- [Canal Energia -- PLD Maximo Estrutural 2023](https://www.canalenergia.com.br/noticias/53234132/aneel-define-pld-maximo-estrutural-para-2023-em-r-67829mwh) -- acessado em 06/04/2026
- [ANEEL -- Nota Tecnica 195/2024-STR](https://www2.aneel.gov.br/cedoc/ndsp20243625.pdf) -- acessado em 06/04/2026

**Nivel de confianca**: Alto -- valores confirmados em multiplas fontes oficiais (ANEEL, ABRACEEL, Canal Energia). Valores de 2023 retificados conforme nota da ANEEL.

**Lacunas**:
- O PLDmin de 2023 (R$ 69,04) e o valor inicial; verificar se houve retificacao como ocorreu com o teto.
- A metodologia exata de calculo do PLDmax Horario (multiplo do Estrutural?) poderia ser detalhada.

---

## Q3 -- Drivers da Volatilidade Intradiaria do PLD no Nordeste

**Resposta**:

A volatilidade intradiaria do PLD no submercado Nordeste decorre de cinco fatores principais que interagem de forma nao linear:

**1. Merit order effect solar (canibalizacao de precos)**
A alta penetracao solar no Nordeste causa queda acentuada dos precos nas horas centrais do dia (10h-15h), quando a geracao solar excede a demanda liquida local. O CMO do DESSEM cai ao piso nessas horas. Esse fenomeno e analogo a "duck curve" observada na California: a geracao solar abundante cria o "ventre do pato" no perfil de precos.

**2. Rampa vespertina (sunset ramp)**
Entre 16h e 19h, a geracao solar declina rapidamente enquanto a demanda aumenta (retorno residencial). O sistema precisa substituir varios GW de solar por geracao termica e/ou hidraulica em poucas horas, gerando picos de CMO. Os precos sobem de forma abrupta, criando o spread intradiario que fundamenta a arbitragem do BESS.

**3. Congestionamento na interligacao NE->SE**
O Nordeste tem excedente estrutural de energia renovavel (eolica + solar), mas a capacidade de transmissao para o Sudeste e limitada. Quando os limites de intercambio sao atingidos -- e isso ocorre frequentemente --, o PLD do Nordeste desacopla do Sudeste. Em 2025, o PLD Nordeste ficou no piso (R$ 58,60/MWh) enquanto o Sudeste ultrapassou R$ 400/MWh. O limite de recebimento do SE oriundo do NE/N era de 15.600 MW em jan/2025, com previsao de aumento para 20.500 MW ate dez/2029 (~+30%).

**4. Regime hidrologico e sazonalidade**
No periodo seco (jul-nov), reservatorios mais baixos elevam o valor da agua (FCF do NEWAVE) e consequentemente os CMOs em horas de ponta. Combinado com a rampa solar, isso amplifica o spread. No periodo umido (dez-mai), agua abundante reduz custos marginais e comprime o spread.

**5. Curtailment solar**
O Nordeste registrou mais de 2 GW de curtailment solar medio (EPE, 2024). Quando o corte de geracao e intenso, o preco no horario solar pode nao cair ao piso (porque o DESSEM ja cortou o excedente), mas a volatilidade permanece pela transicao abrupta quando o corte cessa e a rampa vespertina inicia.

**Dados do projeto**: o spread medio horario no dataset Belmonte varia de R$ 38/MWh (janeiro -- periodo umido, baixa volatilidade) a R$ 212/MWh (outubro -- periodo seco, reservatorios baixos, rampa vespertina intensa). Essa sazonalidade do spread e consistente com a interacao entre os drivers acima.

**Fontes**:
- [MegaWhat -- Bradesco BBI alerta risco submercado Nordeste](https://megawhat.energy/mercado-livre/bradesco-bbi-alerta-para-risco-de-submercado-e-preve-crise-em-renovaveis-no-nordeste/) -- acessado em 06/04/2026
- [Esfera Energia -- Descolamento PLD entre submercados](https://blog.esferaenergia.com.br/noticias/aconteceu-em-maio) -- acessado em 06/04/2026
- [Brasil Energia -- Precificacao horaria e geracao hibrida](https://brasilenergia.com.br/energia/precificacao-horaria-e-a-geracao-eletrica-hibrida) -- acessado em 06/04/2026
- [efagundes.com -- Curva do Pato e Curtailment no Brasil](https://efagundes.com/blog/curva-do-pato-brasil/) -- acessado em 06/04/2026
- [ONS -- PAR/PEL 2024 (Sumario Executivo)](https://www.ons.org.br/paginas/energia-no-futuro/suprimento-eletrico/parpel2024/sumario-executivo/index.html) -- acessado em 06/04/2026
- [LAMPS PUC-Rio -- Apresentacao ONS Volatilidade PLD](https://www.lamps.ind.puc-rio.br/en/noticia/apresentacao-no-ons-volatilidade-do-pld-inconsistencia-temporal-devido-a-simplificacoes-do-modelo-e-co-otimizacao-da-energia-e-servicos-ancilares-reservas-para-cumprir-com-criterio-n-k/) -- acessado em 06/04/2026

**Nivel de confianca**: Alto para os mecanismos qualitativos; Medio para os valores quantitativos de curtailment e limites de intercambio (fontes secundarias).

**Lacunas**:
- Dados granulares de curtailment por usina (Belmonte especificamente) nao foram encontrados em fontes publicas.
- O papel dos servicos ancilares (reserva de potencia) na formacao do preco intradiario nao foi investigado nesta rodada.

**Questao derivada**: a co-otimizacao de energia e servicos ancilares no DESSEM (mencionada na apresentacao LAMPS/PUC-Rio ao ONS) pode afetar a volatilidade do PLD de forma nao capturada pelo modelo do projeto, que considera apenas arbitragem de energia.

---

## Q4 -- Estrutura Contratual de uma UFV Utility-Scale

**Resposta**:

Uma usina solar fotovoltaica (UFV) de grande porte no Brasil pode comercializar energia em dois ambientes:

**Ambiente de Contratacao Regulada (ACR)**
- **CCEAR-D (Disponibilidade)**: modalidade tipica para fontes intermitentes (eolica e solar) nos leiloes de energia nova. O gerador vende a disponibilidade de sua usina; os riscos e beneficios da variacao de producao em relacao a garantia fisica sao repassados ao pool de distribuidoras e, em ultima instancia, ao consumidor cativo. Contratos de 20 anos para solar.
- **CCEAR-Q (Quantidade)**: modalidade onde o gerador assume o risco de producao. Mais comum para hidreletricas. Se a geracao for inferior ao contratado, o gerador compra a diferenca no mercado de curto prazo (spot). Menos usual para solar.

**Ambiente de Contratacao Livre (ACL)**
- **Contratos bilaterais**: negociacao direta entre gerador e consumidor livre/comercializador. Prazos, volumes, precos e perfis de entrega sao livremente pactuados. Contratos podem ser flat (entrega constante, 24x7) ou com perfil de geracao (delivery-as-produced).
- **PPA (Power Purchase Agreement)**: variante de contrato bilateral de longo prazo, comum para viabilizar financiamento de projetos (project finance).

**Garantia Fisica**
A garantia fisica de uma UFV e calculada pela EPE com base na energia anual produtivel (P50 -- probabilidade de 50% de excedencia), expressa em MW medio. E o teto de energia que a usina pode comercializar. Para solar, o calculo considera irradiancia historica e perdas do sistema.

**MRE (Mecanismo de Realocacao de Energia)**
O MRE e exclusivo para usinas hidreletricas. Fontes eolicas e solares NAO participam do MRE. O mecanismo redistribui energia entre hidreletricas para mitigar risco hidrologico individual, garantindo que cada participante receba pelo menos sua garantia fisica (desde que o total do MRE alcance o total de garantia fisica do SIN). Usinas solares e eolicas, por serem fontes intermitentes nao despachaveis, ficam fora desse mecanismo.

**Caso Belmonte**
O Conjunto Belmonte (Solatio, 810 MWp) inclui usinas que venceram leilao de energia nova (80 MWp em leilao de dez/2017, inicio operacao jan/2021). Parte da energia e provavelmente comercializada via CCEAR-D no ACR (originada do leilao) e parte pode ser negociada no ACL via contratos bilaterais. Informacoes detalhadas sobre a composicao exata do portfolio contratual de Belmonte nao sao publicas.

**Fontes**:
- [ANEEL -- Contratos (Versao 2023.3.0)](https://www2.aneel.gov.br/cedoc/aren20221051_2_6.pdf) -- acessado em 06/04/2026
- [ANEEL -- MRE (Versao 2023.3.0)](https://www2.aneel.gov.br/cedoc/aren20221051_2_5.pdf) -- acessado em 06/04/2026
- [EPE -- Garantia Fisica](https://www.epe.gov.br/pt/areas-de-atuacao/energia-eletrica/garantia-fisica) -- acessado em 06/04/2026
- [GESEL/UFRJ -- Contratacao de Energia Eletrica](https://www.gesel.ie.ufrj.br/app/webroot/files/publications/02_TDSE25.pdf) -- acessado em 06/04/2026
- [ANEEL -- REN 1.071/2023 (MRE)](https://www2.aneel.gov.br/cedoc/ren20231071.html) -- acessado em 06/04/2026
- [Canal Energia -- Solatio inaugura complexo 800 MW PE](https://www.canalenergia.com.br/noticias/53180088/solatio-inaugura-complexo-solar-de-800-mw-em-pernambuco) -- acessado em 06/04/2026

**Nivel de confianca**: Alto para a estrutura contratual generica; Baixo para o portfolio especifico de Belmonte (informacao nao publica).

**Lacunas**:
- A divisao exata entre volume contratado no ACR (leilao) e ACL (bilateral) para o Conjunto Belmonte nao foi encontrada.
- Detalhes sobre a sazonalizacao da garantia fisica de Belmonte nao estao disponiveis publicamente.

---

## Q5 -- O Projeto Modela Exposicao Total ao Spot -- Isso e Realista?

**Resposta**:

**A premissa e uma simplificacao significativa, porem aceitavel como caso-limite para fins de modelagem academica.**

**Pratica real**: uma UFV utility-scale tipicamente vende a maior parte de sua energia via contratos de longo prazo (CCEAR no ACR ou PPA no ACL) para viabilizar o project finance e reduzir exposicao a volatilidade. A fracao de energia efetivamente exposta ao spot e geralmente residual: a diferenca entre geracao realizada e volume contratado (positiva ou negativa), liquidada ao PLD na CCEE. Na pratica, geradores buscam contratar entre 80% e 100% de sua garantia fisica, deixando apenas a variabilidade (excedente ou deficit) para o spot.

**O que a simplificacao captura**: modelar 100% spot equivale a calcular o valor maximo teorico da arbitragem temporal com BESS, sem atenuacao por contratos. Isso e util porque:
1. Fornece um upper bound para a receita incremental do BESS via arbitragem de energia.
2. A parcela contratada a preco fixo nao interage com a decisao de carga/descarga do BESS (o BESS opera sobre a margem, e a margem e precificada ao PLD).
3. Se o BESS e dimensionado para operar sobre o excedente nao contratado, o exercicio com 100% spot indica o potencial maximo antes de aplicar a fracao real.

**Limitacoes da simplificacao**:
- Superestima a receita total da usina+BESS se interpretada literalmente (a maior parte da receita real vem de contratos a preco fixo, nao do spot).
- Ignora que o BESS poderia agregar valor em contratos (ex: transformar perfil solar intermitente em entrega flat, capturando premio de firmeza).
- Nao considera a exposicao ao risco de submercado (diferenca entre PLD do submercado de entrega e PLD do submercado do contrato).
- Com a crescente canibalizacao de precos solares, geradores no ACL cada vez mais buscam BESS justamente para remodelar o perfil de entrega e capturar precos de ponta, o que aproxima o cenario real do cenario 100% spot para a parcela incremental.

**Recomendacao para o texto do projeto**: apresentar a modelagem 100% spot como "cenario de referencia que isola o valor da arbitragem temporal do BESS, abstrahendo a estrutura contratual da usina". Mencionar que, na pratica, o beneficio do BESS incide sobre a margem spot (excedente/deficit em relacao ao contrato) e que os resultados representam um limite superior.

**Fontes**:
- [Comerc -- Mercado de curto prazo de energia](https://www.comerc.com.br/panorama/mercado-de-curto-prazo-de-energia) -- acessado em 06/04/2026
- [Maxwell PUC-Rio -- Managing Renewable Energy Risk (tese)](https://www.maxwell.vrac.puc-rio.br/73095/73095.PDF) -- acessado em 06/04/2026
- [ScienceDirect -- Risk-averse portfolio selection renewable Brazil](https://www.sciencedirect.com/science/article/abs/pii/S0360544216313056) -- acessado em 06/04/2026
- [UBS -- Brazil's power market](https://www.ubs.com/global/en/investment-bank/insights-and-data/articles/brazils-power-market.html) -- acessado em 06/04/2026
- [NeoFeed -- Brasil desperdica 20% energia renovavel](https://neofeed.com.br/negocios/brasil-desperdica-20-de-sua-energia-renovavel-e-gera-prejuizos-bilionarios-a-empresas-do-setor-eletrico/en/) -- acessado em 06/04/2026

**Nivel de confianca**: Alto para a avaliacao qualitativa da simplificacao; Medio para a fracao tipica contratada (80-100% da GF), que e uma estimativa de mercado sem fonte regulatoria especifica.

**Lacunas**:
- Dados publicos sobre a fracao tipica de energia contratada vs. exposta ao spot para UFVs no Nordeste nao foram encontrados. A estimativa de 80-100% da GF contratada baseia-se em pratica de mercado relatada em fontes secundarias.
- Nao foi investigado o valor do BESS em contratos flat (premio de firmeza), que seria uma extensao natural do modelo.

**Correcao ao HANDOFF**: o HANDOFF apresenta a exposicao total ao spot como premissa a ser questionada. A conclusao da pesquisa e que a premissa e defensavel como caso-limite academico, desde que o texto do relatorio explicite que se trata de um upper bound e nao de uma representacao da operacao real da usina.

---

## Questoes Derivadas Identificadas

1. **Co-otimizacao energia + servicos ancilares**: o DESSEM ja co-otimiza energia e reservas. O BESS poderia capturar receita adicional com servicos ancilares (regulacao de frequencia, reserva girante). Esse pilar de receita nao esta no escopo do projeto, mas e mencionado na literatura como relevante para viabilidade de BESS.

2. **PLDmax Horario vs. Estrutural**: qual e a frequencia empirica de ocorrencia de precos acima do teto estrutural (entre R$ 785 e R$ 1.611/MWh para 2026)? Isso afeta a cauda direita da distribuicao e, portanto, o valor da descarga do BESS em eventos extremos.

3. **Risco de submercado para Belmonte**: se a usina tem contrato de entrega no submercado Sudeste mas gera no Nordeste, a diferenca de PLD entre submercados gera exposicao adicional. Esse risco nao e modelado no projeto (que assume liquidacao integralmente no Nordeste).

---

## Achados da Auditoria Academica (2026-04-21)

### A1 -- Invariancia do Delta R a estrutura contratual: condicoes explicitas

A afirmacao do projeto de que o delta de receita (ΔR) introduzido pelo BESS e invariante a estrutura contratual sob PPA flat foi auditada formalmente. O resultado matematico sustenta a premissa estritamente sob tres condicoes:

(a) o PPA e flat (mesmo preco em todas as horas);
(b) o gerador nao incorre em penalidade por desvio alem da liquidacao ao PLD;
(c) nao ha limites regulatorios sobre o volume liquidado.

**Casos de quebra**:
- PPAs com clausulas de sazonalizacao ou de volume minimo quebram (a).
- Contratos no mercado regulado (LER, LEN) com lastro por garantia fisica e ressarcimentos por indisponibilidade externa ate o limite da garantia introduzem assimetria que quebra (b).
- O MRE nao se aplica a solar (EPE, 2019), nao invalidando a analise.

Para gerador puramente merchant em ambiente livre com PPA flat bilateral, a premissa e estritamente correta. Para portfolios no ACR ou com clausulas complexas, a premissa quebra por 2-5% tipicamente. **Recomendacao**: explicitar as condicoes (a)-(c) no corpo do trabalho e alertar que a analise demanda correcao especifica para contratos regulados.

### A2 -- Relaxacao LP: piso regulatorio positivo garante exatidao

A relaxacao LP sem binarias para nao-simultaneidade de carga e descarga esta teoricamente protegida para o caso brasileiro. Prat, Lusby e Pinson (2025) demonstram que a relaxacao e exata quando todos os precos sao nao-negativos e a eficiencia round-trip e estritamente menor que 1. O PLD brasileiro tem piso regulatorio positivo (R$ 57,31/MWh em 2026), e nao-negativo por construcao, e satisfaz a condicao.

Mesmo com introducao de custo de carga zero para energia curtailada (conforme premissa do projeto), a condicao permanece satisfeita (todos os precos >= 0). Evidencia empirica adicional pode ser obtida comparando LP e MIP em amostra de 20 dias (prioridade 6 da auditoria).

**Referencia**: PRAT, E.; LUSBY, R.; PINSON, P. arXiv:2508.12999, 2025.

### A3 -- Alerta: regime shift das FCFs em outubro de 2025

Em outubro de 2025 a CCEE atualizou as funcoes de custo futuro do NEWAVE e DECOMP. Funcoes de custo futuro alteradas produzem regimes de PLD diferentes entre o periodo pre (jul/2023-set/2025) e pos (out/2025-mar/2026) da amostra do projeto. Severidade *alta* para a politica ajustada sobre o periodo inteiro.

**Detecao**: teste de quebra estrutural (Chow, CUSUM) em PLD por submercado na fronteira temporal. **Mitigacao**: segmentar o periodo de analise em regimes e reportar resultados por regime. Referencia no risco R2 da secao 5.1 do relatorio de auditoria.
