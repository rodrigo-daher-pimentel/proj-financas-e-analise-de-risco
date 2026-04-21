# Premissas do Modelo — BESS + UFV Belmonte

Documento consolidando os parâmetros financeiros, regulatórios e de engenharia que fundamentam as escolhas do modelo de otimização. Baseia-se nas pesquisas realizadas em `Fundamentação/` (8 blocos de PESQUISA.md).

---

## 1. Parâmetros do BESS

| Parâmetro | Valor no modelo | Faixa realista (pesquisa) | Nota |
|---|---|---|---|
| Potência máxima (P_max) | 50 MW | 25–75 MW | Cobre ~11% do complexo ONS (455 MW = Belmonte I + II) |
| Capacidade (E_max) | 200 MWh | 100–300 MWh | Razão 1:4 (4h) é padrão da indústria |
| SoC mínimo | 10% (20 MWh) | 5–20% | Preserva vida útil |
| Eficiência round-trip | 90% (upper bound) | 80–90% | NREL ATB 2024: 85%. Campo (Accure): 70–80% |
| Degradação por ciclo | Não modelada | ~0,02% capacidade/ciclo (LFP) | Custo equivalente: ~R$ 110/MWh de throughput |
| Ciclagem | Diária (SoC₀ = SoC₂₃) | 0,5–1,5 ciclos/dia | Justificada para BESS 4h; relaxar para semanal adiciona ~2–5% |
| Carga | Apenas geração própria | Conservadora, justificada | Dual tariff TUSD/TUST inviabiliza carga pela rede |
| Não-simultaneidade | Sem variáveis binárias | Correto com PLD > 0 e eta_rt < 1 | PLD piso regulatório positivo garante relaxação LP exata |

### Estrutura de informação

O PLD horário é divulgado pela CCEE no dia anterior (D-1). No modelo operacional (Sprint 3), o PLD é tratado como **parâmetro determinístico** — informação disponível ao decisor antes do despacho. A única variável de incerteza no nível operacional é o **fator de capacidade** (geração solar). No modelo de investimento (Sprint 4), ambos são incertos no horizonte de anos.

### Sensibilidades recomendadas

| Parâmetro | Valores a testar |
|---|---|
| eta_rt | {80%, 85%, 90%} |
| E_max (MWh) | {50, 100, 150, 200, 250, 300} |
| P_max (MW) | {25, 50, 75} |
| c_deg (R$/MWh throughput) | {0, 55, 110, 165} |

---

## 2. Fórmula de Receita e Estrutura Contratual

### Regime contratual real de Belmonte

O Conjunto Belmonte não opera com 100% de exposição ao spot. O regime real, confirmado pelas DFs auditadas de 2024, é:

| Parque | Mecanismo | Contraparte | Parcela da receita |
|---|---|---|---|
| Belmonte I | Autoprodução por equiparação societária (Lei 11.488/2007) | RIMA Industrial S.A. (90% ON, desde ago/2024) | ~97% receita contratual |
| Belmonte II | PPA (Eleia Comercializadora de Energia S.A.) | Eleia Comercializadora | ~63% |
| Belmonte II | Autoprodução via consórcios | Grupo São Mateus | ~37% |
| Ambos | Liquidação residual CCEE | Mercado de curto prazo (PLD) | < 3% |

**Nota 7 — Belmonte I (DF 2024, EY)**: *"praticamente a totalidade da energia gerada pela Companhia possui destinação para atender ao contrato de autoprodução por equiparação societária com um cliente"*

### Fórmula de receita — contrato flat

Sob contrato flat, o gerador compromete-se a entregar Q_c MWh/h constante ao comprador ao preço P_contrato. O gerador solar é naturalmente assimétrico: produz durante o dia (G_t >> Q_c durante horas solares) e nada à noite (G_t = 0 < Q_c). Os desvios são liquidados na CCEE ao PLD:

```
R_t = P_contrato × Q_c + (G_t − Q_c) × PLD_t
```

Reorganizando:

```
R_t = G_t × PLD_t + Q_c × (P_contrato − PLD_t)
```

O segundo termo é um prêmio positivo quando P_contrato > PLD_t (situação típica em contratos de longo prazo firmados antes de 2022, quando o PLD spot era mais baixo). Quando PLD_t > P_contrato, o gerador "perde" na margem contratual mas compensa pela liquidação favorável dos excedentes.

### Invariância da fórmula de delta do BESS

O resultado crítico para o modelo: o delta de receita do BESS **não depende da estrutura contratual**. A demonstração:

```
R_base_t  = P_contrato × Q_c + (G_t − Q_c) × PLD_t
R_BESS_t  = P_contrato × Q_c + (G_t + d_t − c_t^grid − Q_c) × PLD_t

ΔR_t = R_BESS_t − R_base_t
      = d_t × PLD_t − c_t^grid × PLD_t
      = (d_t − c_t^grid) × PLD_t
```

Os termos P_contrato × Q_c e G_t × PLD_t cancelam-se. A fórmula do delta é idêntica à obtida sob premissa de 100% de exposição ao spot. **O modelo de otimização da Sprint 2 em diante está correto**, independentemente do regime contratual real. A premissa de 100% spot afeta apenas o nível absoluto da receita base, não o valor marginal do BESS.

### Mecanismo financeiro sob contrato flat — solar

O gerador solar incorrerá em déficit toda noite (G_t = 0, Q_c > 0) e precisa comprar energia no MCP ao PLD_noite para honrar a entrega contratada. O BESS armazena excedentes diurnos (G_t > Q_c ou curtailment recuperado) e os descarrega à noite, substituindo a compra spot. Esse mecanismo é precisamente o que o modelo captura como arbitragem intradiária — o "custo evitado" de compra noturna.

Evidência empírica: Belmonte II pagou R$ 10,1M à CCEE em 2024 como custo (não receita), refletindo a compra de energia para cobrir os déficits noturnos da obrigação de entrega contratada.

### Custo evitado de compra noturna — mecanismo integrado ao ΔR, não pilar autônomo

O benefício do BESS sob contrato flat pode parecer composto por dois elementos distintos: a arbitragem intradiária (carregar barato, descarregar caro) e a substituição das compras noturnas no MCP. A análise algébrica demonstra que são o mesmo mecanismo, capturado pelo mesmo termo na função objetivo do LP.

À noite, G_t = 0 e, pela restrição `p_c(t) ≤ G(t)`, também c_t = 0. Sem BESS, o settlement CCEE é (0 − Q_c) × PLD_noite < 0 — o gerador compra Q_c ao PLD_noturno. Com descarga d_t, o settlement passa a (d_t − Q_c) × PLD_noite; a melhora é exatamente d_t × PLD_noite, que é o termo de descarga noturna em Σ_t (d_t − c_t) × PLD_t. O LP maximiza naturalmente d_t nos horários de PLD alto — que tendem a ser os vespertinos e noturnos pelo efeito duck curve — produzindo a mesma decisão ótima que "evitar a compra noturna" geraria. Não há pilar adicional: arbitragem intradiária e custo evitado noturno são duas leituras econômicas do mesmo resultado de otimização.

O que constitui um pilar genuinamente separado é a **recuperação de curtailment** (`Extensões.md`, extensão prioritária). A distinção é precisa: a energia curtailada não existe em G_t — foi fisicamente restringida da rede e, sem o BESS, é perdida. Capturá-la exige o dataset COFF/ONS e decompõe a carga em duas variáveis com custos de oportunidade distintos:

```
c_t^solar ≤ G_t                   custo de oportunidade = PLD_t
                                   (cada MWh carregado deixou de ser vendido no spot)

c_t^curt  ≤ curtailment_mw(t)     custo de oportunidade = 0
                                   (a energia seria perdida de qualquer forma)
```

A dinâmica do SoC absorve as duas fontes:

```
SoC_{t+1} = SoC_t + η_c × (c_t^solar + c_t^curt) − d_t / η_d
```

A fórmula do delta **não muda** — Q_c e P_contrato continuam se cancelando pela mesma prova algébrica, pois `c_t^curt` não aparece no settlement de t (a energia curtailada nunca foi injetada na rede naquele instante):

```
ΔR_t = (d_t − c_t^solar) × PLD_t       [idêntico ao caso sem curtailment]
```

O curtailment aumenta ΔR **indiretamente**: a energia gratuita (`c_t^curt`) abastece o SoC sem custo de oportunidade, permitindo descargas maiores em horários de PLD alto sem sacrificar receita spot nas horas de carga. O modelo atual não tem acesso a `c_t^curt` — por isso o pilar é genuíno e requer desenvolvimento adicional.

### Fronteira analítica — o que o modelo responde

O modelo estima o valor marginal do BESS, não a rentabilidade global do projeto solar. A distinção determina o uso correto dos resultados:

| Pergunta | Modelo atual | Requer P_contrato / Q_c |
|---|---|---|
| Quanto vale o BESS? (ΔR anualizado) | Correto | Não |
| Qual o dimensionamento ótimo do BESS? (Sprint 4) | Correto | Não |
| Qual o custo da incerteza de FC? (VSS, Sprint 3) | Correto | Não |
| Qual o NPV/IRR do BESS isolado? (ΔR vs. CAPEX + OPEX_BESS) | Correto | Não |
| Qual a receita absoluta do complexo solar? | Incorreto — R_base diverge do real | **Sim** |
| Qual o NPV/IRR do projeto solar completo (usina + BESS)? | Incorreto | **Sim** |

Sob a premissa de 100% spot, R_base = Σ_t G_t × PLD_t diverge da receita real sempre que P_contrato ≠ PLD_t. Com base na receita auditada de R$ 55,3M para Belmonte I (2024) e na participação de 90% da RIMA, o preço implícito do contrato é estimado em ~R$ 197/MWh — superior ao PLD médio Nordeste de ~R$ 120/MWh em 2024. A receita base real é, portanto, materialmente maior do que o modelo spot sugere. O delta ΔR_BESS permanece correto e invariante; como proporção da receita total do projeto, porém, o valor da bateria é menor do que a comparação com o R_base spot indica.

**Cálculo do preço implícito**: R$ 55,3M ÷ (90% × 155 MW × FC_2024 × 8.760h). Assumindo FC_2024 ≈ 23% (típico para solar Nordeste), obtém-se ~281.000 MWh entregues à RIMA e preço implícito ≈ R$ 197/MWh. Este valor é consistente com PPAs de solar no Nordeste firmados no período 2022–2024 (faixa observada: R$ 150–233/MWh no mercado livre).

Para fins acadêmicos, o escopo declarado do modelo é a estimativa do valor marginal da bateria. A análise de rentabilidade global do projeto solar exigiria os termos contratuais completos (P_contrato, Q_c e perfil de liquidação CCEE) como dados exógenos, não disponíveis publicamente nas DFs auditadas.

### Degradação — componente ausente no modelo

A literatura acadêmica aponta a degradação como o principal componente omitido em modelos de despacho BESS:

| Referência | Custo de degradação | Impacto na receita modelada |
|---|---|---|
| Siffert & Borges (UFRJ, 2023) | κ = R$ 50–110/MWh throughput (LFP) | 13–24% de superestimativa de receita |
| NREL (2024) | ~0,02% capacidade/ciclo | Equivalente a ~R$ 110/MWh throughput |
| Ação recomendada | Sensibilidade c_deg ∈ {0, 55, 110, 165} R$/MWh | Já prevista nas sensibilidades do modelo |

O modelo atual não incorpora o custo de degradação (c_deg = 0), o que representa upper bound da receita de arbitragem. A sensibilidade a c_deg já está prevista na Sprint 2.

### Serviços ancilares — não aplicáveis no Brasil

Diferentemente dos mercados europeu e norte-americano, o Brasil não permite que sistemas de armazenamento participem de mercados de serviços ancilares remunerados. A ANEEL está em fase de regulamentação (prazo: nov/2026). A arbitragem spot é a única fonte de receita imediata para BESS no mercado brasileiro atual. Revenue stacking com LRCAP (leilão de capacidade, previsto abr–jun/2026) é o principal catalisador de viabilidade.

---

## 3. Premissas Financeiras (CAPEX, OPEX, WACC)

### CAPEX

| Cenário | Custo unitário (US$/kWh) | Custo total (200 MWh) | Premissa |
|---|---|---|---|
| Global FOB (BNEF 2025) | 110 | US$ 22M (~R$ 125M) | Sem impostos, sem BOS local |
| Brasil com REIDI | 130–155 | R$ 150–180M | Lei 15.269: II zero, PIS/COFINS isento |
| Brasil sem REIDI | 170–200 | R$ 200–240M | Cascata tributária plena (~40–60% sobre CIF) |

O CAPEX de US$ 110/kWh citado nos HANDOFFs é o custo FOB global, não o custo instalado no Brasil. A faixa **R$ 150–180M com REIDI** é a referência mais provável para projetos enquadrados na Lei 15.269/2025.

### OPEX

| Item | Valor estimado (R$/ano) |
|---|---|
| O&M fixo (monitoramento, manutenção, augmentation) | 3,5–5,0M |
| Seguro | 0,5–0,9M |
| HVAC (consumo elétrico adicional no semiárido) | 0,3–0,7M |
| Provisão para substituição de inversores (ano 10–12) | 0,8–1,2M |
| Encargos de rede (TUSD/TUST) | Pendente de regulamentação |
| **Total (sem encargos de rede)** | **5,1–7,8M** |

Dado crítico: a receita de arbitragem pura (R$ 5,04M/ano, upper bound Sprint 2) mal cobre o OPEX estimado.

### Taxa de desconto

| Cenário | WACC real | Premissa |
|---|---|---|
| Base | 10% | Sem alavancagem BNDES, risco BESS |
| Otimista | 8% | 60–70% de dívida BNDES (TLP + 1,3–2,5%) |
| Conservador | 12% | Projeto merchant puro, sem contrato de capacidade |

WACC regulatório ANEEL (geração, 2026): 8,00% real após impostos. BESS exige prêmio de 2–4 p.p. por risco tecnológico.

### Vida útil e degradação

- **LFP a 80% DoD**: ~6.000 ciclos completos até 80% de capacidade (EoL)
- **1 ciclo/dia**: vida de ~16 anos
- **1,5 ciclos/dia** (arbitragem + capacidade): ~11 anos
- **Augmentation** (reposição parcial de módulos): anos 8–12, custo embutido no FOM (NREL: 2,5% do CAPEX/ano)
- **Substituição de inversores**: anos 10–12, ~US$ 50–80/kW

### Viabilidade — arbitragem pura vs. revenue stacking

| Métrica | Arbitragem pura | Com LRCAP (capacidade) |
|---|---|---|
| Receita anual | R$ 5,04M (upper bound) | R$ 5,04M + R$ 62,5M = ~R$ 68M |
| Payback simples | 30–48 anos (excede vida útil) | 2–4 anos |
| Break-even CAPEX | US$ 35/kWh (impossível hoje) | US$ 464/kWh (amplamente viável) |

**Conclusão**: arbitragem pura de energia não viabiliza o BESS no mercado brasileiro atual. A viabilidade depende de **revenue stacking** — empilhar arbitragem com receita de capacidade (LRCAP), curtailment evitado e, futuramente, serviços ancilares. Esse resultado é consistente com a literatura internacional (EPE, Lazard, World Bank).

Para o projeto acadêmico, a receita de arbitragem isolada é uma métrica válida para quantificar o valor da flexibilidade temporal. A análise de viabilidade com revenue stacking é complementar.

---

## 4. Premissas Regulatórias

### Marco legal

- **Lei 15.269/2025**: sancionada em **24 de novembro de 2025** (não abril, como indicado em alguns HANDOFFs). Define armazenamento como atividade regulada distinta. Permite co-localização, REIDI para BESS (2026–2030, teto R$ 1 bi/ano), II zero para baterias.
- **ANEEL**: prazo de 12 meses para regulamentar (expira nov/2026). NT 13/2025 define três modalidades de SAE (co-localizado, associado, autônomo).
- **LRCAP 2026**: primeiro leilão de baterias previsto para abr–jun/2026. Requisitos: 30 MW mínimo, 4h, 85% eficiência, grid-forming, contratos 10 anos.

### Classificação das premissas do modelo

| Premissa | Status regulatório | Risco | Decisão |
|---|---|---|---|
| BESS co-localizado com UFV | Permitido (Lei 15.269, outorga Sol de Brotas 7) | Baixo | Manter |
| Carga apenas com geração própria | Conservadora, sem impedimento legal | Baixo | Manter |
| Medição conjunta (injeção líquida) | NT 13/2025 define SAE co-localizado assim | Baixo | Manter |
| Venda no spot (PLD) | Depende de regras de liquidação CCEE (em elaboração) | Médio | Declarar como simplificação |
| Sem TUSD/TUST sobre armazenamento | NT 13/2025 propõe isenção de encargos setoriais | Médio | Declarar; cenário de risco se regulamentação divergir |
| Sem ICMS sobre carga própria | Sem jurisprudência para BESS estacionário | Médio | Declarar como hipótese |
| Operação livre hora a hora | Depende de restrições operacionais do ONS | Médio | Manter |
| 100% de exposição ao spot | Belmonte opera sob autoproducão (RIMA) | Alto | Declarar explicitamente como cenário acadêmico |

---

## 5. Dados da Usina — Divergências com o Modelo

| Parâmetro | Modelo do projeto | Dado real (DF 2024) | Tratamento |
|---|---|---|---|
| Capacidade | 50 MW (P_max BESS) | 455 MW no ONS (Belmonte I 155 MW + Belmonte II ~300 MW) | BESS cobre ~11%; CJU_PEBELM = 455 MW |
| Regime de venda | 100% spot (PLD) | Autoproducão por equiparação (RIMA) | Simplificação declarada — cenário de referência |
| TUST | Não modelado | R$ 10,2M/ano (com desconto 50% fonte incentivada) | Declarar como custo omitido |
| Seguros | Não modelado | R$ 3,4M/ano (UFV); BESS adicional ~R$ 0,5–0,9M | Declarar como custo omitido |
| Compra de energia (déficit) | Não modelado | R$ 5,6M/ano (CCEE + compras) | BESS reduziria esse custo (benefício não capturado) |
| Depreciação solar | Não modelado | R$ 24,3M/ano (3,28% a.a.) | Relevante para VPL, não para despacho |
| Carga tributária | Não modelada | ~13,7% da receita bruta | Declarar como custo omitido |
| Garantia física | Não modelada | Estimada 31–43 MWm (20–28% de 155 MW) | BESS não altera GF |

Cada divergência deve ser tratada como (a) custo omitido declarado ou (b) benefício não capturado, conforme a coluna "Tratamento".

---

## 6. Achados da Auditoria Acadêmica (2026-04-21)

Complementos derivados de revisão sistemática da literatura 2020-2026. Nenhum achado invalida as premissas centrais; todos apontam refinamentos documentáveis.

### 6.1 Eficiência round-trip: 0,85 como ponto central, não como extremo

O NREL ATB 2024 (COLE; KARMAKAR, 2024) adota 0,85 como valor de referência para BESS Li-ion utility-scale 4h, baseado em revisão de 16 fontes publicadas em 2022-2023. O valor nominal 0,90 da tabela da seção 1 é otimista em relação a esse benchmark. Recomendação: adotar **0,85 como ponto central** nos modelos das Sprints 3 e 4, mantendo {0,80, 0,85, 0,90} como faixa de sensibilidade. Essa escolha alinha o trabalho ao benchmark internacional mais citado e remove crítica fácil sobre parametrização otimista.

### 6.2 Degradação ET: erro documentado de 5-15%, aceitável com ressalva

O modelo Energy-Throughput (c_deg linear em R$/MWh de throughput) é o mais comum em LP de arbitragem mas subestima o custo em relação a modelos de contagem rainflow (XU et al., 2018; MDPI Energies, 2026). Para perfis de ciclos rasos repetitivos (caso típico de UFV solar), o erro fica na parte inferior da faixa (5-10%). A abordagem do projeto está razoavelmente calibrada; a auditoria recomenda apenas:
- Declarar a limitação explicitamente na seção de limitações.
- Para a Sprint 4, testar sensibilidade a c_deg em +- 20% como proxy do erro residual.

Não é necessário substituir por rainflow.

### 6.3 Invariância do Delta R: condições explícitas para o contrato flat

A prova algébrica da seção 2 ("Invariância da fórmula de delta do BESS") sustenta a premissa estritamente sob três condições:
- (a) PPA é flat (mesmo preço em todas as horas);
- (b) gerador não incorre em penalidade por desvio além da liquidação ao PLD;
- (c) não há limites regulatórios sobre o volume liquidado.

Casos em que falham:
- Cláusulas de sazonalização ou volume mínimo quebram (a).
- Contratos no ACR com ressarcimentos por indisponibilidade externa até o limite da garantia física quebram (b).
- Para gerador puramente merchant no ACL com PPA flat bilateral, a premissa é estritamente correta; para portfolios com cláusulas complexas, quebra por 2-5% tipicamente.

Recomendação: preservar a prova algébrica como está (permanece correta) e adicionar nota de rodapé explicitando as condições (a)-(c). O regime de Belmonte (autoprodução RIMA, Belmonte I ~97% contratual) aproxima-se do caso flat mas mereceria análise específica em extensão futura.

### 6.4 PLD determinístico na Sprint 3: premissa defensável, reforçar com choque estocástico

A premissa de PLD conhecido D-1 é correta no sentido contábil (o PLD publicado é o próprio preço de liquidação do MCP, sem revisão ex-post, conforme SANTOS et al., 2020). O fortalecimento de menor esforço e maior retorno metodológico é aplicar choques multiplicativos sobre o PLD observado (+- 10%, +- 20% em dias de seca, +30% em horas de pico) e reportar robustez da política ótima. Isso endereça a crítica mais esperada de banca sem exigir modelagem estocástica completa do PLD.

### 6.5 Curtailment desagregado por razão — obrigatório pós-Lei 15.269/2025

A premissa de custo marginal zero para carga do BESS a partir de energia curtailada vale integralmente apenas para cortes por razão energética. Cortes por razão de confiabilidade, agora com direito a ressarcimento sob Lei 15.269/2025, geram dupla contagem se tratados como custo zero. O campo `cod_razaorestricao` no dataset COFF do ONS permite a classificação. A extensão prioritária registrada em `Extensões.md` deve obrigatoriamente desagregar; tratar tudo como custo zero superestima modestamente (cerca de 4% até 2029) o valor do BESS via curtailment recovery.

### 6.6 Horizonte de investimento: anualização via FRC como aproximação declarada

A Sprint 4 trata o problema de 15-20 anos como modelo dois estágios com segundo estágio de um ano representativo, anualizado via FRC. Esta é aproximação aceitável (SHAPIRO; DENTCHEVA; RUSZCZYNSKI, 2021) desde que declarada explicitamente na seção de limitações. Ponto a reforçar no texto final: (i) o VSS anual é multiplicado pelo fator de anuidade; (ii) não há tratamento explícito de degradação endógena ano a ano; (iii) para análise multi-estágio completa seriam necessárias técnicas SDDP fora do escopo acadêmico.

### 6.7 Watch-list de riscos para o texto final do projeto

| Risco | Severidade | Detecção | Mitigação mínima |
|---|---|---|---|
| Gap COFF (sem dados abr/2024-) | Média | Diferença de médias entre os 9 meses iniciais e 24 meses com COFF | Reportar caso principal sobre os 24 meses com COFF completo |
| Regime shift out/2025 (CCEE atualizou FCFs) | Alta | Chow/CUSUM no PLD por submercado | Segmentar análise por regime pré/pós |
| Overfitting a 980 dias | Média | Walk-forward out-of-sample | Reportar desempenho em janela de teste separada |
| Regime shift Lei 15.269/2025 | Alta | Comparação "merchant puro" vs. "merchant + LRCAP" | Dois cenários regulatórios na Sprint 4 |
| Degeneração LP na fronteira CVaR | Baixa | Condicionamento da base ótima | alpha = 0,95 como padrão, sensibilidade em {0,90; 0,95; 0,99} |
| Explosão combinatória Sprint 4 | Média | Tempo de execução, número de LPs | Scenario reduction (Dupacova-Roemisch); benchmark com 20 cenários |
| VSS sensível a design de cenários | Média | VSS para S em {5, 20, 50} | Reportar faixa, não valor pontual |

### 6.8 Referências-chave da auditoria

- COLE, W.; KARMAKAR, A. *Cost Projections for Utility-Scale Battery Storage: 2024 Update*. NREL/TP-6A40-93281, 2024.
- SANTOS, T. N. et al. Hourly pricing and day-ahead dispatch setting in Brazil: the DESSEM model. *EPSR*, 189, 2020.
- SHAPIRO, A.; DENTCHEVA, D.; RUSZCZYNSKI, A. *Lectures on Stochastic Programming*. 3. ed. SIAM, 2021.
- XU, B. et al. Factoring the Cycle Aging Cost of Batteries. *IEEE TPWRS*, 2018.
- BRASIL. Lei n. 15.269/2025; ANEEL. REN 1.030/2022.
- WU, Y.; XU, B.; ANDERSON, J. Energy Storage Arbitrage Under Price Uncertainty. arXiv:2501.08472, 2025.

Lista completa em `Extensões.md` (seção "Referências bibliográficas da auditoria").
