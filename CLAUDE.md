# Projeto — Finanças e Análise de Risco

## Visão Geral

Disciplinas de Finanças e Análise de Decisão e Risco, PUC-Rio (Engenharia de Produção). O projeto cobre temas como decisão sob incerteza, árvores de decisão, simulação, modelos média-variância, medidas de risco e otimização sob incerteza.

### Objetivo do Projeto

Otimizar a receita da UFV Conjunto Belmonte (455 MW, PE, submercado Nordeste) via sistema de armazenamento por baterias (BESS), **mitigando o vertimento e realizando arbitragem de energia** no mercado brasileiro. O BESS gera valor por dois mecanismos:
1. **Recuperação de curtailment**: absorver energia que seria perdida por restrições de rede (custo de carga = zero)
2. **Arbitragem intradiária**: carregar quando o PLD está baixo e descarregar quando está alto (custo de carga = PLD)

O projeto deve conter modelo estocástico, simulação e modelo de decisão/otimização, alinhados com os métodos ensinados em aula.

## Estrutura de Pastas

- `Materiais Teóricos/` — slides e documentos das aulas do professor, organizados por disciplina. Contém os métodos, formulações e abordagens que devem ser seguidos. Antes de implementar qualquer modelo ou algoritmo, consultar essa pasta para alinhar com o que foi ensinado em aula. Usar as formulações, notações e exemplos dos materiais como base para a implementação prática sempre que possível — o código deve refletir a teoria conforme apresentada em aula, não versões genéricas.
  - `Análise de Decisão e Risco/` — PDFs das aulas de ADR. Aulas mais relevantes: **5** (programação estocástica dois estágios), **7** (modelos probabilísticos, simulação, SAA), **8** (modelo média-variância), **11** (VaR, CVaR)
- `Fundamentação/` — 8 blocos de investigação teórica, cada um com `HANDOFF.md` (questões) e `PESQUISA.md` (respostas com fontes)
- `Abordagens de Otimização.md` — documento de referência para a formulação matemática: LP determinístico (Sprint 2), modelo estocástico com FC como incerteza (Sprint 3) e modelo dois estágios completo com dimensionamento (Sprint 4). Consultar antes de implementar qualquer modelo de otimização.
- `Premissas do Modelo.md` — documento de referência para premissas do modelo: parâmetros financeiros (CAPEX, OPEX, WACC), regulatórios (Lei 15.269, ANEEL) e de engenharia (eficiência, degradação, vida útil). Consultar antes de definir parâmetros.
- `Extensões.md` — extensões que fortalecem o core metodológico sem adicionar complexidade fora de escopo. Prioritária: curtailment desagregado por razão (segundo pilar de receita). Secundárias registradas como referência.
- `Sprints/` — entregáveis organizados por etapa
  - `1/` — ETL: coleta e consolidação dos dados brutos (PLD + FC + Curtailment)
    - `ETL/` — notebooks de extração, datasets finais em parquet e Excel
      - `PLD/` — ETL do PLD horário (CCEE)
      - `Fator de Capacidade/` — ETL do Fator de Capacidade horário (ONS)
      - `Curtailment/` — ETL dos dados de COFF fotovoltaicas (ONS). Contém `HANDOFF.md` com instruções completas para coleta e integração na Consolidação
      - `Consolidação.ipynb` — merge dos três datasets, filtro para Belmonte + Nordeste
  - `2/` — Otimização determinística com informação perfeita
    - `1 - Otimizacao de Despacho/` — formulação e execução do LP diário × 980 dias, exportação do parquet de resultados
      - `notebook.ipynb`, `outputs.md`, `files/`
    - `2 - Analise de Resultados/` — análise global, estratificação mensal, VaR/CVaR, heatmap, tipo de dia, capture rate
      - `notebook.ipynb`, `outputs.md`, `files/`
    - `3 - Sensibilidades/` — sensibilidades a eficiência round-trip, degradação e dimensionamento (P_max × E_max)
      - `notebook.ipynb`, `outputs.md`, `files/`
    - `4 - Bootstrap/` — Bootstrap A (blocos de dias inteiros) e B (horas independentes), comparação e síntese
      - `notebook.ipynb`, `outputs.md`, `files/`
    - `resultados_despacho.parquet` — 980 linhas com receitas diárias, delta, métricas de PLD
    - `EDA/` — Análise Exploratória de Dados (pré-requisito para Sprint 3)
      - `notebook.ipynb`, `outputs.md`, `files/`
      - `HANDOFF.md` — especificação das análises requeridas
    - `README.md`, `Bootstrap.md` — documentação dos resultados e HANDOFFs
  - `3/` — Otimização estocástica (FC como incerteza, PLD conhecido, bateria fixa)
    - `HANDOFF.md` — especificação do modelo estocástico operacional
  - `4/` — Otimização estocástica dois estágios (PLD + FC incertos, dimensionamento como 1o estágio)
    - `HANDOFF.md` — especificação do modelo dois estágios completo

## Estado do Projeto

### Sprints concluídas

| Sprint | Entregável | Status |
|---|---|---|
| **1 — ETL** | Coleta PLD horário (CCEE) + FC horário (ONS), merge, Consolidado.parquet (23.520 linhas, 980 dias × 24h, jul/2023–mar/2026) | Concluída |
| **2 — Otimização determinística** | LP diário × 980 dias (informação perfeita), bootstrap (A: blocos, B: horas), sensibilidades (eficiência, degradação, dimensionamento) | Concluída |
| **2 — EDA** | Perfis intradiários, ACF/PACF, distribuições marginais, correlação PLD × FC, decomposição sazonal, spread, estacionaridade (ADF/KPSS) | Concluída |

### Sprints pendentes

| Sprint | Entregável | Pré-requisito |
|---|---|---|
| **3 — Otimização estocástica (operacional)** | SAA + CVaR com FC como única incerteza, PLD conhecido, bateria fixa (50 MW / 200 MWh). VSS, fronteira eficiente, comparação com upper bound Sprint 2 | EDA concluída |
| **4 — Otimização estocástica (investimento)** | Modelo genuíno dois estágios: dimensionamento (P_max, E_max) como decisão de 1o estágio, PLD + FC como incertezas conjuntas. Superfície de valor, dimensionamento ótimo | Sprint 3 concluída |

### Resultados de referência (Sprint 2, informação perfeita)

Esses números são o upper bound teórico (informação perfeita sobre PLD e FC). A Sprint 3 isola o efeito da incerteza do FC (com PLD conhecido) e produzirá valores inferiores. A diferença mede o custo de não prever perfeitamente a geração solar.

| Métrica | Valor |
|---|---|
| Valor anual do BESS (delta anualizado) | R$ 5,04M (IC 95%: R$ 4,60M–5,46M) |
| Incremento sobre receita baseline | 4,63% (R$ 109M → R$ 114M/ano) |
| Mediana do delta diário | R$ 30 (média R$ 14.424) — distribuição dominada pela cauda direita |
| Dias com delta > 0 | 491 / 980 (50,1%) |
| Spread intradiário PLD | R$ 38/MWh (jan) a R$ 212/MWh (out) |
| Bootstrap B (horas independentes) | Inflou valor em 4,6× — prova que autocorrelação temporal limita arbitragem |

### Stack técnico

- **Dados**: Pandas (notebooks de análise e modelagem). Polars apenas no ETL de dados brutos (Sprint 1).
- **Solver**: Pyomo + HiGHS via interface `appsi_highs`. Benchmark Sprint 2: ~17ms por LP diário, zero falhas em 1980+ execuções.
- **Visualização**: Matplotlib
- **Estatística**: statsmodels (ACF/PACF, ADF, KPSS), scipy (distribuições)

**Nota sobre Polars vs. Pandas**: o notebook da Sprint 2 foi construído com Polars internamente (exceção histórica). Todos os notebooks novos (EDA, Sprint 3, Sprint 4) devem usar exclusivamente Pandas, conforme a regra geral.

### Progressão metodológica

O projeto segue uma progressão que adiciona uma camada de complexidade por sprint:

1. **Sprint 2** — Informação perfeita: PLD e FC conhecidos. Upper bound teórico.
2. **Sprint 3** — FC estocástico, PLD conhecido, bateria fixa: isola o efeito da incerteza de geração solar. Reflete a estrutura de informação real do mercado brasileiro, onde o PLD é divulgado D-1.
3. **Sprint 4** — PLD + FC estocásticos, dimensionamento como decisão de 1o estágio: problema genuíno dois estágios (Aula 5). No horizonte de investimento, ambas as variáveis são incertas.

## Google Docs MCP Server

O Google Docs está configurado como MCP server (`.mcp.json`) para leitura e edição de documentos.

Práticas de uso:

- Sempre usar `tabId` para ler ou editar uma seção específica, evitando carregar o documento inteiro.
- Para editar um parágrafo: ler a tab com `readDocument` + `tabId`, depois usar `findAndReplace` para substituir o trecho.
- Para adicionar texto ao final de uma seção: usar `appendText` com `tabId`.
- Nunca editar sem antes ler a tab — confirmar o conteúdo atual antes de qualquer modificação.

## Jupyter MCP Server

O Jupyter está configurado como MCP server (`.mcp.json`) para execução interativa de notebooks. Isso permite criar, editar e executar células diretamente, sem o usuário precisar rodar manualmente.

Para usar, o JupyterLab precisa estar rodando localmente:

```
jupyter lab --port 8888 --IdentityProvider.token 427fe4d67f724674110862ccee05d08a --ip 127.0.0.1
```

Práticas de uso:

- Ao desenvolver notebooks do projeto, usar as ferramentas do Jupyter MCP para executar células e validar resultados em tempo real.
- Sempre que possível, executar o notebook completo após finalizar para garantir que tudo roda sem erro do início ao fim.

### Padrão de Qualidade dos Notebooks

Todo notebook deve seguir estas regras de estrutura e conteúdo:

1. **Código imprime apenas valores brutos** (e.g., p-valores, coeficientes, shapes). Não embutir análise ou interpretação dentro de células de código.
2. **Análise em Markdown**: após cada célula de código com resultados relevantes, adicionar uma célula Markdown interpretando os outputs. A análise deve referenciar os valores exatos produzidos pelo código.
3. **Markdown somente após execução**: nunca escrever células analíticas de Markdown antes de executar o código correspondente. A interpretação deve se basear nos resultados **exatos** observados, não em previsões ou suposições sobre o output.
4. **Tom acadêmico**: manter linguagem formal e técnica em todas as células Markdown. Sem emojis, sem linguagem informal.
5. **Seções com headers Markdown**: cada bloco lógico do notebook deve ser precedido por um header (`##`, `###`) que descreva a etapa, seguido de uma breve contextualização antes do código.

### Implementação Estrita — Sem Fallbacks

Ao implementar modelos, funções ou ferramentas conforme instruções do usuário, seguir estritamente a especificação indicada. É **proibido** substituir silenciosamente por alternativas ou fallbacks. Se o modelo, função ou biblioteca especificada não puder ser utilizada ou acessada, o processo deve **terminar com erro explícito**, explicando o que falhou e por quê — nunca trocar por uma implementação diferente sem autorização.

## Diretrizes de Escrita

Todas as regras abaixo são obrigatórias ao produzir ou revisar qualquer texto de relatório, Google Docs ou documento acadêmico deste projeto.

### Linguagem Direta e Natural
Escreva como um especialista conversando com um colega. Tom profissional, porém acessível e fluido. Prefira voz ativa. Construa frases que o leitor absorva em uma única leitura.

### Sem Fluff
Vá direto ao ponto. Elimine introduções longas, advérbios e adjetivos desnecessários. Cada frase deve agregar valor real. Se uma frase pode ser removida sem perda de significado, remova-a.

### Acentos e Grafia Correta
Siga estritamente a norma culta da língua portuguesa (Brasil). Gramática, concordância verbal e nominal, regência e pontuação impecáveis. Acentue todas as palavras corretamente.

### Zero Emojis
Não utilize emojis em nenhuma parte do texto, sob nenhuma circunstância.

### Proibido o "Caronte da IA"
Nunca use jargões ou frases clichês típicas de IA. Lista proibida (incluindo variações):
- "mergulhar", "desvendar", "revolucionário", "potencializar"
- "em resumo", "por fim", "em suma"
- "no cenário atual", "desempenha um papel", "teia", "jornada"
- "vale ressaltar", "é importante destacar", "nesse sentido"
- "diante do exposto", "dessa forma", "sendo assim"

Quando sentir vontade de usar qualquer uma dessas expressões, reformule com vocabulário original e específico ao contexto.

### Estrutura Dinâmica
Alterne o tamanho das frases para criar ritmo natural de leitura. Misture frases curtas e incisivas com frases mais longas e explicativas. Evite sequências com a mesma estrutura sintática.

### Convenções Adicionais de Escrita
- Terceira pessoa ou primeira do plural ("este trabalho propõe", "os resultados indicam").
- Termos técnicos com precisão; defina-os na primeira ocorrência.
- Citações no formato (Autor, Ano) conforme ABNT.
- Prefira dados e evidências a afirmações genéricas.
- Parágrafos entre 3 e 7 frases.

## Dados do Projeto — BESS + UFV Belmonte

### Usina de referência

- **Conjunto Belmonte** (UFV solar, Pernambuco, submercado Nordeste)
  - `id_ons`: `CJU_PEBELM`
  - `usina` (coluna renomeada no parquet): `Conj. Belmonte`
  - **Composição do conjunto ONS**: `CJU_PEBELM` agrega 10 centrais de dois parques:
    - Belmonte I (155 MW): Belmonte 1-1 a 1-4 (PEBE11–PEBE14)
    - Belmonte II (~300 MW): Belmonte 2-1 a 2-6 (PEBE21–PEBE26)
  - **Capacidade total no dataset**: `capacidade_instalada_mw = 455 MW`
  - Ambos compartilham infraestrutura de transmissão (SE UFV Belmonte + LT 230 kV Belmonte–Bom Nome)
  - O BESS de 50 MW no modelo cobre ~11% da capacidade do complexo

### Datasets ETL (Sprint 1)

| Dataset | Caminho | Colunas-chave | Filtros para o projeto |
|---|---|---|---|
| PLD horário | `Sprints/1/ETL/PLD/data/PLD.parquet` | `data_hora`, `submercado`, `pld_rs_mwh` | `submercado == "NORDESTE"` |
| Fator de Capacidade | `Sprints/1/ETL/Fator de Capacidade/data/Fator de Capacidade.parquet` | `data` (datetime), `usina`, `id_ons`, `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw` | `usina == "Conj. Belmonte"` |
| Curtailment (COFF) | `Sprints/1/ETL/Curtailment/data/Curtailment.parquet` | `din_instante`, `id_ons`, `val_geracao`, `val_geracaoreferencia`, `cod_razaorestricao` | `id_ons == "CJU_PEBELM"` |
| Consolidado (parquet) | `Sprints/1/ETL/Consolidado.parquet` | merge horário PLD x FC x Curtailment para Conj. Belmonte | — |
| Consolidado (Excel) | `Sprints/1/ETL/Consolidado.xlsx` | idem, formato xlsx | — |

### Stack de dados

- **Polars LazyFrames** para o ETL (arquivos brutos grandes, ~9M linhas no FC bruto): `scan_parquet` + `filter` + `join` + `collect` / `sink_parquet`
- **Pandas** para notebooks de análise e modelagem. O Consolidado já filtrado para Belmonte tem 23.520 linhas (980 dias x 24h) — pequeno o suficiente para pandas. Usar `pd.read_parquet(...)` ou `pd.read_excel(...)`.
- **Pyomo + HiGHS** (`appsi_highs`) como solver de otimização linear. Padrão para todos os modelos LP do projeto.
- **Regra**: Polars apenas no ETL de dados brutos. Fora do ETL, usar pandas. O notebook da Sprint 2 usa Polars internamente (exceção histórica); notebooks novos devem usar exclusivamente pandas.

### Curtailment e Dados de COFF

O fator de capacidade do ONS (geração verificada / capacidade instalada) já embute perdas por curtailment. O dataset de COFF (Constrained-Off Generation) do ONS fornece diretamente o volume curtailado por usina, permitindo calcular: `curtailment_mw = max(0, val_geracaoreferencia - val_geracao)`.

**Dataset**: `restricao_coff_fotovoltaica` (ONS Dados Abertos). Arquivos mensais em parquet, granularidade semi-horária, todas as usinas FV do Brasil. Filtro para Belmonte: `id_ons == "CJU_PEBELM"`. Cobertura: abr/2024 em diante.

**Magnitudes de referência**: curtailment solar no Nordeste atingiu ~13% médio em 2024, com pico de 37,9% em agosto. Projeção do ONS: 23,5% médio em 2026, com 96% do curtailment classificado como estrutural até 2029.

**Gap temporal**: o COFF cobre abr/2024–mar/2026 (24 meses). O Consolidado cobre jul/2023–mar/2026 (33 meses). Horas antes de abr/2024 terão `curtailment_mw = null`. O ETL bruto e as instruções de integração estão em `Sprints/1/ETL/Curtailment/HANDOFF.md`.

## Git e Versionamento

- **Repo**: `rodrigo-daher-pimentel/proj-financas-e-analise-de-risco` (público)
- **Commits frequentes**: ao concluir etapas diagnosticáveis (implementação de modelo, análise nova, reformulação, correção relevante), criar um commit com mensagem descritiva.
- **Push somente com aprovação**: nunca executar `git push` sem solicitar confirmação explícita do usuário.

## Convenções Gerais

- **Idioma do relatório**: Português (BR)
- **Linguagem**: Python
- **Python path**: `python` (não `python3`)
- **Dados sensíveis**: não expor dados brutos fora do diretório

## graphify

This project has a graphify knowledge graph at graphify-out/.

Rules:
- Before answering architecture or codebase questions, read graphify-out/GRAPH_REPORT.md for god nodes and community structure
- If graphify-out/wiki/index.md exists, navigate it instead of reading raw files
- After modifying code files in this session, run `python3 -c "from graphify.watch import _rebuild_code; from pathlib import Path; _rebuild_code(Path('.'))"` to keep the graph current
