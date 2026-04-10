# Fundamentacao -- Fator de Capacidade e Curtailment

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O objetivo e otimizar a receita da UFV Conjunto Belmonte (PE, submercado Nordeste) via BESS (Battery Energy Storage System), realizando arbitragem de energia no mercado spot brasileiro.

Os dados centrais do projeto sao series horarias de **Fator de Capacidade (FC)** da usina (fonte: ONS) e **PLD horario** (fonte: CCEE), de jul/2023 a mar/2026 (23.520 observacoes). O FC e a variavel que quantifica a geracao solar disponivel para arbitragem. A Sprint 2 ja resolveu a otimizacao sob informacao perfeita e encontrou valor anual do BESS de R$ 5,04M.

A interpretacao correta do FC e critica porque determina se o modelo captura a geracao real, a geracao potencial, ou algo intermediario contaminado por cortes operacionais.

---

## Escopo deste Documento

Investigar como o Fator de Capacidade e calculado pelo ONS, se o curtailment (vertimento/corte de geracao) esta embutido nos dados, e quais implicacoes isso tem para a modelagem do BESS.

---

## O que ja Sabemos

- **FC_h = Geracao Verificada_h / Capacidade Instalada** (definicao do ONS)
- A **geracao verificada** e a energia efetivamente injetada na rede, **nao** a geracao potencial. Se o ONS emitiu uma ordem de COFF (Constrained-Off Generation), a geracao verificada ja reflete a reducao.
- Portanto, o FC dos nossos dados **embute curtailment**: quando a usina e cortada, o FC cai -- mas nao por falta de sol, e sim por restricao do sistema.
- O curtailment solar no Nordeste atingiu ~21% da geracao potencial no 1o semestre de 2025, com pico de 36% em agosto (fontes: Canal Solar, PV Magazine).
- O `CLAUDE.md` do projeto reconhece isso na secao "Extensao Futura -- Curtailment": para modelar recuperacao de energia curtailed pelo BESS, seria necessario estimar FC_potencial e calcular Curt_t = FC_potencial - FC_verificado.

---

## Questoes de Investigacao

### Q1 — Quanto do FC Baixo de Belmonte e Clima vs. Curtailment?

O FC da usina varia ao longo do ano. Nos dados da Sprint 2, a geracao media mensal vai de 1.339 MWh/dia (agosto) a 3.081 MWh/dia (novembro). Parte dessa variacao e irradiacao sazonal (inverno vs. verao), parte e curtailment.

Subquestoes:
- Existe alguma forma de separar os dois efeitos com os dados que temos?
- Usinas solares proximas a Belmonte que nao sofrem curtailment poderiam servir de proxy para FC_potencial?
- Dados de irradiancia (INMET, NASA POWER, Solcast) permitem estimar o FC teorico e comparar com o verificado?
- O ONS publica dados de COFF por usina individual ou apenas agregados por submercado/regiao?

### Q2 — Como o ONS Mede e Reporta a Geracao Verificada?

Entender o pipeline de dados:
- A geracao verificada e medida no ponto de conexao da usina (fronteira com a rede) ou na saida dos inversores?
- Perdas internas da usina (cabeamento, transformador elevador) estao incluidas ou excluidas?
- A medicao e horaria exata (energia no intervalo h a h+1) ou media do intervalo?
- Existe diferenca entre "geracao verificada" e "geracao programada" nos dados do ONS?
- Os dados de FC que usamos (dataset `Fator de Capacidade.parquet`) passam por algum pos-processamento do ONS (suavizacao, correcao, interpolacao de falhas)?

### Q3 — Como Funciona o Mecanismo de COFF no ONS?

Entender o processo operacional de curtailment:
- Quando e por que o ONS emite ordens de COFF para usinas solares?
- Quais sao os criterios (congestionamento de transmissao, excesso de geracao, estabilidade)?
- A ordem de COFF especifica quanto cortar (MW) ou simplesmente desliga a usina?
- Existe prioridade entre usinas para corte? (ex.: proporcional a capacidade, por ordem de despacho, por localizacao na rede?)
- Com que antecedencia a usina recebe a ordem? (minutos, horas, dia anterior?)
- O COFF solar no Nordeste e concentrado em horarios especificos? (provavelmente meio-dia em fins de semana/feriados com baixa demanda)

### Q4 — Se o BESS Absorver Energia Curtailed, Como Isso Aparece na Medicao?

Cenario: a usina esta gerando 40 MW, o ONS manda cortar para 20 MW, mas o BESS absorve os 20 MW excedentes.

Subquestoes:
- Do ponto de vista do ONS, a usina continua injetando 20 MW na rede (cumpre a ordem de COFF)?
- O BESS carregando com energia curtailed e energeticamente "gratis" (nao tem custo de oportunidade, ja que seria desperdicada)?
- Regulatoriamente, isso e permitido? A Lei 15.269/2025 cobre esse caso?
- Se permitido, isso adiciona um segundo pilar de receita ao BESS: alem da arbitragem de preco, recuperacao de energia que seria perdida. Como quantificar esse valor adicional?

### Q5 — Correlacao Sazonal entre FC e PLD

O projeto assume correlacao negativa **intradiaria** (sol gera quando PLD e baixo). Mas existe correlacao **sazonal**?

Hipoteses a testar com os dados:
- Meses de alta irradiacao (verao, nov-fev) tendem a ter PLD baixo (reservatorios cheios)? Ou o PLD e dominado por outros fatores (demanda industrial, chuvas no Sudeste)?
- Meses de baixa irradiacao (inverno, jun-ago) tendem a ter PLD alto (reservatorios esvaziando)?
- Se a correlacao sazonal tambem for negativa, o BESS agrega menos valor do que parece -- a usina gera mais justamente quando o spread e menor.
- Se a correlacao sazonal for positiva ou nula, os dados da Sprint 2 ja mostram: set-out (transicao seca, reservatorios no minimo) combinam PLD volatil com geracao solar razoavel, gerando os maiores deltas.

### Q6 — Impacto Quantitativo do Curtailment no Valor do BESS

Exercicio conceitual:
- Se o FC de Belmonte estiver 10-20% abaixo do potencial por curtailment, qual seria o valor adicional do BESS se ele recuperasse essa energia?
- O valor depende de **quando** o curtailment ocorre: se ocorre no meio-dia (PLD baixo), a energia recuperada vale pouco vendida imediatamente, mas muito se armazenada e vendida a noite.
- Cenario otimista: BESS carrega com energia curtailed (custo zero) e descarrega no pico (PLD alto) -- margem maxima.

---

## Fontes Sugeridas

- ONS: Procedimentos de Rede, dados de COFF, relatorios de operacao
- CCEE: dados de geracao verificada, medicao
- INMET / NASA POWER / Solcast: dados de irradiancia para estimar FC potencial
- Canal Solar, PV Magazine: reportagens sobre curtailment no Nordeste (2024-2025)
- ANEEL: Resolucao sobre compensacao por COFF (REN 1072/2023 e atualizacoes)
- Papers: estudos sobre curtailment solar e valor de armazenamento co-localizado

---

## Criterio de Conclusao

Concluido quando:
1. For possivel afirmar com confianca qual fracao do FC observado de Belmonte reflete curtailment vs. recurso solar.
2. O mecanismo de COFF estiver documentado com detalhes operacionais.
3. O impacto do curtailment no valor do BESS estiver ao menos estimado qualitativamente (ordem de grandeza).
4. A decisao de incluir ou nao a extensao de curtailment no escopo do projeto estiver fundamentada.
