# HANDOFF -- Sprint 3: Otimizacao Estocastica Operacional (FC como incerteza, PLD conhecido)

## O que a Sprint 2 entregou

A Sprint 2 resolveu o problema de despacho otimo de um BESS acoplado a UFV Conjunto Belmonte **sob informacao perfeita**. Um LP deterministico de 24 horas foi resolvido para cada um dos 980 dias historicos (jul/2023 a mar/2026), produzindo a receita otima diaria como upper bound. Bootstrap com 1000 simulacoes quantificou a incerteza amostral. Sensibilidades a eficiencia, degradacao e dimensionamento foram realizadas.

### Numeros de referencia (informacao perfeita)

| Metrica | Valor |
|---|---|
| E[Delta diario] (valor do BESS) | R$ 14.424 |
| IC 95% (Bootstrap A) | [R$ 13.064, R$ 15.753] |
| Delta anualizado | R$ 5,04M [4,60M, 5,46M] |
| Receita anual com BESS | R$ 114,0M |
| Receita anual sem BESS | R$ 109,0M |
| Incremento percentual | 4,63% |
| Dias com delta > 0 | 491 / 980 (50,1%) |
| Capture rate sem BESS | 0,844 |
| Capture rate com BESS | 0,884 (+3,98 pp) |

Esses valores sao o teto teorico (PLD e FC conhecidos). A Sprint 3 isola o efeito da incerteza do FC (com PLD conhecido) e produzira valores inferiores. A diferenca mede o custo de nao prever perfeitamente a geracao solar.

### Sensibilidades realizadas na Sprint 2

| Analise | Resultado principal |
|---|---|
| Eficiencia round-trip {80%, 85%, 90%} | Queda de ~6% por 5 pp de eficiencia |
| Degradacao c_deg em {0, 55, 110, 165} R$/MWh | Ver notebook Sprint 2, secao 18 |
| Dimensionamento P_max x E_max (grid 3x6) | Ver notebook Sprint 2, secao 19 |

### Insights criticos

1. **Autocorrelacao temporal do PLD limita a arbitragem.** O Bootstrap B (reamostragem hora a hora) inflou o valor do BESS em 4,6x (R$ 24,4M vs. R$ 5,3M). Cenarios devem preservar a estrutura temporal intradiaria.

2. **Distribuicao bimodal do delta.** Mediana = R$ 30 vs. media = R$ 14.424. Metade dos dias nao oferece oportunidade. O valor concentra-se em set-out (spread PLD > R$ 200/MWh, reservatorios baixos) e fins de semana.

3. **Degradacao pode eliminar ciclos marginais.** Com c_deg ~ R$ 110/MWh, ciclos com spread liquido inferior ao custo de desgaste destroem valor.

4. **Sazonalidade forte.** Spread intradiario varia de R$ 38/MWh (jan) a R$ 212/MWh (out). Cenarios de FC devem ser estratificados por mes.

---

## Estrutura de informacao do mercado brasileiro

No mercado brasileiro, o PLD horario e divulgado pela CCEE no dia anterior (D-1). O operador do BESS conhece o perfil de precos das 24 horas **antes** de decidir o despacho. A unica incerteza operacional e o **fator de capacidade** (geracao solar), que depende de condicoes meteorologicas nao perfeitamente previsiveis.

| Variavel | No momento do despacho (D-1) | No momento do investimento |
|---|---|---|
| **PLD** | Conhecido | Incerto |
| **Fator de Capacidade** | Incerto | Incerto |

A Sprint 3 modela o **problema operacional**: bateria fixa, PLD como parametro deterministico, FC como unica variavel de incerteza. A Sprint 4 modela o **problema de investimento**: PLD + FC incertos, dimensionamento como decisao de 1o estagio.

---

## Objetivo da Sprint 3

Construir o modelo estocastico operacional com controle de risco, conforme as Aulas 5, 7 e 11 da disciplina. O modelo deve:

1. **Tratar o PLD como informacao disponivel** (parametro deterministico, divulgado D-1)
2. **Modelar apenas o FC como incerteza** (variavel exogena, nao controlavel)
3. **Usar SAA** para discretizar o espaco amostral do FC (Aula 7)
4. **Incorporar CVaR na funcao objetivo** como medida coerente de risco (Aula 11)
5. **Quantificar o VSS** — custo de nao prever perfeitamente a geracao solar

---

## Formulacao teorica

### Problema estocastico operacional

O BESS tem tamanho fixo (50 MW / 200 MWh). O PLD e conhecido. A incerteza e apenas o FC:

```
max  V(Q(PLD, xi_FC))
```

onde:
- **PLD = (PLD_0, ..., PLD_23)**: perfil de preco das 24 horas, conhecido D-1 (parametro)
- **xi_FC = (FC_0, ..., FC_23)**: incerteza do fator de capacidade horario
- **Q(PLD, xi_FC)**: valor otimo do despacho dado PLD e a realizacao do FC

### Despacho horario por cenario

Para cada cenario s (realizacao do FC), dado o perfil PLD conhecido:

```
Q(PLD, xi^s) = max  Sum_t PLD_t * [G_t^s - p_c_t^s + p_d_t^s] - c_deg * [p_c_t^s + p_d_t^s]

s.a.  SoC_{t+1}^s = SoC_t^s + eta_c * p_c_t^s - p_d_t^s / eta_d
      SoC_min <= SoC_t^s <= E_max
      0 <= p_c_t^s <= P_max
      0 <= p_d_t^s <= P_max
      p_c_t^s <= G_t^s
      G_t^s - p_c_t^s + p_d_t^s >= 0
      SoC_0^s = SoC_init,  ciclagem diaria
```

Note que `PLD_t` **nao e indexado por cenario** — e o mesmo para todos os cenarios (conhecido D-1). Apenas `G_t^s = FC_t^s * capacidade_instalada` varia entre cenarios.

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

Parametros:
- **lambda em [0,1]**: peso do risco. lambda=0 -> risk-neutral (SAA puro); lambda=1 -> foco na cauda
- **alpha**: nivel de confianca do CVaR (usar 0,95, padrao da disciplina)

### SAA -- Sample Average Approximation (Aula 7)

A integral E[Q(PLD, xi_FC)] e aproximada por:
```
(1/S) * Sum_{s=1}^{S} Q(PLD, FC^s)
```

Convergencia: O_p(N^{-1/2}). Testar S em {50, 100, 200, 500, 980} e verificar estabilidade da funcao objetivo (criterio: variacao < 1% entre incrementos).

---

## Geracao de cenarios

### Cenarios de FC (unica incerteza)

**Metodo recomendado**: reamostragem de perfis de FC com estratificacao mensal.

Cada dia historico fornece um perfil de FC de 24 horas. Esse perfil e tratado como unidade indivisivel — preserva a autocorrelacao intradiaria da geracao solar e o perfil horario de irradiacao.

Para gerar S cenarios de FC para um dado dia d:
1. Identificar o mes m do dia d
2. Coletar todos os perfis de FC historicos do mes m (pool de ~80-90 dias)
3. Sortear com reposicao S perfis de FC desse pool
4. Cada cenario s = um perfil completo de 24 horas de FC

**Justificativa**: a estratificacao mensal garante que a sazonalidade de irradiacao seja respeitada. Perfis de FC de janeiro (alta irradiacao) nao sao misturados com perfis de julho (baixa irradiacao).

### PLD como parametro

O PLD entra como parametro deterministico. Duas abordagens possiveis:

1. **Por dia historico**: para cada dia d do Consolidado, o perfil PLD_d e conhecido. Os cenarios de FC sao amostrados do pool do mes correspondente. O modelo e resolvido para cada dia d, produzindo a receita otima sob incerteza de FC condicionada ao PLD observado.

2. **Por cluster de PLD**: agrupar dias com perfis de PLD similares (ex: alto spread vs. baixo spread, dia util vs. fim de semana) e resolver o modelo estocastico para cada cluster.

A abordagem (1) e mais simples e direta. Produz uma receita estocastica por dia historico, diretamente comparavel com a receita deterministico da Sprint 2.

---

## Analises obrigatorias

### 1. Convergencia SAA

Resolver o modelo para S em {50, 100, 200, 500, 980} e plotar funcao objetivo vs. S. Referencia: Aula 7, pagina 8 (Problema do Fazendeiro: 3 cenarios = 2,5% erro, 10 = 0,69%).

### 2. VSS -- Value of Stochastic Solution

```
VSS = z_SP - z_EV
```
- z_SP: solucao otima do modelo estocastico (SAA sobre cenarios de FC)
- z_EV: solucao obtida usando o FC medio por hora (E[FC_t] para o mes correspondente), avaliada sobre todos os S cenarios

O VSS mede especificamente o **custo de nao prever a geracao solar**. Diferentemente da literatura internacional (onde o PLD tambem e incerto), aqui o VSS isola o efeito puro da incerteza de geracao.

### 3. Fronteira eficiente E[R] vs. CVaR

Variar lambda em {0, 0.1, 0.25, 0.5, 0.75, 1.0} e plotar E[Receita] vs. CVaR_95% para cada lambda. Analogo a fronteira de Markowitz (Aula 8).

### 4. Comparacao com upper bound (Sprint 2)

| Metrica | Sprint 2 (info perfeita) | Sprint 3 (FC estocastico) |
|---|---|---|
| E[Delta] diario | R$ 14.424 | ? |
| Delta anualizado | R$ 5,04M | ? |
| VaR 95% | R$ 0 | ? |
| CVaR 95% | R$ 0 | ? |

O gap Sprint 2 - Sprint 3 mede o valor da previsao solar perfeita.

### 5. Cenario com contratacao parcial (extensao)

Modelar o caso em que 80% da garantia fisica e contratada e apenas o excedente vai ao spot:
```
G_excedente(t) = max(0, G(t) - GF_contratada / 24)
```
Belmonte opera sob autoproducao (RIMA). O cenario 100% spot e um upper bound academico. Quantificar o valor do BESS no regime real protege contra a critica obvia da banca.

---

## EDA como pre-requisito

A pasta `Sprints/2/EDA/` contem o notebook de Analise Exploratoria (concluido). As analises informam a geracao de cenarios:

| Analise da EDA | Informa na Sprint 3 |
|---|---|
| ACF/PACF do FC | Estrutura de dependencia temporal da geracao solar |
| Distribuicoes marginais do FC | Validacao da reamostragem de perfis de FC |
| Correlacao PLD x FC | Confirmacao de que PLD e FC sao correlacionados, mas a correlacao e preservada pela reamostragem condicionada ao mes |
| Decomposicao sazonal | Estratificacao mensal na geracao de cenarios de FC |
| Estacionaridade | Validade da premissa SAA para o FC |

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

### Parametros do BESS (fixos na Sprint 3)

```python
BESS = {
    "P_max": 50.0,      # MW (parametro fixo)
    "E_max": 200.0,     # MWh (parametro fixo)
    "SoC_min": 20.0,    # MWh (10% de E_max)
    "SoC_init": 100.0,  # MWh (50% de E_max)
    "eta_c": 0.95,
    "eta_d": 0.95,
}
```

O dimensionamento como variavel de decisao e tratado na Sprint 4.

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

A logica de restricoes (dinamica SoC, limites de potencia, carga pela geracao, ciclagem diaria) deve ser replicada no modelo extenso, indexada por cenario s. A diferenca central: `PLD_t` e o mesmo em todos os cenarios (parametro), enquanto `G_t^s` varia.

O custo de degradacao default para Sprint 3 e **c_deg = 0** (caso base, comparavel com Sprint 2), com sensibilidade posterior a {55, 110, 165} R$/MWh.

### Funcoes de risco

```python
def calc_var(receitas: np.ndarray, alpha: float = 0.95) -> float
def calc_cvar(receitas: np.ndarray, alpha: float = 0.95) -> float
```

Implementacao na celula 25 do notebook Sprint 2.

### Stack tecnico

Pandas (dados), NumPy (arrays), Pyomo + HiGHS (solver), Matplotlib (visualizacao).

---

## Materiais teoricos

Os PDFs em `Materiais Teoricos/Analise de Decisao e Risco/` contem as formulacoes que o projeto deve seguir:

| Aula | Topico | Aplicacao na Sprint 3 |
|---|---|---|
| **Aula 5** | Programacao estocastica dois estagios com recurso | Formulacao do problema, VSS |
| **Aula 7** | Modelos probabilisticos, simulacao, SAA | Geracao de cenarios de FC, convergencia |
| **Aula 8** | Modelo media-variancia (Markowitz) | Analogia: fronteira eficiente E[R] vs. CVaR |
| **Aula 11** | Medidas de risco -- VaR, CVaR | CVaR na F.O. (Definicao 4), linearizacao |

O codigo deve refletir as formulacoes dessas aulas, nao versoes genericas.

---

## Armadilhas conhecidas

1. **Nao gerar cenarios de FC hora a hora sem dependencia temporal.** O perfil solar tem estrutura intradiaria forte (geracao zero a noite, pico ao meio-dia). Reamostrar perfis diarios inteiros de FC.

2. **Mediana do delta e R$ 30, nao R$ 14.424.** Cenarios equiprovaveis precisam de massa suficiente na cauda direita. Estratificacao mensal ajuda.

3. **Set-Out concentram valor desproporcional.** Amostragem uniforme ao longo do ano sub-representa os meses mais valiosos.

4. **O LP extenso e obrigatorio, nao opcional.** A formulacao com CVaR vincula todos os cenarios via z e u^s. Resolver S LPs separados e calcular CVaR a posteriori **nao e equivalente** — perde-se a influencia do risco sobre o despacho. Construir UM unico modelo Pyomo com S x 72 variaveis de despacho + 1 z + S u^s.

5. **CVaR sobre o delta colapsa em zero.** Com 50% dos dias tendo delta nulo, o CVaR_95% do delta e zero. Usar CVaR sobre a receita total R*, nao sobre o delta isolado.

6. **Horizonte de 2,7 anos nao cobre ciclo hidrologico completo.** Resultados sao condicionais ao periodo jul/2023-mar/2026. Declarar explicitamente.

7. **100% spot e premissa academica.** Belmonte opera sob autoproducao (RIMA); apenas ~3% da receita vem do spot. Incluir o cenario de contratacao parcial como extensao.

8. **PLD e parametro, nao incerteza.** A Sprint 3 reflete a realidade operacional do mercado brasileiro: o PLD e divulgado D-1. Tratar PLD como incerteza no despacho infla artificialmente a incerteza do modelo. A incerteza do PLD e tratada na Sprint 4 (horizonte de investimento).

---

## Estrutura sugerida do notebook

| # | Secao | Conteudo |
|---|---|---|
| 1 | Setup e carga | Imports, parametros BESS, carga do Consolidado (pandas) |
| 2 | Geracao de cenarios de FC | Reamostragem de perfis de FC, estratificacao mensal |
| 3 | Modelo estocastico | LP extenso com CVaR (Pyomo + HiGHS), lambda fixo, PLD como parametro |
| 4 | Convergencia SAA | F.O. vs. S cenarios de FC |
| 5 | VSS | Custo de nao prever a geracao solar |
| 6 | Fronteira eficiente | Sweep lambda, plot E[R] vs. CVaR |
| 7 | Comparacao com Sprint 2 | Tabela: info perfeita vs. FC estocastico |
| 8 | Cenario contratual | Receita com 80% GF contratada |
| 9 | Exportacao | Resultados em parquet |

---

## Conexao com a Sprint 4

A Sprint 3 responde: **dado que tenho uma bateria de 50 MW / 200 MWh e conheco o PLD, quanto vale o BESS considerando que nao sei exatamente quanto a usina vai gerar?**

A Sprint 4 responde: **qual o tamanho otimo da bateria, considerando que no horizonte de investimento nao sei nem os precos nem a geracao futura?**

Na Sprint 4:
- O PLD volta a ser incerteza (no horizonte de investimento, e genuinamente desconhecido)
- A reamostragem usa dias inteiros (PLD + FC conjuntos)
- O dimensionamento (P_max, E_max) e a decisao here-and-now de 1o estagio (Definicao 2, Aula 5)

Ver `Sprints/4/HANDOFF.md` para a especificacao completa.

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
