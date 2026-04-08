# Fundamentacao -- Modelagem do BESS

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e otimizar a receita da UFV Conjunto Belmonte (PE, submercado Nordeste) via BESS, realizando arbitragem de energia no mercado spot brasileiro.

O BESS no modelo atual tem os seguintes parametros fixos:

| Parametro | Simbolo | Valor |
|---|---|---|
| Potencia maxima | P_max | 50 MW |
| Capacidade de armazenamento | E_max | 200 MWh (4h de duracao) |
| Estado de carga minimo | SoC_min | 20 MWh (10%) |
| Estado de carga inicial/final | SoC_init | 100 MWh (50%) |
| Eficiencia de carga | eta_c | 0,95 |
| Eficiencia de descarga | eta_d | 0,95 |
| Eficiencia round-trip | eta_rt | ~0,90 |

A Sprint 2 resolveu um LP de 24 horas para cada dia historico (980 dias). Restricoes incluem: dinamica do SoC, limites de potencia, carga limitada pela geracao propria, venda nao negativa, e ciclagem diaria (SoC(0) = SoC(23)). Nao ha modelagem de degradacao.

Resultado: valor anual do BESS de R$ 5,27M (upper bound com informacao perfeita).

---

## Escopo deste Documento

Examinar criticamente cada premissa da modelagem do BESS: quais sao realistas, quais sao simplificacoes com impacto material, e quais parametros merecem analise de sensibilidade.

---

## O que ja Sabemos

- O dimensionamento (50 MW / 200 MWh / 4h) segue o padrao utility-scale de referencia. A potencia iguala a capacidade instalada da usina. A duracao de 4h esta alinhada com a Lei 15.269/2025 (requisito minimo para leiloes).
- A eficiencia round-trip de ~90% e tipica de baterias de litio-ferro-fosfato (LFP) em condicoes ideais.
- A restricao `p_c(t) <= G(t)` impede que a bateria carregue da rede -- apenas da geracao propria.
- A restricao `SoC(0) = SoC(23)` forca ciclagem diaria completa.
- O modelo nao penaliza degradacao (cada ciclo e "gratis").
- Nao ha restricao de nao-simultaneidade explicita (p_c e p_d podem ser ambos positivos), mas o solver naturalmente nao faz isso em um LP de maximizacao (seria subotimo).

---

## Questoes de Investigacao

### Q1 — Restricao de Carga pela Geracao Propria: Regulatoria ou Modelagem?

O LP impoe `p_c(t) <= G(t)` -- a bateria so carrega com energia da usina. Investigar:

- Isso e uma restricao regulatoria real (ANEEL/CCEE) ou uma escolha de modelagem conservadora?
- Se a bateria pudesse carregar da rede (comprar a PLD baixo e vender a PLD alto), o valor da arbitragem seria substancialmente maior?
- Quais sao as implicacoes de carregar da rede: TUSD/TUST sobre energia carregada, encargos setoriais, ICMS?
- Para o projeto academico, qual premissa e mais defensavel? Carregar apenas com geracao propria simplifica e evita questoes tributarias -- mas subestima o valor teorico do BESS.
- Cenario hibrido: e se a bateria carrega da rede apenas quando o PLD esta abaixo de um threshold? Isso e modelavel como extensao?

### Q2 — Eficiencia Round-Trip: 90% e Realista?

O modelo usa eta_c = eta_d = 0,95 (round-trip ~90,25%). Investigar:

- **Eficiencia nominal vs. real**: fabricantes reportam 92-95% em condicoes laboratoriais. Em campo, com auxiliares, climatizacao, inversores e transformadores, a eficiencia cai para 82-88% (NREL, 2023).
- **Variacao com C-rate**: carregar/descarregar a potencia maxima (1C para sistema de 1h, 0,25C para sistema de 4h) afeta a eficiencia? Sistemas de 4h operam em C-rates baixos -- eficiencia tende a ser melhor.
- **Variacao com temperatura**: Belmonte esta no semiarido de Pernambuco, com temperaturas que podem ultrapassar 40C. Baterias LFP perdem eficiencia e vida util em temperaturas elevadas. Quanto?
- **Variacao com envelhecimento**: a eficiencia degrada ao longo da vida util? (Sim, tipicamente 1-3% de perda de eficiencia em 10 anos)
- **Analise de sensibilidade**: qual e o impacto no valor anual do BESS para eta_rt = {80%, 85%, 90%, 95%}? Isso pode ser calculado re-rodando os 980 LPs com parametros alterados.

### Q3 — Degradacao: O Elefante na Sala

O modelo atual trata cada ciclo como gratuito. Na realidade, cada ciclo reduz a capacidade e a eficiencia da bateria.

Subquestoes:
- **Mecanismos de degradacao**: ciclica (proporcional a energia processada) vs. calendaria (proporcional ao tempo). Qual domina em um BESS de arbitragem que faz ~1 ciclo/dia?
- **Taxa de degradacao LFP**: literatura indica ~0,02-0,05% de perda de capacidade por ciclo completo equivalente. Em 365 ciclos/ano, isso e 7-18% de perda por ano? Ou o calculo e diferente (ciclos parciais contam menos)?
- **Custo equivalente de degradacao**: se uma bateria de US$ 22M (200 MWh) perde 20% de capacidade em 10 anos (3.650 ciclos), o custo por MWh ciclado e da ordem de US$ 22M * 20% / (200 MWh * 3.650 ciclos) = ~US$ 6/MWh. Isso e material? Como se compara com o spread medio capturado pelo BESS?
- **Modelagem no LP**: como incorporar degradacao no LP? Opcoes:
  - Custo linear por MWh throughput na funcao objetivo (simples)
  - Reducao de E_max ao longo dos dias (dinamica, mais complexa)
  - Restricao de ciclos maximos por dia (simplificacao grosseira)
- **Referencia**: o paper Energy (2024) citado no README mostra que degradacao altera significativamente a politica otima de despacho. Qual e a magnitude da diferenca?

### Q4 — Ciclagem Diaria Fixa: Quanto Valor Multi-Dia Estamos Perdendo?

A restricao SoC(0) = SoC(23) = SoC_init impede arbitragem entre dias. Investigar:

- Existe spread inter-dia significativo no PLD do Nordeste? (ex.: PLD de sexta baixo, PLD de segunda alto)
- Relaxar a restricao para SoC(0) = SoC(T_final) ao longo de uma semana ou mes aumentaria o valor do BESS? Em quanto?
- A ciclagem diaria e uma simplificacao computacional (permite decompor o problema em 980 LPs independentes) ou tem justificativa operacional (a bateria precisa estar "pronta" todo dia)?
- Se a Sprint 3 usa programacao estocastica com horizonte de 24h, a ciclagem diaria e mantida. Mas se o horizonte for estendido para 48h ou 168h (semanal), a restricao seria relaxada naturalmente.

### Q5 — Nao-Simultaneidade de Carga e Descarga

O LP atual nao tem restricao explicita impedindo p_c(t) > 0 e p_d(t) > 0 simultaneamente. Na pratica, o solver nunca faz isso (seria subotimo). Mas:

- Em modelos estocasticos com CVaR, o solver pode achar otimo carregar e descarregar simultaneamente em alguns cenarios (por efeitos de hedging na funcao objetivo)? Se sim, e necessaria uma restricao binaria (o que transforma o LP em MILP).
- A formulacao padrao na literatura usa variaveis binarias delta_c(t), delta_d(t) com delta_c(t) + delta_d(t) <= 1? Ou confia na relaxacao LP?

### Q6 — Dimensionamento Otimo vs. Fixo

Na Sprint 2, P_max e E_max sao parametros fixos. Na formulacao completa de dois estagios (README), eles seriam variaveis de primeiro estagio.

Subquestoes:
- O dimensionamento de 50 MW / 200 MWh / 4h e otimo, ou a relacao custo-beneficio seria melhor com uma bateria menor (ex.: 25 MW / 100 MWh)?
- A analise de sensibilidade ao tamanho do BESS (ex.: variar E_max de 50 a 400 MWh) mostraria uma curva de retorno marginal decrescente?
- Isso e computavel com os dados e modelo atuais: basta re-rodar os 980 LPs com diferentes valores de E_max/P_max.

---

## Fontes Sugeridas

- NREL: "Grid-Scale Battery Storage Performance" (relatorios anuais de eficiencia em campo)
- BNEF / Ember: custos de referencia para BESS utility-scale
- Energy (2024): paper sobre degradacao e politica otima de despacho (citado no README)
- Fabricantes (CATL, BYD, Tesla): datasheets de eficiencia e degradacao para sistemas LFP
- IEEE: Krishnamurthy et al. (2018) e Moazeni et al. (2015) para modelagem de BESS em otimizacao estocastica

---

## Criterio de Conclusao

Concluido quando:
1. Cada premissa do modelo (eficiencia, degradacao, ciclagem diaria, carga propria) estiver classificada como "realista", "conservadora" ou "otimista" com justificativa.
2. A sensibilidade do valor do BESS aos parametros criticos (eficiencia, degradacao, tamanho) estiver ao menos estimada qualitativamente.
3. As premissas do projeto estiverem defensaveis para apresentacao academica.
