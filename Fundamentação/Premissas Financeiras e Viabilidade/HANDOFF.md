# Fundamentacao -- Premissas Financeiras e Viabilidade

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e otimizar a receita da UFV Conjunto Belmonte (PE, submercado Nordeste) via BESS, realizando arbitragem de energia no mercado spot brasileiro.

A Sprint 2 encontrou que o BESS (50 MW / 200 MWh) agrega R$ 5,27M/ano em receita de arbitragem sob informacao perfeita (upper bound). Este e o teto teorico -- a Sprint 3 (otimizacao sob incerteza) produzira valores inferiores.

Para avaliar se o BESS "fecha a conta", e necessario contrastar essa receita com o custo do investimento. Uma analise preliminar sugere que o payback simples seria da ordem de 23-25 anos -- potencialmente inviavel.

---

## Escopo deste Documento

Investigar as premissas financeiras necessarias para avaliar a viabilidade economica do BESS: CAPEX, OPEX, taxa de desconto, vida util, e receitas adicionais alem da arbitragem.

---

## O que ja Sabemos

- **CAPEX de referencia (2025)**: ~US$ 110/kWh para sistemas de 4h (BNEF/Ember). Para 200 MWh: US$ 22M (~R$ 120-130M ao cambio de ~R$ 5,80/USD).
- **Valor anual do BESS (Sprint 2)**: R$ 5,27M (IC 95%: R$ 4,77M a R$ 5,75M). Upper bound com informacao perfeita.
- **Payback simples**: R$ 125M / R$ 5,27M = ~23,7 anos.
- **Custo BESS em queda**: reducao de ~40% vs. 2023, tendencia de queda continuada (curva de aprendizado de baterias LFP).
- O modelo atual nao inclui: OPEX, degradacao, custo de reposicao, receitas de servicos ancilares, beneficios de diferimento de transmissao.

---

## Questoes de Investigacao

### Q1 — O CAPEX de US$ 110/kWh e Correto para o Brasil?

O valor BNEF e global. No Brasil, considerar:

- **Importacao**: baterias LFP sao majoritariamente fabricadas na China. Custos de importacao, frete, seguros?
- **Impostos**: II, IPI, ICMS, PIS/COFINS sobre equipamentos de armazenamento. A Lei 15.269/2025 preve incentivos fiscais?
- **BOS (Balance of System)**: inversores, transformadores, sistema de climatizacao (HVAC), construcao civil, engenharia. Tipicamente 30-50% do custo total alem das celulas.
- **Custo instalado vs. custo de celula**: US$ 110/kWh e o custo do sistema completo (celulas + BOS + instalacao) ou apenas celulas? Se for apenas celulas, o custo instalado pode ser US$ 160-200/kWh.
- **Referencia EPE**: a Empresa de Pesquisa Energetica publicou custos de referencia para leiloes de BESS? Qual valor usam?

### Q2 — Que Outras Receitas o BESS Pode Gerar?

Se arbitragem pura nao viabiliza, quais receitas adicionais existem no mercado brasileiro?

- **Reserva de potencia**: o SIN (Sistema Interligado Nacional) contrata reserva para seguranca operacional. BESS pode fornecer reserva girante/nao-girante?
- **Regulacao de frequencia**: BESS e tecnicamente superior para resposta rapida de frequencia. O ONS contrata esse servico? Quanto paga?
- **Diferimento de reforco de transmissao**: se o BESS alivia congestionamento local, evita investimento em nova linha. Esse beneficio e remuneravel?
- **Contratos de capacidade**: o BESS pode vender lastro/capacidade em leiloes de capacidade?
- **Reducao de perdas de transmissao**: despachar localmente (BESS) vs. importar do Sudeste -- ha economia de perdas?
- **Receita de curtailment evitado**: se o BESS absorve energia que seria cortada, essa energia tem custo zero de "combustivel". Qual e o valor incremental?

### Q3 — Qual Taxa de Desconto Usar?

Para calcular VPL e payback descontado:

- **WACC de projetos de energia renovavel no Brasil**: estimativas tipicas de 8-12% real (acima da SELIC real).
- **Risco do BESS**: tecnologia relativamente nova no Brasil, risco regulatorio (regras em definicao), risco de mercado (PLD futuro incerto). O premio de risco para BESS e maior que para a usina solar em si?
- **Financiamento BNDES**: existem linhas especificas para armazenamento? A que taxa?
- **Comparacao internacional**: qual WACC projetos de BESS usam em mercados maduros (EUA, Europa, Australia)?

### Q4 — Vida Util e Substituicao

- **Vida util de baterias LFP**: fabricantes garantem 15-20 anos ou 4.000-6.000 ciclos equivalentes (o que vier primeiro). Com ~365 ciclos/ano, 4.000 ciclos = ~11 anos. 6.000 ciclos = ~16 anos.
- **End-of-life (EoL)**: definido tipicamente como 80% da capacidade nominal. Aos 80%, a bateria ainda funciona, mas com capacidade reduzida. O modelo deveria simular a receita decrescente ao longo da vida?
- **Substituicao de modulos**: trocar os modulos de bateria no ano 10-12 e comum em projetos de 20-25 anos. Qual o custo de substituicao (tipicamente 50-60% do CAPEX original, em valores nominais, mas o custo de baterias tera caido)?
- **Valor residual**: a bateria degradada tem valor de revenda (second-life para aplicacoes estacionarias menos exigentes)?

### Q5 — Payback Simples vs. VPL vs. TIR

O payback simples de ~24 anos e informativo, mas nao e a metrica de decisao. Investigar:

- **VPL com fluxo de caixa projetado**: receita anual do BESS (decrescente com degradacao) - OPEX anual - substituicao de modulos, descontado ao WACC, contra CAPEX inicial.
- **TIR do projeto BESS incremental**: qual a taxa de retorno que iguala VPL = 0?
- **Analise de sensibilidade cruzada**: como o VPL varia com (i) CAPEX (cenarios: US$ 80, 110, 150/kWh), (ii) eficiencia (85%, 90%, 95%), (iii) receita adicional (ancilares, curtailment)?
- **Break-even de CAPEX**: a que custo de bateria (US$/kWh) o BESS se viabiliza apenas com arbitragem?

### Q6 — OPEX e Custos Operacionais

- **O&M fixo**: tipicamente US$ 5-15/kW-ano para BESS utility-scale. Para 50 MW: US$ 250k-750k/ano.
- **Seguro**: baterias de litio tem risco de incendio (embora LFP seja mais segura que NMC). Custo de seguro?
- **Climatizacao (HVAC)**: no Nordeste, sistema de refrigeracao ativo consome energia e tem custo de manutencao.
- **Substituicao de componentes**: inversores (vida util ~10-15 anos), sistema de gerenciamento (BMS).
- **Custo de conexao e uso da rede**: TUSD/TUST para o BESS? Encargos setoriais?

### Q7 — A Conclusao "Nao Viabiliza com Arbitragem Pura" e Valida?

Se o payback excede a vida util da bateria, a conclusao natural e que arbitragem pura nao justifica o investimento. Isso e um resultado negativo -- mas e informativo e valido academicamente.

Subquestoes:
- Outros estudos chegaram a mesma conclusao para o mercado brasileiro? (O paper IEEE 2020 citado no README pode ter evidencia)
- Em quais mercados internacionais a arbitragem pura viabiliza BESS? O que e diferente la (spread maior, capacidade de carga da rede, regulacao mais favoravel)?
- Qual e o "gap de viabilidade"? Se a receita precisa ser 3x maior para viabilizar, quais combinacoes de receitas adicionais fechariam a conta?
- Projecoes futuras: se o spread do PLD aumentar com mais solar no sistema (canibalizacao crescente), e o CAPEX do BESS continuar caindo, em que ano os projetos se tornam viaveis?

---

## Fontes Sugeridas

- BNEF: Global Energy Storage Outlook (custos, projecoes)
- Ember: Global Electricity Review (custos de BESS por regiao)
- EPE: custos de referencia para leiloes de energia e armazenamento no Brasil
- BNDES: linhas de financiamento para armazenamento
- NREL: Annual Technology Baseline (ATB) -- custos de BESS com projecoes
- Lazard: Levelized Cost of Storage (LCOS) -- referencia global
- IEEE 2020 (citado no README): analise economica de BESS com PLD horario brasileiro
- Energy (2024) (citado no README): impacto da degradacao na politica otima

---

## Criterio de Conclusao

Concluido quando:
1. O CAPEX de referencia estiver validado para o contexto brasileiro (nao apenas o valor global BNEF).
2. As receitas adicionais potenciais estiverem listadas com estimativas de magnitude.
3. Um VPL ou TIR preliminar estiver calculado com premissas explicitas.
4. A conclusao sobre viabilidade (ou inviabilidade) estiver fundamentada e contextualizada.
5. O "gap de viabilidade" estiver quantificado -- quanto falta para fechar a conta.
