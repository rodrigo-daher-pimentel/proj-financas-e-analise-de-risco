# Pesquisa -- PLD (Preco de Liquidacao das Diferencas)

Pesquisa realizada em 08/04/2026 para fundamentar o bloco "PLD" do projeto BESS + UFV Belmonte. Complementa o bloco "Mecanica do Mercado" (que cobre a cadeia de modelos, pisos/tetos e drivers de volatilidade) com profundidade historica, operacional e regulatoria do PLD.

---

## Q1 -- Origem e Evolucao Historica do PLD

**Resposta**:

O PLD nao surgiu de uma unica norma. E produto de uma reforma setorial que se estendeu de 1995 a 2004, com reconfiguracoes apos a crise de 2001.

**Fase 1 -- Setor pre-reforma (ate 1995)**

Antes da reforma, o setor eletrico brasileiro era verticalmente integrado e dominado por estatais (Eletrobras, CHESF, Furnas, distribuidoras estaduais). Nao existia mercado de energia: precos eram tarifas reguladas pelo governo (DNAEE, antecessor da ANEEL), sem relacao com custo marginal. O despacho era centralizado pelo GCOI (Grupo Coordenador para Operacao Interligada), predecessor do ONS. O custo marginal de operacao (CMO) ja era calculado pelo NEWAVE desde os anos 1980, mas servia exclusivamente para otimizacao do despacho hidrotermico, nao para precificacao.

**Fase 2 -- Reforma liberal e criacao do MAE (1995-2001)**

O governo FHC lancou um programa de privatizacao e reestruturacao cujo desenho tecnico foi conduzido pela consultoria Coopers & Lybrand (projeto RE-SEB). O objetivo: desverticalizar geracao, transmissao, distribuicao e comercializacao; introduzir competicao na geracao e comercializacao; manter transmissao e distribuicao como monopolios regulados.

A cadeia legislativa:
- **Lei 8.987/1995** (Lei de Concessoes) e **Lei 9.074/1995**: bases juridicas para concessoes e consumidor livre.
- **Lei 9.427/1996**: criacao da ANEEL como agencia reguladora.
- **Lei 9.648/1998**: marco da reestruturacao. Criou o Mercado Atacadista de Energia Eletrica (MAE) e o Operador Nacional do Sistema Eletrico (ONS).
- **Decreto 2.655/1998**: regulamentou a Lei 9.648. Definiu o preco-limite do mercado de curto prazo (PMAE) em R$ 150/MWh, corrigido pelo IGP-M.
- **Resolucao ANEEL 18/1999**: homologou o Acordo do Mercado. O MAE comecou a operar formalmente.

O preco spot nasceu como PMAE (Preco do Mercado Atacadista de Energia). A logica: a introducao de competicao na geracao exigia um sinal de preco para o curto prazo. Sem esse preco, nao havia como liquidar diferencas entre energia contratada e efetivamente gerada/consumida.

**Fase 3 -- Crise de 2001 e transicao (2001-2004)**

Em abril de 2001, os reservatorios estavam com cerca de 30% da capacidade apos anos de hidrologia desfavoravel, crescimento da demanda e subinvestimento em geracao. Em 1 de junho, o governo decretou racionamento com meta de 20% de reducao no consumo, que durou ate 1 de marco de 2002. A Medida Provisoria 2.147/2001 criou a Camara de Gestao da Crise de Energia Eletrica (GCE), presidida por Pedro Parente.

Consequencias para o PLD e o modelo setorial:
- A crise expos fragilidades do modelo de 1998: o MAE era fracamente institucionalizado (autorregulado, sem personalidade juridica ate 2002), as regras de mercado eram confusas e nao havia planejamento integrado de expansao.
- A **Lei 10.433/2002** fortaleceu o MAE concedendo-lhe personalidade juridica de direito privado.
- A **Resolucao ANEEL 447/2002** formalizou as regras do PMAE como preco do mercado de curto prazo.

**Fase 4 -- Novo Modelo do Setor Eletrico e nascimento do PLD (2004)**

Apos a eleicao de Lula, a equipe liderada pela Ministra Dilma Rousseff redesenhou o setor. Premissas centrais: seguranca de suprimento como prioridade (em contraste com o foco em competicao de 1998), contratacao obrigatoria de 100% da carga pelas distribuidoras via leiloes regulados, planejamento centralizado de expansao (criacao da EPE).

- **Lei 10.848/2004**: instituiu o Novo Modelo, criou ACR e ACL, determinou liquidacao do mercado de curto prazo pelo PLD.
- **Lei 10.847/2004**: criou a EPE (Empresa de Pesquisa Energetica).
- **Decreto 5.177/2004**: criou a CCEE como substituta do MAE. Todos os agentes do MAE tornaram-se automaticamente agentes da CCEE.
- **Resolucao Normativa ANEEL 109/2004**: instituiu a Convencao de Comercializacao de Energia Eletrica, com estrutura e regras de funcionamento da CCEE.

A nomenclatura "PLD" consolidou-se em 2004, com a transicao MAE -> CCEE. O mecanismo de preco de curto prazo (derivado do CMO com limites regulatorios) existe desde 1998 sob o nome PMAE; o PLD herdou a logica e opera desde entao em arcabouco regulatorio mais robusto.

**Fase 5 -- PLD semanal por patamar (2004-2020)**

De 2004 a 2020, o PLD era calculado semanalmente pelo DECOMP para tres patamares de carga:
- **Pesado**: horas de pico (tipicamente 18h-21h em dias uteis).
- **Medio**: horas intermediarias.
- **Leve**: madrugada e fins de semana.

Tres precos por semana por submercado = 48 PLDs por mes (4 semanas x 4 submercados x 3 patamares). A granularidade era insuficiente para capturar a variabilidade intradia causada pela penetracao crescente de eolica e solar.

**Fase 6 -- Transicao para PLD horario (2019-2021)**

- **Portaria MME 301/2019**: determinou a implementacao do PLD horario via DESSEM.
- **REN ANEEL 843/2019**: estabeleceu criterios para elaboracao do PMO e formacao do CMO e PLD. Art. 19 definiu granularidade horaria.
- **REN ANEEL 858/2019**: criou as figuras do PLDmax Estrutural e PLDmax Horario.
- **Janeiro de 2020**: o ONS adotou o DESSEM para a programacao diaria da operacao. Ao longo de 2020, a CCEE rodou o "PLD sombra" (shadow price) com o DESSEM para validacao paralela, sem efeito na liquidacao.
- **REN ANEEL 910/2020**: consolidou a transicao.
- **1 de janeiro de 2021**: inicio oficial do PLD horario. A CCEE passou a usar o DESSEM para calculo do PLD: 24 precos por dia por submercado.
- **REN ANEEL 1.032/2022**: consolidou e revogou as resolucoes anteriores (843, 858, 910), unificando as regras de formacao do PLD.

**Cronologia consolidada**:

| Ano | Marco | Base legal |
|-----|-------|-----------|
| 1995-96 | Reforma liberal: concessoes, consumidor livre, ANEEL | Leis 8.987/95, 9.074/95, 9.427/96 |
| 1998 | Criacao do MAE e ONS. Preco spot nasce como PMAE (teto R$ 150/MWh) | Lei 9.648; Decreto 2.655 |
| 1999 | MAE comeca a operar | Resolucao ANEEL 18/1999 |
| 2001-02 | Crise do racionamento. Expos fragilidade institucional do MAE | MP 2.147/2001 |
| 2002 | MAE ganha personalidade juridica | Lei 10.433; Res. ANEEL 447/2002 |
| 2004 | Novo Modelo. MAE vira CCEE. PMAE vira PLD. Criacao de ACR/ACL, EPE | Leis 10.847, 10.848; Decreto 5.177; RN 109/2004 |
| 2004-20 | PLD semanal por patamar (pesado, medio, leve), calculado pelo DECOMP | Decreto 5.163/2004 |
| 2019 | Aprovacao da transicao para PLD horario | Portaria MME 301/2019; REN 858/2019 |
| 2020 | DESSEM adotado pelo ONS para operacao. PLD sombra pela CCEE | -- |
| 2021 | PLD horario entra em vigor (01/jan). DESSEM para precificacao | REN 843/2019, consolidada na REN 1.032/2022 |

**Fontes**:
- [Lei 9.648/1998 -- Camara dos Deputados](https://www2.camara.leg.br/legin/fed/lei/1998/lei-9648-27-maio-1998-366346-norma-pl.html) -- acessado em 08/04/2026
- [Decreto 2.655/1998 -- Planalto](https://www.planalto.gov.br/ccivil_03/decreto/d2655.htm) -- acessado em 08/04/2026
- [Lei 10.848/2004 -- Planalto](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2004/lei/l10.848.htm) -- acessado em 08/04/2026
- [Decreto 5.177/2004 -- Planalto](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2004/decreto/d5177.htm) -- acessado em 08/04/2026
- [REN ANEEL 1.032/2022](https://www2.aneel.gov.br/cedoc/ren20221032.pdf) -- acessado em 08/04/2026
- [Breve Historia do Setor Eletrico -- CIT Energia](https://www.citenergia.org/breve-hist%C3%B3ria) -- acessado em 08/04/2026
- [Crise do Apagao -- Wikipedia](https://pt.wikipedia.org/wiki/Crise_do_apag%C3%A3o) -- acessado em 08/04/2026
- [O Processo de Reformas do SEB -- BNDES](https://web.bndes.gov.br/bib/jspui/bitstream/1408/11556/1/RB%2012%20O%20Processo%20de%20Reformas%20do%20Setor%20El%C3%A9trico%20Brasileiro_P_BD.pdf) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- legislacao federal e resolucoes ANEEL consultadas diretamente.

---

## Q2 -- Calculo do PLD: o DESSEM e a Transformacao CMO -> PLD

**Resposta**:

O PLD e derivado do CMO (Custo Marginal de Operacao) produzido pelo DESSEM, com aplicacao de limites regulatorios. O processo envolve duas etapas: (1) o DESSEM resolve o despacho otimo e gera o CMO semi-horario; (2) a CCEE transforma o CMO em PLD aplicando pisos, tetos e ajustes.

### O que o DESSEM resolve

O DESSEM e um problema de otimizacao de despacho hidrotermico-eolico-solar de curtissimo prazo, formulado como Programacao Linear Inteira Mista (PLIM). A funcao objetivo minimiza o custo total de operacao: custos variaveis de termicas (CVU x geracao) + custo futuro dado pela FCF do DECOMP.

O modelo determina, para cada meia hora: a geracao de cada usina (termica, hidreletrica, eolica, solar), os fluxos de potencia nas linhas de transmissao (representacao DC linearizada) e o corte de geracao renovavel (constrained-off) quando a rede nao comporta. O unit commitment termico decide quais unidades ligar/desligar, respeitando custos de partida, tempos minimos ligado/desligado e trajetorias de rampa.

### Inputs do DESSEM

| Input | Descricao | Fonte |
|-------|-----------|-------|
| Previsao de carga | Carga por barra/area em base semi-horaria (PrevCargaDESSEM) | ONS |
| Previsao de afluencias | Vazoes naturais previstas (PREVIVAZH) | ONS |
| Previsao de geracao eolica | Cenarios de producao por parque (VENTOS) | ONS (modelos meteorologicos) |
| Previsao de geracao solar | Irradiancia, temperatura, nebulosidade | ONS (modelos meteorologicos) |
| Funcao de Custo Futuro | FCF semanal do DECOMP, que embute a FCF mensal do NEWAVE | DECOMP |
| Dados de rede | Topologia de transmissao, limites de fluxo, restricoes de seguranca | ONS |
| Dados de termicas | CVU, Pmin/Pmax, custos de partida/parada, rampas, tempos minimos | ONS/CCEE |
| Dados de hidreletricas | Funcao de producao, volumes min/max, defluencia minima, tempo de viagem da agua | ONS |
| Limites de intercambio | Capacidade de transferencia entre submercados | ONS |

### Como o CMO e gerado

O CMO semi-horario e a variavel dual (multiplicador de Lagrange / preco-sombra) da restricao de balanco energetico em cada submercado: o custo marginal para suprir 1 MWh adicional de demanda naquele submercado, naquela meia hora.

O DESSEM calcula dois CMOs:
- **CMO completo**: com todas as restricoes de rede intra-submercado.
- **CMO_SR_EA** (Custo Marginal de Operacao Sem Restricao Ex-Ante): exclui restricoes internas ao submercado.

O PLD e derivado do CMO_SR_EA. A premissa regulatoria: o PLD reflete o custo marginal sem gargalos internos ao submercado, porque as restricoes internas geram custos que sao socializados via ESS (Encargos de Servicos do Sistema).

### Transformacao CMO -> PLD

Para cada hora h, o PLD e a media dos dois CMO_SR_EA semi-horarios daquela hora, limitado pelos pisos e tetos:

```
PLD_h = max(PLDmin, min(media(CMO_SR_EA_h1, CMO_SR_EA_h2), PLDmax_horario))
```

Adicionalmente, existe uma regra de ajuste diario: se a media dos 24 PLDs horarios do dia exceder o PLDmax Estrutural, a CCEE aplica um fator de reducao uniforme e proporcional a todos os 24 valores, preservando o perfil intradiario, ate que a media iguale o teto estrutural (respeitando o piso).

### Papeis do ONS vs. CCEE

A separacao e estabelecida por lei. E expressamente vedado ao ONS exercer atividade comercial.

- **ONS**: coordena e controla a operacao do SIN. Elabora o PMO (Programa Mensal da Operacao). Executa o DESSEM para programacao diaria da operacao (despacho fisico). Prepara os dados de entrada (deck). Divulga o CMO.
- **CCEE**: administra contratos de compra e venda. Executa o DESSEM para formacao do PLD. Aplica os limites regulatorios ao CMO. Publica o PLD horario diariamente (D-1). Realiza contabilizacao e liquidacao financeira do MCP. Disponibiliza os decks de precos em seu portal.

### O deck de precos

O "deck de precos" e o conjunto de arquivos de entrada e saida dos modelos NEWAVE, DECOMP e DESSEM. Inclui dados de usinas, previsoes de carga, afluencias, CVUs, topologia de rede, restricoes, FCFs e parametros de otimizacao. Os decks sao publicos: qualquer agente pode baixa-los no portal da CCEE (Home > Precos > Deck de Precos) e reprocessar os modelos localmente. O deck do DECOMP e atualizado semanalmente no PMO e suas revisoes (RV1, RV2, etc.); o deck do DESSEM e atualizado diariamente.

**Fontes**:
- [CEPEL -- DESSEM (Saiba Mais)](https://www.cepel.br/linhas-de-pesquisa/dessem-saibamais/) -- acessado em 08/04/2026
- [CEPEL -- DESSEM Manual de Metodologia (Abril/2021)](https://www.cepel.br/wp-content/uploads/2022/05/DESSEM_ManualMetodologia-Abril-2021.pdf) -- acessado em 08/04/2026
- [CEPEL Libs -- Acoplamento DECOMP/DESSEM](https://see.cepel.br/manual/libs/latest/acoplamento_modelos/acoplamento_decomp_dessem.html) -- acessado em 08/04/2026
- [ANEEL -- Regras de Comercializacao PLD (Versao 2023.3.0)](https://www2.aneel.gov.br/cedoc/aren20221051_2_1.pdf) -- acessado em 08/04/2026
- [BBCE -- O que e Custo Marginal da Operacao](https://www.bbce.com.br/o-que-e-custo-marginal-da-operacao/) -- acessado em 08/04/2026
- [ONS -- Programacao da Operacao (PMO)](https://www.ons.org.br/paginas/energia-no-futuro/programacao-da-operacao) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- manuais tecnicos do CEPEL e regras de comercializacao da ANEEL.

---

## Q3 -- Publicacao do PLD: Cronograma D-1 e Canais de Acesso

**Resposta**:

### O PLD e publicado D-1 (dia anterior ao de vigencia)

O processo diario:
1. O ONS executa o DESSEM no dia D-1, com previsoes de carga, disponibilidade hidrica, ventos, irradiacao solar, niveis de reservatorio e restricoes de transmissao.
2. A CCEE utiliza os resultados do DESSEM para calcular o PLD das 24 horas do dia D.
3. O PLD e publicado no dia D-1, tipicamente entre 17h e 19h.

Evidencias concretas de comunicados oficiais da CCEE:
- PLD para 21/01/2026: publicado em 20/01 as 17h04 (atualizado as 17h08).
- PLD para 16/05/2025: publicado em 15/05 as 18h28 (atualizado as 18h32).

Prazo limite regulatorio: o Programa Diario de Operacao (PDO) deve ser publicado ate 21h (ou 23h quando o DESSEM e publicado apos 14h).

### O PLD e ex-ante e definitivo

O PLD e calculado com base em previsoes, nao no despacho efetivamente realizado. O despacho real pode divergir do programado por contingencias, variacoes de carga ou erros de previsao. O PLD publicado D-1 nao e revisado ex-post. Desvios entre programacao e operacao real geram custos socializados via ESS (Encargos de Servicos do Sistema), nao via recalculo do PLD.

A regra de anterioridade (REN ANEEL 843/2019, Art. 5, par. 1; Resolucao CNPE 7/2016) exige que alteracoes nos dados de entrada que afetem o PLD sejam comunicadas aos agentes com antecedencia minima de 30 dias. O Despacho ANEEL 3.622/2020 reafirmou que a previsibilidade de precos tem prioridade sobre precisao matematica.

### Contingencia

Quando o DESSEM falha (algo que ocorre com alguma regularidade -- a CCEE publica comunicados formais a cada ocorrencia), utiliza-se o resultado do ultimo dia publicado na semana operativa com o mesmo perfil de carga.

### Canais de acesso ao PLD

| Canal | Acesso | Conteudo |
|-------|--------|----------|
| Portal CCEE (autenticado) | Agentes cadastrados | PLD horario apos publicacao diaria |
| Dados Abertos CCEE | Publico | PLD Horario, Diario, Semanal, Mensal. CSV por ano. API para automacao. Historico desde 2001 |
| App CCEE | Publico | PLD horario via mobile |
| InfoPLD Diario | Agentes CCEE | Boletim analitico: seg-qui 13h30, sex 17h30. Analise das variaveis que impactam o PLD, estimativas de ESS, projecoes ate 14 meses |
| InfoPLD Mensal | Agentes CCEE | Avaliacao do sinal economico, publicado na 1a quinzena do mes |

URL dos Dados Abertos: `https://dadosabertos.ccee.org.br/dataset/pld_horario`

### Implicacao para o projeto

O PLD das 24 horas do dia seguinte e conhecido na noite anterior, com carater definitivo. Um operador de BESS com acesso ao portal da CCEE conhece os precos horarios antes da meia-noite do dia de vigencia. Essa e a premissa central da Sprint 3: FC e estocastico, mas PLD e conhecido D-1.

Os datasets de PLD horario utilizados no projeto (coletados via CCEE/Dados Abertos) sao identicos aos precos efetivamente utilizados na liquidacao financeira do MCP. Nao existe "PLD realizado" diferente do "PLD programado".

**Fontes**:
- [CCEE -- CO PLD 21/01/2026](https://www.ccee.org.br/en/web/guest/-/co-pld-referente-ao-dia-21-01-2026-publicado-com-base-no-resultado-do-modelo-dessem-de-20-01-2026) -- acessado em 08/04/2026
- [CCEE -- CO PLD 16/05/2025](https://www.ccee.org.br/en/web/guest/-/co-pld-referente-ao-dia-16-05-2025-publicado-com-base-no-resultado-do-modelo-dessem-de-15-05-2025) -- acessado em 08/04/2026
- [Dados Abertos CCEE -- PLD Horario](https://dadosabertos.ccee.org.br/dataset/pld_horario) -- acessado em 08/04/2026
- [CCEE -- Novos relatorios PLD](https://www.ccee.org.br/en/web/guest/-/conheca-os-novos-relatorios-do-pld-disponiveis-no-portal-da-ccee) -- acessado em 08/04/2026
- [CCEE -- InfoPLD Diario](https://www.ccee.org.br/en/web/guest/-/co-novo-boletim-infopld-diario) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- comunicados oficiais da CCEE com timestamps exatos.

---

## Q4 -- Mercado de Curto Prazo (MCP) e Ciclo de Liquidacao

**Resposta**:

### Natureza do MCP

O MCP nao e um mercado de negociacao ativa (nao ha ofertas de compra e venda). E um mecanismo multilateral de ajuste de diferencas operado pela CCEE. Toda energia gerada e consumida no SIN e contabilizada; a diferenca entre contratos registrados e volumes verificados e valorada ao PLD horario.

### Processo de contabilizacao

1. A CCEE coleta dados de medicao via SCDE (Sistema de Coleta de Dados de Energia).
2. Determina a geracao verificada por usina e o consumo medido por ponto de carga.
3. Compara com os contratos registrados pelos agentes.
4. Calcula o balanco energetico de cada agente (recursos - requisitos) por submercado e periodo.
5. Valora as diferencas ao PLD horario vigente.

### Cronograma mensal de liquidacao

Considere MS = mes de suprimento (mes em que a energia foi gerada/consumida) e "du" = dias uteis.

| Etapa | Prazo | Descricao |
|-------|-------|-----------|
| Entrega de energia | MS | Geracao e consumo ao longo do mes |
| Medicao (SCDE) | MS a MS+7du | Coleta e ajuste dos dados de medicao |
| Liberacao de dados | MS+9du | Dados de medicao liberados para contabilizacao |
| Contabilizacao MCP | MS+9du a MS+21du | Balanco energetico, valoracao de diferencas ao PLD, calculo de ESS |
| Calculo de garantia financeira | MS+12du | CCEE divulga memoria de calculo |
| Aporte de garantia financeira | MS+15du | Prazo para deposito (Bradesco, agencia 0895) |
| Divulgacao dos resultados | MS+21du | Agentes conhecem debitos/creditos |
| Debito (liquidacao) | MS+26du | Bradesco debita agentes devedores |
| Credito (liquidacao) | MS+27du | Bradesco credita agentes credores |

A CCEE realiza recontabilizacoes periodicas quando ha ajustes retroativos (correcoes de medicao, alteracoes de classificacao de COFF, decisoes judiciais).

### Exposicao de uma UFV ao MCP

A diferenca entre energia contratada e gerada e liquidada ao PLD:
- Gerou mais que contratou: recebe excedente ao PLD (posicao credora).
- Gerou menos que contratou: compra diferenca ao PLD (posicao devedora).
- Curtailment agrava a exposicao: o ONS corta geracao, a usina gera menos que contratou e compra a diferenca ao PLD vigente.

**Fontes**:
- [CCEE -- Explica MCP](https://www.ccee.org.br/en/web/guest/-/ccee-explica-te-ajuda-a-entender-o-que-e-o-mercado-de-curto-prazo) -- acessado em 08/04/2026
- [CCEE -- Liquidacao Out/2025 (R$ 2,35 bilhoes)](https://www.ccee.org.br/-/ccee-liquida-r-2-35-bilhoes-no-mercado-de-curto-prazo-referente-a-outubro-de-2025) -- acessado em 08/04/2026
- [CCEE -- Submodulo 5.2 Liquidacao MCP](https://www.ccee.org.br/documents/80415/29314541/5.2_-_Liquidacao_MCP_v4.0.pdf/9ee8a2fb-869a-e552-b98c-8a31341dbe7c) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- regras de comercializacao oficiais da CCEE.

---

## Q5 -- ESS (Encargos de Servicos do Sistema) e sua Relacao com o PLD

**Resposta**:

Os ESS cobrem custos que nao estao incluidos no PLD. O PLD e calculado ex-ante com base em modelos de otimizacao; a operacao real diverge da programacao por restricoes fisicas e decisoes de seguranca. A diferenca entre custo real e custo modelado e coberta pelo ESS.

### Componentes do ESS

1. **Restricao de operacao**: diferenca entre o despacho do ONS (que considera restricoes de transmissao internas) e o calculo de preco da CCEE (que ignora restricoes internas ao submercado). Inclui unit commitment, tempos minimos de operacao termica e restricoes de sistema.
2. **Seguranca energetica**: despacho fora da ordem de merito de termicas, aprovado pelo CMSE (Comite de Monitoramento do Setor Eletrico). Componente mais volumoso em crises hidricas.
3. **Servicos ancilares**: compensacao de potencia reativa, reserva de controle de frequencia, controle automatico de geracao.
4. **Importacao**: custos de importacao de energia da Argentina e Uruguai autorizados pelo ONS.
5. **Deslocamento hidraulico**: compensacao a hidreletricas cuja geracao e reduzida pelo despacho de termicas ou importacao. Valorado pela diferenca entre PLD e PLDx (preco de referencia).

### Alocacao e relevancia para o projeto

Os custos de ESS sao calculados mensalmente pela CCEE e rateados proporcionalmente entre todos os consumidores do SIN. Para o modelo de otimizacao do BESS, o ESS nao entra na formulacao do despacho -- a arbitragem opera exclusivamente sobre o PLD horario. O ESS e relevante como contexto regulatorio, nao como variavel de decisao.

**Fontes**:
- [Mercado Livre de Energia -- ESS](https://www.mercadolivredeenergia.com.br/consumidores-livres-e-especiais/encargos-de-servicos-dos-sistemas/) -- acessado em 08/04/2026
- [Ludfor -- Componentes do ESS](https://www.ludfor.com.br/post/quais-sao-os-encargos-de-servicos-do-sistema-e-qual-o-motivo-dos-agentes-pagarem-valores-elevados-nos-ultimos-meses) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- regras de comercializacao da CCEE.

---

## Q6 -- Limites do PLD: Piso, Teto Estrutural e Teto Horario

**Resposta**:

Desde a REN 858/2019 (consolidada na REN 1.032/2022), existem tres limites:

### PLDmin (Piso)

Corresponde ao maior valor entre a TEO (Tarifa de Energia de Otimizacao) de Itaipu e a TEO das hidreletricas em regime de cotas. Racional: o PLD nao deve ficar abaixo do custo regulatorio dessas hidreletricas. Reajuste anual pelo IPCA.

### PLDmax Estrutural

Corresponde ao nivel de protecao ao risco de 95% da funcao densidade de probabilidades da renda inframarginal, obtida do deck de revisao ordinaria de garantia fisica das usinas hidreletricas. Aplica-se como teto da media diaria dos 24 PLDs horarios. Reajuste anual pelo IPCA.

### PLDmax Horario

Calculado como a media ponderada (pela potencia instalada) dos CVUs das usinas termeletricas a oleo diesel disponiveis no deck do PMO de setembro de 2019. Aplica-se a cada hora individualmente. Reajuste anual pelo IPCA.

### Regra de convivencia diaria

Cada PLD horario individual e limitado ao intervalo [PLDmin, PLDmax_horario]. Adicionalmente, se a media dos 24 PLDs do dia exceder o PLDmax_estrutural, a CCEE aplica um fator de reducao uniforme e proporcional a todos os 24 valores, preservando o perfil intradiario, ate que a media iguale o teto estrutural (respeitando o piso).

### Valores por ano (periodo coberto pelo dataset do projeto)

| Ano  | PLDmin (R$/MWh) | PLDmax Estrutural (R$/MWh) | PLDmax Horario (R$/MWh) |
|------|-----------------|---------------------------|------------------------|
| 2023 | 69,04           | 684,73                    | 1.404,77               |
| 2024 | 61,07           | 716,80                    | 1.470,57               |
| 2025 | 58,60           | 751,73                    | 1.542,23               |
| 2026 | 57,31           | 785,27                    | 1.611,04               |

O PLDmin caiu de R$ 69,04 (2023) para R$ 57,31 (2026), refletindo a crescente oferta renovavel que pressiona o piso para baixo. O spread teorico maximo para arbitragem em 2026 e R$ 57,31 a R$ 1.611,04/MWh.

**Fontes**:
- [ANEEL -- Tarifas e PLD para 2024](https://www.gov.br/aneel/pt-br/assuntos/noticias/2023/agencia-define-tarifas-de-energia-de-otimizacao-de-servicos-ancilares-e-pld-para-2024) -- acessado em 08/04/2026
- [ANEEL -- Tarifas e PLD para 2025](https://www.gov.br/aneel/pt-br/assuntos/noticias/2024/aneel-define-tarifas-de-energia-de-otimizacao-de-servicos-ancilares-e-pld-para-2025) -- acessado em 08/04/2026
- [ANEEL -- Tarifas e PLD para 2026](https://www.gov.br/aneel/pt-br/assuntos/noticias/2025/aneel-define-tarifas-de-energia-de-otimizacao-de-servicos-ancilares-e-pld-para-2026) -- acessado em 08/04/2026
- [ANEEL -- Nota Tecnica 195/2024-STR](https://www2.aneel.gov.br/cedoc/ndsp20243625.pdf) -- acessado em 08/04/2026
- [REN ANEEL 858/2019](https://www2.aneel.gov.br/cedoc/ren2019858.html) -- acessado em 08/04/2026
- [REN ANEEL 1.032/2022](https://www2.aneel.gov.br/cedoc/ren20221032.pdf) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- valores confirmados em multiplas fontes oficiais da ANEEL.

---

## Q7 -- PLD na Perspectiva de uma UFV: Informacao Disponivel ao Operador

**Resposta**:

Um operador de UFV + BESS no Nordeste tem acesso ao seguinte conjunto de informacoes antes de tomar decisoes de despacho:

| Informacao | Quando disponivel | Fonte |
|---|---|---|
| PLD horario das 24h do dia seguinte | Noite anterior (D-1), tipicamente 17h-19h | CCEE (portal autenticado ou Dados Abertos) |
| Previsao de irradiacao solar | D-1 e atualizada intradiariamente | Modelos meteorologicos proprios ou contratados |
| Previsao de geracao eolica/solar (ONS) | D-1, no PDO | ONS Dados Abertos |
| Estado de carga do BESS | Tempo real | SCADA/BMS da usina |
| Historico de curtailment | Dados abertos ONS (COFF) | ONS Dados Abertos |
| InfoPLD Diario | Dias uteis, 13h30 (sextas 17h30) | Portal CCEE |
| PMO e revisoes | Semanal | ONS |

### Assimetria de informacao

O PLD e a unica variavel com informacao perfeita D-1. A geracao solar (fator de capacidade) e incerta ate que o dia ocorra: previsoes meteorologicas tem erro significativo para nebulosidade. Essa assimetria e exatamente o que a Sprint 3 modela: PLD conhecido, FC estocastico.

### Modalidade de operacao no ONS

Usinas solares de grande porte (como Conj. Belmonte, 455 MW) sao classificadas nas modalidades Tipo I ou Tipo II (programacao e/ou despacho centralizados). Na pratica, a usina solar gera conforme o recurso disponivel -- nao ha "despacho" no sentido de ligar/desligar como em termica. O curtailment (constrained-off ordenado pelo ONS) e a unica forma de modulacao imposta.

### PLD zero ou negativo

O arcabouco regulatorio brasileiro impoe piso (PLDmin). Precos negativos, como ocorrem em mercados europeus ou nos EUA (ERCOT, CAISO), nao existem no Brasil. No entanto, o PLD atinge o piso com frequencia no Nordeste durante horas de alta geracao solar, porque a oferta renovavel excede a demanda local e a transmissao para outras regioes esta saturada. Essa concentracao no piso e a manifestacao da "duck curve" brasileira e e o que cria o spread intradiario explorado pelo BESS.

**Fontes**:
- [ONS -- Boletim Geracao Solar](https://www.ons.org.br/Paginas/resultados-da-operacao/boletim-geracao-solar.aspx) -- acessado em 08/04/2026
- [ONS -- Submodulo 26.2 (Modalidades de operacao)](https://www.ons.org.br//ProcedimentosDeRede/M%C3%B3dulo%2026/Subm%C3%B3dulo%2026.2/Subm%C3%B3dulo%2026.2_Rev_1.0.pdf) -- acessado em 08/04/2026
- [ONS Dados Abertos](https://dados.ons.org.br/organization/ons) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- fontes oficiais do ONS e CCEE.

---

## Q8 -- Garantia Fisica, Lastro e GSF para Usinas Solares

**Resposta**:

### Garantia Fisica (GF)

A garantia fisica e a quantidade maxima de energia que uma usina pode comercializar, expressa em MW medio. Para solar, e calculada pela EPE com base na producao anual de energia certificada P50 (probabilidade de ocorrencia >= 50% em 20 anos de variabilidade futura). Desconta-se TEIF (taxa equivalente de indisponibilidade forcada), IP (indisponibilidade programada), consumo interno e perdas eletricas ate o ponto de conexao. Base normativa: Portaria MME 101/2016.

A baixa variabilidade interanual do recurso solar faz com que P50 e P90 sejam proximos (diferentemente da eolica, onde a dispersao e maior).

### Lastro de energia

A CCEE verifica mensalmente se os montantes contratados pelos agentes estao lastreados pela garantia fisica (propria ou adquirida via contratos de compra). Penalidades por insuficiencia de lastro incluem multas proporcionais ao volume descoberto e restricoes a participacao no mercado.

### MRE (Mecanismo de Realocacao de Energia)

O MRE e exclusivo de usinas hidreletricas. Usinas solares nao participam. O GSF (Generation Scaling Factor) e o fator de ajuste da garantia fisica das hidreletricas participantes do MRE:

```
GSF = Geracao total MRE / Soma das Garantias Fisicas MRE
```

GSF > 1 indica condicao hidrologica favoravel (energia secundaria excedente); GSF < 1 indica deficit. Para usinas solares, a exposicao ao PLD ocorre por outro canal: quando a geracao verificada fica abaixo da garantia fisica contratada (por falta de irradiacao ou curtailment), o gerador compra energia no MCP ao PLD vigente.

### Impacto do curtailment na garantia fisica

O curtailment reduz a geracao media verificada, o que pode degradar a garantia fisica nas revisoes anuais da EPE. A REN ANEEL 1.030/2022 classifica os cortes em tres tipos: REL (indisponibilidade externa/transmissao), CNF (confiabilidade eletrica) e ENE (razoes energeticas). A classificacao determina a elegibilidade para compensacao via ESS.

**Fontes**:
- [EPE -- Garantia Fisica](https://www.epe.gov.br/pt/areas-de-atuacao/energia-eletrica/garantia-fisica) -- acessado em 08/04/2026
- [EDP -- Lastro de Energia](https://solucoes.edp.com.br/blog/lastro-de-energia/) -- acessado em 08/04/2026
- [Ensaio Energetico -- Curtailment no setor eletrico](https://ensaioenergetico.com.br/curtailment-no-setor-eletrico-brasileiro-desafios-estruturais-e-estrategias-de-mitigacao/) -- acessado em 08/04/2026
- [Comerc -- O que e GSF](https://www.comerc.com.br/panorama/o-que-e-gsf) -- acessado em 08/04/2026

**Nivel de confianca**: Alto -- fontes regulatorias e setoriais.

---

## Q9 -- Alteracoes Regulatorias Recentes (2022-2026)

**Resposta**:

| Ano | Norma / Evento | Descricao |
|-----|----------------|-----------|
| 2022 | REN ANEEL 1.032/2022 | Consolidou REN 843/2019, regulamentando PMO, CMO e PLD. Criou o CT PMO-PLD |
| 2023 | REN ANEEL 1.078/2023 | Alterou a REN 1.032 com aprimoramentos na governanca de formacao de precos |
| 2024 | Resolucao CNPE 01/2024 | Dissolveu a CPAMP. Determinou que a ANEEL instituisse Comite de Governanca Especifico |
| 2024 | REN ANEEL 1.104/2024 | Novas Regras e Procedimentos de Comercializacao |
| 2024 | REN ANEEL 1.109/2024 | Regulamentou ressarcimento de constrained-off para eolicas |
| 2025 | Lei 15.269/2025 | Reforma do setor eletrico (conversao da MP 1.300/2025). Ampliacao do mercado livre, marco legal para armazenamento em baterias, modernizacao da formacao de precos |
| 2025 | Nova versao do DESSEM | Autorizada pela ANEEL em janeiro/2026. Publicacao de versao atualizada |
| 2026 | Consulta Publica MME (02/03/2026) | Proposta de PLD ex-post e dupla contabilizacao (Projeto Meta II, CCEE + PSR + Banco Mundial). Prazo: 45 dias (ate 15/04/2026). Implementacao plena prevista para 30/06/2028 |

### Projeto Meta II -- PLD ex-post (futuro)

O modelo hibrido proposto preve:
- **Contabilizacao ex-ante**: baseada nos compromissos de geracao/consumo declarados antes da operacao.
- **Contabilizacao ex-post**: baseada nas medicoes verificadas apos a operacao.

Permitiria que usinas nao despachadas centralizadamente (eolicas, solares, GD) informem suas proprias previsoes de geracao. A implementacao plena esta prevista para 30/06/2028, com periodo minimo de 6 meses de testes. Relevante como contexto academico, mas nao afeta o dataset historico nem o modelo operacional proposto pelo projeto.

### Lei 15.269/2025 e BESS

A Lei 15.269 reconhece armazenamento em baterias como infraestrutura estrategica do sistema eletrico. Inseriu o armazenamento no escopo regulatorio da ANEEL. Incentivos: reducao a zero do Imposto de Importacao e inclusao no REIDI, com limite anual de renuncia fiscal de R$ 1 bilhao entre 2026 e 2030. A regulamentacao detalhada da ANEEL (regras de remuneracao, acesso e tratamento comercial do BESS) ainda esta pendente.

Primeiro BESS colocalizado aprovado: Sol de Brotas 7 (1,25 MW / 5 MWh) em Uibai-BA, autorizado pela ANEEL em 06/04/2026.

**Fontes**:
- [REN ANEEL 1.032/2022](https://www2.aneel.gov.br/cedoc/ren20221032.pdf) -- acessado em 08/04/2026
- [CEPEL -- Nova versao DESSEM autorizada (jan/2026)](https://www.cepel.br/2026/01/30/nova-versao-do-dessem-e-autorizada-pela-aneel/) -- acessado em 08/04/2026
- [MME -- Consulta publica PLD ex-post (mar/2026)](https://www.gov.br/mme/pt-br/assuntos/noticias/mme-abre-consulta-publica-para-modernizar-a-formacao-de-precos-de-energia-eletrica-e-a-contabilizacao-no-mercado-de-curto-prazo) -- acessado em 08/04/2026
- [CCEE -- Projeto Meta II](https://www.ccee.org.br/en/web/guest/-/projeto-meta-ii-ccee-e-psr-apresentam-proposta-para-modernizar-modelo-de-formacao-do-preco) -- acessado em 08/04/2026
- [Lei 15.269/2025 -- Clarke Energia](https://clarke.com.br/post/reforma-no-setor-eletrico/) -- acessado em 08/04/2026
- [Canal Solar -- Primeiro BESS colocalizado](https://canalsolar.com.br/primeiro-bess-com-usina-solar-colocalizada-brasil/) -- acessado em 08/04/2026
- [Canal Solar -- Regulamentacao de baterias, nova postergacao ANEEL](https://canalsolar.com.br/regulamentacao-de-baterias-nova-postergacao-aneel/) -- acessado em 08/04/2026

**Nivel de confianca**: Alto para normas vigentes; Medio para o Projeto Meta II (consulta publica, implementacao incerta).

---

## Sintese: Implicacoes para o Projeto BESS + UFV Belmonte

1. **PLD D-1 como informacao perfeita**: o PLD das 24 horas do dia seguinte e publicado na noite anterior (~17h-19h), com carater definitivo (sem revisao ex-post). A Sprint 3 modela corretamente essa estrutura de informacao.

2. **FC como unica incerteza operacional relevante**: o recurso solar (irradiancia/nebulosidade) e a principal fonte de incerteza para o operador no dia-a-dia. A modelagem de FC como variavel estocastica com PLD deterministico e consistente com a realidade operacional do mercado brasileiro.

3. **Dados utilizados no projeto sao identicos aos de liquidacao**: os datasets de PLD horario da CCEE/Dados Abertos refletem exatamente os precos usados na contabilizacao do MCP.

4. **ESS nao entra na formulacao do despacho BESS**: o modelo de otimizacao opera exclusivamente sobre o PLD horario. Os custos de ESS sao socializados e nao afetam a decisao de carga/descarga.

5. **Spread teorico maximo para arbitragem (2026)**: R$ 57,31 (PLDmin) a R$ 1.611,04/MWh (PLDmax Horario). Na pratica, o PLD raramente atinge os extremos, mas a concentracao no piso durante horas solares no Nordeste e estrutural.

6. **Contexto regulatorio favoravel ao BESS**: a Lei 15.269/2025 reconhece armazenamento como infraestrutura estrategica. Primeiro BESS colocalizado aprovado pela ANEEL em abril/2026. Regulamentacao detalhada ainda pendente.

---

## Achados da Auditoria Academica (2026-04-21)

Complementos derivados de revisao sistematica da literatura 2020-2026.

### A1 -- Premissa "PLD deterministico" na Sprint 3: defensavel com ressalva, nao fragil

A caracterizacao do PLD como deterministico na Sprint 3 foi identificada pela auditoria como a premissa mais exposta a critica academica, mas com veredito final de *defensavel com ressalva*, nao *falha*. O PLD horario e formalmente divulgado em D-1 pela CCEE como preco de liquidacao de curto prazo baseado em rodada unica do DESSEM (SANTOS et al., 2020). Entre a divulgacao e a hora efetiva de operacao, havia desvios entre o despacho programado e a realizacao operacional que nao afetam o PLD contabil -- o PLD publicado e o que vale para liquidacao.

Para um agente puramente tomador de PLD, o PLD divulgado em D-1 e o preco que define a receita da arbitragem, e trata-lo como deterministico e correto.

**Recomendacao (adicao de prioridade alta)**: a forma mais barata de fortalecer a premissa nao e reprocessar todo o modelo com PLD como variavel aleatoria, mas aplicar choques multiplicativos ao PLD observado (ex.: +- 10% uniforme, +- 20% em dias de seca, +30% em horas de pico) e repetir o SP com FC estocastico + PLD perturbado. A analise oferece evidencia empirica da robustez da politica a miscalibracao do PLD sem exigir modelagem estocastica completa.

**Referencias**: SANTOS, T. N.; DINIZ, A. L.; SABOIA, C. H.; CABRAL, R. N.; CERQUEIRA, L. F. Hourly pricing and day-ahead dispatch setting in Brazil: the DESSEM model. *Electric Power Systems Research*, v. 189, 2020; WU, Y.; XU, B.; ANDERSON, J. Energy Storage Arbitrage Under Price Uncertainty: Market Risks and Opportunities. arXiv:2501.08472, 2025.

### A2 -- Volatilidade do PLD brasileiro: caracterizacao ARMA-GARCH

Leite e Lima (2023) ajustam ARMA-GARCH ao PLD brasileiro e demonstram que a serie e fortemente dependente do nivel dos reservatorios e da afluencia hidrologica, com volatilidade assimetrica entre regimes seco e umido. Para 2026, o piso regulatorio esta em R$ 57,31/MWh, o maximo estrutural em R$ 785,27/MWh e o maximo horario em R$ 1.611,04/MWh (amplitude de quase 28 vezes entre piso e teto horario). Essa faixa teorica e ampla, mas dias em que o PLD atinge maximo horario sao eventos de cauda.

Relevancia para a Sprint 3: a caracterizacao ARMA-GARCH serve de referencia para calibrar magnitudes de choque estocastico em A1 sem precisar implementar o modelo completo.

**Referencia**: LEITE, A. L. S.; LIMA, M. V. A. A GARCH Model to Understand the Volatility of the Electricity Spot Price in Brazil. *International Journal of Energy Economics and Policy*, v. 13, n. 5, p. 332-338, 2023.

### A3 -- Alerta de risco: mudanca de regime do PLD em outubro de 2025

Em outubro de 2025 a CCEE atualizou as funcoes de custo futuro do NEWAVE e DECOMP. Funcoes de custo futuro alteradas produzem regimes de PLD diferentes, e aplicar politica calibrada em regime antigo a dados novos leva a desempenho degradado. Severidade *alta*. Deteccao via teste de quebra estrutural (Chow, CUSUM) em PLD por submercado. Mitigacao: segmentar o periodo de analise em regimes pre e pos outubro de 2025 e reportar resultados por regime.

### A4 -- Sinal: projeto Meta II (PLD ex-post) nao afeta o projeto academico

A consulta publica do MME de marco de 2026 sobre PLD ex-post (implementacao prevista para 30/06/2028) e contexto regulatorio relevante mas nao afeta o dataset historico nem o modelo operacional proposto. O projeto pode citar como extensao de horizonte de pesquisa futura.
