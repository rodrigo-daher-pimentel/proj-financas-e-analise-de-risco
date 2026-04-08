# Extensões do Projeto

Extensões que fortalecem o core metodológico do projeto (modelo estocástico, simulação, otimização) sem adicionar complexidade fora de escopo. Extensões são incorporadas apenas se o cronograma permitir.

**Nota**: o dimensionamento contínuo no primeiro estágio, anteriormente listado aqui como extensão, foi promovido a Sprint 4 — modelo dois estágios completo com PLD + FC como incertezas conjuntas e (P_max, E_max) como variáveis de decisão de 1o estágio. Ver `Sprints/4/HANDOFF.md` e `Abordagens de Otimização.md`, seção 5.

## Extensão prioritária

### 1. Curtailment específico de Belmonte (COFF/ONS)

Enriquece os **dados de entrada** do modelo com um segundo pilar de receita (carga a custo zero), sem alterar a estrutura metodológica. O ETL já foi iniciado (Sprint 1).

O dataset de COFF desagrega eventos de corte por razão (`cod_razaorestricao`): restrição no parecer de acesso, razão energética, requisitos de confiabilidade e indisponibilidade. Restrição de acesso e razão energética representam energia recuperável pelo BESS a custo zero; indisponibilidade não gera energia para armazenar.

**Magnitudes**: curtailment solar no Nordeste projetado em 23,5% médio para 2026 (ONS), com 96% classificado como estrutural até 2029.

**Dados**: `restricao_coff_fotovoltaica` (ONS Dados Abertos), parcialmente coletado em `Sprints/1/ETL/Curtailment/`.

**Implementação**: adicionar variável de carga com custo zero nas horas curtailadas ao LP. Requer integração do COFF no Consolidado e adaptação da formulação. Aplicável tanto à Sprint 3 (operacional) quanto à Sprint 4 (investimento).

## Extensões secundárias (se o cronograma permitir)

As extensões abaixo adicionam complexidade fora do core metodológico. Registradas como referência para eventual incorporação futura.

- **Dimensionamento contínuo no LP**: tratar (P_max, E_max) como variáveis contínuas dentro do LP da Sprint 4, em vez do grid paramétrico discreto. Ganho: exploração completa do espaço de decisão.
- **Tendência de canibalização do spread**: verificar se o spread intradiário do PLD cai ao longo do período amostral (jul/2023–mar/2026) com a expansão solar. Regressão simples com dados existentes.
- **Degradação calendária com temperatura**: modelar perda de eficiência e vida útil por temperatura do semiárido. Requer dados de temperatura (INMET ou NASA POWER).
- **Stress testing**: decompor os 5% piores e melhores dias para entender drivers de valor extremo. Análise sobre dados existentes da Sprint 2.
- **Revenue stacking (LRCAP)**: receita fixa de capacidade via leilão (Portaria MME 878/2025). Cenário adicional na análise financeira.
- **Cenário de contratação realista**: modelar exposição parcial ao spot (autoproducão + PPA).
- **Cenários tributários**: VPL sob diferentes regimes (REIDI, pós-2030, IBS/CBS).
