# Consolidação — PLD + Fator de Capacidade (Conj. Belmonte)

Merge dos datasets de **PLD horário** (CCEE) e **Fator de Capacidade** (ONS) em uma base unificada para o Conjunto Belmonte (UFV solar, PE, submercado Nordeste).

- **Inputs**: `PLD/data/PLD.parquet`, `Fator de Capacidade/data/Fator de Capacidade.parquet`
- **Output**: `Consolidado.parquet`
- **Granularidade**: horária
- **Filtros**: `usina == "Conj. Belmonte"` (id_ons: `CJU_PEBELM`), `submercado == "NORDESTE"`
- **Stack**: Polars LazyFrames (`scan_parquet` → `filter` → `join` → `sink_parquet`)

## 1. Carga lazy dos datasets

Leitura via `pl.scan_parquet` — nenhum dado é carregado em memória nesta etapa. O Polars monta o plano de execução e aplica predicate/projection pushdown no `.collect()` final.

    PLD schema:
    Schema({'data_hora': Datetime(time_unit='ns', time_zone=None), 'submercado': String, 'pld_rs_mwh': Float64})
    
    FC schema:
    Schema({'id_subsistema': String, 'subsistema': String, 'uf': String, 'estado': String, 'cod_ponto_conexao': String, 'ponto_conexao': String, 'localizacao': String, 'lat_se_coletora': Float64, 'lon_se_coletora': Float64, 'lat_ponto_conexao': Float64, 'lon_ponto_conexao': Float64, 'modalidade_operacao': String, 'tipo_usina': String, 'usina': String, 'id_ons': String, 'ceg': String, 'data': Datetime(time_unit='us', time_zone=None), 'geracao_programada_mw': Float64, 'geracao_verificada_mw': Float64, 'capacidade_instalada_mw': Float64, 'fator_capacidade': Float64})
    

## 2. Filtros — Conj. Belmonte e submercado Nordeste

Aplicação dos filtros antes do join para reduzir o volume de dados. O FC bruto possui ~8,9M linhas (todas as usinas eólicas e solares do Brasil); o filtro por `usina == "Conj. Belmonte"` reduz para as observações horárias dessa usina solar específica. O PLD é filtrado para o submercado Nordeste.

    FC  (Conj. Belmonte):   23,520 registros
    PLD (Nordeste):         46,008 registros
    

## 3. Merge por timestamp

Inner join entre FC e PLD pela coluna de data-hora. Registros sem correspondência em ambos os lados são descartados — o resultado contém apenas horas em que tanto o fator de capacidade quanto o PLD estão disponíveis.

    Shape: 23,520 linhas x 5 colunas
    Colunas: ['data', 'fator_capacidade', 'geracao_verificada_mw', 'capacidade_instalada_mw', 'pld_rs_mwh']
    Range: 2023-07-25 00:00:00 a 2026-03-30 23:00:00
    
    Amostra (primeiras 5 linhas):
    shape: (5, 5)
    ┌─────────────────────┬──────────────────┬──────────────────────┬─────────────────────┬────────────┐
    │ data                ┆ fator_capacidade ┆ geracao_verificada_m ┆ capacidade_instalad ┆ pld_rs_mwh │
    │ ---                 ┆ ---              ┆ w                    ┆ a_mw                ┆ ---        │
    │ datetime[μs]        ┆ f64              ┆ ---                  ┆ ---                 ┆ f64        │
    │                     ┆                  ┆ f64                  ┆ f64                 ┆            │
    ╞═════════════════════╪══════════════════╪══════════════════════╪═════════════════════╪════════════╡
    │ 2023-07-25 00:00:00 ┆ 0.0              ┆ 0.0                  ┆ 50.0                ┆ 69.04      │
    │ 2023-07-25 01:00:00 ┆ 0.0              ┆ 0.0                  ┆ 50.0                ┆ 69.04      │
    │ 2023-07-25 02:00:00 ┆ 0.0              ┆ 0.0                  ┆ 50.0                ┆ 69.04      │
    │ 2023-07-25 03:00:00 ┆ 0.0              ┆ 0.0                  ┆ 50.0                ┆ 69.04      │
    │ 2023-07-25 04:00:00 ┆ 0.0              ┆ 0.0                  ┆ 50.0                ┆ 69.04      │
    └─────────────────────┴──────────────────┴──────────────────────┴─────────────────────┴────────────┘
    
    Amostra (últimas 5 linhas):
    shape: (5, 5)
    ┌─────────────────────┬──────────────────┬──────────────────────┬─────────────────────┬────────────┐
    │ data                ┆ fator_capacidade ┆ geracao_verificada_m ┆ capacidade_instalad ┆ pld_rs_mwh │
    │ ---                 ┆ ---              ┆ w                    ┆ a_mw                ┆ ---        │
    │ datetime[μs]        ┆ f64              ┆ ---                  ┆ ---                 ┆ f64        │
    │                     ┆                  ┆ f64                  ┆ f64                 ┆            │
    ╞═════════════════════╪══════════════════╪══════════════════════╪═════════════════════╪════════════╡
    │ 2026-03-30 19:00:00 ┆ 0.0              ┆ 0.0                  ┆ 455.001             ┆ 1611.04    │
    │ 2026-03-30 20:00:00 ┆ 0.0              ┆ 0.0                  ┆ 455.001             ┆ 1611.04    │
    │ 2026-03-30 21:00:00 ┆ 0.0              ┆ 0.0                  ┆ 455.001             ┆ 1342.13    │
    │ 2026-03-30 22:00:00 ┆ 0.0              ┆ 0.0                  ┆ 455.001             ┆ 389.09     │
    │ 2026-03-30 23:00:00 ┆ 0.0              ┆ 0.0                  ┆ 455.001             ┆ 316.71     │
    └─────────────────────┴──────────────────┴──────────────────────┴─────────────────────┴────────────┘
    

## 4. Validação

Verificações de integridade: cobertura temporal, nulos, duplicatas e estatísticas descritivas.

    Nulos por coluna:
    shape: (1, 5)
    ┌──────┬──────────────────┬───────────────────────┬─────────────────────────┬────────────┐
    │ data ┆ fator_capacidade ┆ geracao_verificada_mw ┆ capacidade_instalada_mw ┆ pld_rs_mwh │
    │ ---  ┆ ---              ┆ ---                   ┆ ---                     ┆ ---        │
    │ u32  ┆ u32              ┆ u32                   ┆ u32                     ┆ u32        │
    ╞══════╪══════════════════╪═══════════════════════╪═════════════════════════╪════════════╡
    │ 0    ┆ 0                ┆ 0                     ┆ 0                       ┆ 0          │
    └──────┴──────────────────┴───────────────────────┴─────────────────────────┴────────────┘
    
    Timestamps duplicados: 0
    
    Registros por ano:
    shape: (4, 2)
    ┌──────┬─────────┐
    │ ano  ┆ n_horas │
    │ ---  ┆ ---     │
    │ i32  ┆ u32     │
    ╞══════╪═════════╡
    │ 2023 ┆ 3840    │
    │ 2024 ┆ 8784    │
    │ 2025 ┆ 8760    │
    │ 2026 ┆ 2136    │
    └──────┴─────────┘
    
    Estatísticas descritivas:
    shape: (9, 6)
    ┌────────────┬────────────┬───────────────────┬───────────────────┬───────────────────┬────────────┐
    │ statistic  ┆ data       ┆ fator_capacidade  ┆ geracao_verificad ┆ capacidade_instal ┆ pld_rs_mwh │
    │ ---        ┆ ---        ┆ ---               ┆ a_mw              ┆ ada_mw            ┆ ---        │
    │ str        ┆ str        ┆ f64               ┆ ---               ┆ ---               ┆ f64        │
    │            ┆            ┆                   ┆ f64               ┆ f64               ┆            │
    ╞════════════╪════════════╪═══════════════════╪═══════════════════╪═══════════════════╪════════════╡
    │ count      ┆ 23520      ┆ 23520.0           ┆ 23520.0           ┆ 23520.0           ┆ 23520.0    │
    │ null_count ┆ 0          ┆ 0.0               ┆ 0.0               ┆ 0.0               ┆ 0.0        │
    │ mean       ┆ 2024-11-25 ┆ 0.223011          ┆ 101.470111        ┆ 454.587734        ┆ 148.810272 │
    │            ┆ 23:30:00   ┆                   ┆                   ┆                   ┆            │
    │ std        ┆ null       ┆ 0.30366           ┆ 138.16579         ┆ 12.930955         ┆ 136.814004 │
    │ min        ┆ 2023-07-25 ┆ 0.0               ┆ 0.0               ┆ 50.0              ┆ 57.31      │
    │            ┆ 00:00:00   ┆                   ┆                   ┆                   ┆            │
    │ 25%        ┆ 2024-03-26 ┆ 0.0               ┆ 0.0               ┆ 455.001           ┆ 61.07      │
    │            ┆ 00:00:00   ┆                   ┆                   ┆                   ┆            │
    │ 50%        ┆ 2024-11-26 ┆ 0.003765          ┆ 1.713             ┆ 455.001           ┆ 69.04      │
    │            ┆ 00:00:00   ┆                   ┆                   ┆                   ┆            │
    │ 75%        ┆ 2025-07-28 ┆ 0.44917           ┆ 204.373           ┆ 455.001           ┆ 257.63     │
    │            ┆ 23:00:00   ┆                   ┆                   ┆                   ┆            │
    │ max        ┆ 2026-03-30 ┆ 1.001312          ┆ 455.598           ┆ 455.001           ┆ 1611.04    │
    │            ┆ 23:00:00   ┆                   ┆                   ┆                   ┆            │
    └────────────┴────────────┴───────────────────┴───────────────────┴───────────────────┴────────────┘
    

## 5. Exportação

Salva o DataFrame consolidado em `Consolidado.parquet` no diretório `Sprints/1/ETL/`.

    Exportado: Consolidado.parquet
    Tamanho:   265.7 KB
    Linhas:    23,520
    Colunas:   ['data', 'fator_capacidade', 'geracao_verificada_mw', 'capacidade_instalada_mw', 'pld_rs_mwh']
    

    Excel exportado: Consolidado.xlsx (721.4 KB)
    
