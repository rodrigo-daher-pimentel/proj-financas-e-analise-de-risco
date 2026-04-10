# Conjunto Belmonte -- Fatos Confirmados

Fontes primarias:
- `Demonstracoes Financeiras - Belmonte I Parque Solar - 31-12-2024 (Auditado EY).pdf`
- `Demonstracoes Financeiras - Belmonte II Parque Solar - 31-12-2024 (Auditado EY).pdf`
- Base ONS (relacao conjunto-usina): mapeamento `CJU_PEBELM`

---

## Composicao do Conjunto ONS

O identificador `CJU_PEBELM` (Conj. Belmonte) no ONS agrega **10 centrais geradoras** de dois parques solares distintos, ambos localizados em Sao Jose do Belmonte, Pernambuco:

| Parque | Central | ID ONS | CEG | Inicio relac. ONS |
|---|---|---|---|---|
| Belmonte I (155 MW) | Belmonte 1-1 | PEBE11 | UFV.RS.PE.040725-9.01 | 2023-07-26 |
| | Belmonte 1-2 | PEBE12 | UFV.RS.PE.040726-7.01 | 2023-07-26 |
| | Belmonte 1-3 | PEBE13 | UFV.RS.PE.040727-5.01 | 2023-07-26 |
| | Belmonte 1-4 | PEBE14 | UFV.RS.PE.040728-3.01 | 2023-07-26 |
| Belmonte II (300 MW) | Belmonte 2-1 | PEBE21 | UFV.RS.PE.040735-6.01 | 2023-07-26 |
| | Belmonte 2-2 | PEBE22 | UFV.RS.PE.040736-4.01 | 2023-07-25 |
| | Belmonte 2-3 | PEBE23 | UFV.RS.PE.040737-2.01 | 2023-07-25 |
| | Belmonte 2-4 | PEBE24 | UFV.RS.PE.040738-0.01 | 2023-07-26 |
| | Belmonte 2-5 | PEBE25 | UFV.RS.PE.040739-9.01 | 2023-07-26 |
| | Belmonte 2-6 | PEBE26 | UFV.RS.PE.043267-9.01 | 2023-07-26 |

**Capacidade total do conjunto: 455 MW** (confirmada pelo campo `capacidade_instalada_mw` no dataset ONS).

---

## Identificacao dos Parques

| Atributo | Belmonte I | Belmonte II |
|---|---|---|
| Razao social | Belmonte I Parque Solar S.A. | Belmonte II Parque Solar S.A. |
| Constituicao | 10/05/2018 | 10/05/2018 |
| Sede administrativa | Av. Marechal Camara, 160 - sala 1737, Centro, RJ | Av. Marechal Camara, 160 - sala 1737, Centro, RJ |
| Localizacao operacional | Sao Jose do Belmonte, PE | Sao Jose do Belmonte, PE |
| Submercado | Nordeste | Nordeste |
| Centrais | 4 (Belmonte 1-1 a 1-4) | 6 (Belmonte 2-1 a 2-6) |
| Capacidade instalada | 155 MW | 300 MW |
| REAs ANEEL | 7.927-7.930 (25/06/2019) | 8.927-8.932 (09/06/2020) |
| Inicio construcao | 03/01/2021 | 03/01/2021 |
| Operacao comercial plena | Dezembro/2023 | Novembro/2023 |
| Prazo concessao | Ate 24/06/2054 | Ate 08/06/2055 |
| Controladora | Belmonte Solar Holding S.A. (BSH) | Belmonte Solar Holding S.A. (BSH) |

## Conexao ao SIN

Infraestrutura compartilhada entre Belmonte I e II (custos rateados pela capacidade instalada):
- Subestacao Coletora SE UFV Belmonte - Aberta (230-34,5 kV, 485 MVA)
- Linha de Transmissao LT 230 kV UFV Belmonte - Bom Nome (27,2 km)
- Modulo de entrada na Subestacao Bom Nome (230 kV)

---

## Modelo Comercial -- Estrutura Contratual

Os dois parques operam sob regimes contratuais distintos, ambos com exposicao residual ao PLD via CCEE:

| Atributo | Belmonte I | Belmonte II |
|---|---|---|
| Mecanismo principal | Autoproducao por equiparacao societaria (Lei 11.488/2007) | PPA com Eleia Comercializadora de Energia S.A. |
| Comprador principal | RIMA Industrial S.A. (90% das ON; adquiriu em ago/2024) | Eleia Comercializadora (~63% da receita) |
| Mecanismo secundario | -- | Autoproducao via consorcios (Belmonte II.2/II.4 e II.3) |
| Comprador secundario | -- | Grupo Sao Mateus (~37% da receita) |
| Liquidacao residual CCEE | R$ 1,6M receita (2024) | R$ 34K receita (2024) |
| Custo CCEE (deficit) | R$ 4,7M (2024) | R$ 10,1M (2024) |
| Fechamento contratual | Agosto/2024 (transacao RIMA) | 2024 |

**Nota 7 — Belmonte I (DF 2024, EY)**: *"praticamente a totalidade da energia gerada pela Companhia possui destinacao para atender ao contrato de autoproducao por equiparacao societaria com um cliente"*

**Mecanismo flat contract e deficit noturno**: sob contrato flat, o gerador compromete-se a entregar Q_c MWh/h constantes. A UFV solar produz apenas durante o dia (G_t = 0 a noite) e precisa comprar energia no MCP ao PLD noturno para honrar a entrega. Os R$ 10,1M de custo CCEE de Belmonte II em 2024 refletem predominantemente essas compras de deficit noturno. O BESS, ao armazenar excedentes diurnos para descarga noturna, substituiria parte dessas compras spot — beneficio adicional nao capturado no modelo de arbitragem pura.

**Implicacao para o modelo**: o delta de receita do BESS (ΔR = d_t × PLD_t − c_t^grid × PLD_t) e invariante a estrutura contratual -- os termos de P_contrato e Q_c cancelam-se algebricamente. A premissa de 100% de exposicao ao PLD afeta apenas o nivel absoluto da receita base, nao o valor marginal do BESS. O modelo de otimizacao esta correto como estimativa do valor incremental da bateria.

**Nota sobre DF 2023 da Holding**: o arquivo `Demonstracoes Financeiras - Belmonte Solar Holding S.A. - 31-12-2023 (Auditado EY).pdf` foi salvo em 06/04/2026 a partir do site do Grupo Cobra. O arquivo esta criptografado (AES-256) e nao pode ser lido diretamente. Os dados consolidados da holding de 2023 permanecem indisponiveis para este projeto.

---

## Decomposicao de Receita por Contrato (R$ mil, 2024 — Nota 14)

| Linha de receita | Belmonte I | Belmonte II | Observacao |
|---|---|---|---|
| Fornecimento de energia (autoproducao RIMA / PPA Eleia) | 55.341 | 62.597 | Belmonte I: RIMA. Belmonte II: Eleia Comercializadora |
| Autoproducao consorcios (Grupo Sao Mateus) | -- | 36.072 | Regime 32% base IRPJ (vs. 8% para fornecimento) |
| Liquidacao CCEE (receita spot residual) | 1.561 | 34 | Desvios positivos liquidados ao PLD |
| (-) ICMS | (3.883) | -- | Belmonte II sem ICMS direto (via consorcios) |
| (-) PIS/COFINS | (2.077) | (3.613) | Inclui ISS em Belmonte II |
| **Receita operacional liquida** | **50.942** | **95.090** | |

---

## Demonstracao do Resultado Comparativa (R$ mil, 2024)

| Linha | Belmonte I | Belmonte II | Complexo (soma) |
|---|---|---|---|
| Receita operacional liquida | 50.942 | 95.090 | 146.032 |
| Custos operacionais | (43.780) | (79.959) | (123.739) |
| **Lucro bruto** | **7.162** | **15.131** | **22.293** |
| Despesas G&A | (8.111) | (9.078) | (17.189) |
| Resultado antes do financeiro | 320 | 6.051 | 6.371 |
| Resultado financeiro | (17.871) | (38.040) | (55.911) |
| IR e CSLL | (1.797) | (6.187) | (7.984) |
| **Prejuizo do exercicio** | **(19.348)** | **(38.176)** | **(57.524)** |

## Custos Operacionais Comparativos (R$ mil, 2024)

| Componente | Belmonte I | Belmonte II | Complexo | R$/MW-ano |
|---|---|---|---|---|
| CCEE | 4.708 | 10.143 | 14.851 | 32.640 |
| Compra de energia | 898 | 3.261 | 4.159 | 9.141 |
| **TUST** | **10.202** | **17.252** | **27.454** | **60.339** |
| O&M | 798 | 2.977 | 3.775 | 8.297 |
| Outros custos | 2.829 | 203 | 3.032 | 6.664 |
| Depreciacao | 24.345 | 46.123 | 70.468 | 154.874 |
| **Total** | **43.780** | **79.959** | **123.739** | **271.954** |

Observacao: Belmonte II tem custos de CCEE 2,2x maiores que Belmonte I, apesar de capacidade 1,9x maior. Sugere maior exposicao ao mercado de curto prazo ou encargos setoriais proporcionalmente maiores.

## Despesas G&A Comparativas (R$ mil, 2024)

| Componente | Belmonte I | Belmonte II | Complexo |
|---|---|---|---|
| Pessoal | 1.046 | 2.015 | 3.061 |
| Seguros | 3.410 | 3.744 | 7.154 |
| Servicos de terceiros | 2.395 | 1.570 | 3.965 |
| Taxas regulatorias | 721 | 1.045 | 1.766 |
| Outros | 539 | 704 | 1.243 |
| **Total** | **8.111** | **9.078** | **17.189** |

## CAPEX e Ativo Imobilizado

| Atributo | Belmonte I | Belmonte II | Complexo |
|---|---|---|---|
| CAPEX total (imobilizado + intangivel) | R$ 735,3M | R$ 1.422,4M | R$ 2.157,7M |
| R$/MW instalado | ~R$ 4,74M/MW | ~R$ 4,74M/MW | ~R$ 4,74M/MW |
| ~US$/kW (cambio R$ 5,80) | ~US$ 820/kW | ~US$ 820/kW | ~US$ 820/kW |
| Taxa depreciacao | 3,28% a.a. | 3,17% a.a. | -- |
| Depreciacao anual | R$ 24,3M | R$ 46,1M | R$ 70,5M |

Custo por MW identico em ambos os parques (R$ 4,74M/MW), consistente com construcao simultanea pelo mesmo grupo.

## Resultado Financeiro e Divida (R$ mil, 2024)

| Componente | Belmonte I | Belmonte II | Complexo |
|---|---|---|---|
| Receitas financeiras | 201 | 1.050 | 1.251 |
| Juros intercompany (BSH) | (16.085) | (35.572) | (51.657) |
| Juros debentures (Cymi) | (674) | (1.622) | (2.296) |
| Juros arrendamentos | (914) | (1.583) | (2.497) |
| Outras despesas financeiras | (399) | (313) | (712) |
| **Resultado financeiro** | **(17.871)** | **(38.040)** | **(55.911)** |
| Debentures (saldo) | 158.100 | 380.465 | 538.565 |

O complexo carrega R$ 538,6M em debentures (Cymi Construcoes) alem de divida intercompany com a BSH. O servico da divida consome todo o resultado operacional.

## Regime Tributario

Ambos os parques operam sob lucro presumido. Belmonte II apresenta diferenca na base de calculo: aplica 32% (nao 8%) sobre a receita de autoproducao por consorcios, elevando a carga de IR/CSLL.

| Tributo | Belmonte I | Belmonte II | Complexo |
|---|---|---|---|
| ICMS | 3.883 | -- | 3.883 |
| PIS/COFINS | 2.077 | 3.603 | 5.680 |
| IR/CSLL | 1.797 | 6.187 | 7.984 |

Belmonte II nao recolhe ICMS diretamente (possivel isencao ou mecanismo diferente de faturamento via consorcios).

## Indicadores Consolidados do Complexo

| Indicador | Belmonte I | Belmonte II | Complexo |
|---|---|---|---|
| Capacidade (MW) | 155 | 300 | 455 |
| Receita liquida (R$ mil) | 50.942 | 95.090 | 146.032 |
| Receita / MW (R$ mil) | 329 | 317 | 321 |
| EBITDA aprox. (R$ mil) | ~24.700 | ~52.200 | ~76.900 |
| Margem EBITDA | ~48% | ~55% | ~53% |
| TUST / Receita | 20,0% | 18,1% | 18,8% |
| Seguros / Receita | 6,7% | 3,9% | 4,9% |
| Prejuizo (R$ mil) | (19.348) | (38.176) | (57.524) |
| Capital circulante liq. (R$ mil) | (34.313) | (47.970) | (82.283) |

Ambas as companhias dependem de financiamento do grupo controlador. As DFs foram preparadas sob pressuposto de continuidade operacional.

---

*Ultima atualizacao: 09/04/2026. Fontes: DFs auditadas pela Ernst & Young (06/11/2025), base ONS (relacao conjunto-usina), pesquisa de estrutura contratual (Notas 7 e 14 das DFs). Adicionados: decomposicao de receita por contrato (Nota 14), mecanismo flat contract, invariancia do delta do BESS, interpretacao dos custos CCEE.*
