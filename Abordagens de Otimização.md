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

## 4. Abordagem B — Modelo Estocástico Operacional (Sprint 3: FC como incerteza, PLD conhecido)

### Estrutura de informação do mercado brasileiro

No mercado brasileiro, o PLD horário é divulgado pela CCEE no dia anterior (D-1). O operador do BESS conhece o perfil de preços das 24 horas antes de decidir o despacho. A incerteza operacional reside no **fator de capacidade** (geração solar), que depende de condições meteorológicas não perfeitamente previsíveis.

| Variável | No momento do despacho (D-1) | No momento do investimento |
|---|---|---|
| **PLD** | Conhecido | Incerto |
| **Fator de Capacidade** | Incerto | Incerto |

A Sprint 3 modela o problema operacional: bateria fixa, PLD como parâmetro determinístico, FC como única variável de incerteza. A Sprint 4 modela o problema de investimento, onde ambas as variáveis são incertas.

### Conceito

Incorporar a incerteza do fator de capacidade diretamente na otimização, usando Sample Average Approximation (Aula 7) para discretizar o espaço amostral e CVaR (Aula 11) como medida de risco na função objetivo. O PLD é tratado como informação disponível — cada cenário opera sobre um perfil de PLD específico (conhecido D-1) com incerteza apenas na geração solar.

### Geração de cenários (SAA)

A integral multidimensional E[Q(PLD, ξ_FC)] é substituída por um somatório sobre S cenários amostrados:

```
E[Q(PLD, ξ_FC)] ≈ (1/S) · Σ_{s=1}^{S} Q(PLD, FC(s))
```

Cada cenário `s` é um perfil de 24 realizações horárias de FC, amostrado do Consolidado. O PLD é tratado como dado para cada instância do problema.

**Abordagem recomendada: reamostragem de perfis de FC com estratificação mensal.** Cada dia histórico fornece um perfil de FC de 24 horas que é tratado como unidade indivisível — preserva a autocorrelação intradiária da geração solar e o perfil horário de irradiação. A estratificação por mês garante que a sazonalidade de irradiação seja respeitada.

O PLD entra como parâmetro de duas formas possíveis:
- **Por dia histórico**: para cada dia d do Consolidado, o PLD_d é conhecido e os cenários de FC são amostrados do pool do mês correspondente
- **Por cluster de PLD**: agrupar dias com perfis de PLD similares e otimizar sobre cenários de FC dentro de cada cluster

Conforme a Aula 7, à medida que S cresce, a solução aproximada converge para a solução real (taxa O(N^{−1/2})). Recomenda-se testar convergência incremental (S = 50, 100, 200, 500, 980) e verificar estabilidade da função objetivo (critério: variação < 1% entre incrementos).

### Formulação — LP estocástico com CVaR

**Parâmetros fixos** (não são variáveis de decisão):
- `P_max = 50 MW`, `E_max = 200 MWh` — dimensionamento fixo da bateria
- `PLD(t)` — perfil de preço das 24 horas, conhecido D-1

**Incerteza** (ξ):
- `FC(t,s)` → `G(t,s) = FC(t,s) × capacidade_instalada` — geração solar no cenário s

**Variáveis de decisão** (indexadas por cenário s e hora t):
- `p_c(t,s)`, `p_d(t,s)`, `SoC(t,s)`: despacho da bateria no cenário s

**Variáveis auxiliares para CVaR**:
- `z`: variável que representa o VaR (escalar)
- `u(s)`: excesso de perda no cenário s (≥ 0)

**Função objetivo** — maximizar retorno ajustado ao risco:

```
max  (1−λ) · (1/S) · Σ_s R(s)  +  λ · [ z − (1/(S·(1−α))) · Σ_s u(s) ]
```

onde `R(s) = Σ_t PLD(t) · [G(t,s) − p_c(t,s) + p_d(t,s)]`. Note que `PLD(t)` não é indexado por cenário — é o mesmo para todos os cenários (conhecido D-1). λ ∈ [0,1] controla o trade-off retorno vs. risco.

**Restrições de CVaR** (linearização de Rockafellar & Uryasev, formulação via CVaR de receita):
```
u(s) ≥ z − R(s)          ∀ s
u(s) ≥ 0                   ∀ s
```

**Restrições físicas da bateria**: idênticas à Abordagem A, replicadas para cada cenário s.

**Dimensão**: para S cenários de 24 horas, o LP possui O(72·S) variáveis e O(168·S) restrições, mais as 2S+1 variáveis/restrições do CVaR. Tratável pelo HiGHS em segundos.

### VSS — Value of Stochastic Solution

O VSS na Sprint 3 mede especificamente o **custo de não prever a geração solar**:

```
VSS = z_SP − z_EV
```

- `z_SP`: solução ótima do modelo estocástico (SAA sobre cenários de FC)
- `z_EV`: solução obtida usando o FC médio por hora (E[FC_t]), avaliada sobre todos os S cenários

### Análises adicionais

| Análise | Descrição | Referência |
|---|---|---|
| Convergência SAA | Receita ótima vs. número de cenários S | Aula 7, gráfico pág. 8 |
| VSS | Custo de ignorar a incerteza do FC | Aula 7, pág. 8 |
| Fronteira eficiente retorno-risco | Variar λ ∈ [0,1] e traçar E[R] vs. CVaR | Análogo à fronteira de Markowitz (Aula 8) |
| Comparação com Sprint 2 | Gap entre informação perfeita e FC incerto | Quantifica o valor da previsão solar perfeita |

### Extensão: degradação como custo linear

O modelo base não penaliza ciclagem. Na prática, cada MWh processado reduz a capacidade da bateria. Para LFP, a taxa de degradação é ~0,02% de capacidade por ciclo completo, resultando em custo estimado de ~R$ 110/MWh de throughput (ver `Premissas do Modelo.md`).

Incorporação simples: adicionar custo de degradação `c_deg` (R$/MWh) como penalidade linear por energia processada:

```
max  Σ_t PLD(t) · [G(t) − p_c(t) + p_d(t)] − c_deg · [p_c(t) + p_d(t)]
```

O efeito é direto: ciclos com spread líquido inferior a `c_deg` deixam de ser executados.

### Limitações

- Bateria fixa: não responde "qual o tamanho ótimo?" (endereçado na Sprint 4).
- A qualidade da solução depende da representatividade dos cenários de FC amostrados.
- Horizonte de dados (980 dias, ~2,7 anos) não cobre um ciclo hidrológico completo (5–7 anos). Resultados condicionais ao período amostrado.
- O modelo assume que o operador decide todo o despacho do dia antes de observar o FC real (compromisso D-1). Na prática, ajustes em tempo real são possíveis.

---

## 5. Abordagem C — Modelo Estocástico Dois Estágios Completo (Sprint 4: dimensionamento + PLD e FC incertos)

### Conceito

No horizonte de investimento, o decisor não conhece nem o PLD nem o FC futuros. A decisão de dimensionamento (P_max, E_max) é tomada **antes** de qualquer realização da incerteza — é a decisão here-and-now genuína (Definição 2, Aula 5). O despacho horário se ajusta a cada cenário no segundo estágio.

Esta abordagem incorpora ambas as fontes de incerteza na otimização e responde: **qual o tamanho ótimo da bateria sob incerteza conjunta de preços e geração?**

### Formulação — Problema dois estágios com recurso

```
max  −c_inv(x) + V(Q(x, ξ))
s.a.  x ∈ X
```

onde:
- **x = (P_max, E_max)**: decisão de 1º estágio — dimensionamento do BESS
- **c_inv(x)**: custo de investimento anualizado (CAPEX amortizado + OPEX fixo)
- **ξ = (PLD_t, FC_t) para t=0,...,23**: incerteza conjunta horária — agora ambas são aleatórias
- **Q(x, ξ)**: valor ótimo do despacho no 2º estágio, dado x e a realização ξ

### Geração de cenários

A incerteza conjunta (PLD, FC) exige cenários que preservem a correlação cruzada entre as duas variáveis. **Reamostragem de dias inteiros com estratificação mensal**: cada dia histórico (bloco de 24 pares PLD_t, FC_t) é tratado como unidade indivisível. O Bootstrap B da Sprint 2 demonstrou que quebrar a estrutura temporal infla o valor em 4,6×.

### Funcional V com CVaR

```
V = (1−λ) · (1/S) · Σ_s R(s)  +  λ · [ z − (1/(S·(1−α))) · Σ_s u(s) ]
```

onde `R(s) = Σ_t PLD(t,s) · [G(t,s) − p_c(t,s) + p_d(t,s)]`. Note que agora `PLD(t,s)` é indexado por cenário (incerto no horizonte de investimento).

**Implementação recomendada: grid paramétrico.** Para cada ponto (P_max, E_max) do grid, resolver o LP extenso SAA+CVaR com parâmetros fixos e coletar a função objetivo. Comparar o valor líquido (receita operacional − custo de investimento anualizado) entre pontos. Produz a superfície de valor e identifica o dimensionamento ótimo.

Grid sugerido:
- P_max ∈ {25, 50, 75} MW
- E_max ∈ {50, 100, 150, 200, 250, 300} MWh
- Total: 18 pontos × 1 LP extenso cada

### Análises adicionais

| Análise | Descrição | Referência |
|---|---|---|
| Convergência SAA | Receita ótima vs. número de cenários S | Aula 7 |
| VSS (investimento) | Custo de ignorar a incerteza conjunta PLD+FC no dimensionamento | Aula 7 |
| Superfície de valor | Receita líquida por (P_max, E_max), com e sem custo de investimento | Sweep paramétrico |
| Fronteira eficiente por tamanho | Família de curvas E[R] vs. CVaR para diferentes (P_max, E_max) | Aula 8 |

### Limitações

- Requer cenários representativos de (PLD, FC) conjuntos (garbage in, garbage out).
- Computacionalmente mais intensivo: 18 LPs extensos (um por ponto do grid).
- No grid paramétrico, a decisão de 1º estágio é discretizada — o espaço contínuo de (P_max, E_max) não é explorado diretamente. Uma extensão possível é tratar (P_max, E_max) como variáveis contínuas no LP.
- Horizonte de dados (980 dias, ~2,7 anos) não cobre um ciclo hidrológico completo.

---

## 6. Comparação entre Abordagens

| Aspecto | A — Determinístico (Sprint 2) | B — FC estocástico (Sprint 3) | C — Dois estágios (Sprint 4) |
|---|---|---|---|
| PLD | Conhecido (info perfeita) | Conhecido (D-1) | Incerto (horizonte de investimento) |
| FC | Conhecido (info perfeita) | Incerto (ξ) | Incerto (ξ) |
| Bateria | Fixa (50 MW / 200 MWh) | Fixa (50 MW / 200 MWh) | Variável (1º estágio) |
| CVaR | A posteriori | Na função objetivo | Na função objetivo |
| Geração de cenários | Desnecessária | FC amostrados, estratificados por mês | Dias inteiros (PLD+FC), estratificados por mês |
| Complexidade | ~980 LPs pequenos | 1 LP extenso por perfil de PLD | 18 LPs extensos (grid) |
| Interpretação | Upper bound teórico | Valor do BESS sob incerteza operacional | Dimensionamento ótimo sob incerteza de investimento |
| Resultado principal | Quanto vale no máximo a bateria? | Qual o valor considerando incerteza do FC? | Qual o tamanho ótimo da bateria? |

### Progressão metodológica

1. **Sprint 2 (A)**: PLD e FC conhecidos → upper bound teórico
2. **Sprint 3 (B)**: PLD conhecido, FC incerto → isola o custo da incerteza de geração
3. **Sprint 4 (C)**: PLD e FC incertos, bateria como decisão → problema dois estágios completo

Cada passo adiciona uma camada de complexidade com justificativa econômica: a Sprint 3 reflete a realidade operacional do mercado brasileiro (PLD divulgado D-1); a Sprint 4 reflete a perspectiva do investidor (ambas as variáveis são incertas no horizonte de anos).

---

## 7. Pipeline de Implementação

| Sprint | Notebook | Conteúdo |
|---|---|---|
| 2 | Otimização de Despacho | LP diário (Pyomo + HiGHS) × 980 dias; upper bound com informação perfeita |
| 2 | EDA | Perfis intradiários, ACF/PACF, distribuições, correlação PLD × FC, estacionaridade |
| 3 | Otimização Estocástica (operacional) | SAA + CVaR com FC como incerteza, PLD conhecido; VSS; fronteira eficiente |
| 4 | Otimização Estocástica (investimento) | Dimensionamento como 1o estágio; PLD+FC incertos; superfície de valor; dimensionamento ótimo |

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

---

## 8. Notas Metodológicas da Auditoria Acadêmica (2026-04-21)

Esta seção documenta refinamentos e ressalvas levantados por revisão sistemática da literatura 2020-2026. Não altera as formulações das seções 3-5, apenas torna explícitas as condições de validade e os caminhos de fortalecimento.

### 8.1 Relaxação LP sem binárias — condição suficiente formal

A não-simultaneidade de carga e descarga é garantida sem variáveis binárias pelo resultado de Prat, Lusby e Pinson (2025): quando todos os preços são não-negativos e a eficiência round-trip é estritamente menor que 1, a relaxação LP é exata. O PLD brasileiro tem piso regulatório positivo (R$ 57,31/MWh em 2026) e é não-negativo por construção, o que, combinado com eta_rt < 1, satisfaz a condição. A propriedade persiste quando se introduz custo de carga zero para energia curtailada (todos os preços continuam >= 0).

Referência: PRAT, E.; LUSBY, R.; PINSON, P. Sufficient A Priori Conditions for the Linear Relaxation of the Energy Storage Scheduling Problem. arXiv:2508.12999, 2025. Recomendação operacional: em amostra de 20 dias, confirmar empiricamente que LP relaxado e MIP com binárias produzem soluções idênticas (3-5 células).

### 8.2 Escolha do nível de confiança alpha do CVaR

A literatura internacional adota alpha = 0,95 como escolha modal (Moazeni, Powell e Hajimiragha, 2015; Krishnamurthy et al., 2018). Valores muito altos (alpha = 0,99) geram mau condicionamento numérico porque poucos cenários ficam na cauda; muito baixos (alpha = 0,80) aproximam CVaR da média. A recomendação é fixar alpha = 0,95 como padrão da disciplina (Aula 11) e reportar fronteira eficiente para alpha em {0,90; 0,95; 0,99} como prevenção contra crítica de escolha arbitrária.

### 8.3 Abordagem B (Sprint 3) — PLD determinístico defensável com ressalva

A premissa de PLD determinístico é correta no sentido contábil: o PLD publicado D-1 pela CCEE é o próprio preço de liquidação do MCP, sem revisão ex-post (Santos et al., 2020). Para um agente tomador de PLD, trata-se de informação perfeita. O fortalecimento mais barato não é modelar PLD como aleatório, mas aplicar choques multiplicativos ao PLD observado (+- 10%, +- 20% em dias de seca) e reportar como a política ótima se comporta sob miscalibração. Adição de esforço médio (4-6 células) que endereça a crítica mais esperada da banca.

### 8.4 Abordagem C (Sprint 4) — dependência conjunta PLD × FC é lacuna *blocker*

Tratar PLD e FC como independentes na geração de cenários sobrestima sistematicamente o valor do BESS. No Nordeste há correlação negativa intradia conhecida entre geração solar e PLD (merit order) e correlação positiva sazonal (mês seco -> PLD alto + horas de sol). A reamostragem de dias inteiros (já especificada na seção 5) preserva empiricamente a dependência; uma copula gaussiana sobre (PLD_h, FC_h) condicional a (hora, mês) é alternativa mais sofisticada se o EDA identificar não-linearidade material. A recomendação da auditoria é confirmar que o bootstrap adotado de fato preserva a correlação cruzada (verificar nos cenários gerados) e, se não, implementar a copula.

### 8.5 Abordagem C (Sprint 4) — LRCAP 2026 como decisão binária de primeiro estágio

A Sprint 4 atual considera apenas sizing (P_max, E_max) como 1o estágio. A literatura e os parâmetros do LRCAP 2026 (ABSAE, 2025; EIXOS, 2025) sustentam a inclusão de uma decisão binária z in {0,1} "participa do LRCAP" no primeiro estágio. Se z = 1, trava-se receita fixa R_LRCAP ~ R$ 1,25 milhão/MW/ano em troca de restrições operacionais (4 horas de disponibilidade no pico, 10 anos de compromisso, início ago/2028). O segundo estágio de despacho fica condicionado a z. Extensão de esforço alto (15-25 células) com ganho acadêmico significativo: coloca o trabalho no ponto de decisão real do setor.

### 8.6 Horizonte de investimento e valor residual na Abordagem C

O modelo de dois estágios é, por construção, snapshot de um ano representativo. A anualização via FRC é aproximação aceitável de um problema multi-estágio (Shapiro, Dentcheva e Ruszczynski, 2021) desde que o texto explicite (i) que o VSS anual é multiplicado pelo fator de anuidade e (ii) que não há tratamento explícito de degradação endógena ano a ano. Registrar na seção de limitações da Sprint 4.

### 8.7 Eficiência round-trip — referenciar ATB 2024 NREL

Valor nominal 0,90 citado na seção 1 é otimista em relação ao benchmark NREL ATB 2024 (0,85). A recomendação é adotar 0,85 como ponto central nos modelos (Sprints 3 e 4) e rodar sensibilidade com 0,80 e 0,90 como extremos. O texto atual já menciona essa faixa; a auditoria reforça a adoção de 0,85 como default, não como extremo inferior.

Referência: COLE, W.; KARMAKAR, A. *Cost Projections for Utility-Scale Battery Storage: 2024 Update*. NREL Technical Report NREL/TP-6A40-93281, 2024.

### 8.8 Curtailment desagregado por razão sob Lei 15.269/2025

A Lei 15.269/2025 (sancionada em 24 de novembro de 2025) alterou o regime de ressarcimento: cortes por razão de confiabilidade passaram a gerar direito a ressarcimento, enquanto cortes por razão energética permanecem sem ressarcimento. A projeção do ONS é de 96% dos cortes em 2029 por razão energética (preservando a tese de custo zero para carga do BESS), mas os 4% remanescentes geram dupla contagem se tratados como custo zero. A extensão prioritária em `Extensões.md` (curtailment específico de Belmonte via COFF) deve obrigatoriamente desagregar por `cod_razaorestricao`.

Referência: BRASIL. Lei n. 15.269, de 24 de novembro de 2025; ANEEL. REN 1.030/2022.

### 8.9 Tabela-resumo de adições ranqueadas

O ranking completo de 10 adições priorizadas por ganho acadêmico por unidade de esforço está consolidado em `Extensões.md`, com ponteiros para os detalhes distribuídos nos blocos de `Fundamentação/`. As adições de prioridade 1 a 3 (Politis-White, curtailment desagregado, choques de PLD) são as mais recomendadas para incorporação antes da entrega final.
