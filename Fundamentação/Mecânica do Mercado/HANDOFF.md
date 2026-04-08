# Fundamentacao -- Mecanica do Mercado de Energia Brasileiro

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e otimizar a receita da UFV (Usina Fotovoltaica) Conjunto Belmonte (Pernambuco, submercado Nordeste) via sistema de armazenamento por baterias (BESS), realizando arbitragem de energia no mercado spot brasileiro.

O BESS armazena energia solar nas horas de preco baixo e despacha nas horas de preco alto, capturando o spread intradiario do PLD. O projeto exige modelo estocastico, simulacao Monte Carlo e otimizacao sob incerteza (programacao estocastica de dois estagios com CVaR).

Dados disponiveis: PLD horario (CCEE/ONS) e Fator de Capacidade horario (ONS) do Conj. Belmonte, de jul/2023 a mar/2026, consolidados em 23.520 observacoes horarias (980 dias x 24h).

Sprint 1 (ETL) e Sprint 2 (otimizacao sob informacao perfeita) concluidas. Sprint 2 encontrou valor anual do BESS de R$ 5,27M (upper bound com informacao perfeita). Sprint 3 (otimizacao sob incerteza com SAA + CVaR) pendente.

---

## Escopo deste Documento

Investigar a mecanica do mercado de energia eletrica brasileiro com foco nos elementos que afetam diretamente a receita de um gerador solar e a viabilidade da arbitragem com BESS.

---

## O que ja Sabemos

- O PLD (Preco de Liquidacao das Diferencas) e o preco spot do mercado de curto prazo, calculado pela CCEE com base em modelos computacionais do CEPEL/ONS.
- Desde janeiro de 2021, o PLD e horario (antes era semanal), derivado do modelo DESSEM.
- O PLD e o preco-sombra (multiplicador de Lagrange) da restricao de balanco energetico no DESSEM -- o custo marginal de suprir 1 MWh adicional naquele submercado, naquela hora.
- Tres modelos encadeados determinam o PLD: NEWAVE (medio/longo prazo, 5 anos, estocastico) -> DECOMP (curto prazo, semanal) -> DESSEM (horario, unit commitment).
- ANEEL define pisos e tetos anuais para o PLD. O PLD = CMO (Custo Marginal de Operacao) limitado a [PLD_min, PLD_max].
- Existem dois ambientes de contratacao: ACR (regulado, leiloes governamentais) e ACL (livre, bilateral).

---

## Questoes de Investigacao

### Q1 — Cadeia de Modelos: NEWAVE -> DECOMP -> DESSEM

Como o "valor da agua" calculado pelo NEWAVE (custo de oportunidade dos reservatorios hidroeletricos) propaga ate o preco horario do DESSEM? Por que isso e relevante para o Nordeste, que depende de transmissao do Sudeste (onde estao os grandes reservatorios)?

Pontos especificos:
- O que cada modelo otimiza (funcao objetivo, restricoes principais)?
- O DESSEM resolve um unit commitment com restricoes de transmissao entre submercados? Ou e um despacho economico simplificado?
- Qual a granularidade temporal do DESSEM (horaria ou semi-horaria)?
- Como as previsoes de geracao renovavel (solar, eolica) entram no DESSEM?

### Q2 — Pisos e Tetos do PLD

O README do projeto cita PLD_min = R$ 58,60 e PLD_max = R$ 1.542,23. A pesquisa indica que em 2025 os valores sao R$ 69,04 e R$ 802,26. Esclarecer:
- Quais sao os valores vigentes para cada ano coberto pelos dados (2023, 2024, 2025, 2026)?
- Como esses limites sao definidos (metodologia da ANEEL)?
- Os pisos/tetos afetam a distribuicao do PLD de forma relevante para a arbitragem? (ex.: se o teto limita spikes, o valor do BESS e subestimado?)

### Q3 — Drivers da Volatilidade Intradiaria do PLD no Nordeste

O spread intradiario (PLD ponta - PLD vale solar) e o motor da arbitragem. Quais fatores determinam esse spread?

Hipoteses a investigar:
- **Merit order effect solar**: entrada massiva de solar no meio-dia empurra termicas caras para fora, derrubando o PLD
- **Rampa de demanda vespertina (17h-20h)**: solar desaparece, demanda sobe, termicas entram, PLD dispara
- **Congestionamento de transmissao NE->SE**: excesso de geracao renovavel no NE sem escoamento derruba PLD local
- **Regime hidrologico**: reservatorios cheios -> valor da agua baixo -> PLD base baixo; reservatorios vazios -> PLD alto e volatil
- **Sazonalidade**: o spread varia entre estacoes do ano? Os dados da Sprint 2 mostram spread de R$ 38/MWh (jan) a R$ 212/MWh (out) -- o que explica essa faixa?

### Q4 — Estrutura Contratual de uma UFV Utility-Scale

Determinar como uma usina solar como Belmonte provavelmente vende sua energia. Isso define a exposicao ao PLD e, portanto, o valor real do BESS.

Subquestoes:
- **Contrato flat**: volume fixo por hora, independente da geracao. O gerador fica "longo" de dia (vende excedente no spot barato) e "curto" de noite (compra no spot caro). O BESS corrige exatamente esse descasamento. Quantificar: qual e a exposicao liquida ao spot de um contrato flat tipico para UFV?
- **Contrato por quantidade (CCEAR-Q)**: usado em leiloes ACR. Desvios entre contratado e gerado sao liquidados no spot. O BESS reduz esses desvios?
- **Contrato por disponibilidade (CCEAR-D)**: tipicamente para termicas. Solar usa?
- **Garantia fisica e lastro**: qual e a garantia fisica tipica de uma UFV no Nordeste como percentual da capacidade instalada? Como isso limita os contratos de venda?
- **MRE (Mecanismo de Realocacao de Energia)**: solar participa? Se sim, como o MRE interage com o BESS?

### Q5 — O Projeto Modela Exposicao Total ao Spot — Isso e Realista?

O LP da Sprint 2 assume que toda a geracao e vendida no mercado spot (receita = SUM(PLD_h * G_h)). Na pratica, a usina provavelmente tem um contrato de longo prazo e apenas o desvio vai ao spot. Investigar:
- Qual fracao da receita de uma UFV tipica vem do spot vs. do contrato?
- Se a usina tem contrato flat, o valor do BESS pode ser ate MAIOR do que o calculado (porque ele tambem evita compras noturnas a PLD alto)?
- Ou a premissa de 100% spot e uma simplificacao aceitavel para medir o valor da flexibilidade?

---

## Fontes Sugeridas

- CCEE: documentacao do PLD horario, regras de comercializacao
- ONS: Procedimentos de Rede, modelos DESSEM/DECOMP
- ANEEL: resolucoes sobre pisos/tetos do PLD, leiloes de energia
- CEPEL: documentacao tecnica dos modelos NEWAVE/DECOMP/DESSEM
- EPE (Empresa de Pesquisa Energetica): estudos sobre contratacao de renovaveis
- Papers academicos sobre merit order effect solar no Brasil
- Canal Solar, PV Magazine Brasil, MegaWhat: noticias e analises do setor

---

## Criterio de Conclusao

Este bloco estara concluido quando for possivel responder, com fontes, cada uma das 5 questoes acima. O resultado deve permitir redigir a secao de "contexto de mercado" do relatorio final do projeto com precisao tecnica.
