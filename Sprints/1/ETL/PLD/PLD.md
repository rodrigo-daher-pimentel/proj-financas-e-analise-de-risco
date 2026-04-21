# ETL — PLD Horário (CCEE)

Pipeline de extração, tratamento e carga dos dados de **Preço de Liquidação das Diferenças (PLD)** horário, publicados pela Câmara de Comercialização de Energia Elétrica (CCEE).

- **Fonte**: API CKAN — Dados Abertos CCEE (`dadosabertos.ccee.org.br`)
- **Granularidade**: horária, por submercado
- **Período**: 2021 a 2026
- **Output**: `data/PLD.parquet`

## 1. Extração

Consulta à API CKAN da CCEE para descoberta automática dos resource_ids do dataset `pld_horario`, seguida do download paginado de cada recurso (2021–2026) via endpoint `datastore_search`.

    URLs de download identificadas:
      2021: https://pda-download.ccee.org.br/SMpDR_R7SCOOj6pMbk1BJg/content
      2022: https://pda-download.ccee.org.br/0YTnGY1jRb-tarnKnSNT9g/content
      2023: https://pda-download.ccee.org.br/HH4Xegm7R56M_H4qPNOvaw/content
      2024: https://pda-download.ccee.org.br/rMsBwN6TT-WUW2_LbGUvkw/content
      2025: https://pda-download.ccee.org.br/korJMXwpSLGyVlpRMQWduA/content
      2026: https://pda-download.ccee.org.br/6A5wq97KTCWv_bvs3CqsQQ/content
    

      OK  2021 →   35,040 linhas
      OK  2022 →   35,040 linhas
      OK  2023 →   35,040 linhas
      OK  2024 →   35,136 linhas
      OK  2025 →   35,040 linhas
      OK  2026 →    8,736 linhas
    
    Arquivos baixados: 6/6
    

    Shape: (184032, 6)
    
    Colunas e tipos:
    MES_REFERENCIA               int64
    SUBMERCADO                  object
    PERIODO_COMERCIALIZACAO      int64
    DIA                          int64
    HORA                         int64
    PLD_HORA                   float64
    dtype: object
    
    Nulos por coluna:
    MES_REFERENCIA             0
    SUBMERCADO                 0
    PERIODO_COMERCIALIZACAO    0
    DIA                        0
    HORA                       0
    PLD_HORA                   0
    dtype: int64
    
    Amostra:
       MES_REFERENCIA SUBMERCADO  PERIODO_COMERCIALIZACAO  DIA  HORA  PLD_HORA
    0          202101   NORDESTE                        1    1     0    204.36
    1          202101      NORTE                        1    1     0    204.37
    2          202101    SUDESTE                        1    1     0    204.37
    3          202101        SUL                        1    1     0    204.37
    4          202101   NORDESTE                        2    1     1    206.82
    

Os dados brutos totalizam 183.936 registros (6 anos x 4 submercados x ~8.760 horas/ano), sem valores nulos. A coluna `DIA` veio como inteiro (dia do mês), e `MES_REFERENCIA` como inteiro no formato AAAAMM. A coluna `PERIODO_COMERCIALIZACAO` representa o índice sequencial da hora dentro do mês — será descartada após a construção da coluna de data-hora.

## 2. Tratamento

Construção da coluna datetime a partir de `MES_REFERENCIA`, `DIA` e `HORA`, renomeação de colunas e remoção de colunas auxiliares.

    Shape final: (184032, 3)
    Tipo data_hora: datetime64[ns]
    Range: 2021-01-01 00:00:00 a 2026-04-01 23:00:00
    Submercados: ['NORDESTE', 'NORTE', 'SUDESTE', 'SUL']
    
    Amostra:
                data_hora submercado  pld_rs_mwh
    0 2021-01-01 00:00:00   NORDESTE      204.36
    1 2021-01-01 00:00:00      NORTE      204.37
    2 2021-01-01 00:00:00    SUDESTE      204.37
    3 2021-01-01 00:00:00        SUL      204.37
    4 2021-01-01 01:00:00   NORDESTE      206.82
    5 2021-01-01 01:00:00      NORTE      206.82
    6 2021-01-01 01:00:00    SUDESTE      206.82
    7 2021-01-01 01:00:00        SUL      206.82
    

O DataFrame tratado contém 183.936 registros com 3 colunas: `data_hora` (datetime), `submercado` (4 categorias: NORDESTE, NORTE, SUDESTE, SUL) e `pld_rs_mwh` (preço em R$/MWh). A cobertura temporal vai de 01/01/2021 00h a 31/03/2026 23h.

## 3. Carga

Exportação do DataFrame consolidado para `data/PLD.parquet`.

    Arquivo salvo: data/PLD.parquet
    Registros: 184,032
    Colunas: ['data_hora', 'submercado', 'pld_rs_mwh']
    
