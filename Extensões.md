# Extensões do Projeto

Extensões que fortalecem o core metodológico do projeto (modelo estocástico, simulação, otimização) sem adicionar complexidade fora de escopo. O foco principal é a Sprint 3; extensões são incorporadas apenas se o cronograma permitir.

## Extensões prioritárias

### 1. Curtailment específico de Belmonte (COFF/ONS)

Enriquece os **dados de entrada** do modelo com um segundo pilar de receita (carga a custo zero), sem alterar a estrutura metodológica. O ETL já foi iniciado (Sprint 1).

O dataset de COFF desagrega eventos de corte por razão (`cod_razaorestricao`): restrição no parecer de acesso, razão energética, requisitos de confiabilidade e indisponibilidade. Restrição de acesso e razão energética representam energia recuperável pelo BESS a custo zero; indisponibilidade não gera energia para armazenar.

**Magnitudes**: curtailment solar no Nordeste projetado em 23,5% médio para 2026 (ONS), com 96% classificado como estrutural até 2029.

**Dados**: `restricao_coff_fotovoltaica` (ONS Dados Abertos), parcialmente coletado em `Sprints/1/ETL/Curtailment/`.

**Implementação**: adicionar variável de carga com custo zero nas horas curtailadas ao LP. Requer integração do COFF no Consolidado e adaptação da formulação.

### 2. Dimensionamento contínuo no primeiro estágio

Transforma o modelo em um problema **genuíno de dois estágios** (Aula 5): a decisão de dimensionamento (P_max, E_max) vira variável de decisão dentro do LP, não um loop externo sobre um grid discreto.

**Ganho metodológico**: alinhamento direto com a teoria de programação estocástica dois estágios ensinada na disciplina. O dimensionamento é a decisão "aqui e agora" (primeiro estágio) tomada antes de observar a incerteza; o despacho horário é o recurso adaptativo (segundo estágio).

**Implementação**: reformulação do LP com custo de investimento `c_inv(P_max, E_max) = (a × P_max + b × E_max) × FRC(r, vida_útil)` como variáveis contínuas de primeiro estágio, sujeitas a restrições de segundo estágio em todos os cenários simultaneamente.

## Extensões secundárias (se o cronograma permitir)

As extensões abaixo são interessantes mas adicionam complexidade fora do core metodológico. Registradas aqui como referência para eventual incorporação futura.

- **Tendência de canibalização do spread**: verificar se o spread intradiário do PLD cai ao longo do período amostral (jul/2023–mar/2026) com a expansão solar. Regressão simples com dados existentes.
- **Degradação calendária com temperatura**: modelar perda de eficiência e vida útil por temperatura do semiárido. Requer dados de temperatura (INMET ou NASA POWER).
- **Stress testing**: decompor os 5% piores e melhores dias para entender drivers de valor extremo. Análise sobre dados existentes da Sprint 2.
- **Revenue stacking (LRCAP)**: receita fixa de capacidade via leilão (Portaria MME 878/2025). Cenário adicional na análise financeira.
- **Cenário de contratação realista**: modelar exposição parcial ao spot (autoproducão + PPA).
- **Cenários tributários**: VPL sob diferentes regimes (REIDI, pós-2030, IBS/CBS).
