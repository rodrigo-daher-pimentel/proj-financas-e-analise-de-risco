# ETL — Fator de Capacidade (ONS)

Pipeline de extração, tratamento e carga dos dados de **Fator de Capacidade** publicados pelo Operador Nacional do Sistema Elétrico (ONS).

- **Fonte**: S3 público do ONS (`dataset/fator_capacidade_2_di`)
- **Granularidade**: horária, por usina/conjunto de usinas eólicas e solares
- **Período**: 2021 a 2026-03
- **Formato de origem**: CSV com separador `;`, decimal `.`, datas `YYYY-MM-DD HH:MM:SS`
  - 2021: arquivo anual (`FATOR_CAPACIDADE_2021.csv`)
  - 2022+: arquivos mensais (`FATOR_CAPACIDADE-2_{YYYY}_{MM}.csv`)
- **Stack**: `httpx` + `httpx-retries` (download assíncrono com retry), **Polars LazyFrames** (`scan_csv`) para processamento lazy e paralelo
- **Output**: `data/Fator de Capacidade.parquet`

## 1. Extração

Download assíncrono dos CSVs do S3 do ONS, salvos como bytes brutos em `data/` (sem parsing durante o download).

- Concorrência limitada por semáforo (10 conexões simultâneas).
- Retry automático com backoff exponencial via `httpx-retries`.
- Arquivos já existentes e com tamanho válido (> 10 KB) são ignorados (idempotência).
- Qualquer falha propaga exceção imediatamente (sem fallback silencioso).

    Arquivos no catálogo: 52
      Primeiro: 2021
      Último:   2026_03
    

      SKIP 2021
      SKIP 2022_01
      SKIP 2022_02
      SKIP 2022_03
      SKIP 2022_04
      SKIP 2022_05
      SKIP 2022_06
      SKIP 2022_07
      SKIP 2022_08
      SKIP 2022_09
      SKIP 2022_10
      SKIP 2022_11
      SKIP 2022_12
      SKIP 2023_01
      SKIP 2023_02
      SKIP 2023_03
      SKIP 2023_04
      SKIP 2023_05
      SKIP 2023_06
      SKIP 2023_07
      SKIP 2023_08
      SKIP 2023_09
      SKIP 2023_10
      SKIP 2023_11
      SKIP 2023_12
      SKIP 2024_01
      SKIP 2024_02
      SKIP 2024_03
      SKIP 2024_04
      SKIP 2024_05
      SKIP 2024_06
      SKIP 2024_07
      SKIP 2024_08
      SKIP 2024_09
      SKIP 2024_10
      SKIP 2024_11
      SKIP 2024_12
      SKIP 2025_01
      SKIP 2025_02
      SKIP 2025_03
      SKIP 2025_04
      SKIP 2025_05
      SKIP 2025_06
      SKIP 2025_07
      SKIP 2025_08
      SKIP 2025_09
      SKIP 2025_10
      SKIP 2025_11
      SKIP 2025_12
      SKIP 2026_01
      SKIP 2026_02
      SKIP 2026_03
    
    Resumo: 0 baixados | 52 já existiam
    Validação: todos os 52 arquivos presentes e íntegros.
    

## 2. Consolidação

Leitura lazy de todos os CSVs via `pl.scan_csv()` e concatenação em um único LazyFrame. Nenhum dado é carregado em memória até o `.collect()` final.

    Arquivos lidos: 52
    Colunas: ['id_subsistema', 'nom_subsistema', 'id_estado', 'nom_estado', 'cod_pontoconexao', 'nom_pontoconexao', 'nom_localizacao', 'val_latitudesecoletora', 'val_longitudesecoletora', 'val_latitudepontoconexao', 'val_longitudepontoconexao', 'nom_modalidadeoperacao', 'nom_tipousina', 'nom_usina_conjunto', 'id_ons', 'ceg', 'din_instante', 'val_geracaoprogramada', 'val_geracaoverificada', 'val_capacidadeinstalada', 'val_fatorcapacidade']
    Schema:
    Schema({'id_subsistema': String, 'nom_subsistema': String, 'id_estado': String, 'nom_estado': String, 'cod_pontoconexao': String, 'nom_pontoconexao': String, 'nom_localizacao': String, 'val_latitudesecoletora': Float64, 'val_longitudesecoletora': Float64, 'val_latitudepontoconexao': Float64, 'val_longitudepontoconexao': Float64, 'nom_modalidadeoperacao': String, 'nom_tipousina': String, 'nom_usina_conjunto': String, 'id_ons': String, 'ceg': String, 'din_instante': String, 'val_geracaoprogramada': Float64, 'val_geracaoverificada': Float64, 'val_capacidadeinstalada': Float64, 'val_fatorcapacidade': Float64})
    

## 3. Tratamento

Renomeação de colunas, parsing de datas e coerção de tipos numéricos via expressões Polars (lazy).

    Shape: 8,888,592 linhas x 21 colunas
    Schema:
    Schema({'id_subsistema': String, 'subsistema': String, 'uf': String, 'estado': String, 'cod_ponto_conexao': String, 'ponto_conexao': String, 'localizacao': String, 'lat_se_coletora': Float64, 'lon_se_coletora': Float64, 'lat_ponto_conexao': Float64, 'lon_ponto_conexao': Float64, 'modalidade_operacao': String, 'tipo_usina': String, 'usina': String, 'id_ons': String, 'ceg': String, 'data': Datetime(time_unit='us', time_zone=None), 'geracao_programada_mw': Float64, 'geracao_verificada_mw': Float64, 'capacidade_instalada_mw': Float64, 'fator_capacidade': Float64})
    
    Range de datas: 2021-01-01 00:00:00 -> 2026-03-30 23:00:00
    
    Nulos por coluna:
    shape: (1, 21)
    ┌─────────────┬────────────┬─────┬────────┬───┬─────────────┬────────────┬────────────┬────────────┐
    │ id_subsiste ┆ subsistema ┆ uf  ┆ estado ┆ … ┆ geracao_pro ┆ geracao_ve ┆ capacidade ┆ fator_capa │
    │ ma          ┆ ---        ┆ --- ┆ ---    ┆   ┆ gramada_mw  ┆ rificada_m ┆ _instalada ┆ cidade     │
    │ ---         ┆ u32        ┆ u32 ┆ u32    ┆   ┆ ---         ┆ w          ┆ _mw        ┆ ---        │
    │ u32         ┆            ┆     ┆        ┆   ┆ u32         ┆ ---        ┆ ---        ┆ u32        │
    │             ┆            ┆     ┆        ┆   ┆             ┆ u32        ┆ u32        ┆            │
    ╞═════════════╪════════════╪═════╪════════╪═══╪═════════════╪════════════╪════════════╪════════════╡
    │ 0           ┆ 0          ┆ 0   ┆ 0      ┆ … ┆ 270840      ┆ 1440       ┆ 25344      ┆ 840        │
    └─────────────┴────────────┴─────┴────────┴───┴─────────────┴────────────┴────────────┴────────────┘
    

    Shape final: 8,888,592 x 21
    
    Registros por ano:
    shape: (6, 2)
    ┌──────┬─────────┐
    │ ano  ┆ len     │
    │ ---  ┆ ---     │
    │ i32  ┆ u32     │
    ╞══════╪═════════╡
    │ 2021 ┆ 1301472 │
    │ 2022 ┆ 1521672 │
    │ 2023 ┆ 1719432 │
    │ 2024 ┆ 1917720 │
    │ 2025 ┆ 1943736 │
    │ 2026 ┆ 484560  │
    └──────┴─────────┘
    
    Tipos de usina: ['Eólica', 'Solar']
    Subsistemas:    ['Nordeste', 'Norte', 'Sudeste/Centro-Oeste', 'Sul']
    Estados:        12
    Usinas:         281
    
    Amostra:
    




<div><style>
.dataframe > thead > tr,
.dataframe > tbody > tr {
  text-align: right;
  white-space: pre-wrap;
}
</style>
<small>shape: (3, 21)</small><table border="1" class="dataframe"><thead><tr><th>id_subsistema</th><th>subsistema</th><th>uf</th><th>estado</th><th>cod_ponto_conexao</th><th>ponto_conexao</th><th>localizacao</th><th>lat_se_coletora</th><th>lon_se_coletora</th><th>lat_ponto_conexao</th><th>lon_ponto_conexao</th><th>modalidade_operacao</th><th>tipo_usina</th><th>usina</th><th>id_ons</th><th>ceg</th><th>data</th><th>geracao_programada_mw</th><th>geracao_verificada_mw</th><th>capacidade_instalada_mw</th><th>fator_capacidade</th></tr><tr><td>str</td><td>str</td><td>str</td><td>str</td><td>str</td><td>str</td><td>str</td><td>f64</td><td>f64</td><td>f64</td><td>f64</td><td>str</td><td>str</td><td>str</td><td>str</td><td>str</td><td>datetime[μs]</td><td>f64</td><td>f64</td><td>f64</td><td>f64</td></tr></thead><tbody><tr><td>&quot;N&quot;</td><td>&quot;Norte&quot;</td><td>&quot;MA&quot;</td><td>&quot;MARANHAO&quot;</td><td>&quot;MAMR--500-A&quot;</td><td>&quot;MIRANDA II500kVA&quot;</td><td>null</td><td>-2.727222</td><td>-42.596389</td><td>-3.566219</td><td>-44.535478</td><td>&quot;Conjunto de Usinas&quot;</td><td>&quot;Eólica&quot;</td><td>&quot;Conj. Paulino Neves&quot;</td><td>&quot;CJU_MAPLN&quot;</td><td>&quot;-&quot;</td><td>2021-01-01 00:00:00</td><td>273.0</td><td>261.174</td><td>426.0</td><td>0.613085</td></tr><tr><td>&quot;NE&quot;</td><td>&quot;Nordeste&quot;</td><td>&quot;BA&quot;</td><td>&quot;BAHIA&quot;</td><td>&quot;BAPND-230-A&quot;</td><td>&quot;PINDAI II - 230 kV (A)&quot;</td><td>&quot;Interior&quot;</td><td>-14.353933</td><td>-42.575842</td><td>-14.415433</td><td>-42.607767</td><td>&quot;Conjunto de Usinas&quot;</td><td>&quot;Eólica&quot;</td><td>&quot;Conj. Abil I&quot;</td><td>&quot;CJU_BAABL&quot;</td><td>&quot;-&quot;</td><td>2021-01-01 00:00:00</td><td>null</td><td>0.0</td><td>null</td><td>0.0</td></tr><tr><td>&quot;NE&quot;</td><td>&quot;Nordeste&quot;</td><td>&quot;BA&quot;</td><td>&quot;BAHIA&quot;</td><td>&quot;BAIGD-69--A&quot;</td><td>&quot;IGAPORA II - 69 kV (A)&quot;</td><td>&quot;Interior&quot;</td><td>-14.208409</td><td>-42.636807</td><td>-14.0303</td><td>-42.6246</td><td>&quot;Conjunto de Usinas&quot;</td><td>&quot;Eólica&quot;</td><td>&quot;Conj. Alvorada&quot;</td><td>&quot;CJU_BAALV&quot;</td><td>&quot;-&quot;</td><td>2021-01-01 00:00:00</td><td>23.5</td><td>19.48</td><td>38.4</td><td>0.507292</td></tr></tbody></table></div>



## 4. Exportação

Salva o DataFrame consolidado e tratado em `data/Fator de Capacidade.parquet` (formato binário comprimido, sem limite de linhas).

    Exportado: data\Fator de Capacidade.parquet
    Tamanho:   97.7 MB
    Linhas:    8,888,592
    Colunas:   21
    
