# Pesquisa -- Fator de Capacidade e Curtailment

Data da pesquisa: 2026-04-06

---

### Q1 -- Quanto do FC Baixo de Belmonte e Clima vs. Curtailment?

**Resposta**: Nao e possivel separar os dois efeitos apenas com os dados de FC verificado do ONS, mas existem caminhos para estimar a decomposicao.

**Curtailment agregado no Nordeste**: Em 2024, o curtailment atingiu ~13% do potencial de geracao fotovoltaica no Nordeste (vs. 8,4% para eolicas). Em agosto de 2024, os cortes solares chegaram a 37,9%, com estados individuais superando 40%. Nos primeiros oito meses de 2025, os cortes de renovaveis cresceram 230% em relacao ao mesmo periodo de 2024. O relatório do GT Curtailment do ONS (RT DGL-ONS 0189-2025) projeta que o corte de geracao solar centralizada chegue a 23,5% na media anual em 2026, podendo atingir 27,7% em 2029.

**Dados de COFF por usina**: O ONS publica dados de constrained-off de usinas fotovoltaicas individuais no portal de Dados Abertos (dataset `restricao_coff_fotovoltaica` e `restricao_coff_fotovoltaica_detail`), incluindo detalhamento por usina. Isso permite, em tese, isolar os eventos de COFF do Conjunto Belmonte diretamente.

**Separacao clima vs. curtailment -- abordagens possiveis**:
1. **Dados de COFF do ONS**: Cruzar os dados horarios de COFF por usina com o FC verificado para identificar horas em que o FC foi deprimido por restricao operacional, nao por falta de recurso solar.
2. **Irradiancia como proxy**: Dados de irradiancia (NASA POWER, Solcast, INMET) para a localizacao de Belmonte (Sao Jose do Belmonte, PE) permitem estimar um FC teorico (potencial). A diferenca FC_potencial - FC_verificado, nas horas sem COFF registrado, mede perdas internas da usina; nas horas com COFF, mede o curtailment.
3. **Usinas proximas como controle**: Usinas solares na mesma regiao que nao sofreram COFF no mesmo periodo poderiam servir de proxy para FC_potencial. Porem, usinas vizinhas no Nordeste tendem a sofrer cortes correlacionados (mesma linha de transmissao), reduzindo a utilidade desse metodo.

**Sazonalidade climatica no Nordeste**: A irradiancia solar no Nordeste apresenta baixa variabilidade sazonal (media anual de ~5,5 kWh/m2/dia, variacao de +/- 0,5 kWh/m2/dia entre verao e inverno). Isso implica que variacoes grandes no FC mensal de Belmonte (ex.: 1.339 MWh/dia em agosto vs. 3.081 MWh/dia em novembro, conforme HANDOFF) nao sao explicaveis apenas por clima, sugerindo contribuicao significativa de curtailment nos meses de FC mais baixo.

**Fontes**:
- [ONS Dados Abertos -- COFF Fotovoltaica](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica)
- [ONS Dados Abertos -- COFF Fotovoltaica Detalhamento](https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica_detail)
- [ONS -- RT DGL-ONS 0189-2025 -- GT Curtailment](https://www.ons.org.br/AcervoDigitalDocumentosEPublicacoes/RT%20DGL-ONS%200189-2025%20-%20GT%20Curtailment%20rev1.pdf)
- [Canal Solar -- Corte de geracao renovavel: um panorama do curtailment](https://canalsolar.com.br/corte-renovavel-panorama-curtailment/)
- [PV Magazine -- Corte de geracao fotovoltaica pode chegar a 27,7% em 2030](https://www.pv-magazine-brasil.com/2025/12/17/corte-de-geracao-fotovoltaica-pode-chegar-a-277-em-2030/)
- [Atlas Brasileiro de Energia Solar -- 2a Edicao (INPE)](https://labren.ccst.inpe.br/atlas_2017.html)

**Nivel de confianca**: Medio -- Os percentuais agregados de curtailment no Nordeste sao bem documentados. Porem, a fracao especifica atribuivel a Belmonte depende dos dados de COFF por usina, que existem no ONS mas nao foram acessados nesta pesquisa.

**Lacunas**:
- Nao foi possivel verificar se o Conjunto Belmonte aparece nominalmente nos datasets de COFF do ONS (requer download e filtragem dos dados).
- A variacao sazonal do FC de Belmonte (1.339 a 3.081 MWh/dia) parece grande demais para ser explicada apenas por irradiancia no Nordeste semi-arido, mas sem dados de irradiancia local nao ha como confirmar a proporcao clima/curtailment.

**Questao derivada**: Qual o identificador exato do Conjunto Belmonte nos datasets de COFF do ONS? Verificar se e `CJU_PEBELM` (mesmo id_ons usado no dataset de FC).

---

### Q2 -- Como o ONS Mede e Reporta a Geracao Verificada?

**Resposta**: A geracao verificada e a potencia ativa trifasica medida no ponto de conexao da usina com a rede (fronteira de medicao para faturamento), nao na saida dos inversores. Perdas internas (cabeamento, transformador elevador) ja estao descontadas.

**Ponto de medicao**: O sistema de medicao para faturamento (SMF) do ONS e instalado na fronteira de conexao da instalacao com a rede basica (ou com a rede de distribuicao, para usinas conectadas fora da rede basica). Para usinas solares de grande porte conectadas a rede basica, o ponto de medicao e tipicamente no lado de alta tensao do transformador elevador, na fronteira com o DIT (Demais Instalacoes de Transmissao) ou ICG (Instalacoes de Conexao de Geracao). Isso significa que perdas internas da usina (inversores, cabeamento CC/CA, transformadores elevadores) ja estao embutidas -- a geracao verificada e menor que a geracao bruta nos paineis.

**Resolucao temporal**: A medicao e registrada em intervalos horarios (energia acumulada por hora), consistente com a granularidade do PLD horario. O dataset de FC do ONS (`Fator de Capacidade.parquet`) reflete essa mesma resolucao.

**Geracao verificada vs. programada**: A geracao programada e a previsao do ONS para a usina (baseada em modelos meteorologicos e historico), usada no despacho e na programacao diaria. A geracao verificada e o valor efetivamente medido apos o fato. A diferenca entre ambas alimenta o calculo de desvios para contabilizacao na CCEE. Para usinas sob despacho centralizado (Tipo I), o ONS controla ativamente a geracao -- a usina deve seguir o despacho programado.

**Pos-processamento**: Os dados publicados no portal de Dados Abertos do ONS passam por validacao de consistencia (deteccao de falhas de medicao, lacunas). Nao ha evidencia de suavizacao ou interpolacao sistematica nos dados de FC horario. Falhas de medicao sao tratadas conforme procedimentos do Submodulo 12.2 dos Procedimentos de Rede.

**Fontes**:
- [ONS -- Cartilha do Sistema de Medicao para Faturamento](https://www.ons.org.br/AcervoDigitalDocumentosEPublicacoes/Cartilha_SistemaMedicaoFaturamento.pdf)
- [ONS -- Submodulo 12.2 Instalacao do SMF](https://www.ons.org.br//ProcedimentosDeRede/M%C3%B3dulo%2012/Subm%C3%B3dulo%2012.2/Subm%C3%B3dulo%2012.2%202019.08.pdf)
- [ONS -- Submodulo 10.13 Confirmacao da Capacidade de Geracao](https://www.ons.org.br//ProcedimentosDeRede/M%C3%B3dulo%2010/Subm%C3%B3dulo%2010.13/Subm%C3%B3dulo%2010.13%202019.08.pdf)
- [ONS -- Geracao e Fator de Capacidade Medios Mensais](https://www.ons.org.br/Paginas/resultados-da-operacao/historico-da-operacao/geracao-fator-capacidade-medios-mensais.aspx)
- [ONS -- Dados Abertos FC Eolica e Solar](https://dados.ons.org.br/dataset/groups/fator-capacidade-2)

**Nivel de confianca**: Alto -- O ponto de medicao na fronteira de conexao e documentado nos Procedimentos de Rede do ONS. A resolucao horaria e confirmada pela estrutura dos datasets.

**Lacunas**:
- Nao foi possivel acessar o conteudo integral do Submodulo 12.2 e do Submodulo 10.13 para confirmar detalhes especificos sobre tratamento de falhas de medicao.
- Nao ha confirmacao explicita sobre se o ONS aplica algum fator de correcao de perdas alem do ponto de medicao.

---

### Q3 -- Como Funciona o Mecanismo de COFF no ONS?

**Resposta**: O COFF e uma ordem do ONS para reduzir ou interromper a geracao de uma usina, motivada por restricoes externas a instalacao. O mecanismo foi regulamentado para usinas solares pela Resolucao Normativa ANEEL 1.073/2023.

**Quando e por que o ONS emite COFF**:
- **Congestionamento de transmissao**: Linhas de transmissao atingem limite de carregamento termico ou de estabilidade, especialmente no Nordeste onde a expansao de renovaveis ultrapassou a capacidade de escoamento. Cerca de 65% dos cortes estao relacionados a problemas na infraestrutura de transmissao (subdimensionamento, atrasos em obras, manutencao).
- **Excesso de geracao vs. demanda local**: Alta geracao renovavel combinada com baixa demanda (fins de semana, feriados, periodo diurno) gera excedente que nao pode ser escoado.
- **Requisitos de confiabilidade eletrica**: Apos o blackout de agosto de 2023, o ONS adotou criterios mais conservadores de operacao, intensificando cortes preventivos para manter estabilidade dinamica (controle de tensao, frequencia, inercia do sistema).

**Classificacao dos eventos (REN 1.073/2023)**:
- **Tipo I -- Indisponibilidade externa**: Restricao causada por falha ou limitacao fora da usina (ex.: falha de linha de transmissao). Sujeita a ressarcimento via ESS (Encargos de Servicos do Sistema).
- **Tipo II -- Confiabilidade eletrica**: Corte para manter requisitos de estabilidade do SIN.
- **Tipo III -- Razao energetica**: Impossibilidade de alocacao da geracao na carga. Apenas o Tipo I (indisponibilidade externa, a partir de abril/2024) gera direito a compensacao financeira.

**Quanto cortar**: O ONS especifica o montante de reducao em MW. A usina pode ser parcialmente limitada (ex.: de 40 MW para 20 MW) ou totalmente desligada, dependendo da severidade da restricao.

**Prioridade entre usinas**: O ONS aplica criterios de despacho centralizado. Nao ha publicacao detalhada de um ranking de prioridade explicito, mas usinas mais proximas ao ponto de congestionamento tendem a ser cortadas primeiro. Para restricoes de transmissao, todas as usinas conectadas ao trecho sobrecarregado podem ser afetadas simultaneamente.

**Antecedencia**: Pode variar de horas (na programacao diaria) a minutos (em tempo real, para contingencias). Restricoes previsiveis (ex.: manutencao de linha) sao programadas com antecedencia; restricoes por excesso de geracao podem ser comandadas em tempo real.

**Concentracao horaria**: Os cortes solares concentram-se entre 09h e 16h, coincidindo com o pico de geracao fotovoltaica. Nesse intervalo, os cortes podem atingir 40 a 50 GW nos cenarios mais criticos, especialmente em fins de semana e feriados quando a carga supervisionada atinge seus minimos diurnos. O nivel de corte pode chegar a 73% da geracao no horario de pico solar.

**Fontes**:
- [ANEEL -- REN 1.073/2023](https://www2.aneel.gov.br/cedoc/ren20231073.pdf)
- [TAGD Law -- ANEEL estabelece regras para COFF fotovoltaico](https://tagdlaw.com.br/aneel-estabelece-regras-para-constrained-off-de-usinas-fotovoltaicas/)
- [Cortez Pimentel -- ANEEL aprova regulamentacao COFF fotovoltaica](https://cortezpimentel.adv.br/aneel-aprova-regulamentacao-de-constrained-off-de-usinas-fotovoltaicas/)
- [Canal Solar -- ANEEL aprova regras para ressarcir geradores solares](https://canalsolar.com.br/aneel-aprova-regras-para-ressarcir-geradores-solares-por-restricoes-operativas/)
- [ONS -- FAQ Curtailment](https://www.ons.org.br/Paginas/faq_curtailment.aspx)
- [PV Magazine -- Corte fotovoltaico pode chegar a 27,7% em 2030](https://www.pv-magazine-brasil.com/2025/12/17/corte-de-geracao-fotovoltaica-pode-chegar-a-277-em-2030/)

**Nivel de confianca**: Alto -- O mecanismo regulatorio esta bem documentado pela ANEEL (REN 1.073/2023). Os dados quantitativos sobre concentracao horaria e percentuais de corte sao consistentes entre multiplas fontes.

**Lacunas**:
- O criterio exato de prioridade entre usinas (ordem de corte) nao esta publicamente detalhado; o ONS define caso a caso conforme estudo eletrico da regiao.
- Nao foi encontrada informacao especifica sobre a frequencia de COFF para Belmonte individualmente.

---

### Q4 -- Se o BESS Absorver Energia Curtailed, Como Isso Aparece na Medicao?

**Resposta**: O BESS co-localizado pode absorver energia que seria cortada, desde que a injecao liquida no ponto de conexao respeite o limite imposto pelo ONS. Do ponto de vista da medicao, a usina cumpre a ordem de COFF (injeta apenas o MW autorizado), e o excedente carrega a bateria internamente. A regulacao ainda esta em construcao, mas a logica operacional e tecnicamente viavel.

**Operacao tecnica**: Se a usina gera 40 MW, o ONS ordena limite de 20 MW na injecao, e o BESS absorve 20 MW internamente. No ponto de medicao (fronteira da usina), o SMF registra apenas 20 MW injetados na rede -- a ordem de COFF e atendida. Os 20 MW que carregam o BESS circulam internamente a usina, antes do ponto de medicao.

**Custo da energia curtailed para o BESS**: A energia que seria desperdicada por COFF tem custo marginal zero para o gerador -- seria perdida de qualquer forma. O BESS carregando com essa energia nao tem custo de oportunidade associado a geracao (a usina nao poderia ter vendido essa energia). Contudo, existem custos reais de desgaste da bateria (degradacao por ciclos adicionais) e perdas de eficiencia (round-trip efficiency ~85-90%).

**Situacao regulatoria**: A regulacao de armazenamento de energia no Brasil esta em fase de consolidacao. A Consulta Publica ANEEL 39/2023 (segundo ciclo) aborda especificamente o tratamento regulatorio do armazenamento behind-the-meter e o uso de BESS para mitigacao de curtailment. A Lei 15.269/2025 inseriu o armazenamento no escopo da ANEEL e estabeleceu condicoes para remuneracao de servicos de BESS. Um ponto em aberto e a tarifacao durante o carregamento: o diretor Fernando Mosna da ANEEL votou para que sistemas autonomos de armazenamento paguem tarifas de geracao apenas na injecao (nao no carregamento), mas ha preocupacao de que a isencao tarifaria no carregamento represente subsidio cruzado para outros consumidores.

**Valor adicional para o BESS**: O curtailment cria um segundo pilar de receita alem da arbitragem de preco:
- **Arbitragem pura**: BESS carrega quando PLD e baixo, descarrega quando PLD e alto. Custo de carga = PLD_baixo.
- **Recuperacao de curtailment**: BESS carrega com energia que seria desperdicada (custo efetivo zero de energia). Se descarrega no pico noturno, a margem e maximizada.
- O valor combinado depende da sobreposicao temporal: curtailment ocorre 09h-16h (PLD tipicamente baixo), e o BESS descarregaria 18h-21h (PLD alto). A margem e PLD_pico - 0 (menos perdas e degradacao), vs. PLD_pico - PLD_vale na arbitragem pura.

**Fontes**:
- [ABSOLAR -- Armazenamento e a solucao para o curtailment](https://www.absolar.org.br/home/armazenamento-e-a-solucao-para-o-curtailment/)
- [Canal Solar -- Regulacao do armazenamento de energia no Brasil](https://canalsolar.com.br/regulacao-do-armazenamento-energia-brasil/)
- [Cenario Energia -- BESS no Brasil: tema estrategico para projetos solares](https://cenarioenergia.com.br/2026/02/23/bess-no-brasil-por-que-armazenamento-virou-tema-estrategico-para-projetos-solares/)
- [ANEEL -- AIR Consulta Publica 39/2023](https://www2.aneel.gov.br/cedoc/air2023001sgm.pdf)
- [Canal Solar -- Regulacao de armazenamento permanece sem definicao](https://canalsolar.com.br/sistemas-armazenamento-permanece-sem-definicao-aneel/)

**Nivel de confianca**: Medio -- A logica operacional (BESS absorve excedente internamente) e tecnicamente solida e amplamente discutida no setor. A regulacao, porem, ainda nao foi finalizada pela ANEEL, o que introduz incerteza sobre o tratamento tarifario e contabil da energia armazenada durante COFF.

**Lacunas**:
- A ANEEL ainda nao publicou regulamentacao definitiva sobre tarifacao de BESS durante carregamento com energia curtailed.
- Nao ha precedente regulatorio claro no Brasil de usina solar + BESS co-localizado operando durante COFF. Os projetos de BESS autorizados (ex.: Statkraft na Bahia) estao em fase inicial.
- Nao esta claro se a CCEE contabilizaria a energia curtailed armazenada como "geracao nao fornecida" (para fins de ressarcimento via ESS) ou como "geracao consumida internamente".

**Questao derivada**: Se o BESS absorve energia durante COFF, o gerador perde o direito ao ressarcimento por constrained-off (REN 1.073/2023) sobre aquele volume? Existe trade-off entre receber o ressarcimento e usar a energia para arbitragem?

---

### Q5 -- Correlacao Sazonal entre FC e PLD

**Resposta**: A correlacao sazonal e mais complexa do que a intradiaria e nao e necessariamente negativa o ano todo. O padrao depende da interacao entre hidrologia (reservatorios), demanda e geracao renovavel.

**Padrao sazonal do PLD**: O PLD brasileiro e dominado pela hidrologia. O padrao classico e: PLD mais baixo no periodo umido (novembro-abril, reservatorios cheios) e PLD mais alto no periodo seco (maio-outubro, reservatorios esvaziando). Contudo, a expansao massiva de renovaveis no Nordeste tem distorcido esse padrao. Em periodos recentes, o PLD nao caiu no periodo umido como esperado, devido a combinacao de demanda elevada e restricoes de transmissao.

**Padrao sazonal do FC solar no Nordeste**: A irradiancia solar no Nordeste semi-arido e relativamente estavel ao longo do ano (variacao de ~10% entre maximo e minimo mensal). Porem, o FC verificado de Belmonte varia muito mais (~57% entre agosto e novembro, conforme HANDOFF), o que sugere que o curtailment amplifica a sazonalidade aparente do FC.

**Analise da correlacao**:
- **Periodo umido (nov-abr)**: Alta irradiancia + reservatorios cheios = FC potencial alto + PLD tendencialmente baixo. Correlacao potencialmente negativa.
- **Periodo seco (mai-out)**: Irradiancia ligeiramente menor + reservatorios baixos = FC potencial moderado + PLD tendencialmente alto. Correlacao potencialmente positiva -- mas o curtailment intenso nesse periodo (pico em agosto) deprime o FC verificado, o que pode inverter o sinal.
- **Transicao seca (set-out)**: Reservatorios no minimo, PLD volatil, geracao solar razoavel antes do pico de curtailment. Conforme indicado no HANDOFF, este e o periodo de maiores spreads observados na Sprint 2.

**Efeito duck curve**: No nivel intradiario, o PLD horario tende a cair entre 10h-15h (excesso de geracao solar) e subir entre 18h-21h (rampa de demanda + queda solar). A correlacao negativa intradiaria esta bem documentada e e o fundamento principal da arbitragem do BESS.

**Implicacao para o BESS**: Se a correlacao sazonal for negativa (FC alto quando PLD baixo), o valor anual do BESS e parcialmente atenuado -- a usina gera mais quando os spreads sao menores. Se for nula ou positiva, o valor do BESS se mantem robusto ao longo do ano. A analise definitiva requer calculo com os dados da Sprint 1 (series horarias FC x PLD).

**Fontes**:
- [Canal Solar -- PLD nao caiu no periodo umido](https://canalsolar.com.br/pld-periodo-umido-mercado-livre/)
- [Clarke Energia -- Historico e tendencias do PLD Horario](https://clarke.com.br/post/historico-e-tendencias-do-pld-horario/)
- [Brasil Energia -- Precificacao horaria e geracao hibrida](https://brasilenergia.com.br/energia/precificacao-horaria-e-a-geracao-eletrica-hibrida)
- [Ecom Energia -- Influencia da meteorologia no preco da energia](https://ecomenergia.com.br/blog/influencia-da-meteorologia-na-formacao-de-preco-da-energia-eletrica-no-mercado-livre)
- [Comerc -- PLD do Nordeste](https://www.comerc.com.br/panorama/pld-do-nordeste)

**Nivel de confianca**: Medio -- O padrao sazonal classico do PLD (seco/umido) e bem estabelecido. A interacao com FC solar e curtailment, porem, nao tem analise publicada especifica para Belmonte. A resposta definitiva depende de analise quantitativa com os dados do projeto.

**Lacunas**:
- Nao foram encontrados estudos publicados com calculo explicito de correlacao sazonal FC solar x PLD no Nordeste.
- O efeito do curtailment crescente (2024-2026) sobre a correlacao sazonal e incerto -- o curtailment pode estar mudando o padrao historico.

---

### Q6 -- Impacto Quantitativo do Curtailment no Valor do BESS

**Resposta**: O curtailment solar no Nordeste representa entre 13% e 36% da geracao potencial (media anual ~13% em 2024, picos mensais acima de 36%), com tendencia de crescimento para 23,5% em 2026. Se o BESS recuperasse essa energia, o valor adicional seria substancial, especialmente porque o curtailment coincide com horarios de PLD baixo (09h-16h), criando a oportunidade de arbitragem maxima (carga a custo zero, descarga no pico).

**Dados quantitativos de referencia**:
- Curtailment solar no Nordeste em 2024: media ~13%, pico em agosto de 37,9%.
- Projecao 2026: 23,5% medio anual; projecao 2029: 27,7%.
- Prejuizo financeiro acumulado desde outubro/2021: R$ 6 bilhoes (solar + eolica).
- Prejuizo solar em 2024: R$ 673 milhoes.
- Curtailment atingiu 20% do potencial de geracao agregado, com perdas de R$ 6,5 bilhoes (relatorio XP, janeiro 2026).

**Exercicio de ordem de grandeza para Belmonte**:
- Capacidade instalada do Conjunto Belmonte: parte do complexo de 810 MWp (com Brigida e Bom Nome).
- Se o FC medio verificado esta ~20% (tipico para solar no Nordeste) e o curtailment representa 13-20% do potencial, o FC potencial estaria entre 23-25%.
- A energia curtailed seria proporcional: se Belmonte gera ~2.000 MWh/dia em media (estimativa), 13-20% de curtailment representam 260-400 MWh/dia nao gerados.
- Com BESS de capacidade limitada (ex.: 4h de duracao), a captura depende da potencia do BESS e da sobreposicao temporal com os eventos de COFF.

**Quando o curtailment ocorre -- implicacao para o valor**:
- Curtailment concentrado entre 09h-16h, exatamente o periodo de PLD mais baixo (duck curve). Energia recuperada vendida imediatamente teria valor limitado.
- Se armazenada e vendida entre 18h-21h (PLD pico), a margem e maximizada: receita = PLD_pico * MWh_recuperado, com custo de energia zero (apenas degradacao + perdas round-trip).
- O cenario otimista (HANDOFF): BESS carrega com curtailment (custo zero) e descarrega no pico. Margem = PLD_pico - custos operacionais do BESS.

**Viabilidade economica do BESS para mitigar curtailment**:
- Custo de baterias de litio-ion: ~US$ 108/kWh em 2025 (reducao de 93% desde 2010).
- Arbitragem bem ajustada pode aumentar a TIR em ate 6 pontos percentuais, segundo analises do setor.
- Porem, sem mercado de capacidade, a bateria nao e viavel apenas para reduzir curtailment -- depende de receitas empilhadas (arbitragem + curtailment + servicos ancilares).
- O Leilao de Reserva de Capacidade e apontado como instrumento-chave para fechar o business case.

**Fontes**:
- [XP Investimentos -- Curtailment atinge 20% com perdas de R$ 6,5 bi](https://conteudos.xpi.com.br/acoes/relatorios/curtailment-atinge-20-do-potencial-de-geracao-com-perdas-de-r-65-bi-veja-o-radar-energia-xp-janeiro/)
- [MegaWhat -- Sem mercado de capacidade, bateria nao e viavel para curtailment](https://megawhat.energy/noticias/sem-mercado-de-capacidade-bateria-nao-e-viavel-para-reduzir-curtailment)
- [Eixos -- Curtailment e baterias: o casamento perfeito?](https://eixos.com.br/energia-eletrica/curtailment-e-baterias-o-casamento-perfeito/)
- [Portal Solar -- Cortes somaram 400 mil horas em 2024](https://www.portalsolar.com.br/noticias/operacao-e-expansao/oem/cortes-na-geracao-solar-e-eolica-somaram-400-mil-horas-em-2024)
- [Petronoticias -- Cortes em 2024 impactaram mais o Nordeste com R$ 1,6 bi](https://petronoticias.com.br/os-cortes-na-geracao-solar-e-eolica-em-2024-impactaram-mais-as-usinas-do-nordeste-com-prejuizo-de-r-16-bilhao/)
- [Moodys -- Research Curtailment (out/2024)](https://moodyslocal.com.br/wp-content/uploads/2024/10/Research-Curtailment-30.10.2024.pdf)
- [ePowerBay -- Curtailment fev/2026](https://www.epowerbay.com/single-post/curtailment-de-geracao-eolica-e-solar-no-brasil-analise-de-fevereiro-de-2026)

**Nivel de confianca**: Medio -- Os percentuais de curtailment agregados sao robustos e provenientes de multiplas fontes. O exercicio de ordem de grandeza para Belmonte e estimativo, pois depende dos dados especificos de COFF da usina. A afirmacao de que a viabilidade do BESS requer revenue stacking (nao apenas curtailment) e consenso no setor.

**Lacunas**:
- Nao ha dados publicados de curtailment especifico do Conjunto Belmonte (MW cortados, horas afetadas).
- A capacidade instalada exata do Conjunto Belmonte isolado (dentro do complexo de 810 MWp) nao foi confirmada nesta pesquisa.
- O impacto do ressarcimento via ESS (REN 1.073/2023) no calculo de valor do BESS nao esta claro: se o gerador ja recebe compensacao pelo COFF, o incentivo para instalar BESS diminui.

**Correcao ao HANDOFF**: O HANDOFF cita "curtailment solar no Nordeste atingiu ~21% da geracao potencial no 1o semestre de 2025, com pico de 36% em agosto". Os dados desta pesquisa indicam que o pico de 37,9% ocorreu em agosto de **2024** (nao 2025). Em 2025, o curtailment cresceu 230% nos primeiros oito meses comparado a 2024, com picos ainda maiores (36% em agosto de 2025 e possivelmente acima). Verificar a data exata nas fontes originais.

---

## Sintese para o Projeto

1. **O FC verificado de Belmonte embute curtailment** -- confirmado. Os dados de COFF por usina no ONS Dados Abertos permitem, em principio, quantificar a fracao de curtailment especifica de Belmonte.

2. **A extensao de curtailment e relevante**: 13-20% medio anual, com picos acima de 35%. Tendencia de crescimento ate pelo menos 2029.

3. **O BESS tem valor adicional via curtailment**: A coincidencia temporal entre curtailment (09h-16h) e PLD baixo cria uma oportunidade natural -- carregar a custo zero e descarregar no pico noturno. Esse segundo pilar de receita pode ser significativo, mas sua quantificacao precisa requer os dados de COFF de Belmonte.

4. **Regulacao ainda em construcao**: O tratamento tarifario do BESS carregando com energia curtailed nao esta finalizado. Para fins do projeto academico, a premissa de custo zero de energia durante COFF e razoavel, mas deve ser explicitamente declarada como hipotese.

5. **Proximo passo recomendado**: Baixar os datasets de COFF fotovoltaica do ONS Dados Abertos e filtrar para o Conjunto Belmonte, cruzando com os dados de FC e PLD ja disponibilizados na Sprint 1. Isso permitira quantificar o curtailment real da usina e estimar o valor incremental do BESS.

---

## Achados da Auditoria Academica (2026-04-21)

Complementos derivados de revisao sistematica da literatura 2020-2026 e do novo marco regulatorio brasileiro.

### A1 -- Desagregacao de curtailment por razao de restricao (lacuna *blocker* pos-Lei 15.269/2025)

A Lei 15.269/2025 (sancionada em 24 de novembro de 2025) alterou o regime de ressarcimento por curtailment. Cortes por indisponibilidade externa, que ja geravam ressarcimento sob ANEEL (2022), continuam com direito. Cortes por **razao de confiabilidade**, que antes nao geravam, passam agora a gerar direito a ressarcimento. Cortes por **razao energetica** permanecem sem direito a ressarcimento.

A projecao do ONS (INSTITUTO ACENDE BRASIL, 2025) e que 96% dos cortes em 2029 serao por razao energetica, confirmando que a grande massa de curtailment continuara sendo assumida pelos geradores sem compensacao, preservando a tese economica do BESS como instrumento de recuperacao de energia perdida. Para os aproximadamente 4% restantes (confiabilidade e externa), a energia recuperada via BESS pode competir com ressarcimento, introduzindo dupla contagem de receita.

**Recomendacao estrutural**: desagregar curtailment por razao no modelo de receita, aplicando custo marginal zero apenas a energia curtailada por razao energetica, e computando ressarcimento para as outras categorias como receita alternativa nao capturada pelo BESS. O campo `cod_razaorestricao` no dataset COFF permite a classificacao.

Prioridade da auditoria: 2 (apenas abaixo da calibracao de bloco do bootstrap). Esforco: 5-8 celulas (classificacao + adaptacao do modelo de receita + recalibracao das metricas). Aplicavel retroativamente a Sprint 2 e centralmente a Sprints 3 e 4.

**Referencias**: BRASIL. Lei n. 15.269, de 24 de novembro de 2025; ANEEL. Resolucao Normativa n. 1.030, de 26 de julho de 2022; INSTITUTO ACENDE BRASIL. Cortes de geracao: o novo (e preocupante) normal. 2025.

### A2 -- Magnitude do curtailment brasileiro supera benchmarks internacionais

Os numeros brasileiros sao substancialmente mais agudos que os referenciais do NEM australiano (curtailment medio de 4,5% em solar utility-scale em 2024). Canal Solar (2025) documenta 1,2 TWh de energia renovavel perdida entre setembro de 2023 e junho de 2024, com Nordeste concentrando 75% das horas cortadas. Instituto Acende Brasil (2025) calcula 18 TWh perdidos em 12 meses (agosto de 2024 a julho de 2025), aproximadamente 11% do potencial de geracao renovavel.

Relevancia academica: o Nordeste brasileiro opera hoje em patamar de curtailment que, no NEM, seria restrito a poucas usinas extremas. Isso valida a tese de que o valor do BESS por mitigacao de curtailment e estruturalmente maior no Brasil do que no benchmark internacional, reforcando a relevancia da extensao prioritaria do projeto (curtailment especifico de Belmonte).

**Referencia**: EKISTICA; ARENA; CEFC. *Generator Operations Series Report 6: Unlocking Curtailed Solar Energy on the NEM Through Storage*. CEFC, nov. 2022.

### A3 -- Dependencia conjunta PLD x FC na Sprint 4 e impacto sobre curtailment

Tratar PLD e FC como independentes sobrestima o valor do BESS porque ignora a correlacao negativa intradia entre geracao solar e PLD (sol reduz preco via merit order). O curtailment e exatamente o mecanismo que materializa essa correlacao: FC potencial alto + transmissao saturada -> curtailment + PLD no piso. Modelos ingenuos que amostram PLD e FC independentemente implicitamente geram cenarios em que o BESS carrega a preco baixo em horas de FC alto *sem* que exista curtailment, o que nao reflete a realidade operacional do Nordeste.

A extensao prioritaria do projeto (curtailment desagregado) nao resolve esse problema automaticamente: e necessario, na Sprint 4, usar geracao de cenarios conjuntos (via copula ou reamostragem em blocos de dias) para preservar a dependencia empirica entre as tres variaveis (PLD, FC, curtailment).
