# Pesquisa -- Modelagem do BESS

Data: 2026-04-06

Parâmetros de referência do modelo: P_max = 50 MW, E_max = 200 MWh (4h), SoC_min = 10%, eta_c = eta_d = 0.95, eta_rt ~90%. Sprint 2: LP determinístico por dia (980 dias), valor anual R$ 5,04M (upper bound, informação perfeita).

---

### Q1 -- Restrição de Carga pela Geração Própria: Regulatória ou Modelagem?

**Resposta**: A restrição p_c(t) <= G(t) é primariamente uma decisão de modelagem com fundamento regulatório indireto. No Brasil, a Lei 15.269/2025 e a regulamentação da ANEEL estabelecem que BESS conectados à rede pagam tarifas duplas (dual tariff): TUSD/TUST tanto ao retirar energia da rede (como consumidor) quanto ao injetar (como gerador). Para um BESS co-localizado com UFV, carregar exclusivamente pela geração própria evita a incidência de TUSD/TUST na carga, eliminando um custo que inviabilizaria a arbitragem na maioria dos cenários.

Se o modelo permitisse carga pela rede, o valor teórico da arbitragem aumentaria -- o BESS poderia carregar em qualquer hora de PLD baixo, não apenas durante a geração solar. Contudo, o custo líquido das tarifas de uso da rede (TUSD na distribuição ou TUST na transmissão) corroeria esse ganho adicional. A magnitude exata depende do nível tarifário aplicável ao ponto de conexão, que varia por distribuidora e classe de tensão.

Para sistemas híbridos co-localizados, a regulamentação permite que o MUST (Montante de Uso do Sistema de Transmissão) contratado seja até 20% inferior à capacidade instalada total, refletindo a capacidade do BESS de suavizar picos de injeção. Essa otimização de infraestrutura compartilhada é um dos incentivos para a co-localização.

A restrição p_c(t) <= G(t) é, portanto, uma simplificação conservadora e operacionalmente justificada: modela o cenário mais provável (carga behind-the-meter, sem encargos de rede) e fornece um lower bound para a receita de arbitragem.

**Fontes**:
- [Strategic Energy Europe -- Brazil advances energy storage regulation and confirms dual grid tariffs for BESS](https://strategicenergy.eu/brazil-advances-energy-storage-regulation-and-confirms-dual-grid-tariffs-for-bess/) -- 2025
- [ESS News -- Brazil adopts legal framework for battery storage](https://www.ess-news.com/2025/12/05/brazil-adopts-legal-framework-for-battery-storage/) -- 2025
- [PV Magazine -- Regulatory changes could shape Brazil's 2026 battery storage auction](https://www.pv-magazine.com/2026/01/07/regulatory-changes-could-shape-brazils-2026-battery-storage-auction/) -- 2026
- [ScienceDirect -- Storage at the edge: Distributed BESS as a technical and regulatory solution for Brazil's energy transition](https://www.sciencedirect.com/science/article/pii/S0301421526000467) -- 2026

**Nivel de confianca**: Alto -- a estrutura de dual tariff da ANEEL e a Lei 15.269/2025 estão documentadas em múltiplas fontes independentes. A lógica econômica de evitar TUSD/TUST é direta.

**Lacunas**: Não foi possível quantificar o valor exato de TUSD/TUST aplicável ao ponto de conexão da UFV Belmonte em Pernambuco. Um cenário comparativo (carga livre vs. carga restrita à geração) exigiria esses valores tarifários específicos.

**Questão derivada**: Qual o valor de TUSD/TUST no ponto de conexão da UFV Belmonte (submercado Nordeste, Pernambuco)? Esse dado permitiria quantificar o custo incremental de carga pela rede e o ganho líquido de relaxar a restrição.

---

### Q2 -- Eficiência Round-Trip: 90% é Realista?

**Resposta**: O valor de 90% (eta_c = eta_d = 0,95) é uma estimativa otimista, porém defensável como valor nominal de referência. A realidade de campo apresenta valores inferiores.

**Referências nominais e de laboratório**:
- NREL ATB 2024: assume 85% de RTE para baterias utility-scale (LFP e NMC combinadas), reduzido de 86% em edições anteriores (2021-2022). Essa estimativa baseia-se em revisão de 16 fontes publicadas em 2022-2023 (Cole e Karmakar, 2023).
- Especificações de fabricantes LFP: tipicamente 92-95% DC-DC, antes de considerar perdas de BOS (balance of system), conversão AC-DC, e HVAC.

**Dados de campo**:
- Accure (análise de 100+ sites BESS operacionais): RTE real situa-se entre 70-80% na maioria dos sistemas em operação. A principal causa da discrepância com o valor nominal é a imprecisão na estimativa de estado de carga (SoC) em LFP -- desvios de +/-15% são comuns, com outliers acima de 40%.
- Perdas parasíticas (HVAC, BMS, conversores) consomem tipicamente 5-10% adicionais além das perdas eletroquímicas.

**Efeito da temperatura (semiárido PE, >40 graus C)**:
- O intervalo operacional ótimo para BESS é 20 graus C, com tolerância entre 5-30 graus C.
- Em climas quentes, o sistema HVAC consome mais energia para manter a temperatura interna, reduzindo o RTE efetivo.
- Baterias em Phoenix (clima quente) duram 73-94% menos que em San Francisco (clima ameno), segundo dados comparativos. No semiárido pernambucano, temperaturas externas acima de 40 graus C são plausíveis, exigindo gerenciamento térmico intensivo.

**Efeito do envelhecimento**:
- A resistência interna aumenta com o envelhecimento, reduzindo RTE progressivamente. Um sistema novo pode operar a ~88-90% RTE (AC-AC), mas após 5-7 anos esse valor pode cair para 82-85%.

**Implicação para o modelo**: O valor de 90% superestima a eficiência real. Uma análise de sensibilidade com RTE = 85% (NREL ATB) e RTE = 80% (campo pessimista) seria prudente. A diferença entre 90% e 85% de RTE reduz a receita de arbitragem em proporção direta -- cada MWh descarregado requer mais energia de carga.

**Fontes**:
- [NREL ATB 2024 -- Utility-Scale Battery Storage](https://atb.nrel.gov/electricity/2024/utility-scale_battery_storage) -- 2024
- [Accure -- What Real Data from 100+ BESS Sites Reveals about Performance](https://www.accure.net/blogs/round-trip-efficiency-battery) -- 2024/2025
- [ScienceDirect -- What drives capacity degradation in utility-scale BESS](https://www.sciencedirect.com/science/article/abs/pii/S2352152X21012147) -- 2021
- [ResearchGate -- The impact of temperature on battery degradation for large-scale BESS in PV plant](https://www.researchgate.net/publication/323057711_The_impact_of_temperature_on_battery_degradation_for_large-scale_BESS_in_PV_plant) -- 2018

**Nivel de confianca**: Alto -- o NREL ATB é a referência padrão da indústria, e os dados de campo da Accure são baseados em 100+ sites reais. A discrepância entre nominal e campo é bem documentada.

**Lacunas**: Não foram encontrados dados de campo específicos para BESS no semiárido nordestino brasileiro. A extrapolação a partir de dados de Phoenix (Arizona) e de estudos europeus é razoável, mas não exata.

**Correção ao modelo**: O valor eta_rt = 90% no Sprint 2 funciona como upper bound. Recomenda-se análise de sensibilidade com eta_rt pertencente a {80%, 85%, 90%} para quantificar o impacto na receita anual.

---

### Q3 -- Degradação: O Elefante na Sala

**Resposta**: A degradação de baterias LFP tem dois componentes: cíclica e calendária. Ambas reduzem a capacidade utilizável ao longo da vida do projeto e representam um custo operacional implícito por MWh processado.

**Degradação cíclica (LFP)**:
- Taxa típica: ~0,02% de perda de capacidade por ciclo completo (100% DoD) em condições ótimas.
- Ciclo de vida: 3.000-6.000 ciclos até 80% da capacidade original em condições típicas; acima de 10.000 ciclos em condições ótimas (baixo DoD, temperatura controlada).
- Dados de campo europeus: 6.000+ ciclos a 80% DoD em armazenamento estacionário.
- Com SoC_min = 10% (DoD efetivo de 90%), espera-se vida cíclica na faixa de 4.000-6.000 ciclos.

**Degradação calendária (LFP)**:
- A 25 graus C: perda de 2-3% de capacidade por ano.
- A 40 graus C: perda de 8-10% de capacidade por ano -- aceleração de 3-4x em relação a 25 graus C.
- Vida calendária projetada: ~45 anos a 10% SoC/25 graus C; ~8,7 anos a 50% SoC/40 graus C.
- Gradientes térmicos dentro do container BESS podem causar diferenças de até 0,97% ao ano na degradação entre os packs mais quentes e mais frios.

No semiárido pernambucano, a degradação calendária pode ser o fator dominante se o gerenciamento térmico for insuficiente. O BESS opera durante horas de alta irradiância solar, quando as temperaturas externas são máximas.

**Custo equivalente por MWh**:
- Usando: capacidade 200 MWh, custo LFP ~$100/kWh (2023-2024), 5.000 ciclos até 80% capacidade.
- Custo total da bateria: ~$20M (200.000 kWh x $100/kWh).
- Energia total processada: 200 MWh x 90% DoD x 5.000 ciclos = 900.000 MWh throughput.
- Custo de degradação por MWh: ~$22/MWh (apenas custo de reposição da bateria).
- Convertendo a R$/MWh (câmbio ~5,0): ~R$ 110/MWh.

Esse custo precisa ser comparado ao spread médio capturado pela arbitragem. Se o spread líquido (após perdas de eficiência) for inferior a R$ 110/MWh, o ciclo marginal destrói valor.

**Incorporação no LP**:
- Abordagem simples: adicionar custo de degradação como penalidade linear por MWh carregado/descarregado. Se c_deg é o custo por MWh de throughput, a função objetivo torna-se: max sum_t [pld(t) * p_d(t) - pld(t) * p_c(t) - c_deg * (p_c(t) + p_d(t))].
- Abordagem sofisticada: modelar a capacidade disponível como variável decrescente ao longo dos dias, atualizando E_max(d) = E_max(0) * (1 - taxa_ciclica * ciclos_acumulados(d)).
- A abordagem linear é preferível para o LP diário -- o custo de degradação entra como um "pedágio" por ciclo que reduz o spread efetivo mínimo para acionar carga/descarga.

**Fontes**:
- [Wikipedia -- Lithium iron phosphate battery](https://en.wikipedia.org/wiki/Lithium_iron_phosphate_battery) -- 2024
- [NREL SAM Forum -- Lithium Ion LFP cycle degradation data](https://sam.nrel.gov/forum/forum-general/3379-lithium-ion-lfp-cycle-degradation-data.html) -- 2023
- [MDPI -- The Degradation Behavior of LiFePO4/C Batteries during Long-Term Calendar Aging](https://www.mdpi.com/1996-1073/14/6/1732) -- 2021
- [MDPI -- Study on Influencing Factors of Calendar Aging and Cycle Aging of LFP Batteries](https://www.mdpi.com/2076-3417/15/23/12749) -- 2025
- [Anern Store -- Data-Backed Cycle-Life Curves for ESS: LFP and Flow Models](https://www.anernstore.com/blogs/diy-solar-guides/cycle-life-curves-ess-lfp-flow) -- 2024
- [NREL -- Cost Projections for Utility-Scale Battery Storage (2024)](https://docs.nrel.gov/docs/fy25osti/93281.pdf) -- 2024

**Nivel de confianca**: Medio-Alto -- as taxas de degradação cíclica (~0,02%/ciclo) e calendária são bem documentadas na literatura, mas variam significativamente com condições operacionais. O custo por MWh é uma estimativa de ordem de grandeza.

**Lacunas**: (1) Dados de degradação em campo específicos para o semiárido brasileiro inexistem na literatura aberta. (2) A interação entre degradação cíclica e calendária não é linear -- modelos semi-empíricos (Arrhenius, Rainflow counting) seriam necessários para projeções precisas. (3) O custo de $100/kWh para LFP pode estar desatualizado -- preços spot em 2024 chegaram a $70/kWh para células, mas o sistema completo (BOS, containers, HVAC) é mais caro.

**Questão derivada**: Qual o custo total instalado (CAPEX) do sistema BESS 50MW/200MWh no Brasil, incluindo importação, BOS e instalação? Esse valor é necessário para calcular o custo de degradação com precisão.

---

### Q4 -- Ciclagem Diária Fixa: Quanto Valor Multi-Dia Perdemos?

**Resposta**: A restrição SoC(0) = SoC(23) elimina a possibilidade de arbitragem inter-dia -- carregar em um dia de PLD baixo para descarregar em um dia de PLD alto. A perda de valor depende da magnitude dos spreads inter-dia no PLD horário do Nordeste.

**Justificativa operacional para ciclagem diária**:
- Um BESS de 4h de duração tem capacidade limitada para sustentar posições multi-dia. Com 200 MWh de capacidade e descarga máxima de 50 MW, o sistema esgota sua energia em 4 horas. Manter energia armazenada por dias inteiros incorre em autodescarga e degradação calendária sem gerar receita.
- A maioria dos operadores planeja entre 0,5 e 1,5 ciclos por dia para BESS de 4h.
- A restrição simplifica o modelo computacional: cada dia pode ser resolvido como um LP independente (980 subproblemas separáveis vs. um LP de 23.520 variáveis).

**Valor de relaxar para semanal ou irrestrito**:
- A literatura indica que estratégias look-ahead (multi-dia) podem capturar spreads inter-dia, mas exigem previsões acuradas do PLD sobre horizontes mais longos.
- Pesquisa em arbitragem de baterias (Hou e Bunn, 2024) distingue entre estratégias "episódicas" (fecham posição no dia) e "contínuas" (mantêm posição aberta). A estratégia contínua pode capturar valor adicional, mas a magnitude depende da autocorrelação dos preços.
- Para PLD horário no Nordeste, a variabilidade intradiária tende a ser alta (picos noturnos vs. vales de geração solar ao meio-dia). O spread intra-dia é o principal driver de valor para um BESS de 4h. Spreads inter-dia existem, mas são capturáveis apenas parcialmente dado o tamanho limitado do reservatório.

**Estimativa qualitativa da perda**:
- Para BESS de 4h co-localizado com solar, o padrão operacional natural é: carga durante pico solar (PLD baixo), descarga durante pico de demanda noturno (PLD alto). Esse ciclo é inerentemente diário.
- Relaxar para semanal provavelmente adicionaria 2-5% de valor, capturando dias específicos de PLD extremo (e.g., manter carga cheia na sexta para descarregar em pico de segunda). Contudo, esse ganho marginal vem com custo de autodescarga e complexidade computacional.
- O horizonte diário é a escolha padrão na literatura de energy arbitrage para BESS de curta duração (4h ou menos).

**Fontes**:
- [SAGE Journals -- Daily Episodic and Continuous Arbitrage Trading With Electric Batteries (Hou e Bunn, 2024)](https://journals.sagepub.com/doi/10.1177/01956574241281143) -- 2024
- [MDPI -- Optimal Daily Trading of Battery Operations Using Arbitrage Spreads](https://www.mdpi.com/1996-1073/14/16/4931) -- 2021
- [ArXiv -- Maximizing Battery Storage Profits via High-Frequency Intraday Trading](https://arxiv.org/html/2504.06932v3) -- 2025
- [Montel -- Battery Storage Revenues Explained](https://montel.energy/resources/blog/battery-storage-revenues-explained) -- 2024

**Nivel de confianca**: Medio -- a justificativa operacional para ciclagem diária com BESS de 4h é sólida. A estimativa de 2-5% de ganho adicional com relaxação é qualitativa e baseada em analogias com mercados europeus. Não há estudos específicos sobre spreads inter-dia do PLD Nordeste.

**Lacunas**: (1) Falta análise empírica dos spreads inter-dia no PLD horário do Nordeste para os 980 dias do dataset. Essa análise poderia ser feita diretamente nos dados do Sprint 1 (Consolidado.parquet). (2) O custo de autodescarga ao manter posição multi-dia não foi quantificado.

**Questão derivada**: Qual a distribuição dos spreads inter-dia (max PLD dia d+1 - min PLD dia d) no dataset consolidado do Nordeste? Se o spread inter-dia for sistematicamente maior que o spread intra-dia, a relaxação semanal seria mais relevante.

---

### Q5 -- Não-Simultaneidade de Carga e Descarga

**Resposta**: Em um LP de arbitragem puro com eficiência round-trip menor que 1, o solver nunca opera carga e descarga simultaneamente na mesma hora. A razão é econômica: carregar e descarregar ao mesmo tempo, com perdas de eficiência, resulta em destruição líquida de energia sem benefício de preço. Cada MWh que entra e sai perde (1 - eta_rt) de energia, sem gerar spread.

**Condições formais para exatidão da relaxação LP**:
- Pozo (2022, arXiv:2204.08240) demonstra que modelos lineares de bateria com eficiência < 1 naturalmente evitam carga e descarga simultâneas quando os preços são estritamente positivos.
- Um resultado mais geral (arXiv:2508.12999) estabelece condições suficientes a priori para que a relaxação linear do problema de scheduling de armazenamento seja exata, mesmo com ineficiências e preços negativos.
- A intuição: se eta_c * eta_d < 1 e o preço é positivo, carregar e descarregar simultaneamente é estritamente dominado por não fazer nada. O solver LP elimina essa opção sem necessidade de variáveis binárias.

**Exceções -- quando binárias são necessárias**:
1. **Preços negativos**: Se o PLD for negativo (situação rara, mas possível com excesso de geração renovável), carregar e descarregar simultaneamente pode se tornar "lucrativo" no modelo -- o operador seria pago para consumir energia e receberia ao injetar. Variáveis binárias previnem essa solução fisicamente impossível.
2. **Custos fixos de ativação**: Se houver custos fixos (start-up) para modo de carga ou descarga, binárias são necessárias para modelar a decisão on/off.
3. **Modelos estocásticos com CVaR**: Em formulações com CVaR, a função objetivo não é uma simples maximização de receita esperada -- inclui penalidade nas caudas da distribuição de perdas. Em princípio, a convexidade do CVaR preserva a propriedade de não-simultaneidade sob preços positivos e eta_rt < 1. Contudo, se cenários individuais apresentarem preços negativos ou se a formulação introduzir variáveis auxiliares que alterem a estrutura do problema, a verificação deve ser feita caso a caso.

**Implicação para o modelo Sprint 2 (LP determinístico)**: Variáveis binárias não são necessárias. O PLD horário brasileiro tem piso regulatório positivo (PLD mínimo > 0), garantindo que preços negativos não ocorram. A relaxação LP é exata.

**Para o modelo estocástico (Sprint futuro com SAA + CVaR)**: Se todos os cenários de PLD mantiverem preços positivos (o que é o caso com o piso regulatório brasileiro), a relaxação LP continua exata. Binárias seriam necessárias apenas se o modelo incorporasse custos fixos de ativação ou se o mercado permitisse preços negativos.

**Fontes**:
- [ArXiv -- Linear Battery Models for Power Systems Analysis (Pozo, 2022)](https://arxiv.org/pdf/2204.08240) -- 2022
- [ArXiv -- Sufficient A Priori Conditions for the Linear Relaxation of the Energy Storage Scheduling Problem](https://arxiv.org/html/2508.12999) -- 2025
- [ScienceDirect -- Profitability of energy arbitrage considering dynamic efficiency and degradation](https://www.sciencedirect.com/science/article/pii/S2352152X24019662) -- 2024
- [Frontiers -- Stochastic optimal allocation for BESS in high renewable-penetrated distribution networks](https://www.frontiersin.org/journals/energy-research/articles/10.3389/fenrg.2024.1345057/full) -- 2024

**Nivel de confianca**: Alto -- o resultado teórico é bem estabelecido na literatura de otimização de armazenamento de energia. A condição suficiente (eta_rt < 1 e preços positivos) é satisfeita no contexto brasileiro.

**Lacunas**: Não foi verificado formalmente se a formulação SAA+CVaR específica do projeto preserva a propriedade. Recomenda-se incluir uma verificação numérica post-solve: se max(p_c(t) * p_d(t)) > 0 para algum t, há simultaneidade e binárias são necessárias.

---

### Q6 -- Dimensionamento Ótimo vs. Fixo

**Resposta**: O dimensionamento de 50 MW / 200 MWh (razão 1:4, duração de 4h) segue a configuração padrão da indústria para BESS utility-scale co-localizado com solar. A razão 1:4 é a mais comum em projetos de larga escala e o NREL ATB utiliza essa configuração como caso de referência. Contudo, não há garantia de que seja o ótimo econômico para a UFV Belmonte especificamente.

**Retornos marginais decrescentes**:
- A literatura confirma que a relação entre capacidade BESS e receita marginal é côncava: os primeiros MWh de capacidade capturam os spreads mais valiosos (picos extremos de PLD), enquanto MWh adicionais capturam spreads progressivamente menores.
- Projetos europeus mostram que sistemas de 4-6h capturam a maior parte do valor de arbitragem intradiária, com retornos decrescentes para durações acima de 6h.
- A capacidade de potência (MW) interage com a restrição de carga p_c(t) <= G(t): se P_max > G_max, a potência excedente nunca é utilizada para carga. Com uma UFV de capacidade instalada comparable a 50 MW, a razão potência-BESS/potência-UFV é próxima de 1:1, o que pode ser excessivo dado que a geração solar raramente atinge 100% do fator de capacidade.

**Dimensionamento versus parâmetros do modelo**:
- O valor marginal de cada MWh adicional de capacidade depende da distribuição dos spreads de PLD. Se o spread intradiário médio for R$ X/MWh, a receita incremental do n-ésimo MWh de capacidade é limitada pelo n-ésimo maior spread disponível em cada dia.
- Para a UFV Belmonte com fator de capacidade médio de ~25-30%, a geração horária média é ~12,5-15 MW (de ~50 MW instalados). A restrição p_c(t) <= G(t) limita a taxa de carga a esses valores, de modo que preencher 200 MWh exigiria ~13-16 horas de sol -- mais do que as ~10h de geração diurna efetiva. O BESS provavelmente nunca atinge carga completa em muitos dias.

**Abordagem para verificar otimalidade**:
- Parametrizar E_max em {50, 100, 150, 200, 250, 300} MWh e P_max em {25, 50, 75} MW.
- Resolver o LP para cada combinação nos 980 dias.
- Plotar receita anual vs. CAPEX para identificar o ponto de retorno marginal decrescente e o ótimo econômico.
- O CAPEX para LFP utility-scale em 2024 situa-se entre $150-250/kWh instalado (sistema completo).

**Fontes**:
- [NREL ATB 2024 -- Utility-Scale Battery Storage](https://atb.nrel.gov/electricity/2024/utility-scale_battery_storage) -- 2024
- [Fluence -- Just right: how to size solar + storage projects](https://blog.fluenceenergy.com/just-right-how-to-size-solar-storage-projects) -- 2023
- [ScienceDirect -- Techno-economical assessment of battery storage combined with large-scale PV](https://www.sciencedirect.com/science/article/pii/S0306261924025844) -- 2024
- [ScienceDirect -- Techno-economic optimization for BESS sizing considering degradation](https://www.sciencedirect.com/science/article/pii/S2352152X24042178) -- 2024
- [World Bank -- Economic Analysis of Battery Energy Storage Systems](https://openknowledge.worldbank.org/bitstream/handle/10986/33971/Economic-Analysis-of-Battery-Energy-Storage-Systems.pdf?sequence=5) -- 2020

**Nivel de confianca**: Medio -- a configuração 1:4 é padrão na indústria, mas a otimalidade depende dos dados específicos de PLD e geração da Belmonte. A análise paramétrica sugerida é computacionalmente viável com os dados do Sprint 1.

**Lacunas**: (1) Não foi realizada a otimização paramétrica -- a recomendação é uma análise a ser executada. (2) O custo CAPEX específico para o Brasil (incluindo importação, câmbio, BOS) não foi pesquisado. (3) A interação entre dimensionamento e degradação (BESS maior cicla menos profundamente, degradando menos) não foi quantificada.

**Questão derivada**: Qual o fator de capacidade horário máximo observado no dataset da Belmonte? Se FC_max * capacidade_instalada < P_max_BESS, a potência do BESS está superdimensionada e deveria ser reduzida.

---

## Achados da Auditoria Academica (2026-04-21)

Complementos derivados de revisao sistematica da literatura 2020-2026.

### A1 -- Eficiencia round-trip: adotar 0,85 como ponto central (ATB 2024 NREL)

O valor nominal de 0,90 assumido no projeto e levemente otimista em relacao ao benchmark internacional mais citado. O NREL ATB 2024 (COLE; KARMAKAR, 2024) assume eficiencia round-trip de 0,85 para Li-ion utility-scale 4 horas, com base em revisao de 16 fontes publicadas em 2022-2023. Celulas individuais LFP da CALB alcancam 0,94-0,95 em condicoes controladas de laboratorio, mas a eficiencia do sistema BESS completo (incluindo conversor, transformador, perdas auxiliares, autoconsumo) tipicamente fica entre 0,80 e 0,88 em campo.

**Recomendacao operacional**: adotar 0,85 como ponto central em todos os modelos (Sprints 3 e 4) e rodar sensibilidade com 0,80 e 0,90 nos extremos. Esta e mudanca de parametro documentada com referencia, removendo critica facil de banca sobre parametrizacao otimista.

**Referencia**: COLE, W.; KARMAKAR, A. *Cost Projections for Utility-Scale Battery Storage: 2024 Update*. NREL Technical Report NREL/TP-6A40-93281, 2024.

### A2 -- Degradacao como R$/MWh throughput linear: erro documentado de 5-15%

O modelo Energy-Throughput (ET) adotado e o mais comum em LP de arbitragem e reconhecidamente subestima o custo em relacao a modelos baseados em contagem rainflow (XU et al., 2018; MDPI Energies, 2026). A ordem de grandeza do erro fica tipicamente entre 5% e 15% quando o perfil operacional e misto, caindo para o extremo inferior (5-10%) quando o perfil e de ciclos rasos repetitivos -- caso tipico de arbitragem solar de UFV, com carregamento diurno parcial e descarga vespertina parcial.

A abordagem do projeto esta razoavelmente calibrada, mas a auditoria recomenda:
1. Declarar explicitamente no texto da Sprint 2 e na secao de limitacoes da Sprint 3/4 que o modelo ET subestima modestamente o custo real.
2. Para a Sprint 4, testar sensibilidade ao custo de degradacao em +- 20% como proxy do erro residual do modelo ET.

Nao e necessario substituir por rainflow, mas e necessario reportar a limitacao.

**Referencia**: XU, B.; OUDALOV, A.; ULBIG, A.; ANDERSSON, G.; KIRSCHEN, D. S. Factoring the Cycle Aging Cost of Batteries Participating in Electricity Markets. *IEEE Transactions on Power Systems*, 2018.

### A3 -- Relaxacao LP sem binarias: condicao suficiente formalmente estabelecida

Prat, Lusby e Pinson (2025) demonstram formalmente que a relaxacao LP e exata quando todos os precos sao nao-negativos e a eficiencia round-trip e estritamente menor que 1. O PLD brasileiro tem piso regulatorio positivo (R$ 57,31/MWh em 2026) e e nao-negativo por construcao regulatoria, o que, combinado com eficiencia round-trip de 0,85-0,90, satisfaz a condicao.

Ressalva relevante pos-introducao de curtailment a custo zero: quando o modelo introduz custo de carga zero para energia curtailada, o "preco sombra" de carga e zero, enquanto o preco de descarga e o PLD horario. A condicao de Prat et al. continua satisfeita (todos os precos sao >= 0) e a relaxacao permanece exata. Nao ha violacao.

**Recomendacao adicional (prioridade 6 da auditoria)**: em amostra aleatoria de 20 dias do consolidado, rodar o LP padrao e um MIP com variaveis binarias explicitas para carga e descarga e confirmar empiricamente que as solucoes coincidem. Evidencia empirica direta a afirmacao teorica e "seguro" metodologico barato (3-5 celulas).

**Referencia**: PRAT, E.; LUSBY, R.; PINSON, P. Sufficient A Priori Conditions for the Linear Relaxation of the Energy Storage Scheduling Problem. arXiv:2508.12999, 2025.
