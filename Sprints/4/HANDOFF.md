# HANDOFF — Sprint 4: Otimização Estocástica Dois Estágios (Dimensionamento + PLD e FC incertos)

---

## O que a Sprint 3 entregou

A Sprint 3 resolveu o problema de despacho ótimo de um BESS de 50 MW / 200 MWh sob **incerteza operacional**: PLD conhecido (D-1), FC como única variável estocástica, bateria de tamanho fixo. Resultados principais:

| Métrica | Valor |
|---|---|
| Receita anual SP (λ=0) | R$ 114,53 M/ano |
| Delta BESS — Sprint 3 SP (base consistente com Sprint 2) | R$ 5,53 M/ano |
| Delta BESS — Sprint 2 upper bound (IC 95%) | R$ 5,04 M (R$ 4,60–5,46 M) |
| Custo da incerteza do FC | < R$ 0,5 M/ano (< 10% do delta total) |
| VSS médio diário | +R$ 402/dia (+R$ 147 mil/ano; 0,13% da receita) |
| Fronteira eficiente | λ=0,10 ótimo: +27,7% CVaR₉₅ a custo zero de E[R] |
| Delta BESS — regime contratual RIMA (80 MWm) | R$ 4,12 M/ano (82% do upper bound Sprint 2) |

**Leitura central**: a estrutura de informação brasileira (PLD divulgado D-1) preserva quase integralmente o valor teórico máximo da bateria — o custo de não prever o FC é inferior a R$ 0,5 M/ano. O VSS é positivo e concentrado em agosto–setembro, onde a dispersão de FC é alta.

A Sprint 3 **não** responde qual o tamanho ótimo da bateria, pois P_max e E_max são parâmetros fixos. A Sprint 4 resolve essa questão.

---

## Adições retroativas à Sprint 3

Dois itens da auditoria acadêmica devem ser adicionados ao **notebook da Sprint 3** antes de iniciar a Sprint 4. Ambos têm esforço baixo e fortalecem a defensabilidade do modelo estocástico que a Sprint 4 herda.

### R3.1 — Sensibilidade do CVaR em α ∈ {0,90; 0,95; 0,99} (auditoria #10)

A Sprint 3 fixou α = 0,95. A fronteira eficiente deve ser recalculada para α ∈ {0,90; 0,95; 0,99} para demonstrar que a escolha de α = 0,95 não é arbitrária. **Esforço**: 3–5 células adicionais ao final da seção 6 (Fronteira eficiente). Referência: Rockafellar & Uryasev (2000).

### R3.2 — Validação out-of-sample walk-forward (auditoria #4, *blocker*)

A SAA da Sprint 3 foi calibrada sobre os 980 dias inteiros sem nenhum teste fora da amostra. Para ser academicamente defensável, o modelo precisa demonstrar que os cenários gerados em uma janela de treinamento antecipam bem os resultados fora dela.

**Protocolo**: para cada mês de teste m (m = 2 a 33), treinar o gerador de cenários com os dias anteriores a m, resolver o LP extenso com os cenários gerados, calcular a receita realizada com o FC observado no mês m e comparar com a receita SP. Reportar o erro de previsão médio e o intervalo de confiança ao longo dos meses.

**Esforço**: 10–15 células. Incluir como seção nova após a seção 7 (Comparação com Sprint 2). Referência: Shapiro, Dentcheva & Ruszczynski (2021).

---

## Objetivo da Sprint 4

Construir o modelo estocástico **genuíno de dois estágios** (Definição 2, Aula 5):

1. **Primeiro estágio (here-and-now)**: dimensionamento do BESS — (P_max, E_max) como decisão de investimento, tomada antes de observar qualquer realização da incerteza
2. **Segundo estágio (recurso)**: despacho horário ótimo, adaptado a cada cenário após observar PLD e FC
3. **Incerteza conjunta**: PLD + FC — no horizonte de investimento (anos), ambas são genuinamente desconhecidas
4. **Curtailment como segundo canal de carga**: c_t^curt ≤ curtailment_mw(t) a custo de oportunidade zero
5. **CVaR na função objetivo**: controle de risco sobre os cenários

---

## Mudança de horizonte: por que o PLD volta a ser incerto

| Aspecto | Sprint 3 (operacional) | Sprint 4 (investimento) |
|---|---|---|
| Horizonte | 1 dia (despacho D-1) | 15–20 anos (vida útil do BESS) |
| PLD | Conhecido (divulgado D-1) | Incerto (perfis futuros desconhecidos) |
| FC | Incerto (meteorologia) | Incerto (meteorologia + degradação de painéis) |
| Curtailment | Ausente no modelo Sprint 3 | Segundo canal de carga (custo zero) |
| Decisão principal | Despacho hora a hora | Tamanho da bateria (P_max, E_max) |
| Justificativa econômica | Valor operacional dado o BESS | Investimento ótimo sob incerteza |

No horizonte de investimento, quem decide construir um BESS em 2026 não sabe os perfis de PLD que enfrentará em 2027–2042. A reamostragem conjunta de dias inteiros (PLD + FC + curtailment) é justificada: preserva a correlação cruzada entre preço, geração e energia recuperável.

---

## Formulação teórica

### Problema dois estágios com recurso (Definição 2, Aula 5)

```
max  −c_inv(x) + V(Q(x, xi))
s.a.  x in X
```

onde:
- **x = (P_max, E_max)**: decisão de primeiro estágio — dimensionamento do BESS
- **c_inv(x) = (a * P_max + b * E_max) * FRC(r, vida_util)**: custo de investimento anualizado
  - `a`: custo por MW de potência (R$/MW)
  - `b`: custo por MWh de capacidade (R$/MWh)
  - `FRC(r, n) = r*(1+r)^n / ((1+r)^n − 1)`: fator de recuperação de capital
- **xi = (PLD_t, FC_t, curtailment_t) para t=0,...,23**: incerteza conjunta horária (trio de vetores por cenário)
- **Q(x, xi)**: valor ótimo do despacho no segundo estágio
- **X**: domínio de x — P_max in [0, 100] MW, E_max in [0, 400] MWh, E_max / P_max >= 2h

### Segundo estágio — despacho horário com curtailment

Para cada cenário s e dado (P_max, E_max):

```
Q(x, xi^s) = max  Sum_t PLD_t^s * [G_t^s − p_c_solar_t^s + p_d_t^s] − c_deg * [p_c_solar_t^s + p_c_curt_t^s + p_d_t^s]

s.a.  SoC_{t+1}^s = SoC_t^s + eta_c * (p_c_solar_t^s + p_c_curt_t^s) − p_d_t^s / eta_d
      SoC_min(E_max) <= SoC_t^s <= E_max
      0 <= p_c_solar_t^s <= G_t^s
      0 <= p_c_curt_t^s  <= curtailment_mw_t^s    (apenas razão energética ou de acesso)
      0 <= p_d_t^s <= P_max
      p_c_solar_t^s + p_c_curt_t^s <= P_max
      G_t^s − p_c_solar_t^s + p_d_t^s >= 0
      SoC_0^s = SoC_init(E_max),  ciclagem diária
```

**Notas críticas**:
- `PLD_t^s` e `G_t^s` e `curtailment_mw_t^s` são todos indexados por cenário — diferença central em relação à Sprint 3.
- A função objetivo contém apenas `p_c_solar_t^s` no termo de receita — `p_c_curt_t^s` não aparece porque energia curtailada não foi injetada na rede no instante t (custo de oportunidade zero). O delta permanece invariante à estrutura contratual.
- `SoC_min(E_max) = 0,10 * E_max` e `SoC_init(E_max) = 0,50 * E_max` dependem da decisão de primeiro estágio.
- A condição de Prat, Lusby e Pinson (2025) garante que a relaxação LP é exata mesmo com `p_c_curt_t^s` (custo zero não viola a condição PLD >= 0).

### Funcional V com CVaR

```
V = (1 − lambda) * (1/S) * Sum_s R^s  +  lambda * [ z − (1/(S*(1−alpha))) * Sum_s u^s ]

s.a.  u^s >= z − R^s    para todo s
      u^s >= 0           para todo s
```

### Função objetivo completa

```
max  −c_inv(P_max, E_max) + (1 − lambda) * (1/S) * Sum_s R^s + lambda * [ z − (1/(S*(1−alpha))) * Sum_s u^s ]

s.a.  restrições de CVaR
      restrições físicas da bateria com curtailment (por cenário s)
      restrições de domínio de x (P_max, E_max)
```

---

## Enriquecimento do Consolidado com curtailment (pré-trabalho, auditoria #2 — *blocker*)

Antes de gerar cenários para a Sprint 4, o Consolidado precisa ser atualizado com o vetor horário de curtailment recuperável. Esse passo é **condição necessária** da formulação: sem `curtailment_mw`, a segunda variável de carga `p_c_curt` não tem suporte.

### ETL COFF

O dataset `restricao_coff_fotovoltaica` (ONS Dados Abertos) está parcialmente coletado em `Sprints/1/ETL/Curtailment/`. As instruções completas estão em `Sprints/1/ETL/Curtailment/HANDOFF.md`.

**Filtros obrigatórios**:
- `id_ons == "CJU_PEBELM"` — apenas Conjunto Belmonte
- `cod_razaorestricao in {"RESTRICAO_ACESSO", "RAZAO_ENERGETICA"}` — razões recuperáveis pelo BESS. Razões de indisponibilidade não geram energia armazenável.
  - Fundamento: Lei nº 15.269/2025 — cortes por razão de confiabilidade passaram a gerar direito a ressarcimento; apenas razões energéticas e de acesso são custo zero para o BESS. A desagregação por `cod_razaorestricao` é obrigatória pela auditoria.

**Cálculo**:
```python
curtailment_mw = max(0, val_geracaoreferencia - val_geracao)
```
Filtrado para as razões recuperáveis.

**Gap temporal**: COFF disponível a partir de abril/2024. Horas antes de abril/2024 recebem `curtailment_mw = 0` (conservador). O Consolidado cobre julho/2023–março/2026 (33 meses); os 9 meses de gap não comprometem a análise — apenas subestimam levemente o valor do canal de curtailment.

**Semigranularidade**: o COFF é semi-horário (30 min). Agregar para granularidade horária somando os dois intervalos do mesmo par (ex: 00:00–00:30 + 00:30–01:00 → 01:00) antes do merge.

**Arquivo de saída**: `Sprints/1/ETL/Consolidado.parquet` atualizado, com coluna `curtailment_mw` adicionada. Não sobrescrever sem salvar backup.

### Análise descritiva do curtailment

Após a integração, produzir análise descritiva:
- Curtailment total recuperável por mês (MWh)
- Distribuição horária do curtailment (quais horas do dia concentram os cortes)
- Razão curtailment / geração por mês (% de energia solar potencialmente recuperável)
- Comparação com as magnitudes de referência: ~13% médio em 2024, pico 37,9% em agosto

---

## Geração de cenários com dependência conjunta

### Método: reamostragem de dias inteiros com trio completo

Cada dia histórico (bloco de 24 triplas `(PLD_t, FC_t, curtailment_mw_t)`) é tratado como unidade indivisível. A reamostragem de dias inteiros preserva:
- Autocorrelação intradiária do PLD
- Correlação cruzada PLD × FC (negativa intradiária, positiva sazonal)
- Perfil solar horário do FC
- Coocorrência de curtailment com FC alto e PLD baixo (causalidade merit order)

O Bootstrap B da Sprint 2 demonstrou que violar a estrutura temporal infla o valor em 4,6×.

Para gerar S cenários:
1. Para cada mês m, sortear com reposição N_m dias do pool histórico daquele mês (pool disponível: apenas dias com curtailment não-nulo após abril/2024, ou todos os dias com curtailment_mw = 0 antes disso)
2. N_m proporcional ao número de dias históricos no mês
3. Cada cenário s = um dia completo (24 triplas PLD_t, FC_t, curtailment_mw_t)

### Validação obrigatória da dependência conjunta (auditoria #5 — *blocker*)

Antes de resolver o grid, confirmar que o bootstrap preserva a estrutura de correlação. Calcular, para os cenários gerados:
- Correlação de Pearson e Spearman entre PLD_h e FC_h (por hora do dia e por mês)
- Comparar com a correlação empírica do Consolidado histórico

**Critério**: divergência < 0,1 em magnitude média. Se a divergência exceder esse limiar, implementar cópula gaussiana bivariada sobre (PLD_h, FC_h) condicional a (hora, mês) antes de avançar para o grid.

Referências: Awad et al. (2021); Shapiro, Dentcheva & Ruszczynski (2021).

---

## Implementação: grid paramétrico

Para cada ponto (P_max, E_max) do grid, resolver o LP extenso SAA+CVaR com parâmetros fixos e coletar a função objetivo. Isso reutiliza diretamente o código da Sprint 3, adicionando o loop externo sobre o grid, a segunda variável de carga `p_c_curt`, e o custo de investimento.

**Grid sugerido**:
- P_max ∈ {25, 50, 75} MW
- E_max ∈ {50, 100, 150, 200, 250, 300} MWh
- Total: 18 pontos × 1 LP extenso cada = 18 resoluções

Cada ponto do grid representa uma decisão de primeiro estágio diferente. Dentro de cada LP, P_max e E_max são parâmetros — o "primeiro estágio" é o loop externo que discretiza o espaço de decisão.

**Nota sobre performance**: o LP extenso Sprint 3 resolveu 979 dias × S=200 em ~25 minutos. O grid de 18 pontos com um único LP por ponto (sem varredura diária) deve ser resolvível em minutos; estimar tempo antes de lançar o sweep completo.

---

## Premissas financeiras para c_inv

Ver `Premissas do Modelo.md` para detalhes. Resumo:

| Parâmetro | Valor base | Faixa |
|---|---|---|
| CAPEX total (50 MW / 200 MWh) | R$ 165 M | R$ 150–180 M (com REIDI) |
| OPEX anual | R$ 6,5 M | R$ 5,1–7,8 M |
| WACC real | 10% | 8–12% |
| Vida útil | 16 anos | 11–20 anos |

O custo de investimento anualizado por ponto (P_max, E_max):
```
c_inv(P_max, E_max) = CAPEX(P_max, E_max) * FRC(WACC, vida_util) + OPEX(P_max, E_max)
```

O CAPEX escala linearmente com P_max e E_max (simplificação; na prática há economias de escala). Declarar essa simplificação nas limitações.

### Horizonte e valor residual (auditoria #9)

O modelo é snapshot de um ano representativo. A anualização via FRC é aproximação aceitável de um problema multi-estágio, desde que o texto explicite:
1. O VSS anual é multiplicado pelo fator de anuidade para obter o VPL.
2. Degradação tratada como custo linear por throughput (`c_deg`), não endógena ano a ano.
3. Tratamento multi-estágio completo (SDDP) está fora do escopo do projeto.

Registrar na seção de limitações do notebook.

---

## Análises obrigatórias

### 1. Convergência SAA

Resolver o modelo para S ∈ {50, 100, 200, 500} e plotar função objetivo vs. S, para o ponto base (50 MW / 200 MWh). A Sprint 3 identificou S=200 como suficiente para o CVaR₉₅ — verificar se a conclusão se mantém com o canal de curtailment ativo.

### 2. VSS (investimento)

```
VSS = z_SP − z_EV
```

O cenário médio usa E[PLD_t] e E[FC_t] e E[curtailment_mw_t] por hora. O VSS mede o custo de ignorar a incerteza conjunta no horizonte de investimento — interpretação diferente do VSS da Sprint 3 (que media apenas o custo da incerteza de FC no despacho operacional).

### 3. Superfície de valor

Para cada ponto (P_max, E_max) do grid:
- Receita operacional estocástica bruta (sem custo de investimento)
- Receita líquida = receita operacional − c_inv
- Heatmap e curvas de nível

Identificar o dimensionamento ótimo (P_max*, E_max*) que maximiza a receita líquida.

### 4. Fronteira eficiente por tamanho

Família de curvas E[R] vs. CVaR₉₅ para diferentes (P_max, E_max). Permite ao investidor visualizar o trade-off risco-retorno condicionado ao tamanho do BESS.

### 5. Comparação consolidada entre sprints

| Métrica | Sprint 2 (info perfeita) | Sprint 3 (FC estoc.) | Sprint 4 (PLD+FC estoc.) |
|---|---|---|---|
| Receita total anual | R$ 114,04 M | R$ 114,53 M (SP) | ? |
| Delta BESS anual | R$ 5,04 M (IC: 4,60–5,46 M) | R$ 5,53 M (base consistente) | ? |
| Delta com curtailment | N/A | N/A | ? |
| Tamanho ótimo | N/A (fixo 50/200) | N/A (fixo 50/200) | (P_max*, E_max*) |
| Receita líquida (c/ CAPEX) | N/A | N/A | ? |
| Custo da incerteza | 0 (upper bound) | < R$ 0,5 M/ano | ? |

### 6. Viabilidade financeira com LRCAP

Apresentar dois cenários regulatórios paralelos, **sem** alterar o LP (evitar o LP misto-inteiro):
- **Cenário merchant puro**: receita = delta BESS da superfície de valor
- **Cenário merchant + LRCAP**: receita = delta BESS + R$ 1,25 M/MW/ano × P_max*
  - Restrição operacional adicional documentada, não modelada: disponibilidade de 4h no pico, compromisso de 10 anos, início ago/2028

Para o ponto (P_max* = 50 MW): receita LRCAP ≈ R$ 62,5 M/ano vs. delta arbitragem ≈ R$ 5 M/ano. A análise financeira (payback, VPL, TIR) deve abranger os dois cenários.

**Justificativa para não modelar como decisão binária**: o LRCAP 2026 é um leilão com data definida e resultado binário. A decisão real do operador é anterior ao modelo de despacho — tratá-lo como parâmetro exógeno é metodologicamente correto para o escopo do projeto.

---

## Decisões sobre extensões e auditoria acadêmica

Abaixo o status de cada item da auditoria (`Extensoes.md`) e as decisões de implementação.

| # | Item | Decisão | Sprint | Justificativa |
|---|---|---|---|---|
| 1 | Calibrar bloco bootstrap (Politis-White 2004) | **Retroativo Sprint 2** | 2 | Baixo esforço; fortalece o IC 95% do delta anual |
| 2 | Desagregar curtailment por razão | **Incorporado Sprint 4** | 4 | Pré-trabalho obrigatório; afeta a formulação do modelo |
| 3 | Choques estocásticos sobre PLD | **Não implementar** | — | Sprint 3 concluída; PLD D-1 determinístico é correto para modelo operacional |
| 4 | Validação OOS walk-forward | **Retroativo Sprint 3** | 3 | Blocker; endereça crítica de overfitting mais esperada |
| 5 | Dependência conjunta PLD × FC | **Incorporado Sprint 4** | 4 | Blocker; condição necessária para cenários corretos |
| 6 | Benchmark LP vs. MIP | **Não implementar** | — | Sprint 2 concluída; Prat et al. (2025) já documenta a condição teórica |
| 7 | LRCAP como decisão binária MIP | **Não implementar** | — | Dois cenários paralelos cobre o objetivo; MIP adiciona 15–25 células sem alterar a conclusão central |
| 8 | Eficiência ATB NREL (0,85 central) | **Incorporado Sprint 4** | 4 | 1–2 células; documenta que η=0,90 é limite superior, não referência |
| 9 | Horizonte e valor residual documentados | **Incorporado Sprint 4** | 4 | Texto na seção de premissas financeiras |
| 10 | Sensibilidade CVaR α ∈ {0,90; 0,95; 0,99} | **Retroativo Sprint 3** | 3 | Baixo esforço; previne crítica de escolha arbitrária de α |

---

## Armadilhas conhecidas

1. **Reamostrar dias inteiros, não horas independentes.** Inflação de 4,6× confirmada no Bootstrap B.

2. **Custo de investimento deve ser anualizado.** Comparar receita anual com CAPEX total é erro — usar FRC para anualizar.

3. **SoC_min e SoC_init dependem de E_max.** Se E_max varia no grid, ajustar: SoC_min = 0,10 × E_max, SoC_init = 0,50 × E_max.

4. **Arbitragem pura não viabiliza o BESS.** O delta Sprint 3 SP (R$ 5,53 M/ano) mal cobre o OPEX (R$ 6,5 M/ano). A superfície de valor provavelmente mostrará receita líquida negativa para todos os tamanhos no cenário merchant puro. Declarar explicitamente; o cenário LRCAP é o driver real de viabilidade.

5. **Curtailment disponível apenas a partir de abril/2024.** Os 9 meses iniciais (jul/2023–mar/2024) terão `curtailment_mw = 0`. Isso subestima levemente o valor do canal de curtailment — documentar como limitação.

6. **Validar dependência conjunta antes de usar os cenários.** Divergência > 0,1 na correlação PLD × FC indica que o bootstrap não preservou a estrutura. Corrigir antes de avançar para o grid.

7. **Não confundir os baselines de delta entre sprints.** A Sprint 3 usa FC médio mensal como baseline (R$ 103,98 M/ano); a Sprint 2 usa FC histórico realizado (R$ 109,00 M/ano). Diferença de R$ 5 M é de baseline, não de valor econômico. A comparação correta é entre receitas totais com BESS.

8. **Grid fino o suficiente.** 18 pontos (3×6) pode ser insuficiente para localizar o ótimo se a superfície for não convexa. Após o sweep inicial, refinar a região promissora com maior densidade.

---

## Estrutura sugerida do notebook

| # | Seção | Conteúdo |
|---|---|---|
| 1 | Setup e carga | Imports, parâmetros, carga do Consolidado atualizado (com curtailment) |
| 2 | Análise descritiva do curtailment | Volume por mês, distribuição horária, razão curtailment/geração |
| 3 | Premissas financeiras | CAPEX, OPEX, WACC, FRC, função c_inv(P_max, E_max), horizonte e valor residual |
| 4 | Geração de cenários com trio PLD × FC × curtailment | Reamostragem de dias inteiros, estratificação mensal |
| 5 | Validação da dependência conjunta | Correlação PLD × FC nos cenários vs. empírica; decisão: bootstrap suficiente ou cópula |
| 6 | Modelo estocástico com curtailment | LP extenso com p_c_solar + p_c_curt; CVaR; validação da relaxação LP |
| 7 | Convergência SAA | F.O. vs. S cenários para o ponto base 50 MW / 200 MWh |
| 8 | VSS (investimento) | Custo de ignorar incerteza conjunta PLD + FC no dimensionamento |
| 9 | Grid de dimensionamento | Superfície de valor, heatmap, curvas de nível, dimensionamento ótimo |
| 10 | Fronteira eficiente por tamanho | Família de curvas E[R] vs. CVaR₉₅ para cada (P_max, E_max) |
| 11 | Viabilidade financeira | Payback, VPL, TIR — dois cenários: merchant puro vs. merchant + LRCAP |
| 12 | Comparação entre sprints | Tabela consolidada Sprint 2 / Sprint 3 / Sprint 4 |
| 13 | Exportação | Resultados em parquet |

---

## Dados e código disponíveis

O notebook será criado em `Sprints/4/`. Âncora:

```python
from pathlib import Path
DIRETORIO_PROJETO = Path("../..").resolve()
```

| Arquivo | Caminho via âncora | Conteúdo |
|---|---|---|
| Consolidado (atualizado) | `DIRETORIO_PROJETO / "Sprints/1/ETL/Consolidado.parquet"` | Dados horários PLD + FC + curtailment Belmonte |
| Resultados Sprint 2 | `DIRETORIO_PROJETO / "Sprints/2/resultados_despacho.parquet"` | Upper bound diário |
| Resultados Sprint 3 | `DIRETORIO_PROJETO / "Sprints/3/resultados_estocastico.parquet"` | Receita estocástica operacional |

---

## Materiais teóricos

| Aula | Tópico | Aplicação na Sprint 4 |
|---|---|---|
| **Aula 5** | Programação estocástica dois estágios com recurso | Formulação genuína: dimensionamento como 1º estágio (Definição 2) |
| **Aula 7** | Modelos probabilísticos, simulação, SAA | Cenários conjuntos (PLD, FC, curtailment), convergência |
| **Aula 8** | Modelo média-variância (Markowitz) | Fronteira eficiente por tamanho de bateria |
| **Aula 11** | Medidas de risco — VaR, CVaR | CVaR na F.O., sensibilidade em α, trade-off risco-retorno por dimensionamento |

---

## Regras do notebook

1. **Código imprime apenas valores brutos** — sem análise em `print()`.
2. **Análise em Markdown** — após cada célula com resultados, interpretar com valores exatos.
3. **Markdown somente após execução** — nunca antes de rodar o código.
4. **Tom acadêmico** — sem emojis, sem informalidade.
5. **Sem fallbacks** — se algo falhar, erro explícito.
6. **Pandas, não Polars** — para todo o notebook.
7. **Não executar células sem autorização do usuário.**
8. **Nomes descritivos por extenso** — evitar siglas e abreviações.

---

## Conexão com o Jupyter MCP

```python
mcp__jupyter__use_notebook(
    notebook_name="sprint4_dois_estagios",
    notebook_path="Sprints/4/Otimizacao Dois Estagios.ipynb",
    mode="create"
)
```
