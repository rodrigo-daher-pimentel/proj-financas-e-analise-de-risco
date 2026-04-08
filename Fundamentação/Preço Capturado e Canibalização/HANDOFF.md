# Fundamentacao -- Preco Capturado e Canibalizacao Solar

## Contexto do Projeto

Projeto academico da disciplina de Analise de Decisao e Risco (PUC-Rio, Engenharia de Producao). O titulo do pitch e **"Otimizacao do Preco Capturado de um Ativo Solar com BESS"** -- o preco capturado e a metrica central do projeto.

A UFV Conjunto Belmonte (PE, submercado Nordeste) gera energia solar concentrada entre 6h e 18h. O PLD horario tende a ser mais baixo durante o pico solar e mais alto a noite. Um BESS acoplado a usina permite deslocar energia para horas de PLD alto, aumentando o preco capturado.

Sprint 2 (concluida) quantificou o valor do BESS sob informacao perfeita: R$ 5,27M/ano, incremento de 4,63% sobre a receita sem bateria. Mas a Sprint 2 mede receita absoluta (R$), nao preco capturado diretamente.

---

## Escopo deste Documento

Definir com precisao o que e preco capturado, como calcula-lo, como o BESS o altera, e investigar o fenomeno de canibalizacao solar que motiva o projeto.

---

## O que ja Sabemos

- **Preco capturado** = media ponderada do PLD pela geracao horaria:

  ```
  Preco Capturado = SUM(Geracao_h * PLD_h) / SUM(Geracao_h)
  ```

- Difere da media simples do PLD porque a geracao solar se concentra nas horas de PLD mais baixo.

- **Capture rate** = Preco Capturado / PLD Medio. Quanto menor que 1, pior para o gerador solar. Essa metrica quantifica o "desconto" que o solar sofre por gerar nos horarios errados.

- **Canibalizacao solar**: a medida que mais capacidade solar entra no sistema, o PLD nas horas de sol cai ainda mais (merit order effect). O capture rate piora ao longo do tempo. Fenomeno documentado globalmente (Alemanha, Australia, California) e agora intensificando-se no Nordeste brasileiro.

- O pitch define:
  - `Hourly income = Spot Price_{h,s} * Hourly Generation_{h,s}`
  - `Captured price = Average income / Average generation`

---

## Questoes de Investigacao

### Q1 — Qual e o Capture Rate Atual de Belmonte?

Com os dados do Consolidado (23.520 observacoes), e trivial calcular:

```
Preco Capturado Mensal = SUM(G_h * PLD_h) / SUM(G_h)   para cada mes
PLD Medio Mensal = MEAN(PLD_h)                           para cada mes
Capture Rate = Preco Capturado / PLD Medio
```

Subquestoes:
- Qual e o capture rate medio ao longo de todo o periodo (jul/2023 a mar/2026)?
- Como ele varia por mes? (Hipotese: pior nos meses de alta irradiacao e muita solar no sistema)
- Existe tendencia temporal? O capture rate de 2025 e pior que o de 2023? (Se sim, evidencia de canibalizacao progressiva)
- Qual e o capture rate por tipo de dia (util vs. fim de semana)? A Sprint 2 mostrou que fins de semana geram mais valor para o BESS -- o capture rate sem BESS e pior nos fins de semana?

### Q2 — Como o BESS Altera o Preco Capturado?

O BESS desloca energia: retira geracao das horas de PLD baixo (carrega) e adiciona nas horas de PLD alto (descarrega). O preco capturado efetivo com BESS seria:

```
Preco Capturado_BESS = SUM((G_h - p_c_h + p_d_h) * PLD_h) / SUM(G_h)
```

Notar: o denominador permanece SUM(G_h) (geracao total da usina), nao a energia liquida despachada. O BESS nao gera energia -- ele redistribui temporalmente.

Subquestoes:
- A Sprint 2 calcula a receita otima R* = SUM(PLD_h * (G_h - p_c_h + p_d_h)), mas calcula o preco capturado explicitamente? Se nao, deveria.
- Qual e o incremento no preco capturado (R$/MWh) alem do incremento percentual na receita (4,63%)?
- O capture rate com BESS pode ultrapassar 1? (Sim, se a bateria descarrega predominantemente acima do PLD medio)

### Q3 — Canibalizacao Solar no Nordeste -- Evidencia Empirica

O Nordeste concentra ~85% da capacidade solar utility-scale do Brasil. A penetracao solar crescente deveria deprimir o PLD nas horas de sol.

Investigar:
- Os dados do Consolidado (jul/2023 a mar/2026) mostram tendencia de queda no PLD das 10h-14h ao longo do periodo?
- A diferenca PLD_noturno - PLD_diurno (spread) esta aumentando? (Se sim, paradoxalmente, a canibalizacao aumenta o valor do BESS)
- Existe "duck curve" (curva de pato) no perfil de PLD do Nordeste, analoga a da California?
- Qual e a projecao: com mais solar entrando no sistema (EPE projeta duplicacao da capacidade solar ate 2030), o capture rate vai cair quanto?

### Q4 — Preco Capturado vs. Receita Absoluta -- Qual Metrica Importa?

O pitch usa "preco capturado" como titulo, mas a Sprint 2 otimiza receita absoluta. Qual e a relacao?

- Receita = Preco Capturado * Geracao Total. Se a geracao e fixa (nao depende do BESS), maximizar receita e maximizar preco capturado -- sao equivalentes.
- Mas se o BESS consome parte da geracao (perdas de eficiencia), a geracao liquida vendida e menor. O preco capturado pode subir (vende nas horas certas) mesmo que a energia total vendida caia (perdas round-trip de ~10%).
- Qual metrica o investidor olha? Provavelmente receita liquida (R$), nao preco capturado (R$/MWh). Mas o preco capturado e mais comunicavel e comparavel entre usinas de tamanhos diferentes.

### Q5 — Comparacao com Outros Mercados

Para contextualizar os resultados:
- Qual e o capture rate solar tipico em outros mercados com alta penetracao (Alemanha, Espanha, Australia, California)?
- Nesses mercados, quanto o BESS melhora o capture rate?
- O Nordeste brasileiro esta em que estagio de canibalizacao comparado a esses mercados?

### Q6 — Preco Capturado e Contrato

Se a usina tem contrato flat (volume fixo por hora):
- A usina efetivamente "paga" a diferenca entre PLD noturno (quando compra) e PLD diurno (quando vende excedente). O custo liquido da posicao spot e negativo (compra caro, vende barato).
- O BESS reduz essa exposicao: menos energia vendida no spot diurno barato, menos energia comprada no spot noturno caro.
- Nesse caso, o valor do BESS nao e so "mais receita" -- e "menos custo de liquidacao". Como modelar isso? A Sprint 2 assume 100% spot, o que pode subestimar ou superestimar o valor real dependendo da estrutura contratual.

---

## Fontes Sugeridas

- CCEE: dados de PLD horario por submercado (para calcular capture rate)
- PV Magazine, Solar Power Europe: estudos sobre canibalizacao solar global
- BNEF, S&P Global: capture rate por tecnologia e mercado
- EPE: projecoes de capacidade solar no Brasil
- Papers: "Renewable capture prices" (S&P Global, Smartest Energy)
- Dados do projeto: Consolidado.parquet permite calcular todas as metricas diretamente

---

## Criterio de Conclusao

Concluido quando:
1. O capture rate de Belmonte estiver calculado (global, mensal, por tipo de dia).
2. O impacto do BESS no capture rate estiver quantificado (com dados da Sprint 2).
3. A tendencia temporal do capture rate estiver documentada (canibalizacao progressiva ou nao).
4. A relacao entre preco capturado, receita absoluta e estrutura contratual estiver clara.
