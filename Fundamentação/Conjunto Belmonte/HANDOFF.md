# Fundamentacao -- Conjunto Belmonte (Dados Especificos da Usina)

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e otimizar a receita da UFV Conjunto Belmonte (PE, submercado Nordeste) via BESS, realizando arbitragem de energia no mercado spot brasileiro.

A Belmonte I Parque Solar S.A. opera 4 centrais geradoras (Belmonte 1-1 a 1-4) com capacidade total de 155 MW em Sao Jose do Belmonte, Pernambuco. Operacao comercial plena desde dezembro de 2023. Concessao ate 2054.

As demonstracoes financeiras auditadas (EY, exercicio 2024) estao disponiveis neste diretorio. O `RESUMO.md` contem os fatos ja extraidos e confirmados. Este HANDOFF lista as questoes abertas.

---

## Escopo deste Documento

Investigar aspectos especificos da usina Belmonte que afetam a modelagem do BESS: estrutura contratual real, custos operacionais, capacidade exata, e divergencias entre o modelo do projeto e a operacao real.

---

## O que ja Sabemos

Fatos confirmados pela DF auditada (ver `RESUMO.md` para detalhes):

- **155 MW** de capacidade instalada total (4 centrais). O projeto usa dados do "Conj. Belmonte" no ONS com capacidade de ~50 MW para uma unidade.
- **Autoproducao por equiparacao**: a energia e destinada a RIMA Industrial S.A. (consumidor industrial), nao ao mercado spot. Contrato firmado em ago/2024.
- **Compradora liquida na CCEE**: paga R$ 4,7M em custos CCEE + R$ 0,9M em compra de energia, vs. R$ 1,6M de receita CCEE. A usina compra mais energia no curto prazo do que vende.
- **TUST de R$ 10,2M/ano** (~20% da receita liquida).
- **Custos de seguro de R$ 3,4M/ano** (~6,7% da receita liquida).
- **O&M de R$ 0,8M/ano** (contrato terceirizado).
- **Depreciacao de R$ 24,3M/ano** (taxa 3,28% a.a., prazo da concessao).
- **CAPEX total de R$ 735,3M** (~R$ 4,74M/MW ou ~US$ 820/kW).
- **Prejuizo de R$ 19,3M** em 2024, dominado por despesas financeiras (juros intercompany + debentures).

---

## Questoes de Investigacao

### Q1 -- Capacidade Instalada: 155 MW ou 50 MW?

O projeto usa dados do ONS para "Conj. Belmonte" com `capacidade_instalada_mw` que reflete os valores do dataset. A DF confirma 155 MW total para as 4 centrais.

Subquestoes:
- O dado de FC do ONS (`CJU_PEBELM`) corresponde ao conjunto de 155 MW ou a uma central individual?
- A coluna `capacidade_instalada_mw` no Consolidado ja reflete o valor correto?
- O BESS de 50 MW no modelo esta dimensionado para uma central individual ou para o conjunto? Se para o conjunto, deveria ser proporcional a 155 MW (nao 50 MW)?
- Verificar no Consolidado: qual valor aparece em `capacidade_instalada_mw`?

### Q2 -- Contrato de Autoproducao vs. Exposicao ao Spot

A DF revela que Belmonte opera sob autoproducao por equiparacao com a RIMA. O modelo do projeto assume 100% de venda no spot.

Subquestoes:
- Antes do contrato com a RIMA (fechamento em ago/2024), como Belmonte vendia energia? A operacao comercial comecou em dez/2023 -- nos primeiros 8 meses (dez/2023 a jul/2024), a energia ia para onde?
- Sob o regime de autoproducao por equiparacao, qual e a exposicao residual ao PLD? Apenas desvios (geracao - consumo contratado)?
- O contrato com a RIMA e flat (consumo constante por hora) ou segue um perfil de demanda industrial? Se flat, a exposicao noturna persiste (a usina precisa comprar a diferenca no spot).
- Os R$ 4,7M pagos a CCEE sao predominantemente compras noturnas? Ou incluem encargos setoriais, ESS (Encargos de Servicos do Sistema)?
- Para o projeto academico, qual e a melhor justificativa para manter a premissa de 100% spot? Sugestao: tratar como "valor da flexibilidade para um gerador solar exposto ao spot no Nordeste" -- cenario de referencia, nao replica da operacao real de Belmonte.

### Q3 -- TUST e Encargos: Impacto no Valor do BESS

A TUST custa R$ 10,2M/ano para a usina solar. Se o BESS for co-localizado:

Subquestoes:
- O BESS pagaria TUST adicional? Ou a TUST e sobre a capacidade de injecao no ponto de conexao (que nao muda com BESS co-localizado)?
- Se o BESS opera como "net metering" (medicao conjunta), a potencia maxima injetada pode nao mudar -- TUST permanece igual.
- Se o BESS carrega da rede (cenario futuro), haveria TUSD sobre a energia carregada?
- Quais encargos setoriais incidem sobre armazenamento? ESS, PROINFA, CDE, CCC sao cobrados sobre energia armazenada?
- O custo de CCEE (R$ 4,7M) inclui encargos que seriam evitados com BESS (ex.: compra de energia noturna eliminada)?

### Q4 -- Custos Reais como Referencia para Modelagem do BESS

A DF fornece custos operacionais reais de uma UFV utility-scale no Nordeste. Usar como benchmark:

| Custo | Valor anual (R$ mil) | R$/MW-ano |
|---|---|---|
| O&M | 798 | ~5.148 |
| Seguros | 3.410 | ~22.000 |
| TUST | 10.202 | ~65.819 |
| CCEE + compra de energia | 5.606 | ~36.168 |
| Taxas regulatorias | 721 | ~4.652 |

Subquestoes:
- O BESS adicionaria custos de O&M proprios (tipicamente US$ 5-15/kW-ano). Como isso se compara ao O&M solar?
- Seguros do BESS: baterias LFP tem risco de incendio. O premio adicional seria proporcional ao custo de seguro solar (R$ 3,4M para 155 MW)?
- O BESS reduziria os custos de CCEE (menos compra de energia no curto prazo)? Se sim, isso e um beneficio adicional alem da receita de arbitragem.

### Q5 -- Perfil Financeiro: A Usina e Rentavel Sem BESS?

A DF mostra prejuizo de R$ 19,3M em 2024. Decompondo:

- Lucro bruto: R$ 7,2M (margem bruta de 14%)
- EBITDA aproximado: R$ 7,2M - R$ 8,1M (G&A) + R$ 24,3M (depreciacao de volta) + R$ 1,3M (outras) = ~R$ 24,7M
- Despesas financeiras: R$ 18,1M

A usina gera caixa operacional (EBITDA positivo), mas o servico da divida consome tudo. Subquestoes:
- Qual e a margem EBITDA tipica de UFVs utility-scale no Brasil? Os ~48% de Belmonte sao competitivos?
- O BESS melhoraria o EBITDA em R$ 5,3M/ano (valor da Sprint 2)? Isso representaria ~21% de incremento no EBITDA -- relevante, mas insuficiente para cobrir o CAPEX do BESS em horizonte razoavel.
- A divida pesada (debentures R$ 158M + intercompany) limita a capacidade de financiar um BESS? Ou o BESS seria financiado separadamente?

### Q6 -- Garantia Fisica e Lastro de Belmonte

A DF nao menciona explicitamente a garantia fisica da usina. Investigar:

- Qual e a garantia fisica (MW medio) atribuida pelo MME a Belmonte? Tipicamente 20-30% da capacidade instalada para solar no Nordeste.
- A garantia fisica limita o volume de contratos de venda. O BESS altera a garantia fisica? (Provavelmente nao -- a ANEEL ainda nao regulamentou isso para storage.)
- O contrato de autoproducao com a RIMA esta limitado a garantia fisica?

### Q7 -- Comparacao com Premissas do Modelo

Tabela de reconciliacao entre dados reais e premissas do projeto:

| Parametro | Modelo do projeto | Dado real (DF) | Divergencia |
|---|---|---|---|
| Capacidade | 50 MW (1 central?) | 155 MW (conjunto) | Verificar dataset ONS |
| Regime de venda | 100% spot (PLD) | Autoproducao por equiparacao | Alta -- simplificacao declarada |
| TUST | Nao modelado | R$ 10,2M/ano | Custo omitido |
| Seguros | Nao modelado | R$ 3,4M/ano | Custo omitido |
| Compra de energia (deficit) | Nao modelado | R$ 5,6M/ano | BESS reduziria esse custo |
| Depreciacao solar | Nao modelado | R$ 24,3M/ano (3,28%) | Relevante para VPL |
| Carga tributaria | Nao modelada | ~13,7% da receita bruta | Custo omitido |

Cada divergencia deve ser (a) incorporada ao modelo, (b) declarada como limitacao/simplificacao, ou (c) analisada via sensibilidade.

---

## Fontes Disponiveis

- `Demonstracoes Financeiras - Belmonte I Parque Solar - 31-12-2024 (Auditado EY).pdf` (neste diretorio)
- ONS: dados de geracao verificada e FC do Conj. Belmonte
- CCEE: registros de liquidacao
- ANEEL: REAs e despachos de autorizacao
- `Sprints/1/ETL/Consolidado.parquet`: dados horarios ja processados

---

## Criterio de Conclusao

Concluido quando:
1. A capacidade real no dataset ONS estiver reconciliada com os 155 MW da DF.
2. A divergencia "100% spot vs. autoproducao" estiver documentada e justificada como premissa do modelo.
3. Os custos reais (TUST, seguros, CCEE) estiverem ao menos estimados como impacto no valor liquido do BESS.
4. A tabela de reconciliacao (Q7) estiver preenchida com decisoes (incorporar, declarar, ou analisar por sensibilidade).
