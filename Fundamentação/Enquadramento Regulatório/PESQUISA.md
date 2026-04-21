# Pesquisa -- Enquadramento Regulatorio

Data da pesquisa: 06/04/2026

---

### Q1 -- O que a Lei 15.269/2025 Permite Explicitamente?

**Resposta**:

A Lei 15.269, sancionada em 24 de novembro de 2025, originou-se da Medida Provisoria 1.304/2025 e constitui o novo marco regulatorio do setor eletrico brasileiro. Os dispositivos centrais sobre armazenamento sao:

**Atividades permitidas**. O armazenamento de energia eletrica passa a ser atividade regulada distinta de geracao, transmissao e distribuicao. A ANEEL recebe competencia para regular, fiscalizar e definir regras de remuneracao e acesso para Sistemas de Armazenamento de Energia (SAE) conectados ao SIN ou a Sistemas Isolados. Os SAE podem ser operados por geradores, transmissores, distribuidores, comercializadores, consumidores ou qualquer outro agente do setor eletrico.

A regulamentacao podera envolver:
- Operacao autonoma ou integrada a outorga de agentes de geracao, comercializacao, transmissao e distribuicao.
- Prestacao de multiplos servicos ao sistema eletrico, incluindo flexibilidade, potencia, servicos ancilares e comercializacao de energia.

**Co-localizacao**. A lei permite expressamente a operacao de SAE de forma integrada a outorga de geracao. A ANEEL emitiu em outubro de 2025 orientacoes especificas para instalacao de SAE co-localizados em usinas ja outorgadas. Em 02/04/2026, a ANEEL autorizou a primeira unidade armazenadora co-localizada com usina fotovoltaica: o SAE na UFV Sol de Brotas 7 (Statkraft, Uibai-BA), com capacidade de 5.016 kWh e potencia de 1.250 kW em baterias de litio-ion.

**Behind the meter vs. front of the meter**. A lei nao utiliza explicitamente essa terminologia. Contudo, a regulamentacao derivada (Nota Tecnica Conjunta 13/2025 da ANEEL) distingue tres modalidades: (i) SAE co-localizado, que compartilha as instalacoes de conexao da usina; (ii) SAE associado, com outorgas independentes e medicao separada; (iii) SAE autonomo, sem vinculo com geracao. Para SAE co-localizado em unidade consumidora, a injecao na rede nao e permitida (demanda contratada de injecao deve ser zero), o que configura operacao behind the meter.

**Incentivos fiscais**. A lei inclui os SAE no REIDI (Regime Especial de Incentivos para o Desenvolvimento da Infraestrutura) entre 2026 e 2030, com teto anual de R$ 1 bilhao. Na pratica, projetos de armazenamento ficam isentos de PIS/PASEP e COFINS sobre servicos contratados e importacao de maquinas e insumos. Adicionalmente, o Poder Executivo fica autorizado a reduzir a zero as aliquotas do Imposto de Importacao para baterias e seus componentes.

**Prazo para a ANEEL regulamentar**. A ANEEL deve regulamentar em 12 meses apos a promulgacao: criterios de participacao do BESS no mercado de curto prazo (PLD), tratamento tarifario da carga (se tributada como carga comum ou com tratamento diferenciado) e habilitacao do BESS como prestador de servicos ancilares. O prazo expira em novembro de 2026.

**Fontes**:
- [Lei 15.269/2025 -- texto integral (Planalto)](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15269.htm) -- 24/11/2025
- [Lei 15.269/2025 (Camara dos Deputados)](https://www2.camara.leg.br/legin/fed/lei/2025/lei-15269-24-novembro-2025-798346-norma-pl.html) -- 24/11/2025
- [Governo sanciona lei que moderniza setor energetico (MME)](https://www.gov.br/mme/pt-br/assuntos/noticias/governo-do-brasil-sanciona-lei-que-moderniza-e-fortalece-a-seguranca-do-setor-energetico) -- 11/2025
- [ANEEL autoriza primeira unidade armazenadora co-localizada](https://www.gov.br/aneel/pt-br/assuntos/noticias/2026/sistema-de-armazenamento-de-energia-aneel-autoriza-primeira-unidade-armazenadora-vinculada-a-usina) -- 04/2026
- [Optgrid -- Lei 15.269](https://optgrid.com.br/posts/lei-no-15-269) -- 2025
- [Engeamazon -- Lei 15.269: abertura de mercado e incentivo ao armazenamento](https://engeamazon.com.br/lei-15-269-abertura-total-do-mercado-compensacao-parcial-de-curtailment-e-incentivo-ao-armazenamento/) -- 2025

**Nivel de confianca**: Alto -- A lei esta publicada, o texto e acessivel e os dispositivos sobre armazenamento sao explicitos. A primeira outorga co-localizada ja foi emitida.

**Lacunas**: O texto integral da lei nao foi acessado diretamente (WebFetch bloqueado); as informacoes foram compiladas a partir de fontes secundarias confiáveis. A distincao behind/front of meter nao consta literalmente na lei -- foi inferida da regulamentacao derivada.

**Correcao ao HANDOFF**: O HANDOFF indica que a Lei 15.269 foi "sancionada em abril de 2025". A data correta e 24 de novembro de 2025 (originada da MP 1.304/2025). Corrigir essa referencia.

---

### Q2 -- Regras de Medicao e Liquidacao na CCEE

**Resposta**:

A forma de medicao do BESS determina como ele participa do mercado de energia. A Nota Tecnica Conjunta 13/2025-SGM-SCE-STD-STE-STR-SFT/ANEEL (publicada em 05/08/2025) consolida as contribuicoes da segunda fase da Consulta Publica 39/2023 e define os contornos regulatorios.

**SAE co-localizado**: compartilha as instalacoes de medicao e faturamento da usina geradora. Opera dentro da outorga da central. A energia armazenada e despachada e medida no ponto de conexao da usina com a rede, resultando em medicao liquida (net). A rede "ve" apenas a injecao resultante. Nesse modelo, o BESS nao e agente independente na CCEE -- a usina responde pela energia total injetada. A primeira outorga nessa modalidade foi emitida em abril de 2026 (UFV Sol de Brotas 7).

**SAE associado**: geradora e armazenador possuem outorgas independentes, com medicao separada e contratos formalizados. A interacao ocorre indiretamente, garantindo rastreabilidade e contabilizacao correta da energia.

**SAE autonomo**: sem vinculo com geracao. O carregamento deve ocorrer por compra de energia no mercado (nao pode carregar diretamente de uma central geradora). A medicao e obrigatoriamente separada por outorga.

**Regras CCEE vigentes**: A CCEE publicou os Cadernos de Regras de Comercializacao com vigencia a partir de janeiro de 2026, incluindo os Cadernos 00 (Preco de Liquidacao das Diferencas), 01 (Medicao Fisica) e 02 (Medicao Contabil), versao 2026.1.0. Esses cadernos foram aprovados pela Resolucao Normativa ANEEL 1.087/2024. Contudo, as regras especificas de liquidacao para SAEs ainda estao em desenvolvimento -- a ANEEL adiou a decisao final sobre armazenamento a pedido do MME em agosto de 2025.

**Impacto no projeto**: O modelo do projeto (BESS 50 MW / 200 MWh co-localizado com a UFV Belmonte, carga com geracao propria) se enquadra na modalidade de SAE co-localizado com medicao conjunta. Isso significa que:
- A arbitragem e implicita: a usina parece gerar menos de dia e mais a noite.
- O BESS nao precisa ser agente separado na CCEE.
- A simplicidade operacional e maior, mas a flexibilidade de participacao no mercado e menor (nao pode vender energia independentemente).

**Fontes**:
- [ANEEL -- Nota Tecnica Conjunta 13/2025 (PDF via APINE)](https://www.apine.com.br/nis/anexos/2025/NI1415a08.pdf) -- 08/2025
- [ANEEL -- analise das contribuicoes da CP 39/2023](https://www.gov.br/aneel/pt-br/assuntos/noticias/2025/armazenamento-de-energia-aneel-publica-analise-das-contribuicoes-recebidas-em-consulta-publica) -- 08/2025
- [HCLB Advogados -- NT 13/2025 analise](https://hclbadvogados.com/regulatorio-e-energias/aneel-divulga-nota-tecnica-com-analise-das-contribuicoes-sobre-sistemas-de-armazenamento/) -- 2025
- [CCEE -- Regras de Comercializacao versao jan/2026](https://www.ccee.org.br/en/web/guest/-/co-publicacao-das-regras-de-comercializacao-versao-jan-2026) -- 01/2026
- [ClimaInfo -- ANEEL adia decisao sobre armazenamento](https://climainfo.org.br/2025/08/27/a-pedido-do-mme-aneel-adia-decisao-sobre-regras-para-armazenamento-de-energia/) -- 08/2025

**Nivel de confianca**: Medio -- As modalidades (co-localizado, associado, autonomo) estao definidas na NT 13/2025, mas a regulamentacao final (Resolucao Normativa) ainda nao foi publicada. A ANEEL adiou a decisao em agosto de 2025 e a agenda regulatoria 2026-2027 preve regulamentacao no primeiro ciclo de 2026.

**Lacunas**: As regras de liquidacao especificas para SAE na CCEE (como o armazenamento entra no calculo do PLD, como e tratada a energia carregada vs. descarregada no balanco contabil) nao estao finalizadas. Os Cadernos de Regras 2026.1.0 da CCEE nao foram acessados diretamente para verificar se ja incorporam provisoes para SAE.

**Questao derivada**: Como a energia descarregada pelo SAE co-localizado e contabilizada no MRE (Mecanismo de Realocacao de Energia)? A energia descarregada aumenta a geracao verificada da usina? Isso afeta a garantia fisica?

---

### Q3 -- Tributacao da Energia Armazenada

**Resposta**:

A tributacao do armazenamento de energia e uma das maiores fontes de incerteza regulatoria para projetos BESS no Brasil. A questao central e se a energia sofre dupla incidencia tributaria ao ser carregada e depois descarregada.

**ICMS**. O STJ decidiu em 2024 (unanimidade da Primeira Secao) que TUSD e TUST integram a base de calculo do ICMS sobre energia eletrica. Isso significa que todo o custo de transporte compoe o preco final tributado. Para o BESS, a questao e: o ICMS incide sobre a carga (energia "comprada"), sobre a descarga (energia "vendida"), ou sobre ambas? Nao ha jurisprudencia especifica para armazenamento em baterias estacionarias. O paralelo mais proximo e o debate sobre recarga de veiculos eletricos (eletropostos), onde a dupla tributacao economica e reconhecida como risco: o operador ja paga ICMS ao comprar energia da distribuidora e, ao "revender" a mesma energia, seria tributado novamente. A ANEEL sinalizou na NT 13/2025 que encargos setoriais (EER, ERCAP, ESS, PROINFA) nao devem incidir sobre armazenamento por nao configurar consumo final, mas a Taxa de Fiscalizacao (TFSEE) e o PDI serao aplicaveis.

**PIS/COFINS**. Projetos incluidos no REIDI (disponivel para SAE entre 2026 e 2030, com teto de R$ 1 bi/ano) ficam isentos de PIS/PASEP e COFINS sobre servicos contratados e importacao de insumos na fase de implantacao. Na operacao, a incidencia de PIS/COFINS sobre a energia descarregada segue o regime geral -- nao ha isencao especifica.

**TUSD/TUST**. A NT 13/2025 da ANEEL determinou que SAEs autonomos pagam TUSD/TUST nas modalidades de carga e geracao, sem distincao em relacao a outros usuarios, porem com flexibilidade na contratacao. Para SAE co-localizado, o BESS compartilha o ponto de conexao da usina, o que em principio evita cobranca adicional de TUSD/TUST pela carga (a energia nao transita pela rede). A descarga, por sua vez, usa o mesmo ponto de conexao da usina e ja esta sujeita ao TUST contratado pela central geradora.

**Reforma tributaria (IBS/CBS)**. A partir de 2026, inicia-se a fase teste do IBS (0,1%) e CBS (0,9%), com carater informativo (sem desembolso real). O PIS/COFINS sera extinto em 2027, substituido pela CBS. O ICMS sera substituido pelo IBS entre 2029 e 2032. O regime de credito amplo do IBS/CBS (que permite creditar insumos incluindo energia eletrica) pode reduzir a carga tributaria efetiva. Contudo, nao ha provisao especifica sobre armazenamento na legislacao da reforma tributaria.

**Risco de bitributacao**. Para o SAE co-localizado com carga por geracao propria (premissa do projeto), o risco de bitributacao e mitigado: a energia nao transita pela rede, nao ha "compra" formal, e o ICMS incide apenas na injecao liquida. Para SAE autonomo carregado pela rede, o risco e concreto e pode corroer o spread de arbitragem.

**Fontes**:
- [STJ -- TUSD e TUST integram base de calculo do ICMS (03/2024)](https://www.stj.jus.br/sites/portalp/Paginas/Comunicacao/Noticias/2024/13032024-TUSD-e-TUST-integram-base-de-calculo-do-ICMS-sobre-energia--define-Primeira-Secao.aspx) -- 03/2024
- [ANEEL -- NT 13/2025 (via APINE)](https://www.apine.com.br/nis/anexos/2025/NI1415a08.pdf) -- 08/2025
- [Tax Group -- Reforma Tributaria 2026 guia completo](https://www.taxgroup.com.br/intelligence/reforma-tributaria-2026-guia-completo-sobre-o-que-muda-e-a-transicao/) -- 2026
- [Conjur -- Dilema tributario recarga de veiculos eletricos](https://www.conjur.com.br/2025-jul-25/a-ascensao-da-mobilidade-eletrica-e-o-dilema-tributario-no-carregamento-de-veiculos-icms-ou-iss/) -- 07/2025
- [Canal Solar -- ANEEL define base regulatoria para SAE](https://canalsolar.com.br/aneel-define-base-regulatoria-sistemas-de-armazenamento/) -- 2025

**Nivel de confianca**: Medio-Baixo -- Nao existe jurisprudencia ou regulamentacao definitiva sobre tributacao de energia armazenada em baterias estacionarias. As sinalizacoes da ANEEL (NT 13/2025) indicam isencao de encargos setoriais, mas a questao do ICMS sobre carga/descarga permanece sem resposta formal.

**Lacunas**: Nao foi encontrada legislacao ou parecer tributario especifico sobre ICMS na carga e descarga de BESS estacionario. O tratamento do PIS/COFINS na fase operacional (energia descarregada) nao esta claro. A reforma tributaria (IBS/CBS) ainda nao incorporou provisoes especificas para armazenamento.

**Questao derivada**: Se o BESS co-localizado opera com medicao conjunta e a energia nunca "sai" e "reentra" na rede (apenas a injecao liquida e medida), o fato gerador do ICMS sobre a carga pode sequer existir. Essa tese precisa de confirmacao juridica.

---

### Q4 -- Servicos Ancilares e Reserva de Capacidade

**Resposta**:

**Regulacao de frequencia**. O Controle Secundario de Frequencia (CSF) e contratado pelo ONS junto a usinas geradoras aptas, que recebem pagamentos fixos anuais (R$/ano) autorizados pela ANEEL. A remuneracao e paga pela CCEE via Encargos de Servicos do Sistema (ESS). Baterias possuem caracteristicas tecnicas superiores para controle de frequencia (tempo de resposta em milissegundos vs. segundos de turbinas), mas nao ha registro de contratacao de SAE para esse servico no Brasil ate o momento. A Lei 15.269 preve que a regulamentacao habilitara o BESS como prestador de servicos ancilares (prazo: novembro de 2026).

**Reserva girante / Reserva de capacidade**. O primeiro Leilao de Reserva de Capacidade com baterias (LRCAP 2026 -- Armazenamento) esta previsto para abril de 2026. A Portaria MME 878/2025 define os requisitos:
- Potencia minima: 30 MW
- Compromisso de entrega: potencia maxima por 4 horas diarias
- Recarga completa: em ate 6 horas
- Eficiencia minima: 85%
- Tecnologia grid-forming obrigatoria
- Contratos CRCAP: receita fixa anual paga em 12 parcelas mensais
- Duracao do contrato: 10 anos
- Inicio de suprimento: 01/08/2028

O segundo LRCAP 2026 (combustiveis e biocombustiveis, nao baterias) contratou 501,3 MW com preco medio de aproximadamente R$ 831,2 mil/MW.ano e desagio medio superior a 50%. O resultado do LRCAP especifico de baterias ainda nao estava disponivel na data da pesquisa.

**Controle de tensao (sandbox regulatorio)**. Em outubro de 2025, a ANEEL autorizou o ONS a contratar, em ambiente regulatorio experimental (sandbox), servicos ancilares de suporte de reativos para controle de tensao. Esse mecanismo cria um modelo competitivo de contratacao, relevante para integracao de fontes renovaveis variaveis.

**Black start**. O ONS contrata servicos de autorrestabelecimento (black start) junto a usinas aptas. A remuneracao e por pagamento fixo anual. Baterias com tecnologia grid-forming poderiam fornecer esse servico, mas nao ha contratacao registrada de SAE para black start no Brasil.

**Inercia sintetica**. Nao regulamentada formalmente no Brasil. A exigencia de tecnologia grid-forming no LRCAP 2026 indica reconhecimento da necessidade de inercia sintetica, mas nao ha mecanismo de remuneracao dedicado.

**Valor estimado**. Nao foram encontrados valores publicos especificos (R$/MW-ano ou R$/MWh) para servicos ancilares prestados por BESS no Brasil. O preco de referencia mais proximo e o LRCAP de potencia (R$ ~831 mil/MW.ano para combustiveis/biocombustiveis), que serve como benchmark superior. Na Australia (NEM), receitas de FCAS para baterias cairam significativamente -- em 2025, FCAS representa valor negligivel em NSW e Victoria, com arbitragem de energia dominando as receitas. Receitas totais de baterias na Australia caíram para AU$ 85.000/MW em setembro de 2025.

**Fontes**:
- [ANEEL -- pagamento de servicos ancilares referentes a 2024](https://canalsolar.com.br/aneel-pagamento-servicos-ancilares/) -- 11/2025
- [ANEEL autoriza ONS a contratar servicos ancilares -- controle de tensao](https://www.pv-magazine-brasil.com/2025/10/21/aneel-autoriza-ons-a-contratar-servicos-ancilares-para-controle-de-tensao/) -- 10/2025
- [Demarest -- LRCAP 2026 Armazenamento consulta publica](https://www.demarest.com.br/lrcap-2026-armazenamento-mme-instaura-consulta-publica-para-o-primeiro-leilao-de-baterias-no-brasil/) -- 2025
- [Canal Solar -- LRCAP 2026 desagio](https://canalsolar.com.br/segundo-lrcap-desagio-medio-superior-50/) -- 03/2026
- [EPE -- Leilao de Reserva de Capacidade 2026](https://www.epe.gov.br/pt/leiloes-de-energia/leiloes/leilao-de-reserva-de-capacidade-na-forma-de-potencia-2026) -- 2026
- [Modo Energy -- Battery storage key trends NEM 2025](https://modoenergy.com/research/battery-energy-storage-key-trends-nem-2025-bess) -- 2025

**Nivel de confianca**: Medio -- O LRCAP 2026 de baterias esta previsto mas nao realizado. A remuneracao de servicos ancilares por BESS nao tem precedente no Brasil. Os valores de referencia sao indiretos.

**Lacunas**: Nao ha valor publico de remuneracao de servicos ancilares por BESS no Brasil. O resultado do LRCAP de baterias (abril/2026) ainda nao foi publicado. A regulamentacao de inercia sintetica nao existe.

**Questao derivada**: O empilhamento de receitas (stacking) -- arbitragem + servicos ancilares + reserva de capacidade -- e viavel regulatoriamente no Brasil? A Lei 15.269 menciona "prestacao de multiplos servicos", mas as regras de stacking nao foram detalhadas.

---

### Q5 -- Premissas Regulatorias do Projeto

**Resposta**:

Com base na pesquisa realizada, segue a classificacao atualizada das premissas regulatorias do modelo:

| Premissa | Status regulatorio | Risco |
|---|---|---|
| BESS co-localizado com UFV | Permitido pela Lei 15.269/2025. Primeira outorga emitida em 04/2026 (UFV Sol de Brotas 7). | **Baixo** |
| Carga apenas com geracao propria | Premissa conservadora. A NT 13/2025 confirma que SAE co-localizado carrega da propria geracao ou da rede. Sem impedimento legal. | **Baixo** |
| Venda de energia descarregada no spot (PLD) | Lei 15.269 permite comercializacao de energia por SAE. Regras de liquidacao especificas da CCEE para SAE ainda nao finalizadas. | **Medio** |
| Sem custo adicional de TUSD/TUST no armazenamento co-localizado | Para SAE co-localizado, energia nao transita pela rede -- compartilha ponto de conexao. NT 13/2025 cobra TUSD/TUST de SAE autonomo, nao de co-localizado. Regulamentacao final pendente. | **Medio** |
| Sem encargos setoriais sobre energia armazenada | NT 13/2025 propoe isencao de EER, ERCAP, ESS, PROINFA para armazenamento (nao e consumo final). TFSEE e PDI permanecem. Regulamentacao final pendente. | **Medio** (reduzido em relacao ao HANDOFF, que classificava como Alto) |
| BESS pode operar livremente hora a hora | Depende de restricoes operacionais do ONS e de regras de despacho para SAE. A exigencia de grid-forming no LRCAP sugere que o ONS pode impor restricoes. | **Medio** |
| Sem ICMS sobre carga do BESS (energia propria) | Para co-localizado com carga propria, a energia nao circula na rede -- fato gerador do ICMS pode nao existir. Sem confirmacao juridica formal. | **Medio** |
| Medicao conjunta (injecao liquida) | Compativel com modalidade co-localizada. Confirmada pela outorga Sol de Brotas 7. | **Baixo** |

**Correcao ao HANDOFF**: A premissa "Sem custo de TUSD/TUST no armazenamento" (risco Alto no HANDOFF) pode ser reclassificada como risco Medio, dada a sinalizacao da NT 13/2025 de que SAE co-localizado compartilha o ponto de conexao e nao paga TUSD/TUST adicional. A premissa "Sem encargos setoriais" tambem pode ser reduzida de Alto para Medio, com a sinalizacao de isencao de EER/ERCAP/ESS/PROINFA na NT 13/2025.

**Fontes**: As mesmas das questoes Q1-Q4.

**Nivel de confianca**: Medio -- A maioria das premissas tem sinalizacao regulatoria favoravel, mas a regulamentacao final (Resolucao Normativa) nao foi publicada. O prazo de 12 meses da Lei 15.269 expira em novembro de 2026.

**Lacunas**: A resolucao normativa final da ANEEL sobre armazenamento ainda nao existe. As premissas classificadas como risco Medio podem migrar para risco Baixo quando a regulamentacao for publicada -- ou para risco Alto, caso a regulamentacao seja desfavoravel.

---

### Q6 -- Experiencia Internacional Comparada

**Resposta**:

**Estados Unidos -- FERC Order 841 e IRA**. A FERC emitiu a Order 841 em fevereiro de 2018, obrigando os mercados organizados (RTOs/ISOs) a remover barreiras para participacao de sistemas de armazenamento nos mercados de capacidade, energia e servicos ancilares. O armazenamento deve ser valorizado simultaneamente como oferta e demanda. O Inflation Reduction Act (IRA, 2022) criou o ITC de 30% para baterias standalone (incluindo projetos nao co-localizados com geracao), com possibilidade de atingir 70% com adicionais (low-income, domestic content, energy community). A elegibilidade via Section 48E (tech-neutral) aplica-se a projetos apos 2024. Esse arcabouco transformou os EUA no maior mercado de BESS do mundo.

**Australia -- NEM e FCAS**. No National Electricity Market (NEM), baterias participam como gerador e carga no mercado spot e no mercado de FCAS (Frequency Control Ancillary Services). Em 2024, pela primeira vez, a receita de arbitragem de energia superou a de FCAS para baterias no NEM. Em 2025, FCAS atingiu seu menor valor historico devido a saturacao (aumento da capacidade de BESS e DSR). Receitas totais de baterias caíram para AU$ 85.000/MW em setembro de 2025. A variacao regional e significativa: em NSW e Victoria, FCAS e negligivel; em South Australia, pode representar mais de 50% da receita anual. O Australia ja soma mais de 19 GWh instalados. Em 2025, o mercado moveu-se para intervalos de 5 minutos de liquidacao, aumentando a captura de volatilidade por baterias.

**Europa -- Clean Energy Package**. A Diretiva de Design do Mercado de Eletricidade (recast), parte do pacote Clean Energy for All Europeans, define armazenamento como categoria separada e proibe dupla tributacao de energia armazenada. Em 30/09/2025, o mercado day-ahead europeu migrou de intervalos horarios para intervalos de 15 minutos (Regulamento EU/2019/943), favorecendo flexibilidade e integracao de renovaveis variaveis. A Europa somou 19,1 GWh de capacidade instalada em 2025, liderada por Italia, Reino Unido e Alemanha. O EU lancou o Clean Industrial Deal com EUR 100 bilhoes+ para renovaveis e armazenamento. Em junho de 2025, a UE anunciou um pacote especifico de armazenamento de energia.

**Chile**. Lider regional em BESS, o Chile ultrapassou 1 GW de armazenamento instalado e triplicou sua meta para 6 GW ate 2030. O pais oferece isencao de imposto de importacao para componentes de BESS. A experiencia chilena tem servido de referencia para o Brasil na estruturacao de leiloes e regulamentacao.

**Posicionamento do Brasil**. O Brasil esta atrasado em relacao a todos os benchmarks, porem avancando rapidamente:
- EUA regularam armazenamento em 2018 (FERC 841) e incentivaram fiscalmente em 2022 (IRA). Brasil criou marco legal apenas em novembro de 2025 (Lei 15.269) e ainda nao finalizou regulamentacao ANEEL.
- Australia ja tem mercado de FCAS operando com BESS ha anos. Brasil nao contratou servicos ancilares de baterias.
- Europa proibe dupla tributacao de armazenamento. Brasil ainda nao tem definicao tributaria para BESS.
- Chile ja tem 1 GW instalado. Brasil realizara seu primeiro leilao de baterias em abril de 2026.

A defasagem e de 4 a 8 anos em relacao a mercados maduros. Contudo, a Lei 15.269, o REIDI e o LRCAP 2026 representam aceleracao substantiva.

**Fontes**:
- [FERC -- Order 841](https://www.ferc.gov/media/order-no-841) -- 02/2018
- [Morgan Lewis -- FERC Outlook for Storage 2026](https://www.morganlewis.com/pubs/2026/03/federal-regulatory-outlook-for-electric-storage-qfs-and-inverter-based-resources) -- 03/2026
- [Alsym Energy -- Guide to Battery Storage Tax Credits 2024](https://www.alsym.com/blog/a-guide-to-battery-energy-storage-tax-credits-in-2024/) -- 2024
- [Modo Energy -- Battery storage key trends NEM 2025](https://modoenergy.com/research/battery-energy-storage-key-trends-nem-2025-bess) -- 2025
- [Energy Storage News -- Battery revenues fall 61% in Australia NEM](https://www.energy-storage.news/battery-storage-revenues-fall-61-as-australias-nem-navigates-market-volatility/) -- 09/2025
- [Norton Rose Fulbright -- Regulatory progress for storage in Europe](https://www.nortonrosefulbright.com/en/knowledge/publications/8b5285f4/regulatory-progress-for-energy-storage-in-europe) -- 2025
- [Morgan Lewis -- EU/UK Energy Storage Legislation Updates](https://www.morganlewis.com/pubs/2025/03/energy-storage-legislation-updates-in-the-european-union-and-united-kingdom) -- 03/2025
- [Eixos -- Experiencia Chile ajuda Brasil](https://eixos.com.br/energia-eletrica/experiencia-do-chile-ajuda-brasil-a-desenvolver-mercado-de-baterias-diz-atlas-renewable-energy/) -- 2025
- [MegaWhat -- Chile triplica meta para 6 GW](https://megawhat.energy/geracao/chile-triplica-meta-para-instalacao-de-baterias-para-6-gw-ate-2030/) -- 2025

**Nivel de confianca**: Alto para EUA e Australia (regulamentacao consolidada e publica). Medio para Europa (regulamentacao fragmentada por pais-membro). Medio para Chile (informacoes de fontes de mercado).

**Lacunas**: Nao foram obtidos valores especificos de remuneracao de servicos ancilares na Australia (AU$/MW ou AU$/MWh por tipo de servico). O detalhamento do modelo regulatorio chileno (como o BESS participa nos leiloes) nao foi aprofundado. O UK pos-Brexit opera fora do Clean Energy Package e merece tratamento separado.

---

## Resumo de Correcoes ao HANDOFF

1. **Data da Lei 15.269**: O HANDOFF indica "sancionada em abril de 2025". A data correta e **24 de novembro de 2025**.
2. **Risco de TUSD/TUST**: O HANDOFF classifica como Alto. A NT 13/2025 sinaliza que SAE co-localizado nao paga TUSD/TUST adicional. Sugestao: reduzir para **Medio**.
3. **Risco de encargos setoriais**: O HANDOFF classifica como Alto. A NT 13/2025 propoe isencao de EER/ERCAP/ESS/PROINFA. Sugestao: reduzir para **Medio**.
4. **Leiloes de BESS**: O HANDOFF indica "primeiro leilao previsto para 2025-2026". O LRCAP 2026 de baterias esta previsto para abril de 2026, com requisitos definidos pela Portaria MME 878/2025 (30 MW minimo, 4h, 85% eficiencia, grid-forming, contratos de 10 anos).

## Questoes Derivadas Identificadas

1. Como a energia descarregada pelo SAE co-localizado e contabilizada no MRE? Afeta a garantia fisica?
2. O fato gerador do ICMS existe quando a energia nunca transita pela rede (carga propria, medicao conjunta)?
3. O empilhamento de receitas (arbitragem + ancilares + capacidade) e viavel regulatoriamente apos a regulamentacao?
4. O LRCAP de baterias (abril/2026) pode servir como proxy de preco para receita fixa de BESS no projeto?

---

## Achados da Auditoria Academica (2026-04-21)

### A1 -- Lei 15.269/2025 altera regime de ressarcimento por curtailment -- impacto direto no modelo

A Lei 15.269/2025 alterou o regime de ressarcimento por curtailment em tres categorias distintas:

| Categoria COFF | Regime pre-Lei 15.269 | Regime pos-Lei 15.269 |
|---|---|---|
| Indisponibilidade externa (Tipo I) | Ressarcimento sob REN 1.030/2022 | Ressarcimento mantido |
| Razao de confiabilidade (Tipo II) | Sem ressarcimento | **Ressarcimento novo** |
| Razao energetica (Tipo III) | Sem ressarcimento | Mantido sem ressarcimento |

Implicacao para o modelo: a premissa do projeto de custo marginal zero para carregamento do BESS a partir de curtailment vale integralmente apenas para razao energetica. Para razao de confiabilidade e externa, contar a energia como custo zero simultaneamente a computar ressarcimento por ESS gera dupla contagem de receita. O ONS projeta 96% dos cortes em 2029 como razao energetica (INSTITUTO ACENDE BRASIL, 2025), preservando a tese central, mas a desagregacao e necessaria para defensibilidade academica.

**Referencias**: BRASIL. Lei n. 15.269/2025; ANEEL. REN 1.030/2022; INSTITUTO ACENDE BRASIL. 2025.

### A2 -- LRCAP 2026: parametros para incorporacao como receita stacked na Sprint 4

O LRCAP 2026 representa oportunidade academica material para a Sprint 4, primeiro leilao de BESS do Brasil. Parametros consolidados:

- Potencia minima: 30 MW (atendido pela configuracao 50 MW do projeto)
- Compromisso: potencia maxima por 4 horas diarias no pico (atendido pela configuracao 200 MWh)
- Recarga completa: em ate 6 horas
- Eficiencia minima: 85%
- Tecnologia: grid-forming obrigatoria
- Contrato: 10 anos, receita fixa em 12 parcelas mensais
- Inicio de suprimento: 01/08/2028
- **Receita estimada (ABSAE, 2025)**: R$ 1,25 milhao/MW/ano para o BESS vencedor, ~25% abaixo do teto de termeletricas (R$ 2,9 milhao/MW/ano)

Para 50 MW: receita potencial de R$ 62,5 milhoes/ano (contrato de capacidade puro, antes de custos operacionais). A incorporacao na Sprint 4 via decisao binaria "participa do LRCAP" no primeiro estagio transforma o trabalho em analise alinhada a decisao real de mercado. Prioridade 7 da auditoria (esforco alto, 15-25 celulas, mas ganho academico significativo).

**Referencias**: ANEEL. Leiloes de Reserva de Capacidade de 2026. 2026; ABSAE. Baterias podem gerar economia superior a R$ 3 bilhoes por ano no LRCAP. 2025; EIXOS. Potencia comprada, tecnologia importada: os limites do LRCAP 2026. 2025.

### A3 -- Posicionamento do Brasil vs. internacional: defasagem de 4 a 8 anos, acelerando

Referencia compilada para situar o arcabouco brasileiro frente a benchmarks maduros:
- EUA: FERC Order 841 (2018), IRA (2022, ITC 30% para BESS standalone). Brasil criou marco legal apenas em novembro de 2025.
- Australia: FCAS operando com BESS ha anos; liquidacao em 5 minutos desde 2025. Brasil nao contratou servicos ancilares de baterias ate a data.
- Europa: Diretiva de Design do Mercado proibe dupla tributacao de energia armazenada (Clean Energy Package).
- Chile: >1 GW instalado, meta de 6 GW ate 2030.

A Lei 15.269, o REIDI e o LRCAP 2026 representam aceleracao substantiva. Relevancia: situa o trabalho em contexto internacional e justifica a parcela de riscos regulatorios em aberto como limitacao explicita (nao como falha do modelo).
