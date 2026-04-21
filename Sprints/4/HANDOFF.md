# HANDOFF -- Sprint 4: Otimizacao Estocastica Dois Estagios (Dimensionamento + PLD e FC incertos)

## O que a Sprint 3 entregou

A Sprint 3 resolveu o problema de despacho otimo de um BESS de 50 MW / 200 MWh sob **incerteza operacional**: PLD conhecido (D-1), FC como unica variavel estocastica. Produziu o valor do BESS sob incerteza de geracao solar, VSS (custo de nao prever o FC), e a fronteira eficiente E[R] vs. CVaR.

A Sprint 3 **nao** responde qual o tamanho otimo da bateria, porque P_max e E_max sao parametros fixos. A Sprint 4 resolve essa questao.

---

## Objetivo da Sprint 4

Construir o modelo estocastico **genuino de dois estagios** (Definicao 2, Aula 5):

1. **Primeiro estagio (here-and-now)**: dimensionamento do BESS — (P_max, E_max) como decisao de investimento, tomada antes de observar qualquer incerteza
2. **Segundo estagio (recurso)**: despacho horario otimo, adaptado a cada cenario apos observar PLD e FC
3. **Incerteza conjunta**: PLD + FC — no horizonte de investimento (anos), ambas sao genuinamente desconhecidas
4. **CVaR na funcao objetivo**: controle de risco sobre os cenarios

---

## Mudanca de horizonte: por que o PLD volta a ser incerto

| Aspecto | Sprint 3 (operacional) | Sprint 4 (investimento) |
|---|---|---|
| Horizonte | 1 dia (despacho D-1) | 15-20 anos (vida util do BESS) |
| PLD | Conhecido (divulgado D-1) | Incerto (nao se sabe os precos futuros) |
| FC | Incerto (meteorologia) | Incerto (meteorologia + degradacao de paineis) |
| Decisao principal | Despacho hora a hora | Tamanho da bateria (P_max, E_max) |
| Justificativa economica | Valor operacional dado o BESS | Investimento otimo sob incerteza |

No horizonte de investimento, quem decide construir um BESS em 2026 nao sabe os perfis de PLD que enfrentara em 2027-2042. A reamostragem conjunta de dias inteiros (PLD + FC) e justificada: preserva a correlacao cruzada entre preco e geracao.

---

## Formulacao teorica

### Problema dois estagios com recurso (Definicao 2, Aula 5)

```
max  -c_inv(x) + V(Q(x, xi))
s.a.  x in X
```

onde:
- **x = (P_max, E_max)**: decisao de primeiro estagio — dimensionamento do BESS
- **c_inv(x) = (a * P_max + b * E_max) * FRC(r, vida_util)**: custo de investimento anualizado
  - `a`: custo por MW de potencia (R$/MW)
  - `b`: custo por MWh de capacidade (R$/MWh)
  - `FRC(r, n) = r*(1+r)^n / ((1+r)^n - 1)`: fator de recuperacao de capital
- **xi = (PLD_t, FC_t) para t=0,...,23**: incerteza conjunta horaria (24 pares por cenario)
- **Q(x, xi)**: valor otimo do despacho no segundo estagio
- **X**: dominio de x — ex: P_max em [0, 100] MW, E_max em [0, 400] MWh, E_max/P_max >= 2h

### Segundo estagio — despacho horario por cenario

Para cada cenario s e dado (P_max, E_max):

```
Q(x, xi^s) = max  Sum_t PLD_t^s * [G_t^s - p_c_t^s + p_d_t^s] - c_deg * [p_c_t^s + p_d_t^s]

s.a.  SoC_{t+1}^s = SoC_t^s + eta_c * p_c_t^s - p_d_t^s / eta_d
      SoC_min(E_max) <= SoC_t^s <= E_max
      0 <= p_c_t^s <= P_max
      0 <= p_d_t^s <= P_max
      p_c_t^s <= G_t^s
      G_t^s - p_c_t^s + p_d_t^s >= 0
      SoC_0^s = SoC_init(E_max),  ciclagem diaria
```

Note que `PLD_t^s` e `G_t^s` **sao ambos indexados por cenario** — diferenca central em relacao a Sprint 3.

Note tambem que `SoC_min(E_max) = 0.10 * E_max` e `SoC_init(E_max) = 0.50 * E_max` dependem da decisao de primeiro estagio.

### Funcional V com CVaR

```
V = (1 - lambda) * (1/S) * Sum_s R^s  +  lambda * [ z - (1/(S*(1-alpha))) * Sum_s u^s ]

s.a.  u^s >= z - R^s    para todo s
      u^s >= 0           para todo s
```

### Funcao objetivo completa

```
max  -c_inv(P_max, E_max) + (1 - lambda) * (1/S) * Sum_s R^s + lambda * [ z - (1/(S*(1-alpha))) * Sum_s u^s ]

s.a.  restricoes de CVaR
      restricoes fisicas da bateria (por cenario s)
      restricoes de dominio de x (P_max, E_max)
```

---

## Implementacao

### Abordagem recomendada: grid parametrico

Para cada ponto (P_max, E_max) do grid, resolver o LP extenso SAA+CVaR com parametros fixos e coletar a funcao objetivo. Isso reutiliza diretamente o codigo da Sprint 3, adicionando apenas o loop externo sobre o grid e o custo de investimento.

Grid sugerido (referencia: sweep Sprint 2 secao 19):
- P_max em {25, 50, 75} MW
- E_max em {50, 100, 150, 200, 250, 300} MWh
- Total: 18 pontos x 1 LP extenso cada = 18 resolucoes

Conceitualmente, cada ponto do grid equivale a uma decisao de primeiro estagio diferente. O grid discretiza o espaco de decisao.

**Nota**: dentro de cada LP do grid, P_max e E_max sao parametros. O "primeiro estagio" e o loop externo. A extensao para variaveis continuas no LP (eliminando o grid) esta registrada em `Extensoes.md`.

### Abordagem alternativa: variaveis continuas no LP

Tratar (P_max, E_max) como variaveis continuas de decisao dentro de um unico LP. Requer que as restricoes de segundo estagio referenciem P_max e E_max como variaveis (nao parametros), o que torna algumas restricoes bilineares (ex: SoC_min = 0.10 * E_max). Para manter linearidade, fixar SoC_min/E_max como proporcao e usar a linearidade da funcao de custo.

---

## Geracao de cenarios

**Metodo**: reamostragem de dias inteiros (PLD + FC conjuntos) com estratificacao mensal.

Cada dia historico (bloco de 24 pares PLD_t, FC_t) e tratado como unidade indivisivel. Preserva:
- Autocorrelacao intradiaria do PLD
- Correlacao cruzada PLD x FC
- Perfil solar horario

O Bootstrap B da Sprint 2 demonstrou que violar a estrutura temporal infla o valor em 4,6x.

Para gerar S cenarios:
1. Para cada mes m, sortear com reposicao N_m dias do pool historico daquele mes
2. N_m proporcional ao numero de dias historicos no mes
3. Cada cenario s = um dia completo (24 pares PLD_t, FC_t)

---

## Premissas financeiras para c_inv

Ver `Premissas do Modelo.md` para detalhes. Resumo:

| Parametro | Valor base | Faixa |
|---|---|---|
| CAPEX total (50 MW / 200 MWh) | R$ 165M | R$ 150-180M (com REIDI) |
| OPEX anual | R$ 6,5M | R$ 5,1-7,8M |
| WACC real | 10% | 8-12% |
| Vida util | 16 anos | 11-20 anos |

Para o grid parametrico, o custo de investimento anualizado por ponto (P_max, E_max) e:
```
c_inv(P_max, E_max) = CAPEX(P_max, E_max) * FRC(WACC, vida_util) + OPEX(P_max, E_max)
```

O CAPEX escala linearmente com P_max e E_max (simplificacao; na pratica ha economias de escala).

---

## Analises obrigatorias

### 1. Convergencia SAA

Resolver o modelo para S em {50, 100, 200, 500, 980} e plotar funcao objetivo vs. S, para o ponto base (50 MW / 200 MWh).

### 2. VSS (investimento)

```
VSS = z_SP - z_EV
```
Aqui o cenario medio usa E[PLD_t] e E[FC_t] por hora — ambas as medias. O VSS mede o custo de ignorar a incerteza conjunta no horizonte de investimento.

### 3. Superficie de valor

Para cada ponto (P_max, E_max) do grid:
- Receita operacional estocastica (sem custo de investimento)
- Receita liquida (receita operacional - c_inv)
- Heatmap e curvas de nivel

Identificar o dimensionamento otimo: ponto (P_max*, E_max*) que maximiza a receita liquida.

### 4. Fronteira eficiente por tamanho

Familia de curvas E[R] vs. CVaR para diferentes (P_max, E_max). Permite ao investidor visualizar o trade-off risco-retorno condicionado ao tamanho do BESS.

### 5. Comparacao com Sprints anteriores

| Metrica | Sprint 2 (info perfeita) | Sprint 3 (FC estoc.) | Sprint 4 (PLD+FC estoc.) |
|---|---|---|---|
| E[Delta] diario | R$ 14.424 | ? (Sprint 3) | ? |
| Delta anualizado | R$ 5,04M | ? (Sprint 3) | ? |
| Tamanho otimo | N/A (fixo) | N/A (fixo) | (P_max*, E_max*) |
| Receita liquida | N/A (sem CAPEX) | N/A (sem CAPEX) | ? |

---

## Dados e codigo disponiveis

### Arquivos em disco

O notebook sera criado em `Sprints/4/`. Ancora:

```python
from pathlib import Path
DIRETORIO_PROJETO = Path("../..").resolve()
```

| Arquivo | Caminho via ancora | Conteudo |
|---|---|---|
| Consolidado | `DIRETORIO_PROJETO / "Sprints/1/ETL/Consolidado.parquet"` | Dados horarios PLD + FC Belmonte |
| Resultados Sprint 2 | `DIRETORIO_PROJETO / "Sprints/2/resultados_despacho.parquet"` | Upper bound diario |
| Resultados Sprint 3 | `DIRETORIO_PROJETO / "Sprints/3/resultados_estocastico.parquet"` | Receita estocastica operacional |

### Stack tecnico

Pandas (dados), NumPy (arrays), Pyomo + HiGHS (solver), Matplotlib (visualizacao).

---

## Materiais teoricos

| Aula | Topico | Aplicacao na Sprint 4 |
|---|---|---|
| **Aula 5** | Programacao estocastica dois estagios com recurso | Formulacao genuina: dimensionamento como 1o estagio (Definicao 2) |
| **Aula 7** | Modelos probabilisticos, simulacao, SAA | Cenarios conjuntos (PLD, FC), convergencia |
| **Aula 8** | Modelo media-variancia (Markowitz) | Fronteira eficiente por tamanho de bateria |
| **Aula 11** | Medidas de risco -- VaR, CVaR | CVaR na F.O., trade-off risco-retorno por dimensionamento |

---

## Armadilhas conhecidas

1. **Reamostrar dias inteiros, nao horas independentes.** Inflacao de 4,6x confirmada no Bootstrap B.

2. **Custo de investimento deve ser anualizado.** Comparar receita anual com CAPEX total e errado — usar FRC para anualizar.

3. **SoC_min e SoC_init dependem de E_max.** Se E_max varia no grid, ajustar: SoC_min = 0.10 * E_max, SoC_init = 0.50 * E_max.

4. **Arbitragem pura nao viabiliza o BESS.** Receita de R$ 5,04M/ano (upper bound) mal cobre OPEX de R$ 5-8M/ano. A superficie de valor provavelmente mostrara receita liquida negativa para todos os tamanhos. Declarar explicitamente e discutir revenue stacking como contexto.

5. **Grid fino o suficiente.** 18 pontos (3x6) pode ser insuficiente para capturar o otimo se a superficie nao for suave. Considerar refinar a regiao promissora.

6. **Horizonte de 2,7 anos nao cobre ciclo hidrologico completo.** Resultados condicionais ao periodo jul/2023-mar/2026.

---

## Estrutura sugerida do notebook

| # | Secao | Conteudo |
|---|---|---|
| 1 | Setup e carga | Imports, parametros, carga dos dados (pandas) |
| 2 | Premissas financeiras | CAPEX, OPEX, WACC, FRC, funcao c_inv(P_max, E_max) |
| 3 | Geracao de cenarios | Reamostragem de dias inteiros (PLD + FC), estratificacao mensal |
| 4 | Modelo estocastico | LP extenso com CVaR, PLD e FC como incertezas |
| 5 | Convergencia SAA | F.O. vs. S cenarios |
| 6 | VSS | Custo de ignorar incerteza conjunta |
| 7 | Grid de dimensionamento | Superficie de valor, heatmap, dimensionamento otimo |
| 8 | Fronteira eficiente por tamanho | Familia de curvas E[R] vs. CVaR |
| 9 | Comparacao com Sprints 2 e 3 | Tabela consolidada |
| 10 | Exportacao | Resultados em parquet |

---

## Regras do notebook

1. **Codigo imprime apenas valores brutos** -- sem analise em print().
2. **Analise em Markdown** -- apos cada celula com resultados, interpretar com valores exatos.
3. **Markdown somente apos execucao** -- nunca antes de rodar o codigo.
4. **Tom academico** -- sem emojis, sem informalidade.
5. **Sem fallbacks** -- se algo falhar, erro explicito.
6. **Pandas, nao Polars** -- para todo o notebook.
7. **Nao executar celulas sem autorizacao do usuario.**
8. **Nomes descritivos por extenso** -- evitar siglas e abreviacoes.

---

## Conexao com o Jupyter MCP

```
mcp__jupyter__use_notebook(
    notebook_name="sprint4_dois_estagios",
    notebook_path="Sprints/4/Otimizacao Dois Estagios.ipynb",
    mode="create"
)
```

---

## Adicoes recomendadas pela auditoria academica (2026-04-21)

Estas adicoes fortalecem a Sprint 4 sem alterar o core metodologico. Ordenadas por prioridade da auditoria (ranking completo em `Extensoes.md`).

### Adicao A -- Dependencia conjunta PLD x FC (Prioridade 5, *blocker*)

A reamostragem de dias inteiros ja especificada na secao "Geracao de cenarios" preserva empiricamente a correlacao cruzada PLD x FC. A auditoria ressalta que esta e condicao *necessaria* da Sprint 4, nao apenas desejavel: tratar PLD e FC como independentes sobrestima sistematicamente o valor do BESS porque ignora a correlacao negativa intradia (sol alto reduz PLD via merit order) e a correlacao positiva sazonal (mes seco com PLD alto e mais horas de sol).

**Validacao obrigatoria no notebook**: apos gerar os cenarios, calcular correlacao de Pearson (ou Spearman) entre PLD_h e FC_h dentro de cada cenario e comparar com a correlacao empirica do consolidado. Divergencia material (>0,1 em magnitude) indica que o bootstrap nao preservou a estrutura. Esforco: 2-3 celulas.

**Alternativa sofisticada** (apenas se necessario): gerar cenarios conjuntos por copula gaussiana ou C-vine sobre (PLD_h, FC_h) marginal condicional a hora do dia e mes. Esforco: 8-12 celulas. Justificado apenas se o EDA identificar nao-linearidade material na dependencia.

Referencia: AWAD et al. (2021); SHAPIRO; DENTCHEVA; RUSZCZYNSKI (2021).

### Adicao B -- LRCAP 2026 como decisao binaria de primeiro estagio (Prioridade 7)

A formulacao atual trata apenas (P_max, E_max) como decisoes de primeiro estagio. A auditoria recomenda incluir uma **decisao binaria adicional** z in {0,1} no primeiro estagio: "participa do LRCAP 2026". Se z = 1:
- trava-se receita fixa anual R_LRCAP ~ R$ 1,25 milhao/MW/ano x P_max (ABSAE, 2025)
- impoe-se compromisso operacional no segundo estagio: potencia maxima por 4 horas diarias no pico (18h-22h)
- compromisso de 10 anos com inicio em ago/2028
- eficiencia minima 85%, tecnologia grid-forming obrigatoria

Funcao objetivo atualizada:
```
max  -c_inv(P_max, E_max) + z * R_LRCAP * P_max + V(Q(x, z, xi))
s.a.  z in {0,1}
      Se z = 1: restricoes adicionais no segundo estagio (disponibilidade no pico)
```

Esforco: 15-25 celulas. Ganho academico: coloca o trabalho alinhado a decisao real de mercado. Revenue stacking altera materialmente a viabilidade economica: com LRCAP, receita anual passa de ~R$ 5M para ~R$ 68M para 50 MW.

**Opcao pragmatica de menor esforco**: dois cenarios regulatorios paralelos (com e sem LRCAP) em vez de decisao endogena, reportando payback e viabilidade em ambos. Evita o LP misto-inteiro.

Referencia: ABSAE (2025); EIXOS (2025); ANEEL. Leiloes de Reserva de Capacidade de 2026, 2026.

### Adicao C -- Benchmark LP vs. MIP em amostra (Prioridade 6)

Antes de resolver o grid completo, em amostra aleatoria de 20 pontos (dias x configuracoes), rodar o LP padrao e um MIP com variaveis binarias explicitas para carga/descarga. Confirmar empiricamente que as solucoes coincidem, validando a condicao de Prat, Lusby e Pinson (2025) de relaxacao LP exata sob PLD >= 0. Esforco: 3-5 celulas. Evidencia empirica direta; "seguro" metodologico barato que previne critica de banca.

Referencia: PRAT, E.; LUSBY, R.; PINSON, P. arXiv:2508.12999, 2025.

### Adicao D -- Horizonte de investimento e valor residual documentados (Prioridade 9)

Explicitar no texto da Sprint 4 que o modelo e dois estagios com segundo estagio representativo de um ano, e que o VPL do investimento e obtido anualizando a receita esperada via FRC. Reportar que isto e aproximacao de um problema multi-estagio completo, e discutir a ordem de grandeza do erro.

Itens a declarar:
1. VSS anual multiplicado pelo fator de anuidade para obter VPL.
2. Degradacao tratada como custo linear por throughput, nao endogena ano a ano.
3. Para analise multi-estagio completa, tecnicas SDDP (FÜLLNER; REBENNACK, 2023) estariam fora do escopo.

Esforco: texto no HANDOFF + 1-2 celulas de explicacao. Previne critica de banca sobre tratamento de horizonte de 15 anos em modelo "snapshot".

Referencia: SHAPIRO; DENTCHEVA; RUSZCZYNSKI (2021), capitulos sobre modelos multi-estagio.

### Adicao E -- Cenarios conjuntos com curtailment (Prioridade 2 aplicada a Sprint 4)

A reamostragem de dias inteiros deve incluir o vetor de curtailment horario (curtailment_mw_t, cod_razaorestricao_t) ao lado de (PLD_t, FC_t). Cada cenario passa a ser um trio de vetores de 24 horas. A dinamica do SoC absorve carga a custo zero de razao energetica e carga a custo PLD de razao de confiabilidade/externa, como especificado em `Extensoes.md`.

Justificativa de ordem operacional: preservar a dependencia entre FC alto, PLD baixo e curtailment intenso no mesmo cenario. Separar qualquer uma das tres variaveis produz cenarios que nao refletem a realidade causal do Nordeste.

### Watch-list de riscos especificos da Sprint 4

| Risco | Mitigacao |
|---|---|
| Explosao combinatoria (PLD + FC + curtailment conjuntos x grid sizing) | Scenario reduction via Dupacova-Roemisch (2003); benchmark inicial com S = 20 cenarios pos-reducao |
| VSS sensivel a numero de cenarios | Reportar VSS para S em {5, 20, 50} e faixa, nao valor pontual |
| Regime shift Lei 15.269/2025 | Cenarios regulatorios "merchant puro" e "merchant + LRCAP" paralelos (ver Adicao B) |
| LP degenerado para alpha = 0,99 | Manter alpha = 0,95 como padrao; sensibilidade em {0,90; 0,95} |
| Superficie de valor achatada | Refinar grid na regiao promissora apos sweep inicial |

### Estrutura revisada do notebook

A estrutura original de 10 secoes permanece valida. Integracoes:

| Adicao | Secao existente | Ajuste |
|---|---|---|
| A. Correlacao PLD x FC | 3. Geracao de cenarios | Validacao estatistica apos bootstrap |
| B. LRCAP | 2. Premissas financeiras + 4. Modelo + 7. Grid | Cenarios paralelos ou binaria no 1o estagio |
| C. LP vs. MIP | 4. Modelo estocastico | Subsecao de validacao |
| D. Horizonte/residual | 2. Premissas financeiras | Texto explicativo |
| E. Curtailment conjunto | 3. Geracao de cenarios | Novo campo no vetor de cenarios |
