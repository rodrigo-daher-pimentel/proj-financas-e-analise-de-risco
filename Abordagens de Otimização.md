# Abordagens de Otimização — Despacho e Arbitragem BESS + UFV Belmonte

## 1. Contexto do Problema

A UFV Conjunto Belmonte (Pernambuco, submercado Nordeste) possui geração solar com perfil intradiário concentrado entre 6h e 18h. O PLD horário do Nordeste apresenta volatilidade intradiária significativa — tipicamente mais baixo durante o pico solar (excesso de oferta renovável) e mais alto no horário de ponta (18h–21h). Um sistema de armazenamento por baterias (BESS) acoplado à usina permite deslocar temporalmente a energia gerada: armazenar em horários de PLD baixo e despachar em horários de PLD alto, capturando o spread intradiário.

A pergunta central: **qual a estratégia ótima de carga/descarga da bateria, hora a hora, que maximiza a receita considerando a incerteza conjunta do PLD e da geração solar?**

### Dados disponíveis

| Dataset | Granularidade | Período | Registros |
|---|---|---|---|
| PLD horário (CCEE) — submercado Nordeste | Horária | jul/2023 – mar/2026 | ~46.000 |
| Fator de Capacidade (ONS) — Conj. Belmonte | Horária | jul/2023 – mar/2026 | ~23.500 |
| Consolidado (merge PLD × FC) | Horária | jul/2023 – mar/2026 | 23.520 |

Colunas do Consolidado: `data`, `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw`, `pld_rs_mwh`.

### Parâmetros do BESS

| Parâmetro | Símbolo | Valor | Descrição |
|---|---|---|---|
| Potência máxima | P_max | 50 MW | Potência de carga/descarga (= capacidade instalada da usina) |
| Capacidade de armazenamento | E_max | 200 MWh | 4 horas de duração a potência máxima |
| Estado de carga mínimo | SoC_min | 20 MWh (10%) | Limite inferior para preservar vida útil |
| Eficiência de carga | eta_c | 0,95 | Perdas na conversão AC → DC → bateria |
| Eficiência de descarga | eta_d | 0,95 | Perdas na conversão bateria → DC → AC |
| Eficiência round-trip | eta_rt | ~0,90 | eta_c × eta_d — **upper bound nominal** |

**Nota sobre eficiência**: o valor eta_rt = 90% é uma estimativa otimista baseada em especificações de fabricantes. O NREL ATB 2024 adota **85%** como referência para BESS utility-scale. Dados de campo (Accure, 100+ sites) reportam **70–80%** em operação real, com perdas parasíticas (HVAC, BMS, conversores) consumindo 5–10% adicionais. O semiárido pernambucano (temperaturas > 40 °C) agrava o consumo de HVAC. A Sprint 2 usa 90% como upper bound; análises de sensibilidade com eta_rt ∈ {80%, 85%, 90%} são recomendadas.
| Estado de carga inicial | SoC_0 | 100 MWh (50%) | Ciclagem diária: SoC(0) = SoC(23) |

---

## 2. Enquadramento Teórico

O problema se enquadra na classe de **decisões sob incerteza com recurso em dois estágios** (Aula 5, ENG 1515).

| Componente | Formulação geral (Aula 5) | Interpretação BESS |
|---|---|---|
| Decisão de 1º estágio (**x**) | Decisões tomadas antes da realização da incerteza | Política de despacho day-ahead ou dimensionamento do BESS |
| Incerteza (**ξ**) | Variáveis aleatórias definidas em (Ω, F) | Realização conjunta horária de (PLD_t, FC_t) |
| Decisão de 2º estágio (**y**) | Recurso: decisões após observar ξ, condicionadas em x | Carga/descarga efetiva em cada hora, venda no mercado spot |
| Funcional V | Quantifica o valor do segundo estágio | E[Receita] ou E[Receita] − λ·CVaR (com controle de risco) |

A formulação geral do problema dois estágios linear com recurso (Definição 2, Aula 5):

```
min { c^T x + V(Q(x, ξ)) | Ax = b, x ≥ 0 }

onde Q(x, ξ) = min { q^T y | Wy = h − Tx, y ≥ 0 }
```

No contexto do BESS, invertemos para maximização da receita e o vetor ξ contém as realizações horárias de PLD e geração.

---

## 3. Abordagem A — Modelo Simplificado (Informação Perfeita)

### Conceito

Resolver um LP determinístico de 24 horas para **cada dia histórico** do Consolidado, assumindo que PLD e geração são conhecidos (informação perfeita). Equivale ao caso `V(min{cx + Q(x,d) | 0 ≤ x ≤ u})` da Aula 5, página 7 — o decisor conhece a realização da incerteza antes de agir.

Essa abordagem produz um **upper bound** da receita de arbitragem: nenhuma estratégia operacional real pode superar sistematicamente a receita obtida sob informação perfeita.

### Formulação — LP diário

Para cada dia `d` do Consolidado, com horas `t = 0, ..., 23`:

**Dados conhecidos** (realizações históricas):
- `PLD(t)`: preço spot na hora t (R$/MWh)
- `G(t)`: geração verificada na hora t (MW)

**Variáveis de decisão**:
- `p_c(t)`: potência de carga da bateria na hora t (MW)
- `p_d(t)`: potência de descarga na hora t (MW)
- `SoC(t)`: estado de carga no início da hora t (MWh)

**Função objetivo** — maximizar receita diária:

```
max  Σ_t  PLD(t) · [ G(t) − p_c(t) + p_d(t) ]
```

A usina vende `G(t)` no spot. A bateria retira `p_c(t)` da venda (carrega) e adiciona `p_d(t)` (descarrega).

**Restrições**:

```
SoC(t+1) = SoC(t) + eta_c · p_c(t) − p_d(t) / eta_d       ∀ t = 0,...,22
SoC_min  ≤ SoC(t) ≤ SoC_max                                 ∀ t = 0,...,23
0 ≤ p_c(t) ≤ P_max                                           ∀ t
0 ≤ p_d(t) ≤ P_max                                           ∀ t
p_c(t) ≤ G(t)                                                ∀ t  (carrega apenas com geração própria)
G(t) − p_c(t) + p_d(t) ≥ 0                                   ∀ t  (venda não negativa)
SoC(0) = SoC_init
SoC(23) = SoC_init                                            (ciclagem diária)
```

**Dimensão**: 72 variáveis (24 × 3) e ~168 restrições por dia. Resolvível em milissegundos por qualquer solver LP.

### Tratamento da sazonalidade

A receita de arbitragem não é estacionária ao longo do ano. O spread intradiário do PLD e o perfil de geração solar variam com o regime hidrológico e a irradiação sazonal. Três regimes aproximados no Nordeste:

| Período | Características | Impacto na arbitragem |
|---|---|---|
| Verão / chuvoso (dez–abr) | Alta irradiação, reservatórios cheios, PLD tendencialmente baixo | Geração alta, spread potencialmente menor |
| Inverno / seco (mai–ago) | Irradiação menor, reservatórios esvaziando, PLD em alta | Geração menor, spread potencialmente maior |
| Transição (set–nov) | Reservatórios no mínimo, PLD volátil, curtailment solar elevado | Alta volatilidade, oportunidades e riscos extremos |

Misturar receitas de todos os meses em uma média global dilui esses padrões e produz métricas que não representam nenhum regime individual. A solução: **otimizar por dia, analisar por mês**.

```
Para cada dia d:
    R*(d)     ← receita ótima com bateria (LP)
    R_base(d) ← receita sem bateria = Σ_t PLD(t) · G(t)

Para cada mês m:
    E[R* | m],  Var[R* | m]
    VaR_α[R* | m],  CVaR_α[R* | m]
    Delta(m) = E[R* | m] − E[R_base | m]
```

Isso produz 12 perfis mensais com métricas de risco independentes, preservando a estrutura sazonal dos dados.

### Métricas de avaliação

| Métrica | Definição | Referência |
|---|---|---|
| Receita baseline R_base(d) | Σ_t PLD(t) · G(t) — vender toda geração no spot | — |
| Receita ótima R*(d) | Solução do LP diário | — |
| Delta(d) = R*(d) − R_base(d) | Valor adicionado pela bateria no dia d | — |
| E[R*] por mês | Receita média mensal com bateria | Valor Esperado (Aula 5) |
| VaR_α(R*) por mês | Pior receita diária ao nível (1−α), por mês | Aula 11, Definição 2 |
| CVaR_α(R*) por mês | Média das receitas abaixo do VaR, por mês | Aula 11, Definição 4 |
| Receita anualizada | Σ_m [ E[R* | m] × dias(m) ] | Soma ponderada, não média global |

### Limitações

- **Upper bound**: informação perfeita não é operacionalmente realizável. A receita real será inferior.
- **Sem otimização sob risco**: o CVaR é calculado a posteriori, não influencia a decisão de despacho.
- **Ciclagem diária fixa**: SoC(0) = SoC(23) impede arbitragem multi-dia.
- **Sem degradação**: não penaliza ciclagem excessiva da bateria.

---

## 4. Abordagem B — Modelo Estocástico Completo (SAA + CVaR)

### Conceito

Incorporar a incerteza diretamente na otimização, usando Sample Average Approximation (Aula 7) para discretizar o espaço amostral e CVaR (Aula 11) como medida de risco na função objetivo. A decisão de 1º estágio é tomada **antes** de conhecer a realização do PLD e da geração; o 2º estágio (despacho horário) se ajusta a cada cenário.

Essa abordagem resolve o problema estocástico dois estágios conforme a Definição 1 da Aula 7, onde o funcional V combina valor esperado com penalização de risco.

### Geração de cenários (SAA)

A integral multidimensional E[Q(x, ξ)] é substituída por um somatório sobre S cenários amostrados:

```
V(Q(x, ξ)) = E[Q(x, ξ)] ≈ (1/S) · Σ_{s=1}^{S} Q(x, ξ(s))
```

Cada cenário `s` é um vetor de 24 realizações horárias conjuntas (PLD_t, FC_t), amostrado do Consolidado.

**Abordagem recomendada: reamostragem de dias inteiros com estratificação mensal.** Cada dia histórico (bloco de 24h) é tratado como unidade indivisível — preserva integralmente a autocorrelação intradiária do PLD, a correlação cruzada PLD × FC e o perfil solar. O Bootstrap B da Sprint 2 demonstrou empiricamente que amostrar horas independentes destrói a estrutura temporal e infla o valor do BESS em 4,6×.

A estratificação por mês garante que a sazonalidade (hidrologia, irradiação, curtailment) seja respeitada sem necessidade de modelagem paramétrica. Sorteia-se com reposição dentro de cada mês ou estação, compondo S cenários representativos.

Alternativas consideradas e descartadas:
- **Moving Block Bootstrap (blocos multi-dia)**: captura dependência inter-dia, mas BESS de 4h opera em ciclo diário — o ganho marginal é estimado em 2–5%
- **Modelo paramétrico (ARIMA, cópulas)**: mais flexível, mas com 980 dias o risco de sobreajuste é relevante e a complexidade não se justifica para o escopo acadêmico

Conforme a Aula 7, à medida que S cresce, a solução aproximada converge para a solução real (taxa O(N^{−1/2})). Com 980 dias históricos disponíveis, o LP extenso com S = 980 cenários gera ~70.000 variáveis — tratável pelo HiGHS em segundos. Recomenda-se testar convergência incremental (S = 100, 200, 500, 980) e verificar estabilidade da função objetivo (critério: variação < 1% entre incrementos).

### Formulação — LP estocástico com CVaR

**Variáveis de 1º estágio** — duas formulações possíveis:

- **Formulação de dimensionamento** (aderente à Definição 2, Aula 5): `x = (P_max, E_max)` como variáveis de decisão, com custo de investimento anualizado na função objetivo. O 2º estágio otimiza o despacho horário para cada cenário, condicionado à capacidade escolhida. Essa formulação responde "qual o tamanho ótimo da bateria?" e permite construir a curva de retorno marginal por tamanho.
- **Formulação de despacho** (parâmetros fixos): `P_max` e `E_max` são dados. Todas as decisões são de 2º estágio. O modelo otimiza a política média de despacho sobre os cenários. Equivale ao caso sem decisão "aqui e agora" — útil para avaliar uma configuração específica (50 MW / 200 MWh) sob incerteza. O dimensionamento é explorado via análise de sensibilidade paramétrica.

Para a Sprint 3, a formulação de despacho com parâmetros fixos é computacionalmente mais simples e suficiente se acompanhada de sensibilidade ao tamanho. A formulação de dimensionamento é a extensão natural.

**Variáveis de 2º estágio** (indexadas por cenário s e hora t):
- `p_c(t,s)`, `p_d(t,s)`, `SoC(t,s)`: despacho da bateria no cenário s

**Variáveis auxiliares para CVaR**:
- `z`: variável que representa o VaR (escalar)
- `u(s)`: excesso de perda no cenário s (≥ 0)

**Função objetivo** — maximizar retorno ajustado ao risco:

```
max  (1−λ) · (1/S) · Σ_s R(s)  −  λ · [ z + (1/(S·(1−α))) · Σ_s u(s) ]
```

onde `R(s) = Σ_t PLD(t,s) · [G(t,s) − p_c(t,s) + p_d(t,s)]` e λ ∈ [0,1] controla o trade-off retorno vs. risco.

**Restrições de CVaR** (linearização de Rockafellar & Uryasev, formulação via CVaR de perda L = −R):
```
u(s) ≥ −R(s) − z          ∀ s
u(s) ≥ 0                   ∀ s
```

**Nota sobre convenção de sinais**: esta formulação usa CVaR de perda (L = −R) com z representando o VaR da perda. A formulação equivalente via CVaR de receita (usada no `Sprints/3/HANDOFF.md`) substitui z_aqui = −z_handoff e u(s) ≥ z_handoff − R(s). Ambas produzem o mesmo LP. **Para implementação, seguir a convenção do HANDOFF da Sprint 3** (CVaR de receita, mais intuitiva).

**Restrições físicas da bateria**: idênticas à Abordagem A, replicadas para cada cenário s.

**Dimensão**: para S cenários de 24 horas, o LP possui O(72·S) variáveis e O(168·S) restrições, mais as 2S+1 variáveis/restrições do CVaR. Com S = 980 (todos os dias históricos): ~70.000 variáveis e ~165.000 restrições — tratável pelo HiGHS em segundos.

### Análises adicionais

| Análise | Descrição | Referência |
|---|---|---|
| Convergência SAA | Receita ótima vs. número de cenários S | Aula 7, gráfico pág. 8 |
| VSS (Valor da Solução Estocástica) | Diferença entre solução estocástica e determinística (usando E[ξ]) | Aula 7, pág. 8 |
| Fronteira eficiente retorno-risco | Variar λ ∈ [0,1] e traçar E[R] vs. CVaR | Análogo à fronteira de Markowitz (Aula 8) |

### Extensão: degradação como custo linear

O modelo base não penaliza ciclagem. Na prática, cada MWh processado reduz a capacidade da bateria. Para LFP, a taxa de degradação é ~0,02% de capacidade por ciclo completo, resultando em custo estimado de ~R$ 110/MWh de throughput (ver `Premissas do Modelo.md`).

Incorporação simples: adicionar custo de degradação `c_deg` (R$/MWh) como penalidade linear por energia processada:

```
max  Σ_t PLD(t) · [G(t) − p_c(t) + p_d(t)] − c_deg · [p_c(t) + p_d(t)]
```

O efeito é direto: ciclos com spread líquido inferior a `c_deg` deixam de ser executados. Se `c_deg ≈ R$ 110/MWh` e o spread médio capturado for inferior a esse valor, o ciclo marginal destrói valor. Essa extensão transforma a decisão de despacho: a bateria só cicla quando o spread justifica o desgaste.

### Limitações

- Requer geração de cenários representativos (garbage in, garbage out).
- Computacionalmente mais intensivo (LP grande, mas tratável).
- A qualidade da solução depende da representatividade amostral de Ω^d em relação a Ω.
- Horizonte de dados (980 dias, ~2,7 anos) não cobre um ciclo hidrológico completo (5–7 anos). Resultados devem ser interpretados como condicionais ao período amostrado (jul/2023 – mar/2026).

---

## 5. Comparação entre Abordagens

| Aspecto | A — Simplificado | B — Estocástico Completo |
|---|---|---|
| Incerteza na otimização | Não (LP determinístico por dia) | Sim (cenários dentro do LP) |
| CVaR | Calculado a posteriori sobre receitas | Na função objetivo (influencia despacho) |
| Geração de cenários | Desnecessária | Reamostragem de dias inteiros, estratificada por mês |
| Complexidade computacional | ~980 LPs pequenos (triviais) | 1 LP grande (~70k variáveis para S=980) |
| Degradação | Não modelada | Extensão disponível: custo linear por MWh de throughput |
| Eficiência | eta_rt = 90% (upper bound nominal) | Sensibilidade recomendada: {80%, 85%, 90%} |
| Interpretação | Upper bound — informação perfeita | Política ótima sob incerteza |
| Sazonalidade | Estratificação mensal na análise | Incorporada via amostragem estratificada de cenários |
| Resultado principal | Valor máximo teórico da bateria | Política operacional implementável + fronteira E[R] vs CVaR |

A Abordagem A responde: **quanto vale no máximo uma bateria acoplada à UFV Belmonte?**

A Abordagem B responde: **qual a melhor política de despacho considerando que não conhecemos o futuro?**

---

## 6. Decisão de Implementação

O projeto segue a **Abordagem A (simplificada)** como primeiro entregável, com possibilidade de extensão para a Abordagem B. A Abordagem A já exercita os conceitos de otimização linear (Aulas 5 e 7), medidas de risco VaR e CVaR (Aula 11), e análise de dispersão (Aula 8), aplicados a posteriori sobre a distribuição de receitas estratificada por mês.

### Pipeline de notebooks

| # | Notebook | Conteúdo |
|---|---|---|
| 1 | Exploratória | Perfis horários de PLD e FC por mês/estação; spread intradiário sazonal; correlação PLD × FC; potencial de arbitragem bruto |
| 2 | Otimização de Despacho | LP diário (Pyomo + HiGHS) para todos os ~980 dias; coleta de receitas R*(d) e R_base(d); validação de restrições |
| 3 | Análise de Risco | Distribuição de receitas estratificada por mês; VaR e CVaR mensais; heatmap sazonal; receita anualizada; comparação com baseline |

---

## 7. Referências

Artigos que fundamentam as escolhas metodológicas:

1. **Krishnamurthy, D., Uckun, C., Zhou, Z., Thimmapuram, P. R., & Botterud, A. (2018).** Energy Storage Arbitrage Under Day-Ahead and Real-Time Price Uncertainty. *IEEE Transactions on Power Systems*, 33(1), 84–93. — Programação estocástica dois estágios para arbitragem BESS. Usa ARIMA com sazonalidade para geração de cenários de preço, com rolling windows e separação dia útil/fim de semana. A abordagem estocástica supera a determinística em até 32%.

2. **Moazeni, S., Powell, W. B., & Hajimiragha, A. H. (2015).** Mean-Conditional Value-at-Risk Optimal Energy Storage Operation in the Presence of Transaction Costs. *IEEE Transactions on Power Systems*, 30(3), 1222–1232. — Valida a formulação Mean-CVaR para operação de armazenamento. Modela o preço como processo estocástico com sazonalidade, caudas pesadas e spikes. Redução substancial de risco com perda inferior a 1% no retorno esperado.

3. **Terlouw, T. et al. (2021).** A Stochastic Planning Model for BESS Coupled with Utility-Scale Solar PV. *Energies*, 14(5), 1244. — Programação estocástica dois estágios para dimensionamento de BESS co-localizado com solar. Representação cronológica do SoC.

4. **Artigo IEEE (2020).** Economic Analysis of an Energy Storage System in the Context of Hourly Electricity Spot Price in Brazil. — Quantificação de oportunidades de arbitragem com PLD horário brasileiro.

5. **Energy (2024).** Optimal Dispatch of BESS for Multi-Service Provision in a Co-located PV Plant Considering Battery Ageing. — Custo de degradação altera significativamente a política ótima de despacho.

### Links de acesso

- [Krishnamurthy et al. (2018) — OSTI](https://www.osti.gov/servlets/purl/1358239)
- [Krishnamurthy et al. (2018) — IEEE Xplore](https://ieeexplore.ieee.org/document/7892020/)
- [Moazeni, Powell & Hajimiragha (2015) — Princeton](https://castle.princeton.edu/wp-content/uploads/2020/11/Moazeni-Mean-conditional-value-at-risk-optimal-energy-storage-operation-IEEE-July-20-2014.pdf)
- [Moazeni, Powell & Hajimiragha (2015) — IEEE Xplore](https://ieeexplore.ieee.org/document/6876053/)
- [NREL — Stochastic Price Generation for BESS](https://docs.nrel.gov/docs/fy23osti/82005.pdf)
