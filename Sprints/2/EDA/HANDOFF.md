# HANDOFF -- Analise Exploratoria de Dados (EDA)

## Contexto do Projeto

Projeto academico de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). Tema: otimizacao da receita de um sistema de armazenamento por baterias (BESS) de 50 MW / 200 MWh acoplado a UFV Conjunto Belmonte (455 MW, solar, Pernambuco, submercado Nordeste), via arbitragem intradiaria no mercado spot brasileiro (PLD horario).

O projeto ja completou:
- **Sprint 1**: ETL de dados -- PLD horario (CCEE) e Fator de Capacidade horario (ONS) do Conj. Belmonte, consolidados num dataset horario de 23.520 linhas (980 dias x 24h, jul/2023 a mar/2026).
- **Sprint 2**: Otimizacao de despacho com informacao perfeita -- LP deterministico de 24h para cada dia historico, produzindo um upper bound da receita de arbitragem. Resultado: delta anualizado de R$ 5,04M (IC 95%: R$ 4,60M-5,46M). Apenas 491 dos 980 dias geram valor positivo. Mediana do delta = R$ 30, media = R$ 14.424 -- distribuicao dominada pela cauda direita.

A proxima etapa (**Sprint 3**) e construir um modelo estocastico operacional com SAA (Sample Average Approximation) e CVaR, onde o FC e a unica variavel de incerteza (o PLD e conhecido D-1 no mercado brasileiro). Esse modelo requer geracao de cenarios representativos de FC, cuja qualidade depende do entendimento da estrutura estatistica dos dados. **Este notebook de EDA e pre-requisito para a Sprint 3.**

### Insight critico da Sprint 2

Um teste de Bootstrap com reamostragem independente por hora (sem preservar autocorrelacao temporal) inflou o valor do BESS em **4,6x** (R$ 24,4M/ano vs. R$ 5,3M/ano). Mecanismo: sortear cada hora de forma independente gera perfis de PLD com spreads intradiarios artificialmente grandes, que o LP explora com informacao perfeita. Isso prova que a estrutura de dependencia temporal do PLD e o fator dominante que limita oportunidades de arbitragem. A EDA deve quantificar essa estrutura formalmente.

### Sazonalidade identificada (Sprint 2)

O spread intradiario do PLD varia de R$ 38/MWh (jan, abr, mai -- PLD estavel) a R$ 212/MWh (out -- reservatorios baixos, PLD volatil). Tres regimes aproximados no Nordeste:
- **Chuvoso (dez-abr)**: alta irradiacao, reservatorios cheios, PLD baixo, spread pequeno
- **Seco (mai-ago)**: irradiacao menor, reservatorios esvaziando, PLD em alta
- **Transicao (set-nov)**: reservatorios no minimo, PLD volatil, maiores oportunidades de arbitragem

---

## Objetivo deste Notebook

Realizar uma analise exploratoria completa dos dados de PLD e Fator de Capacidade, produzindo diagnosticos que informem a geracao de cenarios para o modelo estocastico. Cada analise tem uma justificativa pratica direta para a Sprint 3.

---

## Dados Disponiveis

### Dataset principal

| Arquivo | Caminho | Shape | Colunas |
|---|---|---|---|
| Consolidado | `../../1/ETL/Consolidado.parquet` (relativo ao notebook) | 23.520 x 5+ | `data`, `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw`, `pld_rs_mwh` |

- **Periodo**: jul/2023 a mar/2026 (~2,7 anos, 980 dias completos de 24h)
- **Granularidade**: horaria
- **Submercado**: Nordeste
- **Usina**: Conjunto Belmonte (CJU_PEBELM, 455 MW -- agrega Belmonte I 155 MW + Belmonte II ~300 MW)

**Carregar com pandas** (nao Polars -- diretriz do CLAUDE.md):
```python
import pandas as pd
from pathlib import Path

DIRETORIO_PROJETO = Path("../../..").resolve()  # raiz do projeto
df = pd.read_parquet(DIRETORIO_PROJETO / "Sprints/1/ETL/Consolidado.parquet")
```

**Nota**: todos os caminhos de dados devem usar `DIRETORIO_PROJETO` como ancora, pois o working directory do Jupyter e o diretorio do notebook (`Sprints/2/EDA/`), nao a raiz do projeto.

Adicionar colunas derivadas:
```python
df["dia"] = df["data"].dt.date
df["hora"] = df["data"].dt.hour
df["mes"] = df["data"].dt.month
df["ano"] = df["data"].dt.year
```

### Dataset de referencia (resultados Sprint 2)

| Arquivo | Caminho | Shape | Conteudo |
|---|---|---|---|
| Resultados diarios | `../resultados_despacho.parquet` (relativo ao notebook) | 980 x 11 | `dia`, `receita_otima`, `receita_baseline`, `delta`, `geracao_total_mwh`, `pld_medio`, `pld_spread`, `mes`, `ano`, `delta_pct`, `dia_util` |

Util para cruzar padroes exploratorios com resultados da otimizacao (ex: correlacao entre spread intradiario e delta do BESS).

Carregar via ancora:
```python
df_resultados = pd.read_parquet(DIRETORIO_PROJETO / "Sprints/2/resultados_despacho.parquet")
```

---

## Analises Requeridas

### 1. Perfis intradiarios medios -- PLD e Geracao por hora

**O que fazer**: Calcular PLD medio e geracao media por hora do dia (0-23), estratificado por estacao (chuvoso: dez-abr; seco: mai-ago; transicao: set-nov).

**Por que importa**: Mostra o "duck curve" do Nordeste -- PLD deprimido durante pico solar e elevado na ponta noturna. Essa assimetria e o fundamento economico do BESS. Se o perfil for plano, o BESS nao tem valor.

**Output esperado**: Grafico com 2 eixos Y (PLD a esquerda, geracao a direita) x 24 horas, com 3 curvas (uma por regime sazonal).

### 2. Autocorrelacao do PLD -- ACF e PACF

**O que fazer**:
- ACF/PACF do PLD horario (lags 1-72h, mostrando dependencia intradiaria e inter-diaria)
- ACF/PACF do PLD medio diario (lags 1-60 dias)
- ACF/PACF do spread intradiario diario (max PLD - min PLD por dia) (lags 1-60 dias)

**Por que importa**: A ACF informa o tamanho de bloco para o bootstrap da Sprint 3. Se a autocorrelacao inter-diaria do PLD medio decai para zero em 1-2 lags, blocos de 1 dia sao suficientes. Se persiste por 5-7 dias, blocos maiores podem ser necessarios. O Bootstrap B da Sprint 2 provou que destruir autocorrelacao intradiaria infla o valor em 4,6x -- a ACF quantifica essa dependencia.

**Bibliotecas**: `statsmodels.graphics.tsaplots.plot_acf`, `plot_pacf`.

**Output esperado**: 3 pares de graficos ACF/PACF (PLD horario, PLD diario, spread diario). Interpretar os lags significativos e sua implicacao para o tamanho de bloco.

### 3. Distribuicoes marginais por hora

**O que fazer**: Para cada hora h em {0, ..., 23}, plotar o histograma (ou KDE) do PLD. Comparar a forma da distribuicao entre horas do dia (ex: hora 12 vs. hora 20). Opcionalmente, overlay por estacao.

**Por que importa**: A reamostragem de dias inteiros preserva as distribuicoes marginais por hora (cada hora h vem de um dia real onde as 24 horas coexistiram). Se as marginais variam muito entre meses, isso justifica estratificacao mensal na geracao de cenarios.

**Output esperado**: Grid de subplots (4x6 para 24 horas) com KDE do PLD.

### 4. Correlacao cruzada PLD x Fator de Capacidade

**O que fazer**:
- Correlacao de Pearson entre PLD e fator de capacidade (ou geracao), calculada por hora do dia
- Correlacao por mes
- Scatter plots PLD vs. geracao para horas selecionadas (ex: 10h, 14h, 18h, 22h)

**Por que importa**: A correlacao negativa (solar gera quando PLD e baixo) e o fundamento da arbitragem. Quantifica-la por hora e mes permite avaliar se a reamostragem de pares (PLD_h, G_h) dentro de cada hora preserva a correlacao adequadamente.

**Output esperado**: Grafico de barras (correlacao por hora, 0-23) e heatmap (correlacao por mes x hora). Scatter plots selecionados.

### 5. Decomposicao sazonal

**O que fazer**:
- Medias mensais de PLD, geracao, spread intradiario
- Box plots mensais do PLD medio diario e do delta diario (da Sprint 2)
- Identificar e validar os 3 regimes (chuvoso, seco, transicao)

**Por que importa**: A Sprint 2 identificou sazonalidade forte. A decomposicao formal valida os regimes e informa a estratificacao dos cenarios.

**Output esperado**: Grid 2x2 de box plots mensais (PLD medio, geracao, spread, delta). Tabela com estatisticas por regime.

### 6. Analise do spread intradiario

**O que fazer**:
- Calcular spread diario = max(PLD) - min(PLD) para cada dia
- Distribuicao do spread por mes
- Correlacao entre spread e delta do BESS (usar dados da Sprint 2)

**Por que importa**: O spread intradiario e o driver direto da receita de arbitragem. Se spread < custo round-trip (~10% do PLD), o BESS nao agrega valor.

**Output esperado**: Histograma do spread diario, scatter plot spread vs. delta, tabela com percentis do spread por mes.

### 7. Teste de estacionaridade

**O que fazer**:
- Teste ADF (Augmented Dickey-Fuller) sobre o PLD medio diario
- Teste KPSS sobre o PLD medio diario
- Se nao estacionario, testar em primeira diferenca
- Verificar se ha tendencia visual (queda por entrada de renovaveis, mudanca de regime)

**Por que importa**: A SAA da Sprint 3 assume que os cenarios amostrados do historico representam a distribuicao futura. Se o PLD tem tendencia ou mudanca de regime no periodo amostrado (2,7 anos), a amostragem e enviesada.

**Bibliotecas**: `statsmodels.tsa.stattools.adfuller`, `statsmodels.tsa.stattools.kpss`.

**Output esperado**: Tabela com estatisticas de teste, p-valores e conclusao. Se nao estacionario, discutir implicacoes.

### 8. Duck curve do Nordeste

**O que fazer**: Construir o perfil horario medio da "receita marginal da geracao solar" -- PLD_h x FC_h para cada hora -- e comparar com o perfil de PLD puro. Estratificar por estacao.

**Por que importa**: Mostra visualmente onde o valor se concentra. A area entre as curvas de PLD e PLD x FC e o potencial de arbitragem. Quando PLD x FC cai no pico solar mas o PLD sobe a noite, a bateria captura essa diferenca.

**Output esperado**: Grafico com perfil horario de PLD (barras), PLD x FC (linha), e geracao (area), por estacao.

---

## Conexao com a Sprint 3

Na Sprint 3, o FC e a unica variavel de incerteza (PLD e conhecido D-1). A EDA informa a geracao de cenarios de FC:

| Analise da EDA | Informa na Sprint 3 |
|---|---|
| ACF/PACF do FC | Estrutura de dependencia temporal da geracao solar; tamanho de bloco |
| ACF/PACF do PLD | Confirmacao de que a autocorrelacao limita arbitragem (Bootstrap B: 4,6x) |
| Distribuicoes marginais do FC | Validacao da reamostragem de perfis de FC |
| Correlacao PLD x FC | Confirmacao de correlacao cruzada; preservada pela estratificacao mensal |
| Decomposicao sazonal | Estratificacao mensal na geracao de cenarios de FC |
| Estacionaridade | Validade da premissa SAA para o FC |
| Spread intradiario | Fracao de dias com oportunidade de arbitragem |

---

## Convencoes do Notebook

Extraidas do `CLAUDE.md` do projeto -- todas obrigatorias:

1. **Codigo imprime apenas valores brutos** (p-valores, coeficientes, shapes). Sem analise em `print()`.
2. **Analise em Markdown**: apos cada celula com resultados, inserir Markdown interpretando os outputs com valores exatos.
3. **Markdown somente apos execucao**: nunca escrever interpretacao antes de rodar o codigo.
4. **Tom academico**: linguagem formal e tecnica, sem emojis, sem informalidade.
5. **Secoes com headers Markdown**: cada bloco logico precedido por `##`/`###` com contextualizacao.
6. **Sem fallbacks**: se algo falhar, erro explicito -- nunca substituir silenciosamente.
7. **Pandas, nao Polars**: o Consolidado tem 23.520 linhas.
8. **Nao executar celulas sem autorizacao do usuario** -- apenas escrever.
9. **Nomes descritivos por extenso** -- evitar siglas e abreviacoes em variaveis.

---

## Bibliotecas recomendadas

A primeira celula do notebook deve verificar e instalar dependencias que nao fazem parte da biblioteca padrao:

```python
import subprocess, importlib

for pacote in ["statsmodels", "scipy"]:
    try:
        importlib.import_module(pacote)
    except ImportError:
        subprocess.check_call(["pip", "install", pacote])
```

Imports do notebook:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.ticker as mticker
from pathlib import Path
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
from statsmodels.tsa.stattools import adfuller, kpss
from scipy import stats
```

---

## Estrutura sugerida do notebook

| # | Secao | Analises |
|---|---|---|
| 1 | Setup e carga | Imports, pd.read_parquet, colunas derivadas, shape/describe |
| 2 | Perfis intradiarios | Medias horarias de PLD e geracao, estratificadas por estacao |
| 3 | Duck curve | PLD x FC por hora, potencial de arbitragem visual |
| 4 | Autocorrelacao | ACF/PACF horario e diario do PLD |
| 5 | Distribuicoes marginais | Histogramas/KDE do PLD por hora |
| 6 | Correlacao PLD x FC | Por hora, por mes, scatter plots |
| 7 | Decomposicao sazonal | Box plots mensais, regimes, estatisticas |
| 8 | Spread intradiario | Distribuicao, correlacao com delta Sprint 2 |
| 9 | Estacionaridade | ADF, KPSS, tendencia visual |
| 10 | Sintese | Tabela-resumo das implicacoes para a Sprint 3 |

---

## Arquivo de saida

O notebook deve ser salvo em:
```
Sprints/2/EDA/Analise Exploratoria.ipynb
```

---

## Conexao com o Jupyter MCP

```
mcp__jupyter__use_notebook(
    notebook_name="eda_sprint2",
    notebook_path="Sprints/2/EDA/Analise Exploratoria.ipynb",
    mode="create"
)
```
