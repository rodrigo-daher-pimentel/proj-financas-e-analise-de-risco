# Fundamentacao -- Enquadramento Regulatorio

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e otimizar a receita da UFV Conjunto Belmonte (PE, submercado Nordeste) via BESS, realizando arbitragem de energia no mercado spot brasileiro.

O projeto modela um BESS de 50 MW / 200 MWh co-localizado com a usina solar, que carrega com geracao propria e descarrega nas horas de PLD alto. Para que os resultados do modelo sejam operacionalmente relevantes, as premissas devem estar alinhadas -- ou explicitamente desalinhadas -- com o arcabouco regulatorio vigente.

---

## Escopo deste Documento

Investigar o enquadramento regulatorio de sistemas de armazenamento de energia (BESS) no Brasil, identificando o que e permitido, o que esta em definicao, e quais premissas do projeto precisam ser declaradas como hipoteses regulatorias.

---

## O que ja Sabemos

- **Lei 15.269/2025** (Marco Legal do Armazenamento): sancionada em abril de 2025. Define armazenamento como atividade regulada distinta (nao e geracao, transmissao ou distribuicao). Permite participacao em leiloes e mercado livre. Delega regulamentacao detalhada a ANEEL e MME.
- **Regulamentacao ANEEL**: em elaboracao (mid-2025). Regras de medicao, tarifa, liquidacao na CCEE ainda nao estavam finalizadas.
- **Leiloes de BESS**: primeiro leilao previsto para 2025-2026 (Leilao de Reserva de Capacidade). Requisitos discutidos: minimo 30 MW, 1-4h de duracao, eficiencia acima de 80-85%.
- **Carga pela rede vs. geracao propria**: questao em aberto. Carregar da rede levanta questoes de TUSD/TUST, encargos, ICMS. O projeto assume carga apenas com geracao propria.
- **Medicao**: se conjunta (injecao liquida) ou separada (BESS como agente independente) ainda depende de regulamentacao.

---

## Questoes de Investigacao

### Q1 — O que a Lei 15.269/2025 Permite Explicitamente?

Ler o texto integral da lei e identificar:
- Quais atividades o armazenamento pode realizar? (arbitragem, servicos ancilares, reserva de capacidade, diferimento de transmissao)
- Ha restricao sobre co-localizacao com geracao?
- A lei distingue armazenamento "behind the meter" vs. "front of the meter"?
- Quais incentivos fiscais sao previstos (isencao de TUSD, reducao de encargos)?
- Qual e o prazo para a ANEEL regulamentar?

### Q2 — Regras de Medicao e Liquidacao na CCEE

A forma como o BESS e medido determina como ele participa do mercado:

- **Medicao conjunta (net metering)**: BESS + UFV sao medidos no ponto de conexao com a rede. O que a rede "ve" e a injecao liquida. Nesse caso, a arbitragem e implicita -- a usina parece gerar menos de dia e mais de noite. Simplicidade operacional, mas o BESS nao e um agente separado.
- **Medicao separada**: BESS tem medidor proprio e registro na CCEE como agente. Pode comprar e vender energia independentemente. Mais flexibilidade, mas mais complexidade regulatoria.

Qual modelo a ANEEL esta inclinada a adotar? Como isso afeta o projeto?

### Q3 — Tributacao da Energia Armazenada

Se o BESS carrega energia e depois descarrega, a energia passa por duas "transacoes":
- Carga: energia "comprada" (da propria usina ou da rede)
- Descarga: energia "vendida" no mercado

Questoes tributarias:
- ICMS incide sobre a carga, a descarga, ou ambas? Ha bitributacao?
- PIS/COFINS: idem.
- TUSD/TUST: a energia carregada paga tarifa de uso da rede? E a descarregada?
- A reforma tributaria (IBS/CBS) altera o tratamento do armazenamento?
- Esses custos tributarios podem inviabilizar a arbitragem mesmo se o spread bruto do PLD for positivo?

### Q4 — Servicos Ancilares e Reserva de Capacidade

Alem de arbitragem de energia, o BESS pode fornecer:

- **Regulacao de frequencia**: resposta rapida (milissegundos) a desvios de frequencia do sistema. O ONS contrata esse servico? Como? Quanto paga?
- **Reserva girante/nao-girante**: capacidade disponivel para ser acionada em contingencias. O BESS se qualifica?
- **Black start**: capacidade de reestabelecer o sistema apos apagao. Relevante para BESS?
- **Inercia sintetica**: compensacao da falta de inercia mecanica de renovaveis. Regulamentada no Brasil?

Investigar: qual e o valor estimado desses servicos (R$/MW-ano ou R$/MWh) e como eles se comparam com a receita de arbitragem?

### Q5 — Premissas Regulatorias do Projeto

Listar explicitamente as premissas regulatorias adotadas no modelo e classificar cada uma:

| Premissa | Status regulatorio | Risco |
|---|---|---|
| BESS co-localizado com UFV | Permitido pela Lei 15.269 | Baixo |
| Carga apenas com geracao propria | Premissa conservadora, sem impedimento legal | Baixo |
| Venda de energia descarregada no spot (PLD) | Depende de regras de liquidacao CCEE | Medio |
| Sem custo de TUSD/TUST no armazenamento | Depende de regulamentacao ANEEL | Alto |
| Sem encargos setoriais sobre energia armazenada | Idem | Alto |
| BESS pode operar livremente hora a hora | Depende de restricoes operacionais do ONS | Medio |

Essas premissas devem ser declaradas no relatorio final como hipoteses do modelo.

### Q6 — Experiencia Internacional Comparada

Como outros paises regulamentam BESS co-localizado com solar?

- **EUA (FERC Order 841)**: obriga mercados organizados a remover barreiras para storage. ITC (Investment Tax Credit) de 30-50% para BESS.
- **Australia (NEM)**: BESS participa como gerador/carga no mercado spot. Regras de medicao separada. Receitas de FCAS (ancilares) frequentemente superam arbitragem.
- **Europa (Clean Energy Package)**: define storage como categoria separada. Proibe dupla tributacao de energia armazenada.
- **Chile**: piloto de BESS + solar no deserto de Atacama. Regulacao inspirada no modelo americano.

O Brasil esta mais avancado ou atrasado em relacao a esses mercados?

---

## Fontes Sugeridas

- Texto integral da Lei 15.269/2025
- ANEEL: audiencias publicas e notas tecnicas sobre armazenamento (2024-2025)
- CCEE: documentos sobre regras de liquidacao para armazenamento
- MME: portarias e decretos regulamentadores
- EPE: estudos tecnicos sobre leiloes de BESS
- ABEEolica / ABSOLAR: posicionamento do setor sobre regulacao de storage
- Canal Solar, MegaWhat: cobertura regulatoria
- FERC Order 841 (EUA), AEMO rules (Australia): benchmarks internacionais

---

## Criterio de Conclusao

Concluido quando:
1. As premissas regulatorias do modelo estiverem listadas e classificadas por risco.
2. O que a Lei 15.269 permite vs. o que depende de regulamentacao ANEEL estiver claro.
3. Os custos tributarios potenciais (ICMS, TUSD, encargos) estiverem ao menos estimados.
4. Uma secao de "premissas e limitacoes regulatorias" estiver pronta para o relatorio final.
