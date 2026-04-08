# HANDOFF -- Sprint 3: Otimizacao Estocastica (SAA + CVaR)

## O que a Sprint 2 entregou

A Sprint 2 resolveu o problema de despacho otimo de um BESS acoplado a UFV Conjunto Belmonte **sob informacao perfeita**. Um LP deterministico de 24 horas foi resolvido para cada um dos 980 dias historicos (jul/2023 a mar/2026), produzindo a receita otima diaria como upper bound. Bootstrap com 1000 simulacoes quantificou a incerteza amostral. Sensibilidades a eficiencia, degradacao e dimensionamento foram realizadas.

### Numeros de referencia (informacao perfeita)

| Metrica | Valor |
|---|---|
| E[Delta diario] (valor do BESS) | R$ 14.424 |
| IC 95% (Bootstrap A) | [R$ 13.064, R$ 15.753] |
| Delta anualizado | R$ 5,27M [4,77M, 5,75M] |
| Receita anual com BESS | R$ 114,0M |
| Receita anual sem BESS | R$ 109,0M |
| Incremento percentual | 4,63% |
| Dias com delta > 0 | 491 / 980 (50,1%) |
| Capture rate sem BESS | 0,844 |
| Capture rate com BESS | 0,884 (+3,98 pp) |

Esses valores sao o teto teorico. Qualquer modelo com decisao sob incerteza produzira receitas inferiores. A diferenca e o **VSS (Value of Stochastic Solution)**.

### Sensibilidades realizadas na Sprint 2

| Analise | Resultado principal |
|---|---|
| Eficiencia round-trip {80%, 85%, 90%} | Queda de ~6% por 5 pp de eficiencia |
| Degradacao c_deg em {0, 55, 110, 165} R$/MWh | Ver notebook Sprint 2, secao 18 |
| Dimensionamento P_max x E_max (grid 3x6) | Ver notebook Sprint 2, secao 19 |

### Insights criticos

1. **Autocorrelacao temporal do PLD limita a arbitragem.** O Bootstrap B (reamostragem hora a hora) inflou o valor do BESS em 4,6x (R$ 24,4M vs. R$ 5,3M). Cenarios para o modelo estocastico **devem preservar a estrutura temporal intradiaria** -- reamostrar dias inteiros, nao horas independentes.

2. **Distribuicao bimodal do delta.** Mediana = R$ 30 vs. media = R$ 14.424. Metade dos dias nao oferece oportunidade. O valor concentra-se em set-out (spread PLD > R$ 200/MWh, reservatorios baixos) e fins de semana.

3. **Degradacao pode eliminar ciclos marginais.** Com c_deg ~ R$ 110/MWh, ciclos com spread liquido inferior ao custo de desgaste destroem valor. Verificar resultados da secao 18.

4. **Sazonalidade forte.** Spread intradiario varia de R$ 38/MWh (jan) a R$ 212/MWh (out). Cenarios devem ser estratificados por mes.

---

## Objetivo da Sprint 3

Construir o modelo estocastico dois estagios com controle de risco, conforme as Aulas 5, 7 e 11 da disciplina. O modelo deve:

1. **Ter decisao genuina de primeiro estagio** (here-and-now), tomada antes de observar a incerteza
2. **Usar SAA** para discretizar o espaco amostral (Aula 7)
3. **Incorporar CVaR na funcao objetivo** como medida coerente de risco (Aula 11)
4. **Quantificar o VSS** (Value of Stochastic Solution) -- custo de ignorar a incerteza

---

## Formulacao teorica

### Problema dois estagios com recurso (Definicao 2, Aula 5)

```
max  -c_inv(x) + V(Q(x, xi))
s.a.  x in X
```

onde:
- **x = (P_max, E_max)**: decisao de primeiro estagio -- dimensionamento do BESS
- **c_inv(x)**: custo de investimento anualizado (CAPEX amortizado + OPEX fixo)
- **xi = (PLD_t, G_t) para t=0,...,23**: incerteza conjunta horaria (24 pares por cenario)
- **Q(x, xi)**: valor otimo do despacho no segundo estagio, dado x e a realizacao xi

### Segundo estagio -- despacho horario por cenario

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

### Funcional V com CVaR (Aula 11, Definicao 4)

```
V = (1 - lambda) * (1/S) * Sum_s R^s  +  lambda * CVaR_alpha(R)
```

onde:
```
CVaR_alpha(R) = max_z { z - (1/(S*(1-alpha))) * Sum_s u^s }
s.a.  u^s >= z - R^s    para todo s
      u^s >= 0           para todo s
```

Aqui, z converge para o VaR_alpha(R) e u^s captura o excesso max(z - R^s, 0).

**LP combinado** (funcional V embutido na funcao objetivo do modelo):
```
max  (1 - lambda) * (1/S) * Sum_s R^s  +  lambda * [ z - (1/(S*(1-alpha))) * Sum_s u^s ]

s.a.  u^s >= z - R^s    para todo s
      u^s >= 0           para todo s
      + restricoes fisicas da bateria por cenario
```

**Nota sobre convencao de sinais**: o `Abordagens de Otimizacao.md` usa uma formulacao equivalente baseada em CVaR de perda (L = -R), com variavel z_abord = -z_aqui e restricao u^s >= -R^s - z_abord. As duas formulacoes produzem o mesmo LP apos substituicao. **Para implementacao, usar a formulacao deste HANDOFF** (CVaR de receita, mais intuitiva).

Parametros:
- **lambda em [0,1]**: peso do risco. lambda=0 -> risk-neutral (SAA puro); lambda=1 -> foco na cauda
- **alpha**: nivel de confianca do CVaR (usar 0,95, padrao da disciplina)

### SAA -- Sample Average Approximation (Aula 7)

A integral E[Q(x,xi)] e aproximada por:
```
(1/S) * Sum_{s=1}^{S} Q(x, xi^s)
```

Convergencia: O_p(N^{-1/2}). Testar S em {50, 100, 200, 500, 980} e verificar estabilidade da funcao objetivo (criterio: variacao < 1% entre incrementos).

---

## Abordagens de implementacao

### Opcao A -- Dimensionamento como decisao de primeiro estagio (recomendada)

- **x = (P_max, E_max)** representam a decisao here-and-now de investimento
- Custo de investimento anualizado na funcao objetivo
- O modelo responde: "qual o tamanho otimo da bateria sob incerteza?"
- **Alinhamento pleno com Definicao 2 da Aula 5** -- decisao here-and-now genuina

**Implementacao recomendada: grid parametrico.** Para cada ponto (P_max, E_max) do grid, resolver o LP extenso SAA+CVaR com parametros fixos e coletar a funcao objetivo. Comparar o valor liquido (receita operacional - custo de investimento anualizado) entre pontos. Produz a superficie de valor e identifica o dimensionamento otimo.

Grid sugerido (referencia: sweep Sprint 2 secao 19):
- P_max em {25, 50, 75} MW
- E_max em {50, 100, 150, 200, 250, 300} MWh
- Total: 18 pontos x 1 LP extenso cada = 18 resolucoes

Conceitualmente, cada ponto do grid equivale a uma decisao de primeiro estagio diferente. O grid discretiza o espaco de decisao em vez de trata-lo como variavel continua no LP. Isso e mais simples de implementar e produz o mesmo resultado pratico que um LP unico com P_max/E_max como variaveis (desde que o grid seja fino o suficiente).

**Nota**: dentro de cada LP do grid, nao ha variavel de primeiro estagio — P_max e E_max sao parametros. O "primeiro estagio" e o loop externo sobre o grid. Essa distincao importa para a implementacao Pyomo.

### Opcao B -- Parametros fixos com sensibilidade (mais simples)

- P_max = 50 MW, E_max = 200 MWh fixos
- Todas as variaveis sao de segundo estagio
- **Atencao**: Sem decisao de primeiro estagio, o problema e um programa estocastico degenerado. O VSS mede apenas adaptacao do despacho, nao decisao de investimento.
- Se adotada, **obrigatoriamente complementar** com o grid parametrico da Opcao A (ou o sweep da Sprint 2 secao 19) para suprir a dimensao de investimento.

---

## Analises obrigatorias

### 1. Convergencia SAA

Resolver o modelo para S em {50, 100, 200, 500, 980} e plotar funcao objetivo vs. S. Referencia: Aula 7, pagina 8 (Problema do Fazendeiro: 3 cenarios = 2,5% erro, 10 = 0,69%).

### 2. VSS -- Value of Stochastic Solution

```
VSS = z_SP - z_EV
```
- z_SP: solucao otima do modelo estocastico (SAA)
- z_EV: solucao obtida resolvendo com o "cenario medio" (E[PLD_t], E[G_t] por hora), avaliada sobre todos os S cenarios

O VSS mede quanto se perde por tratar a incerteza como deterministica. Literatura para BESS: VSS ~ 4-28% (Krishnamurthy et al., 2018).

### 3. Fronteira eficiente E[R] vs. CVaR

Variar lambda em {0, 0.1, 0.25, 0.5, 0.75, 1.0} e plotar E[Receita] vs. CVaR_95% para cada lambda. Analogo a fronteira de Markowitz (Aula 8). Se usando Opcao A, gerar uma familia de fronteiras para diferentes (P_max, E_max).

### 4. Comparacao com upper bound (Sprint 2)

| Metrica | Sprint 2 (info perfeita) | Sprint 3 (estocastico) |
|---|---|---|
| E[Delta] diario | R$ 14.424 | ? |
| Delta anualizado | R$ 5,27M | ? |
| VaR 95% | R$ 0 | ? |
| CVaR 95% | R$ 0 | ? |

### 5. Cenario com contratacao parcial (extensao)

Modelar o caso em que 80% da garantia fisica e contratada e apenas o excedente vai ao spot:
```
G_excedente(t) = max(0, G(t) - GF_contratada / 24)
```
Belmonte opera sob autoproducao (RIMA). Dos R$ 57M de receita, apenas R$ 1,6M vem do spot. O cenario 100% spot e um upper bound academico. Quantificar o valor do BESS no regime real protege contra a critica obvia da banca.

---

## EDA como pre-requisito

A pasta `Sprints/2/EDA/` contem um HANDOFF para construcao do notebook de Analise Exploratoria. As analises de autocorrelacao, distribuicoes marginais, correlacao cruzada PLD x FC e estacionaridade **devem ser realizadas antes** de finalizar a geracao de cenarios da Sprint 3.

| Analise da EDA | Informa na Sprint 3 |
|---|---|
| ACF/PACF do PLD | Tamanho de bloco para bootstrap (1 dia vs. multi-dia) |
| Distribuicoes marginais | Validacao da reamostragem de dias inteiros |
| Correlacao PLD x FC | Preservacao da correlacao cruzada nos cenarios |
| Decomposicao sazonal | Estratificacao mensal na geracao de cenarios |
| Estacionaridade | Validade da premissa SAA |

---

## Geracao de cenarios

**Metodo recomendado**: Reamostragem de dias inteiros com estratificacao mensal.

Cada dia historico (bloco de 24h) e tratado como unidade indivisivel. Para gerar S cenarios:
1. Para cada mes m, sortear com reposicao N_m dias do pool historico daquele mes
2. N_m proporcional ao numero de dias historicos no mes (ou fixo se cenarios mensais independentes)
3. Cada cenario s = um dia completo (24 pares PLD_t, G_t)

**Justificativa**: preserva integralmente a autocorrelacao intradiaria do PLD, a correlacao cruzada PLD x FC e o perfil solar horario. O Bootstrap B da Sprint 2 demonstrou que violar a estrutura temporal infla o valor em 4,6x.

---

## Dados e codigo disponiveis

### Arquivos em disco

O notebook sera criado em `Sprints/3/`. Todos os caminhos devem usar uma ancora ao diretorio-raiz do projeto:

```python
from pathlib import Path
DIRETORIO_PROJETO = Path("../..").resolve()
```

| Arquivo | Caminho via ancora | Shape | Conteudo |
|---|---|---|---|
| Consolidado | `DIRETORIO_PROJETO / "Sprints/1/ETL/Consolidado.parquet"` | 23.520 x 5+ | Dados horarios PLD + FC Belmonte |
| Resultados Sprint 2 | `DIRETORIO_PROJETO / "Sprints/2/resultados_despacho.parquet"` | 980 x 11 | Resultados diarios LP (upper bound) |

Colunas do Consolidado: `data` (datetime), `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw`, `pld_rs_mwh`.

**Usar pandas, nao Polars.** Diretriz formalizada no `CLAUDE.md`.

### Parametros do BESS

```python
BESS = {
    "P_max": 50.0,      # MW (variavel de 1o estagio na Opcao A)
    "E_max": 200.0,     # MWh (variavel de 1o estagio na Opcao A)
    "SoC_min": 20.0,    # MWh (10% de E_max)
    "SoC_init": 100.0,  # MWh (50% de E_max)
    "eta_c": 0.95,
    "eta_d": 0.95,
}
```

### Funcao LP do segundo estagio

**IMPORTANTE**: o notebook Sprint 3 e independente — nao compartilha kernel com o notebook Sprint 2. A funcao `solve_daily_lp` da Sprint 2 serve como **referencia de logica**, mas **nao e reutilizavel diretamente** na Sprint 3.

Motivo: o modelo estocastico com CVaR exige um **LP extenso unico** (todos os cenarios num unico modelo Pyomo), porque a variavel z e as variaveis u^s do CVaR vinculam todos os cenarios. Resolver S LPs separados e depois calcular CVaR a posteriori **nao e equivalente** — o CVaR precisa influenciar o despacho durante a otimizacao, nao apos.

**Referencia** (celula 11 do notebook Sprint 2, `Sprints/2/Otimizacao de Despacho e Arbitragem.ipynb`):

```python
def solve_daily_lp(pld: np.ndarray, gen: np.ndarray, bess: dict) -> dict
```

- Input: arrays numpy (24,) de PLD e geracao, dict de parametros
- Output: dict com `receita_otima`, `receita_baseline`, `delta`, `p_carga`, `p_descarga`, `soc`
- Benchmark: ~17ms por LP, zero falhas em 1980+ execucoes

A logica de restricoes (dinamica SoC, limites de potencia, carga pela geracao, ciclagem diaria) deve ser replicada no modelo extenso, indexada por cenario s.

Versao com custo de degradacao na secao 18 do mesmo notebook (`solve_daily_lp_degradacao`). O custo de degradacao default para Sprint 3 e **c_deg = 0** (caso base, comparavel com Sprint 2), com sensibilidade posterior a {55, 110, 165} R$/MWh.

### Funcoes de risco

```python
def calc_var(receitas: np.ndarray, alpha: float = 0.95) -> float
def calc_cvar(receitas: np.ndarray, alpha: float = 0.95) -> float
```

Implementacao na celula 25 do notebook Sprint 2.

### Stack tecnico

Pandas (dados), NumPy (arrays), Pyomo + HiGHS (solver), Matplotlib (visualizacao).

Para SAA com S=980 cenarios em LP extenso: ~70.000 variaveis, ~165.000 restricoes. HiGHS resolve em segundos.

---

## Materiais teoricos

Os PDFs em `Materiais Teoricos/Analise de Decisao e Risco/` contem as formulacoes que o projeto deve seguir:

| Aula | Topico | Aplicacao na Sprint 3 |
|---|---|---|
| **Aula 5** | Programacao estocastica dois estagios com recurso | Formulacao do problema (Definicao 2), VSS |
| **Aula 7** | Modelos probabilisticos, simulacao, SAA | Geracao de cenarios, convergencia |
| **Aula 8** | Modelo media-variancia (Markowitz) | Analogia: fronteira eficiente E[R] vs. CVaR |
| **Aula 11** | Medidas de risco -- VaR, CVaR | CVaR na F.O. (Definicao 4), linearizacao |

O codigo deve refletir as formulacoes dessas aulas, nao versoes genericas.

---

## Armadilhas conhecidas

1. **Nao gerar cenarios hora a hora sem dependencia temporal.** Bootstrap B provou inflacao de 4,6x. Reamostrar dias inteiros.

2. **Mediana do delta e R$ 30, nao R$ 14.424.** Cenarios equiprovaveis precisam de massa suficiente na cauda direita. Estratificacao mensal ajuda.

3. **Set-Out concentram valor desproporcional.** Amostragem uniforme ao longo do ano sub-representa os meses mais valiosos.

4. **O LP extenso e obrigatorio, nao opcional.** A formulacao com CVaR vincula todos os cenarios via z e u^s. Resolver S LPs separados e calcular CVaR a posteriori **nao e equivalente** — perde-se a influencia do risco sobre o despacho. Construir UM unico modelo Pyomo com S x 72 variaveis de despacho + 1 z + S u^s. Pyomo tem overhead de construcao, mas HiGHS resolve o LP resultante em segundos.

5. **Sem decisao de 1o estagio, o modelo e degenerado.** Se P_max e E_max sao fixos, nao ha decisao "aqui e agora". A Opcao A resolve isso.

6. **CVaR sobre o delta colapsa em zero.** Com 50% dos dias tendo delta nulo, o CVaR_95% do delta e zero. Usar CVaR sobre a receita total R*, nao sobre o delta isolado.

7. **Horizonte de 2,7 anos nao cobre ciclo hidrologico completo.** Resultados sao condicionais ao periodo jul/2023-mar/2026. Declarar explicitamente.

8. **100% spot e premissa academica.** Belmonte opera sob autoproducao (RIMA); apenas ~3% da receita vem do spot. Incluir o cenario de contratacao parcial como extensao.

---

## Estrutura sugerida do notebook

| # | Secao | Conteudo |
|---|---|---|
| 1 | Setup e carga | Imports, parametros BESS, carga do Consolidado (pandas) |
| 2 | Geracao de cenarios | Reamostragem de dias inteiros, estratificacao mensal |
| 3 | Modelo estocastico | LP extenso com CVaR (Pyomo + HiGHS), lambda fixo |
| 4 | Convergencia SAA | F.O. vs. S cenarios |
| 5 | VSS | Comparacao solucao estocastica vs. deterministica |
| 6 | Fronteira eficiente | Sweep lambda, plot E[R] vs. CVaR |
| 7 | Dimensionamento otimo | Grid (P_max, E_max) ou variaveis de 1o estagio |
| 8 | Comparacao com Sprint 2 | Tabela: info perfeita vs. estocastico |
| 9 | Cenario contratual | Receita com 80% GF contratada |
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

**Nota**: o `notebook_path` e relativo ao diretorio onde o JupyterLab foi lancado, nao ao diretorio do notebook. Se o JupyterLab foi lancado na raiz do projeto, usar:

```
mcp__jupyter__use_notebook(
    notebook_name="sprint3_estocastico",
    notebook_path="Sprints/3/Otimizacao Estocastica.ipynb",
    mode="create"
)
```

O `DIRETORIO_PROJETO` definido na primeira celula do notebook garante que os caminhos de dados funcionem independentemente do working directory do kernel.
