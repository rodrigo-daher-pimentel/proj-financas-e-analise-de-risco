# Otimização de Despacho e Estratégia de Arbitragem — BESS + UFV Belmonte

Modelo simplificado de arbitragem com informação perfeita para um sistema de armazenamento por baterias (BESS) acoplado à UFV Conjunto Belmonte (PE, submercado Nordeste).

**Abordagem**: para cada dia histórico do Consolidado (PLD × Fator de Capacidade, jul/2023–mar/2026), resolver um LP determinístico de 24 horas que maximiza a receita diária da usina solar + bateria. A bateria desloca temporalmente a energia: armazena em horas de PLD baixo e despacha em horas de PLD alto, capturando o spread intradiário.

**Fundamentação teórica**:
- Otimização linear com recurso (Aula 5, ENG 1515)
- Informação perfeita — upper bound da receita de arbitragem (Aula 5, pág. 7)
- Medidas de risco VaR e CVaR aplicadas a posteriori (Aula 11)
- Análise estratificada por mês para preservar sazonalidade

**Referências**: Krishnamurthy et al. (2018), Moazeni, Powell & Hajimiragha (2015). Detalhes em `Abordagens de Otimização.md`.

## 1. Setup e Carga dos Dados

Importação das bibliotecas e leitura do dataset consolidado (merge horário PLD × Fator de Capacidade para o Conj. Belmonte, submercado Nordeste). O Consolidado contém 23.520 registros horários de jul/2023 a mar/2026, com as colunas: `data`, `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw`, `pld_rs_mwh`.

    Shape: 23,520 linhas x 5 colunas
    Colunas: ['data', 'fator_capacidade', 'geracao_verificada_mw', 'capacidade_instalada_mw', 'pld_rs_mwh']
    Range: 2023-07-25 00:00:00 a 2026-03-30 23:00:00
    
    Schema:
    Schema({'data': Datetime(time_unit='us', time_zone=None), 'fator_capacidade': Float64, 'geracao_verificada_mw': Float64, 'capacidade_instalada_mw': Float64, 'pld_rs_mwh': Float64})
    
    Amostra:
    shape: (5, 5)
    ┌─────────────────────┬──────────────────┬───────────────────────┬──────────────────────┬────────────┐
    │ data                ┆ fator_capacidade ┆ geracao_verificada_mw ┆ capacidade_instalada ┆ pld_rs_mwh │
    │ ---                 ┆ ---              ┆ ---                   ┆ _mw                  ┆ ---        │
    │ datetime[μs]        ┆ f64              ┆ f64                   ┆ ---                  ┆ f64        │
    │                     ┆                  ┆                       ┆ f64                  ┆            │
    ╞═════════════════════╪══════════════════╪═══════════════════════╪══════════════════════╪════════════╡
    │ 2023-07-25 00:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 01:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 02:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 03:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 04:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    └─────────────────────┴──────────────────┴───────────────────────┴──────────────────────┴────────────┘
    

### 1.1 Verificação da Capacidade Instalada ao Longo do Período

O identificador `CJU_PEBELM` no ONS corresponde ao Conjunto Belmonte, que agrega 10 centrais geradoras de dois parques — Belmonte I (4 centrais, 155 MW) e Belmonte II (6 centrais, ~300 MW) — totalizando 455 MW de capacidade instalada. A operação comercial plena de Belmonte I ocorreu em dezembro de 2023, com despachos ANEEL n. 4.733 a 4.736. As centrais de Belmonte II seguiram cronograma próprio. Antes da declaração completa, centrais individuais podem ter entrado em operação parcial.

A coluna `capacidade_instalada_mw` do dataset ONS reflete a capacidade declarada em cada período. Verificamos sua evolução para entender se o dataset captura a entrada gradual das centrais.

    === Capacidade Instalada e Geração por Mês ===
    
     Ano-Mês | Cap. Média |  Cap. Max |  Ger. Pico | Ger. Média |  FC Pico
    ---------------------------------------------------------------------------
    2023-07  |      397.1 |     455.0 |       45.6 |        2.2 |     0.10
    2023-08  |      455.0 |     455.0 |      113.5 |       12.2 |     0.25
    2023-09  |      455.0 |     455.0 |      154.8 |       30.3 |     0.34
    2023-10  |      455.0 |     455.0 |      322.8 |       66.8 |     0.71
    2023-11  |      455.0 |     455.0 |      437.4 |      122.1 |     0.96
    2023-12  |      455.0 |     455.0 |      426.6 |      100.3 |     0.94
    2024-01  |      455.0 |     455.0 |      439.3 |      132.4 |     0.97
    2024-02  |      455.0 |     455.0 |      440.1 |      125.8 |     0.97
    2024-03  |      455.0 |     455.0 |      447.1 |      128.6 |     0.98
    2024-04  |      455.0 |     455.0 |      452.4 |      120.2 |     0.99
    2024-05  |      455.0 |     455.0 |      450.0 |      110.2 |     0.99
    2024-06  |      455.0 |     455.0 |      437.2 |       96.0 |     0.96
    2024-07  |      455.0 |     455.0 |      435.4 |       96.4 |     0.96
    2024-08  |      455.0 |     455.0 |      454.2 |       75.9 |     1.00
    2024-09  |      455.0 |     455.0 |      455.1 |      104.0 |     1.00
    2024-10  |      455.0 |     455.0 |      455.1 |      131.0 |     1.00
    2024-11  |      455.0 |     455.0 |      455.6 |      150.8 |     1.00
    2024-12  |      455.0 |     455.0 |      454.9 |      130.5 |     1.00
    2025-01  |      455.0 |     455.0 |      450.4 |      100.0 |     0.99
    2025-02  |      455.0 |     455.0 |      453.1 |      117.3 |     1.00
    2025-03  |      455.0 |     455.0 |      454.3 |      120.1 |     1.00
    2025-04  |      455.0 |     455.0 |      427.3 |      120.0 |     0.94
    2025-05  |      455.0 |     455.0 |      418.2 |       85.7 |     0.92
    2025-06  |      455.0 |     455.0 |      400.7 |       91.8 |     0.88
    2025-07  |      455.0 |     455.0 |      404.9 |       77.8 |     0.89
    2025-08  |      455.0 |     455.0 |      389.2 |       79.4 |     0.86
    2025-09  |      455.0 |     455.0 |      402.2 |      102.7 |     0.88
    2025-10  |      455.0 |     455.0 |      384.5 |      104.2 |     0.85
    2025-11  |      455.0 |     455.0 |      427.3 |      112.3 |     0.94
    2025-12  |      455.0 |     455.0 |      441.3 |      114.4 |     0.97
    2026-01  |      455.0 |     455.0 |      405.1 |      110.7 |     0.89
    2026-02  |      455.0 |     455.0 |      439.4 |      100.0 |     0.97
    2026-03  |      455.0 |     455.0 |      446.7 |      103.9 |     0.98
    
    Valores únicos de capacidade_instalada_mw: [50.0, 455.001]
    Capacidade mínima no dataset: 50.0 MW
    Capacidade máxima no dataset: 455.0 MW
    

### Interpretação — Capacidade Instalada

O identificador `CJU_PEBELM` no ONS corresponde ao **Conjunto Belmonte**, que agrega 10 centrais geradoras de dois parques solares distintos:

| Parque | Centrais | ID ONS | CEG |
|---|---|---|---|
| Belmonte I (155 MW) | Belmonte 1-1 | PEBE11 | UFV.RS.PE.040725-9.01 |
| | Belmonte 1-2 | PEBE12 | UFV.RS.PE.040726-7.01 |
| | Belmonte 1-3 | PEBE13 | UFV.RS.PE.040727-5.01 |
| | Belmonte 1-4 | PEBE14 | UFV.RS.PE.040728-3.01 |
| Belmonte II (~300 MW) | Belmonte 2-1 | PEBE21 | UFV.RS.PE.040735-6.01 |
| | Belmonte 2-2 | PEBE22 | UFV.RS.PE.040736-4.01 |
| | Belmonte 2-3 | PEBE23 | UFV.RS.PE.040737-2.01 |
| | Belmonte 2-4 | PEBE24 | UFV.RS.PE.040738-0.01 |
| | Belmonte 2-5 | PEBE25 | UFV.RS.PE.040739-9.01 |
| | Belmonte 2-6 | PEBE26 | UFV.RS.PE.043267-9.01 |

Fonte: base de dados ONS (relação conjunto-usina), todas com início de relacionamento em jul/2023.

A capacidade total do conjunto é **455 MW** (confirmada pela coluna `capacidade_instalada_mw` no dataset). Belmonte I e II compartilham a infraestrutura de transmissão (SE UFV Belmonte + LT 230 kV Belmonte–Bom Nome), o que justifica o agrupamento no ONS.

Dois valores de `capacidade_instalada_mw` existem no dataset: **50,0 MW** (apenas nos primeiros dias de jul/2023, durante entrada em operação parcial) e **455,0 MW** (a partir de ago/2023, com todo o complexo declarado).

Implicações para o modelo:

- A **receita baseline** calculada pelo LP reflete a receita do complexo de 455 MW, não de uma usina individual.
- O **BESS de 50 MW / 200 MWh** equivale a ~11% da capacidade do complexo. A restrição `p_c(t) <= G(t)` raramente é ativa, dado que a geração diurna supera 50 MW na grande maioria das horas solares.
- O **fator de capacidade** no dataset é calculado pelo ONS sobre a base de 455 MW e está correto.
- Para fins do projeto acadêmico, o modelo avalia o valor de um BESS de 50 MW acoplado a um complexo solar de grande porte no Nordeste. A análise é válida e generalizável.

## 2. Preparação dos Dados — Agrupamento Diário

O modelo de otimização opera na granularidade diária: cada dia corresponde a um LP independente de 24 horas. Precisamos agrupar os dados horários em blocos diários de exatamente 24 registros. Dias incompletos (menos de 24 horas) são descartados para evitar LPs mal-definidos.

    Dias completos (24h): 980
    Registros: 23,520
    Período: 2023-07-25 a 2026-03-30
    

## 3. Parâmetros do BESS

Configuração do sistema de armazenamento. Os valores seguem referências de mercado para BESS utility-scale co-localizado com solar (Lei 15.269/2025: mínimo 30 MW, 4h, 85% eficiência round-trip).

| Parâmetro | Valor | Descrição |
|---|---|---|
| P_max | 50 MW | Potência máxima de carga/descarga |
| E_max | 200 MWh | Capacidade total (4h a potência máxima) |
| SoC_min | 20 MWh (10%) | Estado de carga mínimo |
| SoC_init | 100 MWh (50%) | Estado de carga inicial = final |
| eta_c, eta_d | 0,95 | Eficiência de carga e descarga |

           P_max =    50.00
           E_max =   200.00
         SoC_min =    20.00
        SoC_init =   100.00
           eta_c =     0.95
           eta_d =     0.95
    

## 4. Formulação do LP Diário

Para cada dia `d`, o LP maximiza a receita da usina (geração solar + bateria) no mercado spot:

$$\max \sum_{t=0}^{23} \text{PLD}(t) \cdot \bigl[ G(t) - p_c(t) + p_d(t) \bigr]$$

Sujeito a:

| Restrição | Expressão | Significado |
|---|---|---|
| Dinâmica do SoC | $\text{SoC}(t{+}1) = \text{SoC}(t) + \eta_c \cdot p_c(t) - p_d(t) / \eta_d$ | Balanço energético da bateria |
| Limites de SoC | $\text{SoC}_{\min} \leq \text{SoC}(t) \leq E_{\max}$ | Capacidade física |
| Potência de carga | $0 \leq p_c(t) \leq P_{\max}$ | Limite de potência |
| Potência de descarga | $0 \leq p_d(t) \leq P_{\max}$ | Limite de potência |
| Carga limitada pela geração | $p_c(t) \leq G(t)$ | Carrega apenas com geração própria |
| Venda não negativa | $G(t) - p_c(t) + p_d(t) \geq 0$ | Sem compra de energia |
| Condição inicial | $\text{SoC}(0) = \text{SoC}_{\text{init}}$ | Estado de carga no início do dia |
| Ciclagem diária | $\text{SoC}(23) + \eta_c \cdot p_c(23) - p_d(23)/\eta_d = \text{SoC}_{\text{init}}$ | SoC ao final da última hora retorna ao estado inicial |

**Dimensão**: 72 variáveis (24 horas × 3 variáveis) e ~168 restrições por dia. Resolvível em milissegundos via HiGHS.

    Função solve_daily_lp definida.
    

### 4.1 Validação — Teste com um dia

Antes de executar para todos os 980 dias, validamos o LP com um dia de exemplo. Selecionamos um dia com geração solar positiva e variação de PLD para verificar que a bateria efetivamente desloca energia das horas baratas para as horas caras.

    Dia de teste: 2025-10-15
    PLD  — min: 58.60, max: 323.24, spread: 264.64 R$/MWh
    Geração — soma: 3054.2 MWh, pico: 327.0 MW
    

    
    Receita baseline (sem BESS): R$ 448,852.28
    Receita ótima (com BESS):    R$ 491,538.94
    Valor adicionado (delta):    R$ 42,686.66 (9.5%)
    


    
![png](notebook_files/notebook_14_0.png)
    


### Interpretação — Validação do Despacho Ótimo

O dia de teste (15/10/2025) pertence ao período de transição seco–chuvoso, quando o spread intradiário do PLD atinge seus maiores valores. O spread observado de R$ 264,64/MWh (mínimo R$ 58,60, máximo R$ 323,24) confirma esse padrão sazonal.

O solver explora o diferencial de preço com a estratégia esperada: carrega a bateria durante as horas de geração solar elevada (quando o PLD tende a ser mais baixo por excesso de oferta renovável) e descarrega no horário de ponta noturno (PLD mais alto). O perfil de SoC reflete esse ciclo — sobe durante o dia, desce à noite, retornando ao valor inicial de 100 MWh ao final das 24 horas.

O delta de R$ 42.686,66 (9,5% sobre a receita baseline de R$ 448.852,28) ilustra o potencial de arbitragem em um dia de spread alto. O gráfico de três painéis permite verificar visualmente que todas as restrições físicas são respeitadas: potência dentro de ±50 MW, SoC entre 20 e 200 MWh, e venda líquida não negativa em todas as horas.

## 5. Execução para Todos os Dias

Loop sobre os 980 dias completos do Consolidado. Para cada dia, extrai os vetores de PLD e geração (24h), resolve o LP, e armazena as receitas. O solver HiGHS resolve cada LP em milissegundos; o loop completo leva poucos minutos.

      200/980 dias (21.0s)
    

      400/980 dias (28.9s)
    

      600/980 dias (41.1s)
    

      800/980 dias (61.3s)
    

    
    Concluido: 980 dias resolvidos, 0 falhas, 101.7s total
    

    Shape: (980, 10)
    
    Estatisticas descritivas:
    shape: (9, 6)
    ┌────────────┬───────────────┬──────────────────┬───────────────┬────────────┬────────────┐
    │ statistic  ┆ receita_otima ┆ receita_baseline ┆ delta         ┆ delta_pct  ┆ pld_spread │
    │ ---        ┆ ---           ┆ ---              ┆ ---           ┆ ---        ┆ ---        │
    │ str        ┆ f64           ┆ f64              ┆ f64           ┆ f64        ┆ f64        │
    ╞════════════╪═══════════════╪══════════════════╪═══════════════╪════════════╪════════════╡
    │ count      ┆ 980.0         ┆ 980.0            ┆ 980.0         ┆ 980.0      ┆ 980.0      │
    │ null_count ┆ 0.0           ┆ 0.0              ┆ 0.0           ┆ 0.0        ┆ 0.0        │
    │ mean       ┆ 320384.666964 ┆ 305960.520538    ┆ 14424.146426  ┆ 6.320499   ┆ 121.453541 │
    │ std        ┆ 326492.020729 ┆ 321079.693605    ┆ 22451.511151  ┆ 13.186466  ┆ 187.442685 │
    │ min        ┆ 0.0           ┆ 0.0              ┆ 0.0           ┆ 0.0        ┆ 0.0        │
    │ 25%        ┆ 140245.54504  ┆ 132694.6018      ┆ 0.0           ┆ 0.0        ┆ 0.0        │
    │ 50%        ┆ 207790.642655 ┆ 198470.72123     ┆ 44.51         ┆ 0.005001   ┆ 24.48      │
    │ 75%        ┆ 375086.960315 ┆ 337550.48956     ┆ 27772.603684  ┆ 6.976949   ┆ 231.26     │
    │ max        ┆ 2.4534e6      ┆ 2.4079e6         ┆ 162941.203158 ┆ 127.867554 ┆ 1553.73    │
    └────────────┴───────────────┴──────────────────┴───────────────┴────────────┴────────────┘
    

### Interpretação — Resultados Globais

O solver resolveu todos os 980 dias sem falhas, com tempo total de ~102 segundos (~104 ms por LP). A formulação é numericamente estável em todo o espectro de condições do dataset.

A distribuição do delta é fortemente assimétrica à direita: mediana de R$ 44,51 contra média de R$ 14.424,15. Pelo menos metade dos dias apresenta delta próximo de zero (percentil 50 do delta percentual = 0,005%), enquanto o percentil 75 salta para R$ 27.772,60. O valor da bateria concentra-se em um subconjunto de dias com spread intradiário de PLD elevado — o percentil 75 do spread é R$ 231,26/MWh, mas a mediana é apenas R$ 24,48/MWh.

Esses resultados constituem o upper bound teórico sob informação perfeita: o decisor conhece PLD e geração solar antes de otimizar o despacho. Nenhuma estratégia operacional pode superar sistematicamente esses valores. Os notebooks seguintes (NB2–NB4) estratificam, decompõem e testam a robustez desses resultados.

## 6. Exportação dos Resultados

Salvar o DataFrame de resultados diários para uso nos notebooks de análise (NB2–NB4) e na Sprint 3.

    Exportado: resultados_despacho.parquet
    Tamanho:   37.1 KB
    Linhas:    980
    Colunas:   ['dia', 'receita_otima', 'receita_baseline', 'delta', 'geracao_total_mwh', 'pld_medio', 'pld_spread', 'mes', 'ano', 'delta_pct']
    

# Otimização de Despacho e Estratégia de Arbitragem — BESS + UFV Belmonte

Modelo simplificado de arbitragem com informação perfeita para um sistema de armazenamento por baterias (BESS) acoplado à UFV Conjunto Belmonte (PE, submercado Nordeste).

**Abordagem**: para cada dia histórico do Consolidado (PLD × Fator de Capacidade, jul/2023–mar/2026), resolver um LP determinístico de 24 horas que maximiza a receita diária da usina solar + bateria. A bateria desloca temporalmente a energia: armazena em horas de PLD baixo e despacha em horas de PLD alto, capturando o spread intradiário.

**Fundamentação teórica**:
- Otimização linear com recurso (Aula 5, ENG 1515)
- Informação perfeita — upper bound da receita de arbitragem (Aula 5, pág. 7)
- Medidas de risco VaR e CVaR aplicadas a posteriori (Aula 11)
- Análise estratificada por mês para preservar sazonalidade

**Referências**: Krishnamurthy et al. (2018), Moazeni, Powell & Hajimiragha (2015). Detalhes em `Abordagens de Otimização.md`.

## 1. Setup e Carga dos Dados

Importação das bibliotecas e leitura do dataset consolidado (merge horário PLD × Fator de Capacidade para o Conj. Belmonte, submercado Nordeste). O Consolidado contém 23.520 registros horários de jul/2023 a mar/2026, com as colunas: `data`, `fator_capacidade`, `geracao_verificada_mw`, `capacidade_instalada_mw`, `pld_rs_mwh`.

    Shape: 23,520 linhas x 5 colunas
    Colunas: ['data', 'fator_capacidade', 'geracao_verificada_mw', 'capacidade_instalada_mw', 'pld_rs_mwh']
    Range: 2023-07-25 00:00:00 a 2026-03-30 23:00:00
    
    Schema:
    Schema({'data': Datetime(time_unit='us', time_zone=None), 'fator_capacidade': Float64, 'geracao_verificada_mw': Float64, 'capacidade_instalada_mw': Float64, 'pld_rs_mwh': Float64})
    
    Amostra:
    shape: (5, 5)
    ┌─────────────────────┬──────────────────┬───────────────────────┬──────────────────────┬────────────┐
    │ data                ┆ fator_capacidade ┆ geracao_verificada_mw ┆ capacidade_instalada ┆ pld_rs_mwh │
    │ ---                 ┆ ---              ┆ ---                   ┆ _mw                  ┆ ---        │
    │ datetime[μs]        ┆ f64              ┆ f64                   ┆ ---                  ┆ f64        │
    │                     ┆                  ┆                       ┆ f64                  ┆            │
    ╞═════════════════════╪══════════════════╪═══════════════════════╪══════════════════════╪════════════╡
    │ 2023-07-25 00:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 01:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 02:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 03:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    │ 2023-07-25 04:00:00 ┆ 0.0              ┆ 0.0                   ┆ 50.0                 ┆ 69.04      │
    └─────────────────────┴──────────────────┴───────────────────────┴──────────────────────┴────────────┘
    

### 1.1 Verificação da Capacidade Instalada ao Longo do Período

O identificador `CJU_PEBELM` no ONS corresponde ao Conjunto Belmonte, que agrega 10 centrais geradoras de dois parques — Belmonte I (4 centrais, 155 MW) e Belmonte II (6 centrais, ~300 MW) — totalizando 455 MW de capacidade instalada. A operação comercial plena de Belmonte I ocorreu em dezembro de 2023, com despachos ANEEL n. 4.733 a 4.736. As centrais de Belmonte II seguiram cronograma próprio. Antes da declaração completa, centrais individuais podem ter entrado em operação parcial.

A coluna `capacidade_instalada_mw` do dataset ONS reflete a capacidade declarada em cada período. Verificamos sua evolução para entender se o dataset captura a entrada gradual das centrais.

    === Capacidade Instalada e Geração por Mês ===
    
     Ano-Mês | Cap. Média |  Cap. Max |  Ger. Pico | Ger. Média |  FC Pico
    ---------------------------------------------------------------------------
    2023-07  |      397.1 |     455.0 |       45.6 |        2.2 |     0.10
    2023-08  |      455.0 |     455.0 |      113.5 |       12.2 |     0.25
    2023-09  |      455.0 |     455.0 |      154.8 |       30.3 |     0.34
    2023-10  |      455.0 |     455.0 |      322.8 |       66.8 |     0.71
    2023-11  |      455.0 |     455.0 |      437.4 |      122.1 |     0.96
    2023-12  |      455.0 |     455.0 |      426.6 |      100.3 |     0.94
    2024-01  |      455.0 |     455.0 |      439.3 |      132.4 |     0.97
    2024-02  |      455.0 |     455.0 |      440.1 |      125.8 |     0.97
    2024-03  |      455.0 |     455.0 |      447.1 |      128.6 |     0.98
    2024-04  |      455.0 |     455.0 |      452.4 |      120.2 |     0.99
    2024-05  |      455.0 |     455.0 |      450.0 |      110.2 |     0.99
    2024-06  |      455.0 |     455.0 |      437.2 |       96.0 |     0.96
    2024-07  |      455.0 |     455.0 |      435.4 |       96.4 |     0.96
    2024-08  |      455.0 |     455.0 |      454.2 |       75.9 |     1.00
    2024-09  |      455.0 |     455.0 |      455.1 |      104.0 |     1.00
    2024-10  |      455.0 |     455.0 |      455.1 |      131.0 |     1.00
    2024-11  |      455.0 |     455.0 |      455.6 |      150.8 |     1.00
    2024-12  |      455.0 |     455.0 |      454.9 |      130.5 |     1.00
    2025-01  |      455.0 |     455.0 |      450.4 |      100.0 |     0.99
    2025-02  |      455.0 |     455.0 |      453.1 |      117.3 |     1.00
    2025-03  |      455.0 |     455.0 |      454.3 |      120.1 |     1.00
    2025-04  |      455.0 |     455.0 |      427.3 |      120.0 |     0.94
    2025-05  |      455.0 |     455.0 |      418.2 |       85.7 |     0.92
    2025-06  |      455.0 |     455.0 |      400.7 |       91.8 |     0.88
    2025-07  |      455.0 |     455.0 |      404.9 |       77.8 |     0.89
    2025-08  |      455.0 |     455.0 |      389.2 |       79.4 |     0.86
    2025-09  |      455.0 |     455.0 |      402.2 |      102.7 |     0.88
    2025-10  |      455.0 |     455.0 |      384.5 |      104.2 |     0.85
    2025-11  |      455.0 |     455.0 |      427.3 |      112.3 |     0.94
    2025-12  |      455.0 |     455.0 |      441.3 |      114.4 |     0.97
    2026-01  |      455.0 |     455.0 |      405.1 |      110.7 |     0.89
    2026-02  |      455.0 |     455.0 |      439.4 |      100.0 |     0.97
    2026-03  |      455.0 |     455.0 |      446.7 |      103.9 |     0.98
    
    Valores únicos de capacidade_instalada_mw: [50.0, 455.001]
    Capacidade mínima no dataset: 50.0 MW
    Capacidade máxima no dataset: 455.0 MW
    

### Interpretação — Capacidade Instalada

O identificador `CJU_PEBELM` no ONS corresponde ao **Conjunto Belmonte**, que agrega 10 centrais geradoras de dois parques solares distintos:

| Parque | Centrais | ID ONS | CEG |
|---|---|---|---|
| Belmonte I (155 MW) | Belmonte 1-1 | PEBE11 | UFV.RS.PE.040725-9.01 |
| | Belmonte 1-2 | PEBE12 | UFV.RS.PE.040726-7.01 |
| | Belmonte 1-3 | PEBE13 | UFV.RS.PE.040727-5.01 |
| | Belmonte 1-4 | PEBE14 | UFV.RS.PE.040728-3.01 |
| Belmonte II (~300 MW) | Belmonte 2-1 | PEBE21 | UFV.RS.PE.040735-6.01 |
| | Belmonte 2-2 | PEBE22 | UFV.RS.PE.040736-4.01 |
| | Belmonte 2-3 | PEBE23 | UFV.RS.PE.040737-2.01 |
| | Belmonte 2-4 | PEBE24 | UFV.RS.PE.040738-0.01 |
| | Belmonte 2-5 | PEBE25 | UFV.RS.PE.040739-9.01 |
| | Belmonte 2-6 | PEBE26 | UFV.RS.PE.043267-9.01 |

Fonte: base de dados ONS (relação conjunto-usina), todas com início de relacionamento em jul/2023.

A capacidade total do conjunto é **455 MW** (confirmada pela coluna `capacidade_instalada_mw` no dataset). Belmonte I e II compartilham a infraestrutura de transmissão (SE UFV Belmonte + LT 230 kV Belmonte–Bom Nome), o que justifica o agrupamento no ONS.

Dois valores de `capacidade_instalada_mw` existem no dataset: **50,0 MW** (apenas nos primeiros dias de jul/2023, durante entrada em operação parcial) e **455,0 MW** (a partir de ago/2023, com todo o complexo declarado).

Implicações para o modelo:

- A **receita baseline** calculada pelo LP reflete a receita do complexo de 455 MW, não de uma usina individual.
- O **BESS de 50 MW / 200 MWh** equivale a ~11% da capacidade do complexo. A restrição `p_c(t) <= G(t)` raramente é ativa, dado que a geração diurna supera 50 MW na grande maioria das horas solares.
- O **fator de capacidade** no dataset é calculado pelo ONS sobre a base de 455 MW e está correto.
- Para fins do projeto acadêmico, o modelo avalia o valor de um BESS de 50 MW acoplado a um complexo solar de grande porte no Nordeste. A análise é válida e generalizável.

## 2. Preparação dos Dados — Agrupamento Diário

O modelo de otimização opera na granularidade diária: cada dia corresponde a um LP independente de 24 horas. Precisamos agrupar os dados horários em blocos diários de exatamente 24 registros. Dias incompletos (menos de 24 horas) são descartados para evitar LPs mal-definidos.

    Dias completos (24h): 980
    Registros: 23,520
    Período: 2023-07-25 a 2026-03-30
    

## 3. Parâmetros do BESS

Configuração do sistema de armazenamento. Os valores seguem referências de mercado para BESS utility-scale co-localizado com solar (Lei 15.269/2025: mínimo 30 MW, 4h, 85% eficiência round-trip).

| Parâmetro | Valor | Descrição |
|---|---|---|
| P_max | 50 MW | Potência máxima de carga/descarga |
| E_max | 200 MWh | Capacidade total (4h a potência máxima) |
| SoC_min | 20 MWh (10%) | Estado de carga mínimo |
| SoC_init | 100 MWh (50%) | Estado de carga inicial = final |
| eta_c, eta_d | 0,95 | Eficiência de carga e descarga |

           P_max =    50.00
           E_max =   200.00
         SoC_min =    20.00
        SoC_init =   100.00
           eta_c =     0.95
           eta_d =     0.95
    

## 4. Formulação do LP Diário

Para cada dia `d`, o LP maximiza a receita da usina (geração solar + bateria) no mercado spot:

$$\max \sum_{t=0}^{23} \text{PLD}(t) \cdot \bigl[ G(t) - p_c(t) + p_d(t) \bigr]$$

Sujeito a:

| Restrição | Expressão | Significado |
|---|---|---|
| Dinâmica do SoC | $\text{SoC}(t{+}1) = \text{SoC}(t) + \eta_c \cdot p_c(t) - p_d(t) / \eta_d$ | Balanço energético da bateria |
| Limites de SoC | $\text{SoC}_{\min} \leq \text{SoC}(t) \leq E_{\max}$ | Capacidade física |
| Potência de carga | $0 \leq p_c(t) \leq P_{\max}$ | Limite de potência |
| Potência de descarga | $0 \leq p_d(t) \leq P_{\max}$ | Limite de potência |
| Carga limitada pela geração | $p_c(t) \leq G(t)$ | Carrega apenas com geração própria |
| Venda não negativa | $G(t) - p_c(t) + p_d(t) \geq 0$ | Sem compra de energia |
| Condição inicial | $\text{SoC}(0) = \text{SoC}_{\text{init}}$ | Estado de carga no início do dia |
| Ciclagem diária | $\text{SoC}(23) + \eta_c \cdot p_c(23) - p_d(23)/\eta_d = \text{SoC}_{\text{init}}$ | SoC ao final da última hora retorna ao estado inicial |

**Dimensão**: 72 variáveis (24 horas × 3 variáveis) e ~168 restrições por dia. Resolvível em milissegundos via HiGHS.

    Função solve_daily_lp definida.
    

### 4.1 Validação — Teste com um dia

Antes de executar para todos os 980 dias, validamos o LP com um dia de exemplo. Selecionamos um dia com geração solar positiva e variação de PLD para verificar que a bateria efetivamente desloca energia das horas baratas para as horas caras.

    Dia de teste: 2025-10-15
    PLD  — min: 58.60, max: 323.24, spread: 264.64 R$/MWh
    Geração — soma: 3054.2 MWh, pico: 327.0 MW
    

    
    Receita baseline (sem BESS): R$ 448,852.28
    Receita ótima (com BESS):    R$ 491,538.94
    Valor adicionado (delta):    R$ 42,686.66 (9.5%)
    


    
![png](notebook_files/notebook_36_0.png)
    


### Interpretação — Validação do Despacho Ótimo

O dia de teste (15/10/2025) pertence ao período de transição seco–chuvoso, quando o spread intradiário do PLD atinge seus maiores valores. O spread observado de R$ 264,64/MWh (mínimo R$ 58,60, máximo R$ 323,24) confirma esse padrão sazonal.

O solver explora o diferencial de preço com a estratégia esperada: carrega a bateria durante as horas de geração solar elevada (quando o PLD tende a ser mais baixo por excesso de oferta renovável) e descarrega no horário de ponta noturno (PLD mais alto). O perfil de SoC reflete esse ciclo — sobe durante o dia, desce à noite, retornando ao valor inicial de 100 MWh ao final das 24 horas.

O delta de R$ 42.686,66 (9,5% sobre a receita baseline de R$ 448.852,28) ilustra o potencial de arbitragem em um dia de spread alto. O gráfico de três painéis permite verificar visualmente que todas as restrições físicas são respeitadas: potência dentro de ±50 MW, SoC entre 20 e 200 MWh, e venda líquida não negativa em todas as horas.

## 5. Execução para Todos os Dias

Loop sobre os 980 dias completos do Consolidado. Para cada dia, extrai os vetores de PLD e geração (24h), resolve o LP, e armazena as receitas. O solver HiGHS resolve cada LP em milissegundos; o loop completo leva poucos minutos.

      200/980 dias (21.0s)
    

      400/980 dias (28.9s)
    

      600/980 dias (41.1s)
    

      800/980 dias (61.3s)
    

    
    Concluido: 980 dias resolvidos, 0 falhas, 101.7s total
    

    Shape: (980, 10)
    
    Estatisticas descritivas:
    shape: (9, 6)
    ┌────────────┬───────────────┬──────────────────┬───────────────┬────────────┬────────────┐
    │ statistic  ┆ receita_otima ┆ receita_baseline ┆ delta         ┆ delta_pct  ┆ pld_spread │
    │ ---        ┆ ---           ┆ ---              ┆ ---           ┆ ---        ┆ ---        │
    │ str        ┆ f64           ┆ f64              ┆ f64           ┆ f64        ┆ f64        │
    ╞════════════╪═══════════════╪══════════════════╪═══════════════╪════════════╪════════════╡
    │ count      ┆ 980.0         ┆ 980.0            ┆ 980.0         ┆ 980.0      ┆ 980.0      │
    │ null_count ┆ 0.0           ┆ 0.0              ┆ 0.0           ┆ 0.0        ┆ 0.0        │
    │ mean       ┆ 320384.666964 ┆ 305960.520538    ┆ 14424.146426  ┆ 6.320499   ┆ 121.453541 │
    │ std        ┆ 326492.020729 ┆ 321079.693605    ┆ 22451.511151  ┆ 13.186466  ┆ 187.442685 │
    │ min        ┆ 0.0           ┆ 0.0              ┆ 0.0           ┆ 0.0        ┆ 0.0        │
    │ 25%        ┆ 140245.54504  ┆ 132694.6018      ┆ 0.0           ┆ 0.0        ┆ 0.0        │
    │ 50%        ┆ 207790.642655 ┆ 198470.72123     ┆ 44.51         ┆ 0.005001   ┆ 24.48      │
    │ 75%        ┆ 375086.960315 ┆ 337550.48956     ┆ 27772.603684  ┆ 6.976949   ┆ 231.26     │
    │ max        ┆ 2.4534e6      ┆ 2.4079e6         ┆ 162941.203158 ┆ 127.867554 ┆ 1553.73    │
    └────────────┴───────────────┴──────────────────┴───────────────┴────────────┴────────────┘
    

### Interpretação — Resultados Globais

O solver resolveu todos os 980 dias sem falhas, com tempo total de ~102 segundos (~104 ms por LP). A formulação é numericamente estável em todo o espectro de condições do dataset.

A distribuição do delta é fortemente assimétrica à direita: mediana de R$ 44,51 contra média de R$ 14.424,15. Pelo menos metade dos dias apresenta delta próximo de zero (percentil 50 do delta percentual = 0,005%), enquanto o percentil 75 salta para R$ 27.772,60. O valor da bateria concentra-se em um subconjunto de dias com spread intradiário de PLD elevado — o percentil 75 do spread é R$ 231,26/MWh, mas a mediana é apenas R$ 24,48/MWh.

Esses resultados constituem o upper bound teórico sob informação perfeita: o decisor conhece PLD e geração solar antes de otimizar o despacho. Nenhuma estratégia operacional pode superar sistematicamente esses valores. Os notebooks seguintes (NB2–NB4) estratificam, decompõem e testam a robustez desses resultados.

## 6. Exportação dos Resultados

Salvar o DataFrame de resultados diários para uso nos notebooks de análise (NB2–NB4) e na Sprint 3.

    Exportado: resultados_despacho.parquet
    Tamanho:   37.1 KB
    Linhas:    980
    Colunas:   ['dia', 'receita_otima', 'receita_baseline', 'delta', 'geracao_total_mwh', 'pld_medio', 'pld_spread', 'mes', 'ano', 'delta_pct']
    
