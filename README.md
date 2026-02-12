# Projeto Semantix EBAC Inadimplência por UF

## 1. Contexto

Este projeto analisa a inadimplência por Unidade Federativa com dados mensais do Banco Central do Brasil (SGS).

A base final usada no notebook contém:

1. `uf`: sigla da UF
2. `ano_mes`: período no formato YYYY MM
3. `inadimplencia`: percentual de inadimplência
4. `saldo`: saldo em R$ milhões

O objetivo é identificar padrões regionais de risco, mudanças ao longo do tempo e relações entre saldo e inadimplência.

## 2. Perguntas do estudo

1. Quais UFs têm inadimplência estruturalmente mais alta e mais baixa?
2. Saldo e inadimplência caminham juntos?
3. Quais UFs combinam alto saldo com alta inadimplência?
4. Quais UFs têm maior volatilidade de inadimplência?
5. Existem clusters de UFs com comportamento semelhante?
6. Houve mudança entre períodos econômicos fixos?
7. É possível explicar inadimplência por saldo, crescimento, tempo e defasagem?

## 3. Coleta e preparação dos dados

1. O próprio notebook `analise_inadimplencia_uf.ipynb` faz a coleta via API SGS do Banco Central.
2. O dataframe final (`df_final`) é montado e tratado no próprio notebook.
3. Foram feitas validações de qualidade:
1. nulos
2. duplicidade de chave `uf` e `ano_mes`
3. cobertura temporal

## 4. Métodos usados (explicação simples)

1. Estatística descritiva para resumir média e dispersão.
2. Correlação para medir se duas variáveis sobem ou caem juntas.
3. Testes estatísticos para comparar períodos.
4. PCA para reduzir várias variáveis em 2 eixos visuais.
5. Kmeans para agrupar UFs parecidas.
6. Regressão para estimar inadimplência com saldo e variáveis de tempo.

## 5. Respostas objetivas às perguntas

### 5.1 UFs com inadimplência estruturalmente mais alta e mais baixa

**Resposta curta**

As UFs com maiores médias de inadimplência são **PE, MA, BA, AM e RJ**. As menores médias aparecem em **MT, MS, PR, SC e RS**.

**Implicação prática**

A régua de risco pode ser diferenciada por UF, com monitoramento reforçado nas UFs de maior média histórica.

### 5.2 Saldo e inadimplência caminham juntos

**Resposta curta**

Na visão agregada, a relação é negativa moderada.

**Evidência**

Correlação global de Pearson: **-0.2686**. Correlação global de Spearman: **-0.5120**.

**Implicação prática**

Crescimento de saldo, isoladamente, não implica aumento de inadimplência.

### 5.3 UFs com alto saldo e alta inadimplência

**Resposta curta**

As UFs com maior exposição composta (saldo alto + inadimplência alta) são **SP, RJ, PE, BA e MA**.

**Implicação prática**

Essas UFs devem ter prioridade em políticas de mitigação de risco.

### 5.4 UFs com maior volatilidade de inadimplência

**Resposta curta**

As UFs com maior volatilidade (desvio padrão) são **MA, MT, PE, PI e CE**.

**Referência de estabilidade**

As mais estáveis nesse critério foram **SC, RS, ES, PR e MG**.

**Implicação prática**

UFs mais voláteis exigem limites mais conservadores e revisão mais frequente.

### 5.5 Clusters de comportamento semelhante

**Resposta curta**

Sim. O Kmeans gerou 4 clusters, com separação útil para análise exploratória (silhouette ≈ **0.3286**).

**Composição dos clusters**

1. Cluster 0: AL, AM, BA, CE, MA, PA, PB, PE, PI, RN, RR, SE
2. Cluster 1: DF, ES, MG, PR, RJ, RS, SC
3. Cluster 2: AC, AP, GO, MS, MT, RO, TO
4. Cluster 3: SP

**Implicação prática**

Permite criar estratégias por grupo de comportamento, e não apenas UF a UF.

### 5.6 Mudança entre períodos econômicos

**Resposta curta**

Sim. A inadimplência média caiu de forma relevante entre períodos.

**Médias por período**

1. 2004 a 2008: **5.8185**
2. 2009 a 2014: **5.0435**
3. 2015 a 2019: **3.7461**
4. 2020 em diante: **3.7253**

**Teste estatístico**

Kruskal Wallis com `p value` muito baixo, indicando diferença estatística entre períodos.

### 5.7 Poder explicativo da regressão

**Resposta curta**

Sim. O modelo apresentou alto poder explicativo no recorte avaliado.

**Métricas no teste temporal**

1. R²: **0.9616**
2. MAE: **0.1695**
3. RMSE: **0.2195**

**Implicação prática**

O modelo é útil para monitoramento e apoio à previsão de curto prazo.

## 6. Considerações finais com UFs explícitas

1. **PE, MA e BA** aparecem entre as maiores médias de inadimplência e pedem atenção contínua.
2. **SP e RJ** combinam forte exposição por saldo com inadimplência elevada, elevando risco agregado.
3. **SC, RS e PR** apresentaram comportamento mais estável e menor média relativa no período.
4. **MA, PI e CE** aparecem com maior oscilação, reforçando a necessidade de gestão dinâmica de risco.
5. **SP** formou um cluster isolado, sugerindo perfil estrutural distinto das demais UFs.

## 7. Limitações e próximos passos

1. O estudo usa duas variáveis principais; incluir desemprego, renda e juros pode melhorar explicação causal.
2. Clusters são exploratórios; vale testar outros algoritmos e diferentes números de grupos.
3. O modelo deve ser recalibrado periodicamente para acompanhar mudanças de regime.

## 8. Como reproduzir

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib scipy scikit-learn statsmodels requests jupyter
jupyter notebook analise_inadimplencia_uf.ipynb
```

Execute as células do notebook em ordem.
