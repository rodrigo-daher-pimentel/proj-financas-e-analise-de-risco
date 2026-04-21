# Premissas Financeiras e Viabilidade -- Pesquisa

Data da pesquisa: 2026-04-06

---

## Q1 -- O CAPEX de US$110/kWh e Correto para o Brasil?

**Resposta**: O valor de US$110/kWh para um sistema BESS 4h de duracao *nao* representa o custo total instalado no Brasil. Trata-se de uma estimativa global razoavel para o custo do *sistema completo* (turnkey) em mercados competitivos, mas ignora o premium brasileiro.

**Custos globais de referencia (2025)**:
- BNEF Energy Storage Systems Cost Survey 2025: media global turnkey de US$117/kWh; sistemas 4h a US$110/kWh; sistemas 2h a US$124/kWh.
- Ember (outubro 2025): CAPEX all-inclusive para projetos 4h+ (excluindo China e EUA) de US$125/kWh, sendo ~US$75/kWh em equipamento (FOB China) e ~US$50/kWh em instalacao e conexao.
- BNEF preco de pack (celulas + modulo): US$70/kWh em 2025, queda de 45% em relacao a 2024.
- Projecao 2026: analistas projetam custos de sistema se aproximando de US$80/kWh para utility-scale.

**Custo no Brasil**:
- EPE (Caderno de Parametros): referencia de R$6.000-7.000/kW de potencia BESS (dados de agosto 2024).
- ABSAE/Newcharge (2025): R$1.163-1.363/kWh para sistemas large-scale, com projecao de queda de 28% na proxima decada.
- Canal Energia (2026): custo de implantacao caiu para ~R$2 milhoes/MW.
- Carga tributaria historica: Imposto de Importacao (II) de 16%, elevado a 20% a partir de abril 2026; IPI; PIS/COFINS (2,1% + 9,65%); ICMS (17-25% conforme estado). A cascata tributaria adiciona 40-60% sobre o valor CIF.

**Lei 15.269/2025 -- incentivos fiscais**:
- Incluiu BESS no REIDI (Regime Especial de Incentivos para o Desenvolvimento da Infraestrutura), isentando de PIS/PASEP e COFINS sobre servicos e importacao de maquinas e insumos.
- Aliquota do Imposto de Importacao para BESS e componentes *reduzida a zero*.
- Renuncia fiscal limitada a R$1 bilhao/ano, vigente de janeiro 2026 a dezembro 2030.
- Com o REIDI, o custo efetivo de importacao cai significativamente. A isencao de II, PIS e COFINS pode reduzir o custo internado em 25-35%, aproximando o CAPEX brasileiro do benchmark global.

**CAPEX ajustado para o projeto (estimativa)**:
- Sem REIDI: US$110/kWh FOB + tributos (~45%) + BOS local (30-50%) = US$170-200/kWh instalado.
- Com REIDI (Lei 15.269): US$110/kWh FOB + tributos reduzidos (~10-15%) + BOS local = US$130-155/kWh instalado.
- Para 200 MWh: R$150-180M (com REIDI) a R$200-240M (sem REIDI), ao cambio de ~R$5,70/USD.

**Fontes**:
- BNEF Energy Storage Systems Cost Survey 2025 -- https://www.energy-storage.news/battery-storage-system-prices-continue-to-fall-sharply-bnef-and-ember-reports-find/
- Ember, "How cheap is battery storage?" -- https://ember-energy.org/latest-insights/how-cheap-is-battery-storage/
- EPE, Caderno MMGD Baterias 2035 -- https://www.epe.gov.br/sites-pt/publicacoes-dados-abertos/publicacoes/PublicacoesArquivos/publicacao-894/Caderno_MMGD_Baterias_2035_v2025.07.31.pdf
- ABSAE, "Custo dos sistemas de armazenamento em baterias segue em queda" -- https://www.absae.org.br/post/custo-dos-sistemas-de-armazenamento-em-baterias-segue-em-queda-e-amplia-viabilidade-no-brasil
- Lei 15.269/2025 -- https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15269.htm
- Engeamazon, analise Lei 15.269 -- https://engeamazon.com.br/lei-15-269-abertura-total-do-mercado-compensacao-parcial-de-curtailment-e-incentivo-ao-armazenamento/
- Canal Energia, "Custo de implantacao diminui para R$2M/MW" -- https://www.canalenergia.com.br/noticias/53292127/custo-de-implantacao-de-baterias-diminui-para-r-2-milhoes-o-mw

**Nivel de confianca**: Medio-Alto -- Os custos globais estao bem documentados (BNEF, Ember, NREL). O premium brasileiro e mais incerto: a Lei 15.269 muda o cenario fiscal de forma substancial, mas a regulamentacao detalhada do REIDI para BESS ainda esta em curso. O custo de BOS local (montagem, engenharia, conexao) carece de benchmarks publicos especificos para utility-scale no Brasil.

**Lacunas**:
- Custo real de BOS (balance of system) para projetos utility-scale no Nordeste brasileiro.
- Regulamentacao detalhada do REIDI para BESS (portarias complementares).
- Impacto da elevacao do II para 20% (abril 2026) vs. isencao via REIDI -- qual prevalece na pratica.

**Correcao ao HANDOFF**: O CAPEX de US$110/kWh citado no HANDOFF e o custo de celula/sistema (FOB). O custo *instalado* no Brasil e significativamente maior sem REIDI (~US$170-200/kWh). Com a Lei 15.269, a faixa US$130-155/kWh e mais realista. O CAPEX total do projeto (US$22M = R$125M) precisa ser revisado para cima: R$150-240M dependendo do enquadramento no REIDI.

---

## Q2 -- Que Outras Receitas o BESS Pode Gerar?

**Resposta**: Alem da arbitragem de energia (comprar barato, vender caro no PLD horario), um BESS utility-scale no Brasil pode acessar pelo menos cinco fluxos adicionais de receita. A viabilidade de cada um depende do marco regulatorio em evolucao.

**1. Reserva de Capacidade (LRCAP)**:
- O LRCAP 2026 e o primeiro leilao dedicado a baterias no Brasil. Previsto para abril-junho 2026, contratos de 10 anos, suprimento a partir de agosto 2028.
- Requisitos tecnicos (Portaria 878/2025): potencia minima 30 MW, descarga de 4h diarias, eficiencia minima 85%, tecnologia grid-forming obrigatoria.
- Receita fixa estimada: R$1,25 milhao/MW.ano (estudo Aurora Research), desde que haja REIDI, 15 anos de contrato e sem dupla tarifacao de rede.
- Para 50 MW: receita potencial de R$62,5M/ano (contrato de capacidade puro, antes de custos operacionais).
- O 3o LRCAP convencional (marco 2026) contratou termeletricas a preco medio de R$831 mil/MW.ano com 50% de desagio. Baterias precisam competir nessa faixa.

**2. Regulacao de Frequencia e Servicos Ancilares**:
- BESS responde em milissegundos, ideal para regulacao primaria e secundaria de frequencia.
- Internacionalmente, servicos ancilares representam 30-40% da receita de BESS (dados de mercados maduros como UK e Alemanha).
- No Brasil, o mercado de servicos ancilares e centralizado pelo ONS e remunerado via encargos. Nao existe ainda mercado competitivo de frequencia para BESS. A regulacao esta em discussao na ANEEL.

**3. Diferimento de Investimento em Transmissao**:
- BESS instalado em pontos de congestionamento pode postergar investimentos em linhas e subestacoes.
- No Nordeste, onde ha gargalo de escoamento para solar e eolica, esse valor e alto.
- Nao ha mecanismo regulatorio definido no Brasil para remunerar BESS por diferimento de transmissao. E uma receita "potencial" pendente de regulamentacao.

**4. Curtailment Evitado**:
- O Nordeste sofre cortes crescentes de geracao renovavel por restricoes de transmissao.
- Compensacao atual (Resolucao ANEEL 1.030/2022) e limitada: apenas cortes "por indisponibilidade externa" sao parcialmente reembolsados. Cortes "por confiabilidade eletrica" ou "por razao energetica" ficam por conta do gerador.
- BESS acoplado a UFV pode absorver energia que seria cortada e despacha-la em horarios de preco alto. A receita adicional depende do volume de curtailment e do spread de precos.
- Lei 15.269/2025 introduziu compensacao parcial para curtailment, ampliando o incentivo a instalar armazenamento.

**5. Contratos Bilaterais e Mercado Livre**:
- BESS pode firmar contratos de venda de energia no ACL (Ambiente de Contratacao Livre) com precos diferenciados por horario.
- Revenue stacking (empilhamento de receitas) e a estrategia dominante em mercados maduros: combinar arbitragem + capacidade + ancilares + curtailment.

**Fontes**:
- BCLP, "Battery storage revenues and routes to market" -- https://www.bclplaw.com/en-US/events-insights-news/battery-storage-revenues-and-routes-to-market.html
- ScienceDirect, "BESS and ancillary services markets" -- https://www.sciencedirect.com/science/article/pii/S0306261924015368
- Green Dealflow, "How to create revenue with a BESS project" -- https://greendealflow.com/how-to-create-revenue-with-a-bess-project
- ABSAE, estimativas LRCAP -- https://www.absae.org.br/post/baterias-podem-gerar-economia-superior-a-r-3-bilh%C3%B5es-por-ano-no-leil%C3%A3o-de-reserva-de-capacidade-se
- ANEEL, preco-teto LRCAP 2026 -- https://www.gov.br/aneel/pt-br/assuntos/noticias/2026/aneel-aprova-novos-precos-teto-dos-editais-dos-leiloes-de-reserva-de-capacidade
- Brasil BESS, LRCAP 2026 -- https://brasilbess.com/news/lrcap-2026-baterias-bess-podem-mudar-o-jogo-energ-tico
- Canal Solar, leiloes de potencia -- https://canalsolar.com.br/leiloes-de-potencia-armazenamento/
- Echoenergia, curtailment -- https://echoenergia.com.br/blog/cortes-de-geracao-de-energia-o-que-e-e-como-o-curtailment-afeta-o-setor-eletrico/

**Nivel de confianca**: Medio -- A receita de capacidade via LRCAP e a mais concreta e proxima de se materializar (leilao previsto para 2026). Servicos ancilares e diferimento de transmissao dependem de regulamentacao futura. Curtailment evitado e quantificavel, mas a remuneracao regulatoria e incerta.

**Lacunas**:
- Resultado efetivo do leilao BESS (ainda nao realizado em abril 2026).
- Regulamentacao de servicos ancilares competitivos para BESS no ONS.
- Dados quantitativos de curtailment na UFV Belmonte (volume e frequencia de cortes).

**Questao derivada**: Qual o volume anual de curtailment no Conj. Belmonte, e quanto da energia cortada um BESS de 200 MWh poderia recuperar?

---

## Q3 -- Qual Taxa de Desconto Usar?

**Resposta**: A taxa de desconto deve refletir o custo de oportunidade do capital para um projeto de armazenamento de energia no Brasil, considerando o risco-pais, o risco tecnologico do BESS e as condicoes de financiamento disponiveis.

**WACC Regulatorio ANEEL (2026)**:
- Distribuicao: 8,10% real apos impostos (12,28% real antes de impostos).
- Transmissao e Geracao: 8,00% real apos impostos (12,11% real antes de impostos).
- Esses valores servem de piso: remuneram o capital em ativos regulados com risco moderado. BESS, como tecnologia nova no Brasil, exigiria premio adicional.

**WACC de mercado para renovaveis no Brasil**:
- Projetos solares e eolicos maduros operam com WACC real de 8-10% (equity + divida).
- Para BESS standalone (sem historico de operacao no pais), o mercado provavelmente exige 10-14% real, incorporando premio de risco tecnologico (2-4 p.p. acima de solar/eolica).

**Financiamento BNDES**:
- BNDES Finem -- Geracao de Energia: linha disponivel para projetos de geracao e armazenamento.
- Em fevereiro 2026, o BNDES aprovou R$280M para a WEG construir fabrica de sistemas de armazenamento (primeiro projeto na acao conjunta BNDES-Finep para transicao energetica).
- Taxas BNDES tipicas para energia: TLP + spread de 1,3-2,5% a.a. A TLP em marco 2026 estava em ~6,5% nominal (equivalente a ~2,5-3% real). Custo total: 4-5,5% real.
- Se o projeto conseguir 60-70% de divida BNDES, o WACC cai para 7-9% real.

**Comparacao internacional**:
- EUA (pos-IRA): WACC para BESS de 6-8% nominal, ~3-5% real.
- Europa: 5-8% nominal para projetos com revenue contract.
- Australia: 7-10% nominal para BESS merchant.
- O Brasil, com premio de risco soberano e cambial, situa-se 3-5 p.p. acima dos mercados desenvolvidos.

**Recomendacao para o modelo**:
- Cenario base: 10% real (sem alavancagem BNDES).
- Cenario otimista: 8% real (com 60-70% de divida BNDES).
- Cenario conservador: 12% real (projeto merchant puro, sem contrato de capacidade).
- Analise de sensibilidade: varrer 7-14% para mapear o impacto no VPL.

**Fontes**:
- ANEEL, WACC Regulatorio 2026 -- https://www.gov.br/aneel/pt-br/assuntos/noticias/2026/aneel-atualiza-taxa-regulatoria-de-remuneracao-do-capital-wacc-regulatorio
- Cenario Energia, ANEEL WACC 2026 -- https://cenarioenergia.com.br/2026/03/05/aneel-wacc-regulatorio-2026-remuneracao-investimento-setor-eletrico/
- BNDES Finem Energia -- https://www.bndes.gov.br/wps/portal/site/home/financiamento/produto/bndes-finem-energia
- Agencia Brasil, BNDES R$280M para fabrica WEG -- https://agenciabrasil.ebc.com.br/economia/noticia/2026-02/bndes-libera-r-280-mi-para-fabrica-de-bateria-da-transicao-energetica
- Energia Sollar, financiamento baterias -- https://energiasollar.com/financiamento-de-baterias-e-armazenamento-linhas-garantias-e-como-provar-o-payback/

**Nivel de confianca**: Medio-Alto -- O WACC regulatorio ANEEL e dado oficial. A faixa de 8-12% real para renovaveis e consistente com a literatura e pratica de mercado. O premio de BESS (2-4 p.p.) e estimativa baseada em analogia com mercados internacionais, nao ha dados publicos de transacoes BESS no Brasil para calibrar.

**Lacunas**:
- Condicoes exatas de financiamento BNDES para BESS utility-scale (taxa, prazo, carencia, exigencias de conteudo local).
- Beta alavancado de BESS no Brasil (nao existem comparaveis listados).

---

## Q4 -- Vida Util e Substituicao

**Resposta**: Baterias LFP (Lithium Iron Phosphate) sao o padrao para BESS utility-scale e oferecem vida util de 15-20 anos calendarios, limitada por 4.000-8.000 ciclos completos equivalentes ate atingir 80% da capacidade nominal (End of Life, EoL).

**Ciclos e degradacao**:
- LFP a 80% DoD (Depth of Discharge): 6.000 ciclos completos equivalentes ate 80% de capacidade residual (EoL).
- LFP a 100% DoD: ~4.000 ciclos.
- Fabricantes premium (CATL, BYD) garantem 6.000-8.000 ciclos a 80% DoD.
- O DOE (2024) identifica LFP como a unica quimica litio que atende o requisito de 15 anos para grid-scale storage.
- Degradacao e aproximadamente linear apos queda inicial nos primeiros 100-200 ciclos.

**Cenario do projeto (1 ciclo/dia, 365 dias/ano)**:
- 6.000 ciclos / 365 = ~16,4 anos ate EoL (80% capacidade).
- Se operar 1,5 ciclos/dia (arbitragem + capacidade): ~11 anos.
- Com 2 ciclos/dia: ~8,2 anos.

**Augmentation (reposicao parcial)**:
- Pratica padrao: adicionar modulos de bateria ao longo da vida para manter capacidade nominal. Tipicamente nos anos 8-12.
- Custo de augmentation: incorporado no FOM pelo NREL (2,5% do CAPEX/kW ao ano inclui augmentation).
- Alternativa: dimensionar 10-15% acima da capacidade nominal no inicio para postergar augmentation.

**Substituicao total (repowering)**:
- Necessaria no ano 15-20 se o projeto continuar operando.
- A estrutura civil, transformadores e PCS (Power Conversion System) podem durar 25-30 anos. Apenas os modulos de bateria precisam ser trocados.
- Custo projetado de reposicao em 2040: US$40-60/kWh (pack apenas), com base nas curvas de queda de custo do NREL.

**Valor residual**:
- A 80% de capacidade, modulos LFP tem valor para second-life (armazenamento de menor exigencia).
- Valor residual tipico: 10-20% do custo original dos modulos.
- Componentes eletronicos (inversores, PCS) podem precisar de substituicao no ano 10-12 (vida util tipica de inversores: 10-15 anos).

**Fontes**:
- NextG Power, "The LFP Battery Life Cycle: 8000 Cycles and 70% SOH" -- https://nextgpower.com/the-lfp-battery-life-cycle-understanding-8000-cycles-and-70-soh/
- Pebblex, "Charging cycles and lifespan of BESS" -- https://bepebblex.com/en/ciclos-carga-vida-util-bess/
- PKNERGY, "Cycle Life of LiFePO4 Batteries" -- https://pknergypower.com/what-is-the-cycle-life-of-lifepo4-batteries/
- NREL ATB 2024, Utility-Scale Battery Storage -- https://atb.nrel.gov/electricity/2024/utility-scale_battery_storage
- NREL, "Cost Projections for Utility-Scale Battery Storage: 2025 Update" -- https://research-hub.nrel.gov/en/publications/cost-projections-for-utility-scale-battery-storage-2025-update/
- Origotek, "LiFePO4 Cycle Life Guide" -- https://www.origotek.com/understanding-lithium-battery-cycle-life-and-its-impact-on-energy-storage

**Nivel de confianca**: Alto -- A vida util de LFP e um parametro bem estudado, com dados de campo e laboratorio convergentes. A faixa de 4.000-8.000 ciclos e robusta. A incerteza principal esta no perfil operacional real (quantos ciclos/dia).

**Lacunas**:
- Impacto do clima do Nordeste (temperaturas altas, media 28-32C) na degradacao acelerada. LFP e mais tolerante a calor que NMC, mas acima de 35C a degradacao acelera.
- Garantias especificas de fabricantes para operacao no semiarido brasileiro.

---

## Q5 -- Payback Simples vs. VPL vs. TIR

**Resposta**: O payback simples de ~25 anos (R$125M / R$5,04M/ano) e uma metrica insuficiente para avaliar o projeto. Tres problemas: (i) ignora o valor do dinheiro no tempo; (ii) considera apenas arbitragem pura; (iii) usa CAPEX subestimado. A avaliacao correta exige VPL e TIR com fluxo de caixa projetado.

**Payback simples revisado**:
- CAPEX corrigido: R$150-240M (ver Q1).
- Receita de arbitragem pura: R$5,04M/ano (upper bound do modelo).
- Payback simples: 30-48 anos -- *excede a vida util* do equipamento em qualquer cenario.
- Conclusao: arbitragem pura *nao viabiliza* o projeto por payback simples.

**VPL com fluxo projetado**:
- A analise de VPL deve incorporar: (i) receita de arbitragem; (ii) receita de capacidade (LRCAP); (iii) curtailment evitado; (iv) degradacao da bateria; (v) augmentation e substituicao de inversores; (vi) OPEX.
- Referencia internacional: para BESS 100MW/4h, a TIR atinge 8-9% quando CAPEX < 325 EUR/kWh e o sistema empilha receitas (arbitragem + capacidade + ancilares).
- A 125 EUR/kWh (~US$135/kWh), estudos europeus encontram TIR de ~35% com payback de 3 anos -- mas isso inclui mercados de capacidade maduros e subsidios.

**Sensibilidade cruzada**:
- CAPEX: variavel de maior impacto. Reducao de 20% no CAPEX pode dobrar o VPL.
- Receitas adicionais: incluir R$1,25M/MW.ano de capacidade (50 MW = R$62,5M/ano) muda radicalmente a equacao. Payback simples cairia para ~2-4 anos.
- Eficiencia (round-trip): variacao de 85% para 90% aumenta receita liquida em ~6%.
- Taxa de desconto: com WACC de 8% vs. 12%, o VPL pode variar em 40-60%.

**Break-even de CAPEX (somente arbitragem)**:
- Para VPL = 0 com receita de R$5,04M/ano, WACC de 10% real e vida util de 16 anos:
- VPL da receita = R$5,04M x fator de anuidade (10%, 16 anos) = R$5,04M x 7,82 = R$39,4M.
- Break-even CAPEX = ~R$39M, ou ~US$35/kWh para 200 MWh.
- Isso confirma que arbitragem pura e insuficiente: o break-even (US$35/kWh) esta muito abaixo do custo atual (US$110-155/kWh).

**Break-even com revenue stacking**:
- Arbitragem (R$5,04M) + Capacidade LRCAP (R$62,5M) = R$67,5M/ano.
- VPL = R$67,5M x 7,82 = R$528M. Break-even CAPEX = R$528M = US$464/kWh.
- Com revenue stacking, o projeto se torna altamente viavel -- *se* a receita de capacidade se materializar.

**Fontes**:
- ScienceDirect, "Techno-economic optimization utility-scale BESS wind farm arbitrage" -- https://www.sciencedirect.com/science/article/pii/S2352152X25002130
- Energy Finance Institute, "Investment Analysis in BESS" -- https://www.energyfinanceinstitute.com/investment-analysis-in-bess/
- World Bank, "Economic Analysis of Battery Energy Storage Systems" -- https://documents1.worldbank.org/curated/en/222731592289791721/pdf/Economic-Analysis-of-Battery-Energy-Storage-Systems.pdf
- KTH, "Techno-economic analysis of utility scale BESS projects" -- https://kth.diva-portal.org/smash/get/diva2:1949584/FULLTEXT01.pdf

**Nivel de confianca**: Alto -- A logica financeira (VPL, TIR, break-even) e solida e replicavel. Os numeros de receita de capacidade (R$1,25M/MW.ano) sao estimativas de mercado, nao valores contratados. A receita de arbitragem (R$5,04M) e output do modelo proprio.

**Lacunas**:
- Fluxo de caixa detalhado ano a ano com degradacao, augmentation, O&M e substituicao de inversores.
- Cenarios de preco de capacidade pos-leilao BESS (ainda nao realizado).

**Correcao ao HANDOFF**: O payback de ~25 anos no HANDOFF usa CAPEX subestimado (US$22M). Com CAPEX corrigido (R$150-240M), o payback simples por arbitragem pura sobe para 30-48 anos. A viabilidade depende fundamentalmente de receitas adicionais (capacidade, curtailment).

---

## Q6 -- OPEX e Custos Operacionais

**Resposta**: O OPEX de um BESS utility-scale compoe-se de O&M fixo, seguro, resfriamento (HVAC), substituicao de inversores e encargos de rede. O custo total situa-se entre US$15-25/kW.ano, ou 2-3% do CAPEX anualmente.

**O&M fixo**:
- NREL ATB 2024: 2,5% do CAPEX em $/kW ao ano, incluindo augmentation de bateria para manter capacidade nominal ao longo de 15 anos.
- Para 50 MW / US$110/kWh (pack) = US$5.500/kW -> FOM = US$137,5/kW.ano (~2,5%).
- Ajuste: se o CAPEX instalado for US$150/kWh = US$600/kW (4h) -> FOM = US$15/kW.ano.
- Faixa tipica de mercado: US$15-25/kW.ano (inclui monitoramento remoto, manutencao preventiva, garantias estendidas e pecas).

**Seguro**:
- 0,3-0,5% do valor do ativo ao ano.
- Para CAPEX de R$180M: R$540-900 mil/ano.
- Premios podem ser maiores no Brasil por falta de historico atuarial com BESS utility-scale.

**HVAC e resfriamento no Nordeste**:
- LFP opera idealmente entre 15-35C. No Nordeste, temperaturas ambientes de 28-38C exigem resfriamento ativo.
- Custo de HVAC: embutido no OPEX geral, mas o consumo eletrico de refrigeracao pode representar 2-5% da energia armazenada.
- Alternativa: containeres com resfriamento liquido (mais eficiente em climas quentes).

**Inversores e PCS (Power Conversion System)**:
- Vida util do inversor: 10-15 anos. Substituicao necessaria no meio da vida do projeto.
- Custo de substituicao: ~US$50-80/kW.
- Para 50 MW: US$2,5-4M por substituicao (anos 10-12).

**Encargos de rede (TUSD/TUST)**:
- A "dupla tarifacao" e um dos maiores obstaculos regulatorios: BESS pagaria como consumidor ao carregar e como gerador ao descarregar.
- Lei 15.269/2025 enderecoou parcialmente a questao: custos de reserva de capacidade para baterias sao custeados por geradores (nao consumidores).
- A regulamentacao completa da incidencia de TUSD/TUST sobre BESS ainda esta pendente na ANEEL.

**Estimativa consolidada de OPEX anual (50 MW / 200 MWh)**:
| Item | Valor estimado (R$/ano) |
|---|---|
| O&M fixo (monitoramento, manutencao, augmentation) | R$3,5-5,0M |
| Seguro | R$0,5-0,9M |
| HVAC (consumo eletrico adicional) | R$0,3-0,7M |
| Provisao para substituicao de inversores | R$0,8-1,2M |
| Encargos de rede (TUSD/TUST) | A definir (regulamentacao pendente) |
| **Total (sem encargos de rede)** | **R$5,1-7,8M/ano** |

**Fontes**:
- NREL ATB 2024, Utility-Scale Battery Storage -- https://atb.nrel.gov/electricity/2024/utility-scale_battery_storage
- NextG Power, "Complete BESS Cost Breakdown 2026" -- https://nextgpower.com/the-complete-bess-cost-breakdown-for-2026-avoiding-surprise-budget-pitfalls/
- Exencell, "BESS Costs Analysis" -- https://exencell.com/blogs/bess-costs-analysis-understanding-the-true-costs-of-battery-energy-storage-systems
- FFD Power, "Energy Storage System Cost & ROI Analysis" -- https://ffdpower.com/the-cost-and-roi/
- EIA, "Capital Cost and Performance Characteristics for Utility-Scale" -- https://www.eia.gov/analysis/studies/powerplants/capitalcost/pdf/capital_cost_AEO2025.pdf

**Nivel de confianca**: Medio -- O FOM de 2,5% do CAPEX (NREL) e referencia solida para EUA. No Brasil, custos de mao de obra sao menores, mas logistica e pecas importadas encarecem. O seguro e a dupla tarifacao sao os itens de maior incerteza.

**Lacunas**:
- Custo real de HVAC para operacao no clima do Nordeste (dados de projetos pilotos nao disponiveis publicamente).
- Definicao regulatoria de TUSD/TUST para BESS (pode representar R$2-5M/ano adicionais e inviabilizar projetos).

**Questao derivada**: A receita liquida de arbitragem (R$5,04M bruto - R$5,1-7,8M de OPEX) e *negativa* em todos os cenarios. Isso reforca que arbitragem pura nao sustenta sequer os custos operacionais.

---

## Q7 -- A Conclusao "Nao Viabiliza com Arbitragem Pura" e Valida?

**Resposta**: Sim, a conclusao e valida e esta alinhada com a literatura academica, relatorios da EPE e a experiencia internacional. Arbitragem pura de energia e insuficiente para viabilizar BESS utility-scale na maioria dos mercados, incluindo o Brasil.

**Evidencias no Brasil**:
- EPE (PDE 2035, Caderno MMGD Baterias): "baterias contam com baixa viabilidade economica no horizonte decenal devido ao elevado custo dos equipamentos, alta carga tributaria nacional e fraco sinal de precos ao consumidor final."
- EPE nao ve viabilidade para baterias atras do medidor ate 2035, especialmente se o objetivo for apenas reducao de conta de luz (analogo a arbitragem pura).
- O PDE questiona viabilidade financeira das baterias ate 2035.

**Evidencias internacionais**:
- Mercados onde BESS viabiliza incluem UK, Alemanha, Australia e Texas (ERCOT). Todos possuem: (i) mercados de capacidade ou ancilares bem remunerados; (ii) alta volatilidade de precos; (iii) subsidios ou incentivos fiscais (ITC nos EUA).
- Mesmo nesses mercados, receitas de ancilares cairam mais que o esperado em 2023-2024 devido a saturacao (excesso de BESS competindo pelos mesmos servicos). Na Alemanha, precos de FCR (regulacao primaria de frequencia) despencaram com entrada massiva de baterias.
- Lazard LCOS 2025: LCOS de US$115-254/MWh para BESS 4h utility-scale (sem ITC). A arbitragem so viabiliza se o spread medio superar o LCOS -- o que exige spreads de precos muito altos ou subsidios.

**Mercados onde viabiliza (com revenue stacking)**:
- UK: mercado de capacidade (T-4 auctions) garante receita fixa de 15 anos. Combinado com arbitragem e balanceamento, payback de 3-6 anos.
- Texas (ERCOT): volatilidade extrema de precos (picos de US$5.000/MWh) cria oportunidades de arbitragem que nao existem no Brasil.
- Australia (NEM): servicos de regulacao de frequencia bem remunerados. Hornsdale Power Reserve (Tesla) atingiu payback em ~2 anos, primariamente via servicos ancilares.

**Gap de viabilidade no projeto**:
- Receita de arbitragem: R$5,04M/ano.
- OPEX estimado: R$5,1-7,8M/ano.
- Receita liquida de arbitragem: R$(-2,8) a R$(-0,1)M/ano (negativa em todos os cenarios).
- CAPEX: R$150-240M.
- Conclusao: arbitragem pura nao cobre sequer o OPEX. O gap e estrutural.

**Projecoes futuras que podem alterar o cenario**:
1. LRCAP-Armazenamento 2026: se baterias vencerem o leilao a ~R$1,25M/MW.ano, a receita de capacidade (R$62,5M/ano para 50 MW) fecha o gap com folga.
2. Queda de CAPEX: NREL projeta reducao de 47% ate 2030 no cenario otimista. A US$60-70/kWh instalado, a arbitragem pura comeca a se aproximar da viabilidade.
3. Aumento do spread de precos: com mais renovaveis no mix e restricoes de transmissao, a volatilidade do PLD tende a aumentar no Nordeste.
4. Regulamentacao de ancilares: se o Brasil criar mercado competitivo de regulacao de frequencia, BESS ganha fluxo de receita adicional.
5. Curtailment crescente: volume de cortes de renovaveis no Nordeste esta em tendencia de alta. BESS acoplado a UFV captura valor crescente.

**Fontes**:
- EPE, "EPE nao ve viabilidade economica para baterias no horizonte decenal" -- https://www.canalenergia.com.br/noticias/53146702/epe-nao-ve-viabilidade-economica-para-baterias-no-horizonte-decenal
- MegaWhat, "PDE questiona viabilidade financeira das baterias ate 2035" -- https://megawhat.energy/planejamento/pde-questiona-viabilidade-financeira-das-baterias-ate-2035
- Energy-Storage.News, "Brazilian energy storage hampered by technical challenges and lack of regulation" -- https://www.ess-news.com/2025/06/30/brazilian-energy-storage-hampered-by-technical-challenges-and-lack-of-regulation/
- Lazard LCOE+ June 2025 -- https://www.lazard.com/research-insights/levelized-cost-of-energyplus-lcoeplus/
- Energy-Storage.News, "Lazard LCOS 2025" -- https://www.energy-storage.news/lazard-says-us-energy-storage-cost-reduction-in-2025-offsets-prior-pandemic-driven-increases/
- ScienceDirect, "Assessing economic viability of BESS in distributed PV in Brazil: 2030 outlook" -- https://www.sciencedirect.com/science/article/abs/pii/S0960148124003173
- ScienceDirect, "Utility-scale energy storage: Brazilian perspectives" -- https://www.sciencedirect.com/science/article/abs/pii/S2352152X22010684
- Canal Solar, "BESS in Brazil: how storage can revolutionize the energy matrix" -- https://canalsolar.com.br/en/bess-brazil-storage-revolutionize-energy-matrix/
- Modo Energy, "German ancillary service saturation" -- https://modoenergy.com/research/en/october-2025-germany-afrr-saturation-bess-frequency-services
- Ember, "How cheap is battery storage?" -- https://ember-energy.org/latest-insights/how-cheap-is-battery-storage/

**Nivel de confianca**: Alto -- A conclusao e corroborada por multiplas fontes independentes (EPE, Lazard, estudos academicos, experiencia internacional). O consenso e claro: BESS utility-scale requer revenue stacking para viabilidade. O diferencial do projeto esta em *quantificar o gap* e identificar *quais combinacoes de receitas* fecham a equacao.

**Lacunas**:
- Projecao de spreads de PLD horario para 2028-2038 (horizonte do LRCAP).
- Resultado do leilao BESS 2026 (preco efetivo de contratacao).
- Evolucao regulatoria de servicos ancilares e dupla tarifacao.

---

## Sintese das Correcoes ao HANDOFF

| Item | HANDOFF original | Correcao proposta |
|---|---|---|
| CAPEX total | US$22M (~R$125M) | R$150-240M dependendo do enquadramento no REIDI (Lei 15.269) |
| Payback simples | ~25 anos | 30-48 anos (com CAPEX corrigido e arbitragem pura) |
| Viabilidade | Potencialmente inviavel | Inviavel por arbitragem pura; viavel com revenue stacking (capacidade LRCAP + curtailment) |

## Questoes Derivadas Identificadas

1. Qual o volume anual de curtailment na UFV Conj. Belmonte, e quanto energia um BESS de 200 MWh poderia recuperar?
2. Qual o impacto da temperatura do Nordeste na degradacao acelerada de baterias LFP e no consumo de HVAC?
3. Qual o resultado efetivo do leilao LRCAP-Armazenamento 2026 (preco de contratacao, volume)?
4. A receita liquida de arbitragem (R$5,04M bruto - OPEX de R$5-8M) e efetivamente negativa?

---

## Achados da Auditoria Academica (2026-04-21)

Complementos derivados de revisao sistematica da literatura 2020-2026.

### A1 -- WACC de referencia IEA 2024 para solar no Brasil: 10,75%

Referencia adicional para calibracao do WACC: IEA Cost of Capital Observatory (2024) reporta WACC de 10,75% para solar PV no Brasil. Essa fonte complementa o intervalo ja estabelecido (8-12% real) e pode ser citada como benchmark internacional independente do WACC regulatorio ANEEL.

**Referencia**: IEA. Cost of Capital Observatory -- Brazil solar WACC 10,75%. International Energy Agency, 2024.

### A2 -- LRCAP 2026 como mecanismo-chave para viabilidade

A conclusao da Q7 de que "arbitragem pura nao viabiliza" e confirmada pela literatura internacional auditada. A auditoria reforca que a via mais defensavel para fechar o business case academicamente e a incorporacao do LRCAP 2026 como decisao de primeiro estagio na Sprint 4. Receita estimada pela ABSAE (2025) em R$ 1,25 milhao/MW/ano, comparada ao teto de termeletricas de R$ 2,9 milhao/MW/ano. Para 50 MW: R$ 62,5 milhoes/ano, valor que muda qualitativamente a viabilidade.

A formulacao sugerida: variavel binaria z in {0,1} no primeiro estagio; se z=1, travar receita fixa R_LRCAP em troca de restricoes operacionais de 4 horas de disponibilidade no pico e compromisso de 10 anos com inicio em agosto de 2028. O segundo estagio (dispatch) fica condicionado a z.

**Referencias**: ABSAE. 2025; EIXOS. Potencia comprada, tecnologia importada. 2025; ANEEL. Leiloes de Reserva de Capacidade de 2026. 2026.

### A3 -- Horizonte de investimento e valor residual na Sprint 4

Bateria LFP tem vida util de 15 anos (NREL, 2024); o modelo de dois estagios da Sprint 4 deveria, em rigor, ser multi-estagio ou ter valor residual corretamente precificado. A pratica comum na literatura e anualizar o capex via fator de recuperacao de capital e aplicar o segundo estagio sobre um ano representativo (aproximacao aceitavel desde que o VSS anual seja multiplicado pelo fator de anuidade). Esta convencao deve estar explicita no texto.

Esforco: baixo (texto no HANDOFF + 1-2 celulas de explicacao). Prioridade 9 da auditoria. Objetivo: eliminar a possibilidade de a banca questionar tratamento de horizonte de 15 anos em modelo "snapshot" de um ano.

**Referencia**: SHAPIRO, A.; DENTCHEVA, D.; RUSZCZYNSKI, A. *Lectures on Stochastic Programming*. SIAM, 2021 (capitulos sobre modelos multi-estagio).

### A4 -- VSS sensivel ao design da arvore de cenarios

A literatura reporta que o VSS pode variar entre 2% e 15% conforme o numero de cenarios, o metodo de geracao e a inclusao ou nao de cauda. Recomendacao: reportar VSS para diferentes numeros de cenarios (5, 20, 50), sensibilidade ao metodo de geracao, e triangular com multiplos designs -- reportar *faixa*, nao valor pontual. Interpretacoes como "ha 5% de chance do BESS perder valor" devem ser refraseadas em termos estritos de incerteza de amostragem, nao de predicao futura.
