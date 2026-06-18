# HANDOFF — Sprint 5: Modelagem Financeira do Projeto (UFV + BESS)

---

## Posição no projeto

As Sprints 2 a 4 produziram o **valor operacional** do BESS — quanto a bateria adiciona de receita por arbitragem intradiária (ΔR), sob informação perfeita (Sprint 2), incerteza de FC (Sprint 3) e incerteza conjunta com dimensionamento (Sprint 4). A Sprint 5 consome esse ΔR e o transforma em uma **decisão de investimento**: vale a pena adicionar o BESS ao Conjunto Belmonte, que já opera?

ΔR disponível como insumo (R$/ano, base bateria fixa 50 MW / 200 MWh):

| Origem | ΔR anual | Observação |
|---|---|---|
| Sprint 2 — upper bound (info perfeita) | R$ 5,04 M (IC 95%: 4,60–5,46 M) | Teto teórico; usar o IC como insumo da camada de risco |
| Sprint 3 — SP, base consistente com Sprint 2 | R$ 5,53 M | Despacho sob incerteza de FC, PLD D-1 |
| Sprint 3 — regime contratual RIMA (80 MWm) | R$ 4,12 M | Mais aderente ao regime real de Belmonte; **caso-base recomendado** |

A Sprint 5 não re-otimiza o despacho. Trata o ΔR como receita exógena anual e foca na engenharia financeira do projeto.

---

## Objetivo da Sprint 5

Construir o modelo financeiro do ativo em operação, no formato de project finance praticado por desenvolvedores e investidores de energia no Brasil, com três entregas:

1. **Formulação matemática** completa do fluxo de caixa do projeto (FCFF anual), receita à métrica de decisão.
2. **Análise do projeto**: caso-base determinístico com VPL, TIR, payback (simples e descontado), LCOS e índice de lucratividade.
3. **Sensibilização dos drivers principais**, incluindo um estudo dedicado de **alavancagem**, e uma **camada de risco** (simulação de Monte Carlo → distribuição de VPL/TIR, VaR e CVaR) que conecta o DCF aos métodos das Aulas 7, 8 e 11.

Princípio de escopo: modelagem financeira do projeto, **nada mais, nada menos**. Sem curtailment recovery e sem receita de capacidade (LRCAP) — essas ficam registradas como extensões.

---

## Enquadramento: brownfield, ativo completo, incremento do BESS

A UFV Belmonte opera desde 2024. O CAPEX da usina é **afundado** (brownfield): não é reavaliado. A decisão sob análise é **adicionar o BESS** hoje.

O modelo representa o **fluxo de caixa do ativo completo em operação** (UFV + BESS) como pano de fundo realista — receita contratada, TUST, tributos, OPEX — e roda dois casos:

| Caso | Receita | CAPEX no horizonte | OPEX |
|---|---|---|---|
| **Sem BESS** | Geração contratada da UFV | Zero (UFV afundada) | O&M UFV + TUST + encargos + seguro UFV |
| **Com BESS** | Geração contratada + arbitragem (ΔR) | CAPEX do BESS (ano 0) + augmentation + inversores | OPEX acima + O&M BESS + seguro BESS + HVAC |

O **incremento** do BESS é a diferença entre os dois casos. A decisão de investimento usa o incremento; o ativo completo dá o contexto realista (margem, carga tributária efetiva, cobertura de OPEX).

### O que cancela e por que ainda modelamos o ativo completo

Sob tributação por Lucro Real (alíquota linear), a receita contratada da UFV, a TUST de nível da usina e os encargos setoriais **cancelam** na diferença com/sem BESS — o incremento depende apenas de ΔR, do OPEX incremental do BESS, da depreciação do BESS e do CAPEX do BESS. Isso é o análogo financeiro da invariância do ΔR demonstrada em `Premissas do Modelo.md` (seção 2).

Três razões mantêm o ativo completo no modelo, mesmo com o cancelamento:

1. **Realismo**: o pedido é a modelagem financeira do projeto como na prática. Apresentar a DRE/FCFF completos do ativo é o que um desenvolvedor faz, ainda que a métrica de decisão seja o incremento.
2. **Interação tributária**: o cancelamento limpo só vale sob Lucro Real com base positiva em todos os anos. Sob Lucro Presumido (tributo sobre faturamento) ou anos de prejuízo fiscal, a interação não é trivial e exige o modelo completo. O regime tributário é um cenário a testar.
3. **ΔTUST do BESS**: a tese de que a TUST cancela pressupõe ΔMUST ≈ 0. Como o BESS carrega só com geração própria e descarrega pelo ponto de conexão existente, não eleva o MUST contratado. Essa premissa deve ser **declarada e testada** — se a operação do BESS exigir ampliação do MUST, ΔTUST ≠ 0 e entra no incremento.

---

## Convenções

- **Termos reais**, WACC real. Contratos e dívida indexados a IPCA entram aproximadamente constantes em termos reais. Declarar a consistência real-real explicitamente.
- **Períodos anuais** t = 0, 1, ..., T. CAPEX do BESS em t = 0; operação de t = 1 a T.
- **Horizonte** T = vida econômica do BESS. Base: 15 anos (LFP, ~1 ciclo/dia, com augmentation). Sensibilidade em T ∈ {12, 15, 20}.
- **Tom acadêmico**, sem fallbacks. Se um parâmetro-chave (P_contrato, TUST nodal) não puder ser obtido, declarar e usar a calibração documentada — nunca substituir silenciosamente.

---

## Formulação matemática

### 1. Receita

Receita bruta anual no caso com BESS:

```
RB_t = RB_UFV_t + ΔR_t
```

**Receita da UFV sob contrato flat** (agregação anual da fórmula horária de `Premissas do Modelo.md`, seção 2):

```
RB_UFV_t = Sum_h [ Q_c · P_contrato + (G_{h,t} − Q_c) · PLD_{h,t} ]
         = E_ger_t · P_contrato_efetivo
```

onde:
- `E_ger_t`: energia anual gerada (MWh) = capacidade · FC_medio · 8760 · (1 − δ_solar)^t
- `δ_solar`: degradação anual dos painéis (~0,5%/ano)
- `P_contrato`: preço do contrato (R$/MWh), calibrado pelo **preço implícito** das DFs auditadas (~R$ 197/MWh para Belmonte I; método em `Premissas`, seção 2). Q_c e P_contrato são insumos de calibração, não dados exatos — declarar como cenário.

**Receita de arbitragem do BESS**, com degradação de capacidade:

```
ΔR_t = ΔR_0 · (1 − δ_bess)^t
```

- `ΔR_0`: valor base (R$ 4,12 M, regime RIMA; alternativas R$ 5,04 M e R$ 5,53 M)
- `δ_bess`: perda de capacidade útil por ano (~2%/ano antes do augmentation)

**Premissa real-real sobre o spread.** Diferentemente de P_contrato (indexado a IPCA, aproximadamente constante em termos reais), ΔR deriva de arbitragem sobre o PLD spot, que não é indexado. Manter ΔR_0 constante em termos reais — degradando apenas por δ_bess — assume spread de arbitragem real estável por todo o horizonte. Com a expansão de armazenamento e renováveis, o spread tende a comprimir (canibalização). Declarar a hipótese explicitamente e testar uma trajetória de erosão do spread (ex.: −1 a −3%/ano real) na sensibilidade ou na camada de risco.

### 2. Construção do fluxo de caixa (FCFF anual)

Cascata por ano t, idêntica em estrutura para os casos sem e com BESS (linhas do BESS zeradas no caso sem). A estrutura espelha o DCF da EPE para a contratação do CTJL (Lei 14.299/2022) — referência de prática de mercado para ativo de geração existente:

```
  Receita Bruta                         RB_t
(−) PIS/COFINS (não-cumulativo)          d_rev · RB_t − créditos_t   (1,65% + 7,6% = 9,25%; ICMS: ver §tributos)
= Receita Líquida                       RL_t
(−) OPEX                                 OPEX_t
= EBITDA                                EBITDA_t = RL_t − OPEX_t
(−) Depreciação                          Dep_t
= EBIT                                  EBIT_t = EBITDA_t − Dep_t
(−) Base ajustada por JCP                EBIT_t − JCP_t              (JCP dedutível; ver §JCP)
(−) IR + CSLL                            τ · max(EBIT_t − JCP_t, 0)
= NOPAT*                                NOPAT*_t = EBIT_t − IRCSLL_t
(+) Depreciação                          + Dep_t
(−) CAPEX                                − CAPEX_t
(−) Variação de capital de giro          − ΔNWC_t
= FCFF                                  FCFF_t
```

Observação: o JCP é mecanismo de financiamento (distribuição ao acionista), não custo operacional. No FCFF não-alavancado, entra apenas pelo **escudo fiscal** `τ · JCP_t` — tratado como linha de tributos, análogo ao escudo da dívida. Modelar como refinamento/cenário, não no caso-base puro.

**OPEX detalhado** (solar + BESS):

```
OPEX_t = OM_UFV + OM_BESS·1{com BESS}
       + TUST_t + Conexao_t + TFSEE_t
       + Seguro_t + HVAC_BESS·1{com BESS}
```
- **P&D não entra**: a Lei 9.991/2000, art. 2º, isenta geração solar do encargo de P&D (1% da ROL). Aplicar P&D a Belmonte superestimaria o custo. Declarar a isenção explicitamente — é favorável e específico de fonte solar/incentivada.
- `Conexao_t`: encargos de conexão (CCT/CUSC), linha **separada da TUST**. Custo de nível da usina; cancela no incremento sob ΔMUST = 0.
- `TFSEE_t`: Taxa de Fiscalização ANEEL = 0,4% do Benefício Econômico (≈ R$ 4,3/kW.ano). Aplica-se à solar; pequena, mas real.

**TUST** (custo de nível da usina; ver seção dedicada abaixo):

```
TUST_t = TUST_nodal_t · MUST · (1 − φ)
```
- `TUST_nodal_t`: tarifa nodal do barramento NE da REH vigente (ciclo jul–jun), projetada pela regra de transição de 10 ciclos
- `MUST`: montante de uso contratado (MW)
- `φ`: desconto de fonte incentivada (50% para solar, conforme regra vigente de geração incentivada)

**PIS/COFINS — regime não-cumulativo (Lucro Real)**: alíquotas de 1,65% (PIS) e 7,6% (COFINS) sobre a receita, conforme Leis 10.637/02 e 10.833/03 (mesma base usada pela EPE). Sob o regime não-cumulativo, parte dos custos e do CAPEX gera **créditos** abatíveis — o CAPEX do BESS, em particular, pode creditar PIS/COFINS sobre os equipamentos. Modelar a alíquota líquida de créditos; não aplicar 9,25% bruto sobre a receita sem reconhecer o crédito do investimento.

**Depreciação** (relevante pelo escudo fiscal):
- UFV: taxa ~3,28%/ano (~30 anos) sobre a base existente
- BESS: linear sobre a vida fiscal `n_dep` (testar incentivos de depreciação acelerada)
- **CAPEX de meio de vida (augmentation, inversores) depreciado pela vida remanescente**: cada aporte é depreciado pelo intervalo entre o ano do desembolso e o fim do horizonte, como faz a EPE (item 3.4). Um augmentation no ano 10, com horizonte 15, deprecia em 5 parcelas — não sobre 15.

**CAPEX** ao longo do horizonte:
```
CAPEX_t = CAPEX_BESS · 1{t=0}
        + Augmentation · 1{t = t_aug}        (ano ~8–12)
        + Reposicao_inversores · 1{t = t_inv} (ano ~10–12)
```
UFV: CAPEX = 0 (afundado).

**Valor residual** em t = T, somado ao FCFF_T:
```
VR_T = VR_modulos_BESS (10–20% do custo dos módulos, segunda vida) + VR_PCS_civil
```

### 3. Métricas de decisão

**Valor presente líquido (projeto, não-alavancado)**:
```
VPL = Sum_{t=0}^{T} FCFF_t / (1 + WACC)^t
```

**Incremento do BESS** (a métrica de decisão central):
```
VPL_BESS = Sum_{t=0}^{T} ΔFCFF_t / (1 + WACC)^t

ΔFCFF_t = (1 − τ) · (ΔR_t − ΔOPEX_t) + τ · ΔDep_t − ΔCAPEX_t
```
onde ΔOPEX_t = OM_BESS + Seguro_BESS + HVAC + ΔTUST_t (ΔTUST = 0 sob a premissa de MUST inalterado).

**Taxa interna de retorno**: a taxa r tal que VPL_BESS(r) = 0.

**Payback simples**: menor T' com Sum_{t≤T'} ΔFCFF_t ≥ 0.
**Payback descontado**: idem, com ΔFCFF_t descontado a WACC.

**LCOS — custo nivelado de armazenamento** (R$/MWh):
```
LCOS = [ CAPEX_BESS + Sum_t (OPEX_BESS_t + Custo_carga_t) / (1+r)^t ]
       / [ Sum_t E_descarregada_t / (1+r)^t ]
```
Comparar com o spread médio capturado e com a faixa Lazard (US$ 115–254/MWh).

**Índice de lucratividade**:
```
PI = (VPL_BESS + CAPEX_BESS) / CAPEX_BESS
```

### 4. Alavancagem (estudo de sensibilidade)

Base do modelo: **não-alavancado** (FCFF a WACC). O estudo de alavancagem varia a fração de dívida `λ_d ∈ {0; 50%; 60%; 70%}` (dívida BNDES Finem) e mede o efeito sobre o retorno do equity e a robustez do serviço da dívida.

**Nível de aplicação.** O serviço da dívida e o DSCR só têm leitura econômica no **ativo completo** (UFV + BESS), cujo caixa operacional é positivo e capaz de servir a dívida. O incremento isolado do BESS tem CFADS negativo no caso-base (ΔR < OPEX_BESS), de modo que DSCR e TIR do equity *do incremento* são indefinidos ou enganosos. Calcular alavancagem, FCFE, DSCR e TIR do equity sobre o ativo completo; reservar o incremento para a decisão não-alavancada (VPL_BESS a WACC).

```
D_0 = λ_d · CAPEX_BESS
```
- `k_d`: custo real da dívida (TLP + spread 1,3–2,5%; ~4–5,5% real)
- Serviço da dívida: amortização (price ou sculpting por DSCR-alvo), prazo `n_d`, carência

**Fluxo de caixa do equity**:
```
FCFE_t = FCFF_t − Juros_t · (1 − τ) − Amortizacao_t + Saque_t
```

**Índice de cobertura do serviço da dívida**:
```
DSCR_t = CFADS_t / (Juros_t + Amortizacao_t)
       , CFADS_t = EBITDA_t − IRCSLL_t − ΔNWC_t
```
Reportar DSCR mínimo e médio; covenant típico ≥ 1,3.

**WACC em função da alavancagem**:
```
WACC(λ_d) = (E/V) · k_e + (D/V) · k_d · (1 − τ)
```
Mostrar como o VPL do projeto (via WACC) e a **TIR do equity** se movem com λ_d. Atenção ao sinal: a alavancagem amplifica o retorno apenas quando a TIR do projeto excede k_d. Se o incremento do BESS tiver TIR < k_d (caso provável no caso-base de arbitragem pura), a alavancagem *amplifica a perda* do equity — reportar esse efeito como tal, não como ganho.

### 4b. Custo de capital próprio via CAPM (derivação, não só faixa)

A EPE ancora a taxa de desconto na metodologia regulatória ANEEL (CAPM). O WACC regulatório de geração é **8,00% real após impostos** (12,11% antes de impostos) no ciclo vigente a partir de mar/2026, ~7,89% no ciclo anterior — consistente com `Premissas do Modelo.md` §3. Adotar a mesma construção, com prêmio para o risco tecnológico do BESS:

```
k_e = r_f + β · ERP + risco_país        (em termos reais, após impostos)
```
- `r_f`: livre de risco — NTN-B (indexada a IPCA), consistente com o regime real
- `β`: beta alavancado de geração (referência ANEEL ~0,77)
- `ERP`: prêmio de risco de mercado (S&P500, ~6,7%)
- `risco_país`: EMBI+BR
- **Prêmio BESS**: +2–4 p.p. sobre a referência de geração regulada, pelo risco tecnológico e ausência de comparáveis listados no Brasil (`Fundamentação`, Q3)

Resultado: a referência regulatória de geração (8,00% real após impostos) mais o prêmio de risco do BESS (+2–4 p.p.) justifica a faixa 10–12%, com 10% como base do projeto. O WACC base de 10% não é o WACC regulatório da UFV (que é ~8%), e sim geração regulada + prêmio BESS. Reportar a derivação CAPM como base do cenário, não apenas citar 8/10/12%.

### 5. Camada de risco — simulação de Monte Carlo

Núcleo da disciplina de Análise de Decisão e Risco. O caso-base é determinístico; a camada de risco propaga a incerteza para uma **distribuição de VPL e TIR**.

Variáveis aleatórias e fontes:
- `ΔR_0`: a distribuição deve ser coerente com o regime do caso-base. No caso-base RIMA (R$ 4,12 M), centrar a distribuição em 4,12 M com dispersão derivada do IC 95% **relativo** da Sprint 2 (±9% em torno do centro), não herdar o IC absoluto da Sprint 2 (R$ 4,60–5,46 M), cujo piso já excede o caso-base. Tratar o regime de comercialização (RIMA vs. spot 100%) como variável discreta de cenário, com a distribuição contínua condicionada ao regime escolhido.
- `CAPEX_BESS`, `η_rt`, `c_deg`, `δ_bess`: distribuições a partir das faixas de `Premissas do Modelo.md`
- `WACC`, `P_contrato`: distribuições nos cenários documentados

Para cada amostra m = 1..M, recalcular VPL_BESS^m e TIR^m. Reportar:
```
E[VPL],  σ[VPL],  P(VPL < 0)
VaR_95(VPL) = − quantil_{5%}(VPL)          (Aula 11, Def. 2)
CVaR_95(VPL) = − E[VPL | VPL ≤ quantil_{5%}] (Aula 11, Def. 4)
```
Opcional: fronteira eficiente E[VPL] vs. CVaR variando a aversão ao risco, reaproveitando o λ da Sprint 3 (Aula 8).

### 6. Sensibilidade univariada e tornado

Variar cada driver para os extremos das faixas de `Premissas` (um de cada vez) e medir o impacto em VPL_BESS e TIR. Ordenar por amplitude (gráfico tornado):

| Driver | Faixa | Origem |
|---|---|---|
| CAPEX do BESS | R$ 150–240 M | Premissas §3 (com/sem REIDI) |
| WACC real | 8% / 10% / 12% | Premissas §3 |
| ΔR_0 (arbitragem) | R$ 4,12 / 5,04 / 5,53 M | Sprints 2–3 |
| η_rt | 80% / 85% / 90% | Premissas §1 / auditoria 6.1 |
| c_deg | 0 / 55 / 110 / 165 R$/MWh | Premissas §2 |
| Vida / horizonte | 12 / 15 / 20 anos | Premissas §3 |
| Alavancagem λ_d | 0 / 50% / 60% / 70% | seção 4 |
| Regime tributário | Lucro Real / Presumido | seção 2 |
| Valor residual | 0 / 10% / 20% módulos | Premissas Q4 |

---

## TUST — tratamento formal

Belmonte (455 MW, conexão em 230 kV) está em **Rede Básica → TUST**, não TUSDg. Base: REN ANEEL 559/2013 (metodologia locacional, base mensal) + REH anual (valores), ciclo tarifário 01/jul–30/jun.

```
EUST_mensal = TUST_nodal · MUST_contratado
```

Pontos a incorporar:
- **TUST nodal** do barramento NE pela REH do ciclo vigente (`nreh2025xxxx.pdf`, site ANEEL).
- **Regra de transição (10 ciclos)**: Ciclo 1 = 1/3 nova + 2/3 vigente; Ciclo 2 = 2/3 nova + 1/3 vigente. Relevante para a projeção de longo prazo.
- **Ultrapassagem** (Res. 281/1999, art. 15): tarifa de 3× a TUST sobre o excedente quando a demanda ultrapassa o MUST em mais de 5%.
- **Sobrecontratação**: parcela de ineficiência se a demanda < 90% do MUST.
- **Desconto de fonte incentivada** (φ = 50%, quando aplicável a solar): aplicar e declarar a regra de elegibilidade/expiração.
- **TUSDg não se aplica** a Belmonte (Rede Básica). Documentar o porquê (REN 1.024/2022 cobre geração conectada à distribuição, ≤ 138 kV em geral).
- **ΔTUST do BESS**: premissa-base ΔMUST = 0 (BESS dentro da capacidade existente). Testar o cenário em que o BESS exige ampliação do MUST.

Magnitude de referência (DF 2024): TUST ≈ R$ 10,2 M/ano com desconto de 50% — custo de nível da usina, cancela no incremento sob ΔMUST = 0.

---

## Premissas numéricas (referência)

Detalhe completo em `Premissas do Modelo.md`. Resumo dos insumos do modelo financeiro:

| Parâmetro | Base | Faixa |
|---|---|---|
| CAPEX BESS (50 MW / 200 MWh) | R$ 165 M | R$ 150–240 M |
| OPEX BESS anual | R$ 6,5 M | R$ 5,1–7,8 M |
| WACC real | 10% | 8–12% |
| Alíquota IR + CSLL (Lucro Real) | 34% | — |
| Vida econômica do BESS | 15 anos | 12–20 |
| Degradação BESS | 2%/ano | 0,02%/ciclo (LFP) |
| Degradação solar | 0,5%/ano | 0,4–0,8% |
| η round-trip | 85% (central) | 80–90% |
| P_contrato implícito | ~R$ 197/MWh | R$ 150–233/MWh |
| TUST UFV | R$ 10,2 M/ano | com φ = 50% |
| Augmentation | ano ~10 | ano 8–12 |
| Reposição inversores | ano ~11 | ano 10–12, US$ 50–80/kW |
| Valor residual BESS | 15% módulos | 10–20% |

---

## Análises obrigatórias

1. **Caso-base determinístico**: DRE/FCFF ano a ano (sem e com BESS), VPL, TIR, payback simples e descontado, LCOS, PI do incremento.
2. **Cobertura de OPEX**: confrontar ΔR com o OPEX do BESS — provavelmente negativa, confirmando que arbitragem pura não sustenta o BESS (consistente com `Fundamentação`, Q6/Q7).
3. **Estudo de alavancagem**: TIR do equity e DSCR vs. λ_d ∈ {0; 50%; 60%; 70%}; WACC(λ_d).
4. **Simulação de Monte Carlo**: distribuição de VPL/TIR, P(VPL < 0), VaR_95, CVaR_95.
5. **Tornado de sensibilidade**: ranking dos drivers por impacto no VPL.
6. **Cenários discretos**: REIDI on/off, regime tributário (Real vs. Presumido), WACC alavancado vs. merchant.
7. **Síntese**: tabela de decisão com o veredito sob cada combinação de premissas; ligação com os resultados das Sprints 2–4.

---

## Armadilhas conhecidas

1. **Consistência real-real.** Não misturar fluxo nominal com WACC real. Se algum insumo vier nominal (TLP), deflacionar antes.
2. **Arbitragem pura não cobre o OPEX.** ΔR (R$ 4–5,5 M) ≈ OPEX do BESS (R$ 5,1–7,8 M). O incremento será provavelmente VPL < 0. Esse é o resultado honesto e esperado — declará-lo, não maquiá-lo.
3. **Cancelamento depende do regime tributário.** O incremento limpo só vale sob Lucro Real com base positiva. Verificar antes de assumir o cancelamento.
4. **ΔTUST = 0 é premissa, não fato.** Declarar e testar a hipótese de MUST inalterado.
5. **Escudo fiscal da depreciação.** Não esquecer o termo τ·ΔDep no ΔFCFF — é parte material do retorno de um ativo intensivo em capital.
6. **VaR/CVaR sobre VPL ≠ VaR/CVaR sobre receita.** A camada de risco da Sprint 5 mede a cauda do valor presente, não da receita anual da Sprint 3. Não confundir as duas leituras.
7. **Augmentation e inversores são CAPEX no meio da vida**, não OPEX. Alocá-los corretamente no ano correspondente.
8. **BESS fixo em 50/200.** A Sprint 5 não re-otimiza o tamanho. Se a Sprint 4 apontar outro ótimo, re-rodar o modelo financeiro com o novo (P_max, E_max).

---

## Estrutura sugerida do notebook

| # | Seção | Conteúdo |
|---|---|---|
| 1 | Setup e premissas | Imports, parâmetros financeiros, carga dos ΔR das Sprints 2–3 |
| 2 | Enquadramento | Brownfield, ativo completo, incremento; convenções real-real |
| 3 | Receita | RB_UFV (contrato flat, preço implícito) e ΔR com degradação |
| 4 | OPEX e TUST | Detalhamento do OPEX, formulação da TUST, ΔTUST |
| 5 | FCFF — caso-base | Cascata ano a ano, sem e com BESS, em tabela |
| 6 | Métricas de decisão | VPL, TIR, payback, LCOS, PI do incremento |
| 7 | Estudo de alavancagem | FCFE, DSCR, TIR do equity, WACC(λ_d) |
| 8 | Simulação de Monte Carlo | Distribuição de VPL/TIR, VaR, CVaR |
| 9 | Tornado de sensibilidade | Ranking dos drivers |
| 10 | Cenários | REIDI, regime tributário, alavancagem |
| 11 | Síntese e decisão | Tabela-resumo; ligação com Sprints 2–4 |
| 12 | Exportação | Resultados em parquet |

---

## Dados e código disponíveis

Notebook em `Sprints/5/`. Âncora:

```python
from pathlib import Path
DIRETORIO_PROJETO = Path("../..").resolve()
```

| Arquivo | Caminho via âncora | Conteúdo |
|---|---|---|
| Resultados Sprint 2 | `DIRETORIO_PROJETO / "Sprints/2/resultados_despacho.parquet"` | ΔR diário, upper bound (R$ 5,04 M/ano; IC 95% 4,60–5,46 M) |
| Resultados Sprint 3 | `DIRETORIO_PROJETO / "Sprints/3/Otimizacao Estocastica.md"` | ΔR: R$ 5,53 M (SP, base consistente) e R$ 4,12 M (regime RIMA) |
| Premissas | `DIRETORIO_PROJETO / "Premissas do Modelo.md"` | CAPEX, OPEX, WACC, vida útil, tributos |

**Insumos de ΔR são escalares anuais, não arquivo.** A Sprint 3 não exportou parquet — os três valores de ΔR (4,12 / 5,04 / 5,53 M) entram como parâmetros fixos no notebook, lidos do markdown/notebook da Sprint 3, sem leitura de arquivo de dados. O parquet da Sprint 2 fica disponível apenas se a camada de risco optar por reamostrar a distribuição diária de ΔR em vez de usar o IC 95% agregado. Caso a Sprint 3 venha a exportar `resultados_estocastico.parquet`, atualizar esta âncora.

---

## Materiais teóricos

| Aula | Tópico | Aplicação na Sprint 5 |
|---|---|---|
| **Aula 7** | Modelos probabilísticos, simulação | Monte Carlo sobre os insumos → distribuição de VPL/TIR |
| **Aula 8** | Modelo média-variância | Fronteira E[VPL] vs. risco (opcional) |
| **Aula 11** | VaR, CVaR | Cauda do VPL: VaR_95 e CVaR_95 do investimento |

---

## Regras do notebook

1. **Código imprime apenas valores brutos** — sem análise em `print()`.
2. **Análise em Markdown** após cada célula com resultados, com os valores exatos.
3. **Markdown somente após execução** — nunca antes de rodar o código.
4. **Tom acadêmico** — sem emojis, sem informalidade.
5. **Sem fallbacks** — se um insumo-chave faltar, erro explícito.
6. **Pandas, não Polars.**
7. **Não executar células sem autorização do usuário.**
8. **Nomes descritivos por extenso.**

---

## Conexão com o Jupyter MCP

```python
mcp__jupyter__use_notebook(
    notebook_name="sprint5_modelagem_financeira",
    notebook_path="Sprints/5/Modelagem Financeira.ipynb",
    mode="create"
)
```
