# Fundamentacao -- Fontes de Dados Oficiais do Setor Eletrico Brasileiro

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e modelar a viabilidade economica de um sistema de armazenamento por baterias (BESS) de 50 MW / 200 MWh co-localizado com a UFV (Usina Fotovoltaica) Conjunto Belmonte (Pernambuco, submercado Nordeste, `CJU_PEBELM` no ONS), realizando arbitragem de energia no mercado spot brasileiro.

O BESS carrega com energia solar nas horas de PLD baixo (10h-15h, merit order effect solar) e despacha nas horas de PLD alto (16h-19h, rampa vespertina). Segundo pilar potencial: recuperacao de energia curtailada (curtailment solar no NE atingiu ~13% medio em 2024, com projecao de 23,5% em 2026).

O projeto utiliza programacao estocastica de dois estagios com CVaR, simulacao Monte Carlo e otimizacao sob incerteza. Tres sprints: ETL (concluido), otimizacao com informacao perfeita (concluido, upper bound de R$ 5,04M/ano), e otimizacao sob incerteza com SAA + CVaR (pendente).

---

## Escopo deste Documento

Mapear todas as fontes de dados oficiais (portais CKAN e APIs) relevantes para o projeto, classificando cada dataset por nivel de relevancia, indicando URLs de acesso, conteudo, formato, e justificativa de uso. Este documento serve como referencia para que qualquer agente independente consiga identificar, localizar e baixar os dados necessarios sem contexto adicional.

---

## O que ja esta no ETL

O Sprint 1 consolidou dois datasets em `Sprints/1/ETL/Consolidado.parquet` (e `.xlsx`), com 23.520 linhas (980 dias x 24h, jul/2023 a mar/2026):

| Dado | Fonte | Filtros aplicados |
|---|---|---|
| PLD horario (R$/MWh) | CCEE (`pld_horario`) | `submercado == "NORDESTE"` |
| Fator de Capacidade horario | ONS (`fator-capacidade-2`) | `usina == "Conj. Belmonte"` (id_ons: `CJU_PEBELM`) |

Ambos ja foram baixados e processados com Polars LazyFrames. O Consolidado filtrado e pequeno o suficiente para pandas.

---

## Portal ONS -- dados.ons.org.br

Portal CKAN com 80 datasets, API aberta (sem autenticacao). Formatos disponiveis: CSV, XLSX, Parquet, JSON, PDF (dicionarios de dados). Licenca Creative Commons Atribuicao.

### ONS-1. Fator de Capacidade de Geracao Eolica e Solar

- **URL**: https://dados.ons.org.br/dataset/fator-capacidade-2
- **Nome CKAN**: `fator-capacidade-2`
- **Periodicidade**: Horaria
- **Resources**: 198 (arquivos por mes/ano, formatos CSV/XLSX/Parquet)
- **Conteudo**: FC = geracao verificada / capacidade instalada, por usina e conjunto de usinas eolicas e solares despachadas pelo ONS.
- **Status no projeto**: JA UTILIZADO no ETL Sprint 1.
- **Por que importa**: E a base de um dos dois inputs do modelo. O FC de `CJU_PEBELM` determina quanta energia solar esta disponivel a cada hora para o BESS armazenar. O FC do ONS ja embute curtailment (geracao verificada, nao potencial), o que subestima a energia disponivel para o BESS em cenarios de recuperacao de curtailment.

### ONS-2. COFF Fotovoltaica -- Detalhe por Usina

- **URL**: https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica_detail
- **Nome CKAN**: `restricao_coff_fotovoltaica_detail`
- **Periodicidade**: Semi-horaria
- **Resources**: 78 (arquivos por mes/ano)
- **Conteudo**: Apuracao de restricoes de operacao por Constrained-off em usinas fotovoltaicas, classificadas por Tipo I (indisponibilidade externa, elegivel para reembolso ESS), Tipo II-B e Tipo II-C. Detalhado por usina individual.
- **Status no projeto**: NAO BAIXADO. Dataset mais critico entre os pendentes.
- **Por que importa**: Unico dataset que permite isolar o curtailment especifico de Belmonte, filtrando por `CJU_PEBELM`. A diferenca entre o FC potencial (sem corte) e o FC verificado (com corte) quantifica a energia que o BESS poderia recuperar a custo marginal zero de energia -- segundo pilar de receita do BESS. Curtailment no NE e concentrado entre 09h-16h, coincidindo com horas de PLD baixo, o que maximiza a margem de arbitragem quando o BESS carrega com energia curtailada e despacha no pico vespertino.
- **Limitacoes**: (1) A granularidade e semi-horaria, enquanto o modelo opera em base horaria -- necessario agregar. (2) Os dados passam por processo de consistencia recorrente e podem ser atualizados retroativamente. (3) O identificador da usina neste dataset pode nao ser `CJU_PEBELM` -- verificar o dicionario de dados (PDF incluso nos resources) para confirmar o campo de filtro correto.

### ONS-3. COFF Fotovoltaica -- Agregado

- **URL**: https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica
- **Nome CKAN**: `restricao_coff_fotovoltaica`
- **Periodicidade**: Semi-horaria
- **Resources**: 77
- **Conteudo**: Mesma apuracao do ONS-2, porem agregada (sem detalhe por usina). Valores totais de curtailment fotovoltaico por modalidade.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Contextualizacao. Permite calcular a participacao de Belmonte no curtailment total fotovoltaico do NE e comparar com benchmarks setoriais. Tambem util para narrativa do relatorio (magnitudes de referencia: R$ 673M de perdas solar em 2024, projecao de 96% estrutural ate 2029).

### ONS-4. CMO Semi-Horario

- **URL**: https://dados.ons.org.br/dataset/cmo-semi-horario
- **Nome CKAN**: `cmo-semi-horario`
- **Periodicidade**: Semi-horaria
- **Resources**: 23 (por ano, formatos CSV/XLSX/Parquet, 2020-2026)
- **Conteudo**: Custo Marginal de Operacao estimado pelo DESSEM para cada barra do sistema, agregado por subsistema (media ponderada por carga). O PLD e derivado do CMO aplicando pisos e tetos definidos pela ANEEL.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: O PLD ja esta no ETL, mas o CMO bruto (sem caps) revela o sinal de preco real do sistema. Em diversas horas, o CMO do NE e negativo ou muito superior ao teto do PLD -- informacao relevante para: (1) analise de sensibilidade sobre limites regulatorios do PLD, (2) projecao de spreads futuros caso a ANEEL ajuste os caps, (3) entendimento do valor marginal real da flexibilidade do BESS. Pisos e tetos do PLD: 2025 = [R$ 58,60; R$ 1.542,23], 2026 = [R$ 57,31; R$ 1.611,04].
- **Limitacoes**: Granularidade semi-horaria (30 min), necessario agregar para base horaria. Nao e o PLD final -- o PLD publicado pela CCEE ja incorpora caps e e o preco de liquidacao efetivo.

### ONS-5. Geracao por Usina em Base Horaria

- **URL**: https://dados.ons.org.br/dataset/geracao-usina-2
- **Nome CKAN**: `geracao-usina-2`
- **Periodicidade**: Horaria
- **Resources**: 226 (por mes/ano)
- **Conteudo**: Geracao verificada (MW) de usinas, conjuntos e grupos de pequenas usinas despachadas pelo ONS.
- **Status no projeto**: NAO BAIXADO (dados equivalentes ja derivados via FC x capacidade instalada).
- **Por que importa**: Valor absoluto de geracao em MW, nao percentual. Util para: (1) validacao cruzada com o FC (geracao = FC x capacidade_instalada), (2) resolver a ambiguidade de capacidade instalada do ONS (se a geracao maxima observada for ~155 MW, confirma que `CJU_PEBELM` agrega o complexo inteiro; se ~49 MW, corresponde a uma central individual). Esta verificacao e uma questao aberta do projeto (ver `Fundamentacao/Conjunto Belmonte/HANDOFF.md`, Q1).

### ONS-6. Balanco de Energia nos Subsistemas

- **URL**: https://dados.ons.org.br/dataset/balanco-energia-subsistema
- **Nome CKAN**: `balanco-energia-subsistema`
- **Periodicidade**: Horaria
- **Resources**: 83
- **Conteudo**: Carga e oferta de energia por fonte (hidraulica, termica, eolica, fotovoltaica, nuclear) e intercambio, horario, por subsistema.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Permite analisar o merit order effect solar no NE (penetracao fotovoltaica que derruba o PLD ao piso) e a dinamica de congestionamento NE→SE (excedente de geracao renovavel no NE com limites de transmissao). Esses sao os dois drivers estruturais do spread intradiario que o BESS captura. Util para narrativa e projecao de cenarios (expansao solar projetada: ~6 GW centralizados adicionais ate 2030 segundo EPE PDE).

### ONS-7. Intercambios Entre Subsistemas

- **URL**: https://dados.ons.org.br/dataset/intercambio-nacional
- **Nome CKAN**: `intercambio-nacional`
- **Periodicidade**: Horaria
- **Resources**: 60
- **Conteudo**: Fluxo de potencia ativa (MWmed) nas linhas de fronteira entre subsistemas.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: O limite de intercambio NE→SE (15.600 MW em jan/2025, expandindo para 20.500 MW ate dez/2029) e driver do desacoplamento de precos entre submercados. Quando o NE exporta no limite, o CMO do NE desacopla do SE e cai -- abrindo spread. Dados historicos de fluxo permitem identificar horas de congestionamento e correlacionar com spreads observados.
- **Limitacoes**: Dados de fluxo verificado, nao de capacidade maxima da interligacao. O limite operativo precisa ser obtido de relatorios do ONS (PAR/PEL).

### ONS-8. Capacidade Instalada de Geracao

- **URL**: https://dados.ons.org.br/dataset/capacidade-geracao
- **Nome CKAN**: `capacidade-geracao`
- **Periodicidade**: Cadastral (nao temporal)
- **Resources**: 5
- **Conteudo**: Potencia nominal por unidade geradora de usinas despachadas pelo ONS (Tipo I, II-A, II-B, II-C).
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Confirma a potencia nominal exata das UGs de Belmonte conforme registrado no ONS. Resolve definitivamente a questao de capacidade (Q1 do HANDOFF de Conjunto Belmonte).

### ONS-9. EAR Diario por Subsistema

- **URL**: https://dados.ons.org.br/dataset/ear-diario-por-subsistema
- **Nome CKAN**: `ear-diario-por-subsistema`
- **Periodicidade**: Diaria
- **Resources**: 83
- **Conteudo**: Energia armazenada (percentual do volume util) nos reservatorios hidroeletricos, por subsistema.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: O nivel dos reservatorios e o principal driver de medio/longo prazo do CMO/PLD (via NEWAVE). Reservatorios baixos = CMO alto = spreads maiores = mais valor para o BESS. Util como variavel exogena para cenarios estocasticos e para explicar a sazonalidade dos spreads (periodo seco = agosto-outubro = PLD alto = spreads de ate R$ 212/MWh).
- **Limitacoes**: Relacao EAR→PLD e mediada pela cadeia NEWAVE→DECOMP→DESSEM, com defasagem e nao-linearidade. Nao e input direto do modelo de otimizacao, mas contextualiza cenarios.

### ONS-10. Curva de Carga Horaria

- **URL**: https://dados.ons.org.br/dataset/curva-carga
- **Nome CKAN**: `curva-carga`
- **Periodicidade**: Horaria
- **Resources**: 83
- **Conteudo**: Perfil de consumo de energia eletrica, discretizacao horaria, por subsistema.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: O perfil de carga do NE (com pico vespertino 17h-20h) e o que sustenta o PLD alto no horario de despacho do BESS. Se a carga muda (ex.: penetracao de ar-condicionado deslocando pico para tarde quente), o spread muda. Relevancia secundaria -- mais para contexto e narrativa.

---

## Portal CCEE -- dadosabertos.ccee.org.br

Portal CKAN com datasets de contabilizacao do mercado de curto prazo. **API CKAN bloqueada (HTTP 403)** -- nao e possivel consultar via ferramentas programaticas (MCP server CKAN, requests diretos). Os datasets precisam ser acessados manualmente pelo navegador ou via download direto das URLs dos resources (quando conhecidas).

### CCEE-1. PLD Horario

- **URL**: https://dadosabertos.ccee.org.br/dataset/pld_horario
- **Conteudo**: PLD final por submercado, base horaria. Calculado pela CCEE diariamente para cada hora do dia seguinte, derivado do CMO do DESSEM com aplicacao dos caps da ANEEL.
- **Status no projeto**: JA UTILIZADO no ETL Sprint 1.
- **Por que importa**: Um dos dois inputs primarios do modelo. Preco efetivo de liquidacao no mercado de curto prazo.

### CCEE-2. PLD Media Diaria

- **URL**: https://dadosabertos.ccee.org.br/dataset/pld_media_diaria
- **Conteudo**: Media aritmetica diaria do PLD por submercado.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Conveniencia para visualizacoes e analises agregadas. O modelo usa dados horarios, mas graficos de tendencia sazonal ficam mais legiveis com medias diarias.
- **Limitacoes**: A media diaria mascara o spread intradiario, que e justamente o que o BESS captura.

### CCEE-3. PLD Media Mensal

- **URL**: https://dadosabertos.ccee.org.br/dataset/pld_media_mensal
- **Conteudo**: Media mensal do PLD por submercado.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Sazonalidade do PLD. O spread medio varia de R$ 38/MWh (janeiro, periodo umido) a R$ 212/MWh (outubro, seco). Util para calibrar cenarios no modelo estocastico.

### CCEE-4. Geracao Horaria por Submercado

- **URL**: https://dadosabertos.ccee.org.br/dataset/geracao_horaria_submercado
- **Conteudo**: Geracao por fonte e submercado, base horaria (periodo comercial de 1h). Resources por ano (2024, 2025 confirmados).
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Mostra a penetracao solar agregada no NE hora a hora. Quantifica o merit order effect: quanta geracao solar esta ativa quando o PLD cai ao piso. Permite calcular a taxa de canibalizacao solar do submercado Nordeste (capture rate = receita media do gerador solar / PLD medio).

### CCEE-5. Geracao Consolidada

- **URL**: https://dadosabertos.ccee.org.br/dataset/geracao_consolidada
- **Conteudo**: Parametros de geracao usados na contabilizacao do MCP, incluindo constrained-on, reserva operativa, e custos de deslocamento.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Complementa os dados de curtailment do ONS com a perspectiva da CCEE (contabilizacao financeira vs. operacao fisica). Pode conter informacoes sobre compensacao financeira por COFF Tipo I.

### CCEE-6. CDE Demonstrativo de Entrada

- **URL**: https://dadosabertos.ccee.org.br/dataset/cde_demonstrativo_entrada
- **Conteudo**: Recursos financeiros movimentados pela Conta de Desenvolvimento Energetico (CDE), por agente beneficiario, item e mes.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: A Nota Tecnica Conjunta 13/2025 da ANEEL propoe isentar SAEs (sistemas de armazenamento) de EER, ERCAP, ESS e PROINFA, mas mantem TFSEE e PDI. Este dataset permite estimar o volume financeiro desses encargos para Belmonte, calibrando o beneficio regulatorio do BESS co-localizado.
- **Limitacoes**: Abrange apenas CDE, nao todos os encargos setoriais.

### CCEE-7. Sumario Mensal de Resultado

- **URL**: https://dadosabertos.ccee.org.br/dataset/sumario_mensal_resultado
- **Conteudo**: Resultado mensal de contabilizacao por perfil de agente. Inclui encargos totais (ENCARGOS).
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: Permite estimar o peso total de encargos sobre um gerador solar no NE. A DF auditada de Belmonte mostra R$ 4,7M/ano em custos CCEE (encargos + compras de energia). Este dataset permite decompor essa cifra e estimar quanto o BESS reduziria (ex.: eliminacao de compras noturnas de energia).

### CCEE-8. Perda na Rede Basica Horaria

- **URL**: https://dadosabertos.ccee.org.br/dataset/perda_rb_horario
- **Conteudo**: Geracao total, consumo e perdas na rede basica, por periodo comercial (1h) e mes de referencia.
- **Status no projeto**: NAO BAIXADO.
- **Por que importa**: As perdas na rede basica sao um fator de ajuste na contabilizacao da CCEE. Afetam o volume liquido de energia creditado ao gerador. Relevancia marginal para o modelo -- mais importante para reconciliacao com dados reais de faturamento.

---

## Portal ANEEL -- dadosabertos.aneel.gov.br

Portal CKAN com 69 datasets, API aberta. Formatos: CSV, PDF, XML, JSON. Licenca ODbL.

### ANEEL-1. SIGA -- Sistema de Informacoes de Geracao

- **URL**: https://dadosabertos.aneel.gov.br/dataset/siga-sistema-de-informacoes-de-geracao-da-aneel
- **Nome CKAN**: `siga-sistema-de-informacoes-de-geracao-da-aneel`
- **Resources principais**: `siga-empreendimentos-geracao-diario.csv` (DataStore ativo, atualizacao diaria), `siga-empreendimentos-geracao.csv` (DataStore ativo, atualizacao mensal)
- **Conteudo**: Cadastro de todos os empreendimentos de geracao do Brasil: capacidade instalada, tipo de geracao, fase (outorgada, em construcao, operacao), garantia fisica, CEG (Codigo Unico de Empreendimento de Geracao), localizacao, data de outorga e operacao comercial.
- **Status no projeto**: NAO CONSULTADO.
- **Por que importa**: (1) Confirma a **garantia fisica oficial** de Belmonte -- parametro estimado entre 31-43 MWm nas Fundamentacoes, mas nunca verificado contra a fonte primaria. (2) Resolve a questao de capacidade instalada (155 MW para Belmonte I ou 455 MW para o complexo inteiro Belmonte I + II). (3) Confirma dados de outorga, concessao e operacao comercial. O DataStore ativo permite consulta via API CKAN (datastore_search) sem necessidade de baixar o CSV inteiro.

### ANEEL-2. Resultado de Leiloes de Geracao e Transmissao

- **URL**: https://dadosabertos.aneel.gov.br/dataset/resultado-de-leiloes
- **Nome CKAN**: `resultado-de-leiloes`
- **Resources**: `resultado-leiloes-geracao.csv` (DataStore ativo), `resultado-leiloes-transmissao.csv` (DataStore ativo)
- **Conteudo**: Resultados de todos os leiloes de energia desde 2005. Campos incluem: leilao, empreendimento, garantia fisica, energia vendida, preco teto, preco de venda, desagio, potencia instalada, investimento, RAP.
- **Status no projeto**: NAO CONSULTADO.
- **Por que importa**: (1) Identifica o **leilao original em que Belmonte foi contratado**, com preco de venda e GF atribuida. (2) Calibra a premissa de receita de capacidade do LRCAP 2026 (estimada em R$ 1,25M/MW-ano pela Aurora Research). (3) Permite comparar com precos de termicas no LRCAP nao-bateria (vencedoras a R$ 831K/MW-ano). O DataStore ativo permite consulta direta via API.

### ANEEL-3. TFSEE -- Taxa de Fiscalizacao de Servicos de Energia Eletrica

- **URL**: https://dadosabertos.aneel.gov.br/dataset/tfsee
- **Nome CKAN**: `tfsee`
- **Resources**: `taxa-fiscalizacao-servicos-energia-eletrica.csv` (DataStore ativo, atualizacao diaria)
- **Conteudo**: Valores anuais da TFSEE por agente, usina, tipo de exploracao, tipo de geracao e periodo. TFSEE = 0,4% do beneficio economico anual.
- **Status no projeto**: NAO CONSULTADO.
- **Por que importa**: A Nota Tecnica 13/2025 da ANEEL confirma que TFSEE permanece aplicavel a SAEs. Este dataset permite: (1) obter o valor exato da TFSEE que Belmonte paga, (2) estimar a TFSEE incremental do BESS co-localizado, (3) verificar se o 0,4% incide sobre receita bruta ou outro conceito de "beneficio economico".

### ANEEL-4. Agentes de Geracao de Energia Eletrica

- **URL**: https://dadosabertos.aneel.gov.br/dataset/agentes-de-geracao-de-energia-eletrica
- **Nome CKAN**: `agentes-de-geracao-de-energia-eletrica`
- **Resources**: `agentes-geracao-energia-eletrica.csv` (DataStore ativo, atualizacao mensal)
- **Conteudo**: CEG, CNPJ, percentual de participacao por agente na propriedade, regime de exploracao.
- **Status no projeto**: NAO CONSULTADO.
- **Por que importa**: Confirma regime de exploracao de Belmonte (autoproducao por equiparacao com RIMA Industrial, contrato encerrado ago/2024) e estrutura societaria atual. Relevancia secundaria -- a DF auditada (EY, 2024) ja fornece esses dados.

### ANEEL-5. Liberacao para Operacao Comercial

- **URL**: https://dadosabertos.aneel.gov.br/dataset/liberacao-para-operacao-comercial-de-empreendimentos-de-geracao
- **Nome CKAN**: `liberacao-para-operacao-comercial-de-empreendimentos-de-geracao`
- **Resources**: `detalhado-unidades-geradoras-liberadas-operacao-comercial.csv` (DataStore ativo)
- **Conteudo**: Datas de liberacao de operacao comercial por UG, com CEG, usina, tipo de geracao e potencia.
- **Status no projeto**: NAO CONSULTADO.
- **Por que importa**: Confirma os Despachos ANEEL 4.733-4.736 (dez/2023) de liberacao comercial de Belmonte. Permite verificar potencia liberada por UG individual. Relevancia baixa -- informacao ja obtida via DF e documentacao regulatoria.

---

## Portais Inacessiveis via API

| Portal | URL | Status | Alternativa |
|---|---|---|---|
| CCEE Dados Abertos | https://dadosabertos.ccee.org.br | API CKAN retorna HTTP 403 (Forbidden) | Acesso manual pelo navegador; download direto dos CSVs via URLs dos resources |
| MME Dados Abertos | https://dadosabertos.mme.gov.br | API CKAN retorna HTTP 403 (Forbidden) | Acesso manual pelo navegador |

---

## Fontes Nao-CKAN Referenciadas nas Fundamentacoes

Estas fontes sao citadas nos documentos de pesquisa do projeto, mas nao estao disponiveis em portais CKAN. Listadas para completude.

| Fonte | Conteudo | URL/Acesso |
|---|---|---|
| NASA POWER | Irradiancia solar horaria para Sao Jose do Belmonte, PE | API aberta: power.larc.nasa.gov |
| Solcast | Irradiancia solar e FC estimado por localizacao | API com cota gratuita limitada |
| INMET | Dados meteorologicos de estacoes automaticas | Portal INMET / BDMEP |
| ANEEL PRORET | Tarifas TUST/TUSD por concessionaria e ponto de conexao | Documentos regulatorios no site da ANEEL (nao em CKAN) |
| ePowerBay | Garantia Fisica historica por usina | Plataforma comercial |
| NREL ATB 2024 | Parametros tecnicos de BESS (CAPEX, OPEX, RTE, degradacao) | atb.nrel.gov |
| BNEF / Lazard LCOS | Benchmarks de custo de armazenamento | Relatorios pagos |
| EPE Caderno de Parametros | CAPEX de referencia para BESS no Brasil | Publicacoes EPE |

---

## Priorizacao para Download

### Prioridade 1 -- Critico (gap direto no modelo)

1. **ONS-2**: COFF Fotovoltaica Detail -- curtailment de Belmonte, segundo pilar de receita
2. **ANEEL-1**: SIGA -- garantia fisica oficial, questao aberta desde Sprint 1

### Prioridade 2 -- Alto (enriquece o modelo ou resolve questoes abertas)

3. **ONS-4**: CMO Semi-Horario -- analise de sensibilidade sobre caps do PLD
4. **ANEEL-2**: Resultado de Leiloes -- contrato original de Belmonte, benchmark LRCAP
5. **ONS-5**: Geracao por Usina Horaria -- resolve ambiguidade de capacidade instalada (Q1)

### Prioridade 3 -- Medio (contexto, narrativa e cenarios)

6. **ONS-6**: Balanco de Energia nos Subsistemas -- merit order effect, congestionamento
7. **CCEE-4**: Geracao Horaria por Submercado -- penetracao solar e canibalizacao
8. **ONS-3**: COFF Fotovoltaica Agregado -- contexto de curtailment NE
9. **ANEEL-3**: TFSEE -- encargos regulatorios do BESS

### Prioridade 4 -- Baixo (complementar)

10. **ONS-7 a ONS-10**: Intercambio, EAR, Curva de Carga, Capacidade Instalada
11. **CCEE-2, 3, 5-8**: PLDs agregados, encargos, perdas, contabilizacao

---

## Limitacoes Gerais

1. **Consistencia retroativa**: Tanto ONS quanto CCEE advertem que dados publicados podem ser atualizados apos publicacao (processos de consistencia recorrente). Para reproducibilidade, fixar a data de download e versao dos arquivos.

2. **Granularidade temporal**: O modelo opera em base horaria. ONS-2 (COFF) e ONS-4 (CMO) sao semi-horarios (30 min) -- necessario agregar. CCEE-1 (PLD) e horario e ja esta no ETL.

3. **Identificadores de usina**: O ONS usa `id_ons` (ex.: `CJU_PEBELM`), a ANEEL usa CEG (Codigo Unico), e a CCEE usa perfil de agente. A correspondencia entre esses identificadores nao e trivial e precisa ser verificada nos dicionarios de dados de cada portal.

4. **Portais bloqueados**: CCEE e MME retornam HTTP 403 na API CKAN. Downloads manuais pelo navegador funcionam normalmente.

5. **Dados de BESS/armazenamento**: Nenhum dos tres portais possui datasets especificos sobre armazenamento de energia ou baterias. O marco regulatorio (Lei 15.269/2025) e recente (nov/2025) e a ANEEL tem ate nov/2026 para regulamentar. Os primeiros dados de operacao de SAEs devem aparecer nos portais apenas apos 2027.

6. **Garantia Fisica**: O campo pode existir no SIGA (ANEEL) mas nao e certo que esteja preenchido para todas as usinas. Caso ausente, a GF deve ser buscada nas portarias do MME (SPE) ou em plataformas como ePowerBay.
