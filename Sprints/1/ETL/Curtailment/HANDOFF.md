# HANDOFF -- ETL de Dados de Curtailment (COFF) Fotovoltaicas

## Contexto do Projeto

Projeto academico de otimizacao da receita de um sistema de armazenamento por baterias (BESS) acoplado a uma usina solar fotovoltaica (UFV Conjunto Belmonte, 455 MW, Pernambuco, submercado Nordeste). O BESS gera valor por dois mecanismos: arbitragem de energia (deslocar geracao para horas de preco alto) e recuperacao de curtailment (absorver energia que seria perdida por restricoes de rede, a custo zero).

O projeto ja possui dois datasets brutos coletados:
- `Sprints/1/ETL/PLD/data/PLD.parquet` — PLD horario por submercado (CCEE)
- `Sprints/1/ETL/Fator de Capacidade/data/Fator de Capacidade.parquet` — Fator de capacidade horario por usina (ONS)

Esses datasets brutos sao consolidados pelo notebook `Sprints/1/ETL/Consolidacao.ipynb`, que filtra para o Conj. Belmonte e o submercado Nordeste, faz o merge e exporta o `Consolidado.parquet`.

**Este ETL coleta o terceiro dataset bruto**: dados de curtailment (COFF) de **todas** as usinas fotovoltaicas do Brasil, publicados pelo ONS. O arquivo bruto resultante sera usado pelo notebook de Consolidacao para filtrar Belmonte e integrar com os demais dados.

---

## Fonte de Dados

### Dataset ONS: Restricao de Operacao por Constrained-off de Usinas Fotovoltaicas

- **Portal**: https://dados.ons.org.br/dataset/restricao_coff_fotovoltaica
- **Descricao**: Apuracao das restricoes de operacao por Constrained-off nas usinas fotovoltaicas classificadas nas modalidades Tipo I, Tipo II-B e Tipo II-C
- **Licenca**: Creative Commons Atribuicao
- **Granularidade**: Semi-horaria (registros a cada 30 minutos)
- **Cobertura temporal**: Abril/2024 em diante (arquivos mensais)
- **Formatos disponiveis**: CSV, XLSX, Parquet
- **Volume**: ~22.000 linhas por mes (todas as usinas FV do Brasil), ~800 KB por parquet

### URLs dos arquivos Parquet

Os arquivos seguem o padrao:
```
https://ons-aws-prod-opendata.s3.amazonaws.com/dataset/restricao_coff_fotovoltaica_tm/RESTRICAO_COFF_FOTOVOLTAICA_{ANO}_{MES:02d}.parquet
```

Meses a coletar (abr/2024 a mar/2026 — overlap com os demais datasets do projeto):

| Mes | Arquivo |
|---|---|
| 2024-04 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_04.parquet` |
| 2024-05 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_05.parquet` |
| 2024-06 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_06.parquet` |
| 2024-07 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_07.parquet` |
| 2024-08 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_08.parquet` |
| 2024-09 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_09.parquet` |
| 2024-10 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_10.parquet` |
| 2024-11 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_11.parquet` |
| 2024-12 | `RESTRICAO_COFF_FOTOVOLTAICA_2024_12.parquet` |
| 2025-01 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_01.parquet` |
| 2025-02 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_02.parquet` |
| 2025-03 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_03.parquet` |
| 2025-04 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_04.parquet` |
| 2025-05 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_05.parquet` |
| 2025-06 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_06.parquet` |
| 2025-07 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_07.parquet` |
| 2025-08 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_08.parquet` |
| 2025-09 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_09.parquet` |
| 2025-10 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_10.parquet` |
| 2025-11 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_11.parquet` |
| 2025-12 | `RESTRICAO_COFF_FOTOVOLTAICA_2025_12.parquet` |
| 2026-01 | `RESTRICAO_COFF_FOTOVOLTAICA_2026_01.parquet` |
| 2026-02 | `RESTRICAO_COFF_FOTOVOLTAICA_2026_02.parquet` |
| 2026-03 | `RESTRICAO_COFF_FOTOVOLTAICA_2026_03.parquet` |

Total: 24 arquivos.

---

## Schema do Dataset Bruto

| Coluna | Tipo no parquet | Descricao |
|---|---|---|
| `id_subsistema` | string | Sigla do submercado (ex: NE, SE, S, N) |
| `nom_subsistema` | string | Nome do submercado |
| `id_estado` | string | Sigla da UF |
| `nom_estado` | string | Nome do estado |
| `nom_usina` | string | Nome da usina |
| `id_ons` | string | Identificador ONS da usina |
| `ceg` | string | Codigo de empreendimento de geracao |
| `din_instante` | datetime64 | Timestamp do registro (semi-horario, a cada 30 min) |
| `val_geracao` | **object** | Geracao real despachada (MW) |
| `val_geracaolimitada` | **object** | Limite de despacho imposto pelo ONS (MW). Vazio = sem limite |
| `val_disponibilidade` | **object** | Capacidade disponivel da usina (MW) |
| `val_geracaoreferencia` | **object** | Geracao que a usina teria sem restricao (MW) |
| `val_geracaoreferenciafinal` | **object** | Geracao de referencia apos ajustes finais (MW) |
| `cod_razaorestricao` | string | Codigo da razao da restricao (REL, CNF, ENE, ou vazio) |
| `cod_origemrestricao` | string | Codigo da origem da restricao |
| `dsc_restricao` | string | Descricao textual da restricao |

**ATENCAO CRITICA**: as colunas `val_*` vem como tipo `object` (string) no parquet, nao como float. Devem ser convertidas com `pd.to_numeric(col, errors='coerce')`. Strings vazias viram `NaN` apos conversao.

### Codigos de razao de restricao

| Codigo | Significado | Tipo regulatorio |
|---|---|---|
| `REL` | Confiabilidade do sistema | Tipo II-B |
| `CNF` | Congestionamento de rede | Tipo II-C |
| `ENE` | Restricao energetica | Tipo I (elegivel a ressarcimento ESS) |
| (vazio) | Sem restricao ativa naquele intervalo | -- |

---

## Objetivo deste ETL

Baixar os 24 arquivos mensais, concatenar **todas** as usinas num unico DataFrame, converter colunas numericas, e exportar como parquet bruto. **Nao filtrar por usina** — o filtro para Belmonte sera feito no notebook de Consolidacao (`Sprints/1/ETL/Consolidacao.ipynb`), seguindo o mesmo padrao dos ETLs de PLD e Fator de Capacidade.

---

## Pipeline do ETL

### Passo 1: Setup

```python
import pandas as pd
from pathlib import Path

BASE_URL = "https://ons-aws-prod-opendata.s3.amazonaws.com/dataset/restricao_coff_fotovoltaica_tm"
DATA_DIR = Path("data")
DATA_DIR.mkdir(exist_ok=True)
```

### Passo 2: Download e concatenacao

```python
meses = []
for ano in [2024, 2025, 2026]:
    for mes in range(1, 13):
        if (ano == 2024 and mes < 4) or (ano == 2026 and mes > 3):
            continue
        meses.append((ano, mes))

frames = []
for ano, mes in meses:
    filename = f"RESTRICAO_COFF_FOTOVOLTAICA_{ano}_{mes:02d}.parquet"
    url = f"{BASE_URL}/{filename}"
    print(f"Baixando {filename}...")
    df_mes = pd.read_parquet(url)
    frames.append(df_mes)
    print(f"  {len(df_mes)} linhas, {df_mes['id_ons'].nunique()} usinas")

coff_bruto = pd.concat(frames, ignore_index=True)
print(f"\nTotal: {len(coff_bruto)} linhas, {coff_bruto['id_ons'].nunique()} usinas")
```

### Passo 3: Converter colunas numericas

```python
colunas_numericas = [
    "val_geracao",
    "val_geracaolimitada",
    "val_disponibilidade",
    "val_geracaoreferencia",
    "val_geracaoreferenciafinal",
]
for coluna in colunas_numericas:
    coff_bruto[coluna] = pd.to_numeric(coff_bruto[coluna], errors="coerce")
```

### Passo 4: Validacao rapida

```python
print(f"Shape: {coff_bruto.shape}")
print(f"Periodo: {coff_bruto['din_instante'].min()} a {coff_bruto['din_instante'].max()}")
print(f"Usinas unicas: {coff_bruto['id_ons'].nunique()}")
print(f"Submercados: {coff_bruto['id_subsistema'].unique().tolist()}")
print(f"\nDtypes:")
print(coff_bruto.dtypes)
print(f"\nNulls por coluna:")
print(coff_bruto.isnull().sum())
print(f"\nRazoes de restricao:")
print(coff_bruto["cod_razaorestricao"].value_counts(dropna=False))
```

### Passo 5: Exportar parquet bruto

```python
caminho_saida = DATA_DIR / "Curtailment.parquet"
coff_bruto.to_parquet(caminho_saida, index=False)
print(f"Exportado: {caminho_saida} ({caminho_saida.stat().st_size / 1e6:.1f} MB)")
```

---

## Output Esperado

### Arquivo: `Sprints/1/ETL/Curtailment/data/Curtailment.parquet`

- **Conteudo**: Todas as usinas fotovoltaicas do Brasil, sem filtro
- **Granularidade**: Semi-horaria (30 min)
- **Periodo**: Abril/2024 a Marco/2026
- **Shape estimado**: ~530.000 linhas (24 meses x ~22.000 linhas/mes)
- **Colunas**: as 16 do schema original, com `val_*` convertidas para float64
- **Tamanho estimado**: ~15-20 MB

### Nota sobre uso downstream

O notebook `Sprints/1/ETL/Consolidacao.ipynb` consumira este parquet para:
1. Filtrar por `id_ons == 'CJU_PEBELM'` (Conj. Belmonte)
2. Agregar de semi-horario para horario (media dos dois intervalos de 30 min por hora)
3. Calcular curtailment: `max(0, val_geracaoreferencia - val_geracao)`
4. Fazer merge com o Consolidado existente (PLD + FC)

A usina Conj. Belmonte tem `id_ons = 'CJU_PEBELM'` e `val_disponibilidade ~ 455 MW`.

---

## Estrutura do Notebook

O notebook deve ser criado em: `Sprints/1/ETL/Curtailment/Curtailment.ipynb`

| # | Secao | Conteudo |
|---|---|---|
| 1 | Setup | Imports, constantes (URL base, diretorio de saida) |
| 2 | Download | Loop sobre 24 meses, download dos parquets, concatenacao |
| 3 | Limpeza de tipos | Converter `val_*` de object para float64 |
| 4 | Exploracao rapida | Shape, periodo, contagem de usinas, restricoes por tipo, sample |
| 5 | Exportacao | Salvar `Curtailment.parquet` em `data/` |

**Nao** incluir filtro por usina, agregacao horaria, calculo de curtailment ou merge com Consolidado. Essas etapas pertencem ao notebook de Consolidacao.

---

## Convencoes Tecnicas

- **Linguagem**: Python
- **Bibliotecas**: Pandas
- **Sem fallbacks**: se um download falhar ou uma coluna nao existir, o processo deve parar com erro explicito. Nao substituir por valores sinteticos ou dados alternativos.
- **Nao executar celulas automaticamente** — apenas escrever o codigo. O usuario controla a execucao.
- **Nomes descritivos por extenso** — evitar siglas e abreviacoes em variaveis e nomes de arquivo.
- **Codigo imprime apenas valores brutos** (shapes, dtypes, contagens). Analise em celulas Markdown separadas, somente apos execucao.
- **Tom academico**: linguagem formal e tecnica, sem emojis, sem informalidade.

---

## Conexao com o Jupyter MCP

```
mcp__jupyter__use_notebook(
    notebook_name="etl_curtailment",
    notebook_path="Sprints/1/ETL/Curtailment/Curtailment.ipynb",
    mode="create"
)
```

---

## Checklist de Entrega — ETL Bruto

- [ ] 24 arquivos mensais (abr/2024 a mar/2026) baixados com sucesso
- [ ] Todos concatenados num unico DataFrame (todas as usinas, sem filtro)
- [ ] Colunas `val_*` convertidas de object para float64
- [ ] Exploracao rapida impressa: shape, periodo, numero de usinas, distribuicao de restricoes
- [ ] `Curtailment.parquet` exportado em `Sprints/1/ETL/Curtailment/data/`
- [ ] Nenhuma celula executada automaticamente

---
---

# Parte 2 — Integracao do Curtailment no Notebook de Consolidacao

Apos o ETL bruto estar completo (`Curtailment.parquet` salvo), o notebook `Sprints/1/ETL/Consolidacao.ipynb` deve ser atualizado para incorporar o curtailment ao `Consolidado.parquet`.

## Estado atual do notebook de Consolidacao

O notebook usa **Polars LazyFrames** (excecao historica — manter Polars por consistencia com o codigo existente). Estrutura atual (12 celulas):

| Indice | Tipo | Conteudo |
|---|---|---|
| 0 | markdown | Header: "Consolidacao — PLD + Fator de Capacidade (Conj. Belmonte)" |
| 1 | markdown | Secao 1: Carga lazy dos datasets |
| 2 | code | `pl.scan_parquet` para PLD e FC |
| 3 | markdown | Secao 2: Filtros — Conj. Belmonte e submercado Nordeste |
| 4 | code | Filtro `usina == "Conj. Belmonte"`, `submercado == "NORDESTE"` |
| 5 | markdown | Secao 3: Merge por timestamp |
| 6 | code | Inner join FC + PLD por `data`/`data_hora`, `.collect()` → `df` |
| 7 | markdown | Secao 4: Validacao |
| 8 | code | Nulos, duplicatas, cobertura por ano, `describe()` |
| 9 | markdown | Secao 5: Exportacao |
| 10 | code | `write_parquet("Consolidado.parquet")` |
| 11 | code | `write_excel("Consolidado.xlsx")` |

Variaveis em memoria apos celula 6:
- `df` — DataFrame Polars com colunas: `data`, `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw`, `pld_rs_mwh`
- `BASE` — `Path(".")`
- Constantes: `USINA = "Conj. Belmonte"`, `SUBMERCADO = "NORDESTE"`

## Alteracoes necessarias

### 1. Atualizar celula 0 (markdown header)

Adicionar Curtailment ao titulo e a lista de inputs:

```markdown
# Consolidacao — PLD + Fator de Capacidade + Curtailment (Conj. Belmonte)

Merge dos datasets de **PLD horario** (CCEE), **Fator de Capacidade** (ONS) e **Curtailment COFF** (ONS)
em uma base unificada para o Conjunto Belmonte (UFV solar, PE, submercado Nordeste).

- **Inputs**: `PLD/data/PLD.parquet`, `Fator de Capacidade/data/Fator de Capacidade.parquet`, `Curtailment/data/Curtailment.parquet`
- **Output**: `Consolidado.parquet`
- **Granularidade**: horaria
- **Filtros**: `usina == "Conj. Belmonte"` / `id_ons == "CJU_PEBELM"`, `submercado == "NORDESTE"`
- **Stack**: Polars LazyFrames
- **Nota**: O COFF cobre abr/2024-mar/2026 (24 meses). Horas anteriores a abr/2024 terao `curtailment_mw = null`.
```

### 2. Adicionar carga do COFF na celula 2

Adicionar apos as linhas existentes de `lf_pld` e `lf_fc`:

```python
COFF_PATH = BASE / "Curtailment" / "data" / "Curtailment.parquet"
lf_coff = pl.scan_parquet(COFF_PATH)

print("\nCOFF schema:")
print(lf_coff.collect_schema())
```

### 3. Adicionar filtro + agregacao do COFF na celula 4

Adicionar apos os filtros existentes de FC e PLD:

```python
ID_ONS_BELMONTE = "CJU_PEBELM"

lf_coff_belm = (
    lf_coff
    .filter(pl.col("id_ons") == ID_ONS_BELMONTE)
    .with_columns([
        pl.col("val_geracao").cast(pl.Float64, strict=False),
        pl.col("val_geracaoreferencia").cast(pl.Float64, strict=False),
        pl.col("val_geracaolimitada").cast(pl.Float64, strict=False),
        pl.col("din_instante").dt.truncate("1h").alias("hora_cheia"),
    ])
    .group_by("hora_cheia")
    .agg([
        pl.col("val_geracao").mean().alias("coff_geracao_real_mw"),
        pl.col("val_geracaoreferencia").mean().alias("geracao_referencia_mw"),
        pl.col("val_geracaolimitada").mean().alias("geracao_limitada_mw"),
    ])
    .with_columns(
        (pl.col("geracao_referencia_mw") - pl.col("coff_geracao_real_mw"))
        .clip(lower_bound=0)
        .fill_null(0)
        .alias("curtailment_mw")
    )
    .select("hora_cheia", "curtailment_mw", "geracao_referencia_mw")
)

n_coff = lf_coff_belm.select(pl.len()).collect().item()
print(f"COFF (Conj. Belmonte, horario): {n_coff:>8,} registros")
```

**Notas sobre a agregacao**:
- `din_instante` e semi-horario (HH:00 e HH:30). `truncate("1h")` agrupa os dois registros na hora cheia.
- `mean()` e correto porque os valores sao potencia instantanea (MW), nao energia (MWh).
- `curtailment_mw = max(0, geracao_referencia - geracao_real)`. Quando `geracao_referencia` e null (sem restricao), `fill_null(0)` garante curtailment = 0.
- Colunas `val_*` do COFF sao strings no parquet bruto — o `cast(pl.Float64, strict=False)` converte para float (strings vazias viram null).

### 4. Modificar o merge na celula 6

Adicionar o left join com curtailment **apos** o inner join PLD+FC existente:

```python
lf_merged = (
    lf_fc_belm
    .join(lf_pld_ne, left_on="data", right_on="data_hora", how="inner")
    .join(lf_coff_belm, left_on="data", right_on="hora_cheia", how="left")
    .sort("data")
)

df = lf_merged.collect()
```

O `how="left"` preserva todas as horas do merge PLD+FC. Horas antes de abr/2024 (sem dados COFF) terao `curtailment_mw = null` e `geracao_referencia_mw = null`.

### 5. Atualizar validacao na celula 8

Adicionar apos as validacoes existentes:

```python
# Curtailment
n_coff_valido = df.filter(pl.col("curtailment_mw").is_not_null()).shape[0]
n_coff_positivo = df.filter(pl.col("curtailment_mw") > 0).shape[0]
print(f"\nCurtailment:")
print(f"  Horas com dado COFF: {n_coff_valido:,} / {df.shape[0]:,}")
print(f"  Horas com curtailment > 0: {n_coff_positivo:,}")
if n_coff_positivo > 0:
    media_curt = df.filter(pl.col("curtailment_mw") > 0)["curtailment_mw"].mean()
    print(f"  Curtailment medio (quando > 0): {media_curt:.1f} MW")
```

### 6. Exportacao (celulas 10 e 11)

Nao requer alteracao — o `df` atualizado ja inclui as colunas de curtailment e sera exportado normalmente.

## Colunas do Consolidado atualizado

| Coluna | Tipo | Origem |
|---|---|---|
| `data` | datetime64 | FC + PLD (inner join) |
| `fator_capacidade` | float64 | FC |
| `geracao_verificada_mw` | float64 | FC |
| `capacidade_instalada_mw` | float64 | FC |
| `pld_rs_mwh` | float64 | PLD |
| `curtailment_mw` | float64 | **COFF** — energia curtailada (MW). null antes de abr/2024 |
| `geracao_referencia_mw` | float64 | **COFF** — geracao sem restricao (MW). null antes de abr/2024 |

Shape: 23.520 linhas (inalterado — left join nao adiciona nem remove linhas).

## Checklist de Entrega — Consolidacao

- [ ] Header atualizado para mencionar Curtailment
- [ ] `lf_coff` carregado via `scan_parquet`
- [ ] Filtro por `CJU_PEBELM`, agregacao semi-horaria para horaria, calculo de curtailment
- [ ] Left join com o merge PLD+FC existente
- [ ] Validacao de curtailment (horas com dado, horas com curtailment > 0, media)
- [ ] `Consolidado.parquet` exportado com 7 colunas (5 originais + 2 novas)
- [ ] Shape inalterado (23.520 linhas)
- [ ] Horas antes de abr/2024 com curtailment = null (nao zero)
