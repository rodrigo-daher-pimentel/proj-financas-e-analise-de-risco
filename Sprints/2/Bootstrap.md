# HANDOFF — Bootstrap de Cenários (1000 Simulações)

## Contexto do Projeto

Projeto acadêmico de Análise de Decisão e Risco (PUC-Rio, Eng. Produção). Tema: otimização da receita de um BESS (sistema de armazenamento por baterias) acoplado à UFV Conjunto Belmonte (solar, PE, submercado Nordeste), via arbitragem intradiária no mercado spot brasileiro.

O notebook da Sprint 2 (`Sprints/2/Otimização de Despacho e Arbitragem.ipynb`) já implementa a **Abordagem A do projeto** (LP determinístico com informação perfeita): resolve um LP de 24 horas para cada dia histórico (980 dias, jul/2023 a mar/2026), obtendo a receita ótima diária como upper bound. VaR e CVaR são calculados a posteriori sobre a distribuição de receitas.

O professor orientou a adição de **bootstrap com 1000 simulações** para expandir o conjunto de cenários e obter intervalos de confiança para as métricas de receita. Esta tarefa implementa essa extensão.

---

## Objetivo

Implementar duas abordagens de bootstrap no notebook existente, como novas seções após a seção 12 (Exportação):

1. **Abordagem A — Bootstrap de Blocos (dias inteiros)**: reamostrar dias completos com reposição.
2. **Abordagem B — Bootstrap Estratificado por Hora**: construir dias sintéticos reamostrando (PLD_h, FC_h) por hora.

Ambas devem produzir intervalos de confiança (IC 95%) para E[R*], VaR, CVaR e delta anual.

---

## Dados Disponíveis no Kernel

Ao executar as novas células, os seguintes objetos já estarão em memória (definidos nas células anteriores do notebook):

### `df` — DataFrame horário (Polars)
- **Shape**: 23.520 linhas (980 dias x 24 horas)
- **Colunas**: `data` (datetime), `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw`, `pld_rs_mwh`, `dia` (Date), `hora` (int 0–23)
- **Uso**: fonte para bootstrap B (resampling por hora)

### `df_res` — DataFrame de resultados diários (Polars)
- **Shape**: 980 linhas
- **Colunas**: `dia` (Date), `receita_otima`, `receita_baseline`, `delta`, `geracao_total_mwh`, `pld_medio`, `pld_spread`, `mes`, `ano`, `delta_pct`, `dia_util`
- **Uso**: fonte para bootstrap A (resampling de dias inteiros — já tem as receitas calculadas)

### `BESS` — dict com parâmetros da bateria
```python
{
    "P_max": 50.0,      # MW
    "E_max": 200.0,     # MWh
    "SoC_min": 20.0,    # MWh (10%)
    "SoC_init": 100.0,  # MWh (50%)
    "eta_c": 0.95,
    "eta_d": 0.95,
}
```

### `solve_daily_lp(pld, gen, bess)` — função do LP diário
- **Input**: arrays numpy (24,) de PLD e geração, dict de parâmetros
- **Output**: dict com `receita_otima`, `receita_baseline`, `delta`, arrays de despacho
- **Tempo**: ~17ms por dia (980 dias em 17s)
- **Solver**: Pyomo + HiGHS (`appsi_highs`)

### Funções auxiliares já definidas
```python
def calc_var(receitas: np.ndarray, alpha: float = 0.95) -> float
def calc_cvar(receitas: np.ndarray, alpha: float = 0.95) -> float
```

### Imports já disponíveis
`polars as pl`, `numpy as np`, `pyomo.environ as pyo`, `matplotlib.pyplot as plt`, `matplotlib.ticker as mticker`, `Path`, `time`

### Variáveis auxiliares
- `MESES_PT`: dict {1: "Jan", ..., 12: "Dez"}
- `DIAS_MES`: dict {1: 31, 2: 28.25, ..., 12: 31}
- `n_dias`: 980

---

## Abordagem A — Bootstrap de Blocos

### Conceito

Reamostrar **dias inteiros** com reposição a partir de `df_res`. Cada amostra bootstrap contém 980 dias (mesmo tamanho do original). Para cada amostra, recalcular as métricas agregadas. Repetir 1000 vezes.

Esta abordagem **não requer resolver o LP novamente** — basta reamostrar as receitas já calculadas. Execução rápida (segundos).

### Pseudocódigo

```python
N_BOOT = 1000
n = df_res.shape[0]  # 980

receitas = df_res["receita_otima"].to_numpy()
deltas = df_res["delta"].to_numpy()
baselines = df_res["receita_baseline"].to_numpy()

rng = np.random.default_rng(seed=42)

resultados_boot_a = []
for b in range(N_BOOT):
    idx = rng.choice(n, size=n, replace=True)
    rec_b = receitas[idx]
    del_b = deltas[idx]
    bas_b = baselines[idx]
    
    resultados_boot_a.append({
        "E_receita_otima": np.mean(rec_b),
        "E_delta": np.mean(del_b),
        "VaR_95_otima": calc_var(rec_b),
        "CVaR_95_otima": calc_cvar(rec_b),
        "VaR_95_delta": calc_var(del_b),
        "CVaR_95_delta": calc_cvar(del_b),
        "delta_anual": np.mean(del_b) * 365.25,  # estimativa simples
    })
```

### Output esperado
- Tabela com IC 95% (percentis 2,5% e 97,5%) para cada métrica
- Histograma da distribuição bootstrap de E[delta] com IC marcado

---

## Abordagem B — Bootstrap Estratificado por Hora

### Conceito

Construir **dias sintéticos** que nunca existiram no histórico. Para cada dia sintético e cada hora h ∈ {0, ..., 23}, sortear aleatoriamente uma observação (PLD_h, Geração_h) do pool histórico de **hora h**. Resolver o LP para cada dia sintético.

Esta abordagem preserva:
- A distribuição marginal de cada hora (PLD das 14h vem do pool de observações das 14h)
- A correlação entre PLD e geração **no mesmo instante** (o par é sorteado junto)

Esta abordagem destrói:
- A autocorrelação temporal entre horas consecutivas (PLD das 14h não se correlaciona com PLD das 13h do mesmo dia sintético)

O efeito: perfis de PLD um pouco mais "serrilhados" que os reais. Para arbitragem diária com LP, o viés tende a ser pequeno — o solver se adapta ao perfil recebido.

### Pseudocódigo

```python
N_BOOT_B = 1000

# Pré-computar pools por hora
# Para cada hora h, extrair todos os pares (PLD, geração) históricos
pools = {}
for h in range(24):
    df_hora = df.filter(pl.col("hora") == h)
    pools[h] = {
        "pld": df_hora["pld_rs_mwh"].to_numpy(),
        "gen": df_hora["geracao_verificada_mw"].to_numpy(),
    }

rng = np.random.default_rng(seed=42)

resultados_boot_b = []
for b in range(N_BOOT_B):
    pld_sintetico = np.zeros(24)
    gen_sintetico = np.zeros(24)
    for h in range(24):
        idx = rng.integers(0, len(pools[h]["pld"]))
        pld_sintetico[h] = pools[h]["pld"][idx]
        gen_sintetico[h] = pools[h]["gen"][idx]
    
    res = solve_daily_lp(pld_sintetico, gen_sintetico, BESS)
    if res is not None:
        resultados_boot_b.append({
            "receita_otima": res["receita_otima"],
            "receita_baseline": res["receita_baseline"],
            "delta": res["delta"],
        })

# Computar métricas sobre os 1000 dias sintéticos
```

### Tempo estimado
- 1000 LPs x ~17ms = ~17 segundos
- Adicionar overhead de resampling: ~20-25 segundos total

### Output esperado
- Distribuição de receitas e deltas dos dias sintéticos
- Comparação com a distribuição histórica (sobrepor histogramas)
- IC 95% para as métricas

---

## Variante opcional — Bootstrap B estratificado por mês

Para preservar a sazonalidade, o pool de cada hora pode ser restrito ao mês correspondente:

```python
# Pool por (mês, hora) em vez de só hora
for m in range(1, 13):
    for h in range(24):
        df_sub = df.filter((pl.col("dia").dt.month() == m) & (pl.col("hora") == h))
        pools[(m, h)] = {"pld": ..., "gen": ...}
```

Isso gera cenários condicionados ao mês, preservando a estrutura sazonal. Recomendado como extensão se o tempo permitir, mas não obrigatório.

---

## Estrutura de Células a Inserir

Inserir as novas seções **após a célula 37** (última célula do notebook, exportação do parquet). As seções devem seguir a numeração existente (continuar de 13 em diante).

### Seção 13 — Bootstrap A (Blocos de Dias)

| Célula | Tipo | Conteúdo |
|---|---|---|
| 38 | markdown | Header + contextualização (resampling de blocos, IC) |
| 39 | code | Execução do bootstrap A (1000 iterações) + tabela de IC |
| 40 | code | Histograma de E[delta] bootstrap com IC 95% |

### Seção 14 — Bootstrap B (Estratificado por Hora)

| Célula | Tipo | Conteúdo |
|---|---|---|
| 41 | markdown | Header + contextualização (dias sintéticos, preservação marginal) |
| 42 | code | Construção dos pools por hora + execução do bootstrap B (1000 LPs) |
| 43 | code | Tabela de métricas dos dias sintéticos |
| 44 | code | Histograma comparando distribuição histórica vs. sintética |

### Seção 15 — Comparação e Síntese do Bootstrap

| Célula | Tipo | Conteúdo |
|---|---|---|
| 45 | markdown | Header + contextualização |
| 46 | code | Tabela comparativa: histórico vs. bootstrap A vs. bootstrap B |

**Células de Markdown analíticas** (interpretando os resultados) devem ser adicionadas **somente após a execução** das células de código correspondentes. Não escrever interpretação antes de ver os outputs.

---

## Regras do Notebook (obrigatórias)

Extraídas do `CLAUDE.md` do projeto:

1. **Código imprime apenas valores brutos** — sem análise embutida em `print()`.
2. **Análise em Markdown** — após cada célula com resultados, inserir Markdown interpretando os outputs com os valores exatos observados.
3. **Markdown somente após execução** — nunca escrever interpretação antes de rodar o código.
4. **Tom acadêmico** — linguagem formal e técnica, sem emojis, sem informalidade.
5. **Seções com headers Markdown** — cada bloco precedido por `##`/`###` com contextualização.
6. **Sem fallbacks** — se algo falhar, parar com erro explícito. Não substituir silenciosamente.

---

## Regras de Visualização (skill `decision-visualization`)

1. **Um gráfico, uma ideia** — não combinar plots não relacionados.
2. **Gráficos contam a história, texto interpreta** — sem blocos de texto dentro do plot.
3. **Título descritivo**, eixos rotulados com unidades, legenda quando necessário.
4. **`figsize` adequado**, `dpi=150`, `plt.tight_layout()`.
5. **Figuras separadas** em sequência, com Markdown entre elas.

---

## Regras de Interação com o Notebook

- **Não executar células automaticamente** — apenas escrever o código. O usuário controla a execução.
- **Não modificar células já executadas** — inserir novas células apenas.
- **Usar nomes descritivos por extenso** — evitar siglas e abreviações em variáveis.
- **Confirmar escopo antes de agir** — o usuário pode interromper se algo divergir.

---

## Conexão com o Notebook via Jupyter MCP

O notebook precisa ser conectado antes de inserir células:

```
mcp__jupyter__use_notebook(
    notebook_name="sprint2_despacho",
    notebook_path="Sprints/2/Otimização de Despacho e Arbitragem.ipynb",
    mode="connect"
)
```

Ferramentas necessárias (carregar via ToolSearch):
- `mcp__jupyter__insert_cell` — inserir células
- `mcp__jupyter__read_cell` — ler células existentes
- `mcp__jupyter__read_notebook` — visão geral do notebook
- `mcp__jupyter__edit_cell_source` — editar células existentes

---

## Checklist de Entrega

- [ ] Seção 13 (Bootstrap A) implementada com tabela de IC e histograma
- [ ] Seção 14 (Bootstrap B) implementada com 1000 LPs, tabela e histograma comparativo
- [ ] Seção 15 com tabela síntese comparando histórico vs. A vs. B
- [ ] Seed fixo (`np.random.default_rng(42)`) para reprodutibilidade
- [ ] Nenhuma célula existente modificada
- [ ] Células de Markdown analíticas adicionadas somente após execução
- [ ] README.md da Sprint 2 atualizado com os resultados do bootstrap (após execução)
