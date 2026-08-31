# 🎯 Checkpoint — Previsão e Engenharia de Atributos

<p align="center">
  <img src="https://img.shields.io/badge/FIAP-2TSCPF-ec1c2e?style=for-the-badge" alt="FIAP"/>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/scikit--learn-Pipelines-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="sklearn"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/R²_médio-0.6892-2ea44f?style=flat-square" alt="R2 medio"/>
  <img src="https://img.shields.io/badge/R²_Cirque-0.7108-2ea44f?style=flat-square" alt="R2 Cirque"/>
  <img src="https://img.shields.io/badge/R²_Gado-0.6676-2ea44f?style=flat-square" alt="R2 Gado"/>
</p>

> Dois problemas de **regressão** independentes, resolvidos no mesmo notebook.
> Métrica de avaliação: **R² médio** = (R² Cirque + R² Gado) / 2.

---

## 📚 Índice

- [🗂️ Estrutura do repositório](#️-estrutura-do-repositório)
- [📊 Os dados](#-os-dados)
  - [🎪 `cirque_funcionarios.csv`](#-cirque_funcionarioscsv)
  - [🐄 `gado_racao.csv`](#-gado_racaocsv)
  - [🧹 Corrupção presente nos dois datasets](#-corrupção-presente-nos-dois-datasets)
- [📓 O notebook `checkpoint_regressao.ipynb`](#-o-notebook-checkpoint_regressaoipynb)
  - [🧭 Roteiro das seções](#-roteiro-das-seções)
  - [🔧 Decisões de tratamento](#-decisões-de-tratamento)
  - [🏗️ Engenharia de atributos](#️-engenharia-de-atributos)
  - [⏳ Validação temporal](#-validação-temporal)
  - [🏆 Modelos finais](#-modelos-finais)
- [▶️ Como executar](#️-como-executar)

---

## 🗂️ Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| 📓 `checkpoint_regressao.ipynb` | Notebook único com os dois problemas resolvidos do início ao fim |
| 🎪 `cirque_funcionarios.csv` | Dataset do problema 1 — 290 linhas, 16 colunas |
| 🐄 `gado_racao.csv` | Dataset do problema 2 — 342 linhas, 10 colunas |
| 📄 `enunciado_checkpoint_2TSCPF.pdf` | Enunciado oficial do checkpoint |

---

## 📊 Os dados

### 🎪 `cirque_funcionarios.csv`

**Alvo:** `funcionarios_necessarios` — quantos funcionários escalar para cada fim de semana de exibição do Cirque du Soleil.

Todas as features estão disponíveis **antes** do fim de semana (ingressos vendidos até quarta, previsão do tempo, promoções programadas), então **não há vazamento de dados**.

| Coluna | Tipo | Papel no modelo |
|---|---|---|
| `fim_de_semana` | data | → `ano`, `mes_sin`, `mes_cos` |
| `cidade` | categórica | one-hot (10 categorias) |
| `uf` | categórica | ❌ removida (redundante com `cidade`) |
| `sessoes_programadas` | numérica | usada |
| `capacidade_total` | numérica | usada — maior correlação com o alvo |
| `ingressos_vendidos_ate_quarta` | numérica | → `taxa_ocupacao`, `ingressos_por_sessao` |
| `preco_medio_ingresso` | numérica | usada |
| `investimento_marketing` | numérica | usada |
| `promocao` | categórica | one-hot (3 categorias) |
| `feriado`, `evento_concorrente` | binária | usadas (0/1) |
| `chuva_prevista_mm` | numérica | usada |
| `temperatura_prevista_c` | numérica | usada |
| `eventos_vip` | numérica | usada |
| `atendimentos_acessibilidade_estimados` | numérica | usada (estimativa a priori) |
| `funcionarios_necessarios` | numérica | 🎯 **alvo** |

### 🐄 `gado_racao.csv`

**Alvo:** `racao_comprada_kg` — quantos quilos de ração a fazenda compra por semana.

Features de planejamento conhecidas no início da semana (rebanho, clima, preço da ração). Sem colunas categóricas nem IDs.

| Coluna | Tipo | Papel no modelo |
|---|---|---|
| `inicio_semana` | data | → `ano`, `mes_sin`, `mes_cos` |
| `numero_cabecas` | numérica | → `densidade_cabecas`, `biomassa_total` |
| `peso_medio_kg` | numérica | → `biomassa_total` |
| `area_pastagem_ha` | numérica | → `densidade_cabecas` |
| `chuva_semana_mm` | numérica | maior correlação (negativa) com o alvo |
| `temperatura_media_c` | numérica | usada |
| `dias_confinamento_parcial` | numérica | usada (sem inconsistências) |
| `ocorrencias_sanitarias` | numérica | usada (sem inconsistências) |
| `preco_racao_kg` | numérica | usada |
| `racao_comprada_kg` | numérica | 🎯 **alvo** |

### 🧹 Corrupção presente nos dois datasets

Ambos os CSVs vêm com ruído proposital que precisa ser tratado antes de qualquer modelagem:

- 📅 **Datas inválidas** — `31/02/2023`, `sem_data`, `2023-13-40`, `data_desconhecida` (2 casos em cada dataset)
- ➖ **Valores negativos** em colunas fisicamente não-negativas (ingressos, preços, pesos, chuva, área)
- 🌡️ **Temperaturas impossíveis** — mínimo de −48 °C e máximo de 91 °C no Cirque
- 🔢 **Outliers de digitação no alvo** — funcionários de 728/800/860 (normal ~260); ração de 56–64 mil kg (normal ~19 mil)
- 🕳️ **Linhas sem o alvo** — removidas (imputar o alvo introduziria viés)
- 📉 **Correlações artificialmente baixas** nos dados brutos — só voltam ao normal depois da limpeza

---

## 📓 O notebook `checkpoint_regressao.ipynb`

**Princípio:** testar poucos modelos, comparar de forma objetiva e só adicionar complexidade quando ela melhora o R² de validação. Cada decisão de limpeza ou imputação é explicada no momento em que é tomada, deixando o notebook verificável do início ao fim.

### 🧭 Roteiro das seções

```
📦 Setup           Seções 1–3    Imports, carregamento dos dois CSVs
🎪 PROBLEMA 1      Seções 4–14   Cirque du Soleil
   ├─ EDA rápida               estrutura, qualidade, correlação com o alvo
   ├─ Tratamento               5 regras de limpeza (ver abaixo)
   ├─ Split temporal 80/20     primeiros 80% das datas = treino
   ├─ Baseline                 DummyRegressor (R² CV ≈ −0.04)
   ├─ 5 modelos                Linear, RF, ExtraTrees, HistGB, Dummy
   ├─ Feature engineering      ano, sazonalidade cíclica, taxa de ocupação
   ├─ Tuning                   GridSearchCV de alpha (Ridge / Lasso)
   └─ Avaliação + importância  coeficientes padronizados + permutation
🐄 PROBLEMA 2      Seções 15–25  Alimentação do gado
   └─ mesma estrutura + janelas temporais (lag, média móvel) e TimeSeriesSplit
🏁 Comparação final              tabela dos dois modelos + R² médio
```

### 🔧 Decisões de tratamento

Aplicadas identicamente aos dois datasets, cada uma com a evidência que a justifica:

| # | Regra | Ação |
|---|---|---|
| 1️⃣ | Datas inválidas | remove a linha (2 casos, sem recuperação confiável) |
| 2️⃣ | Negativos em colunas não-negativas | → `NaN` → imputação pela **mediana do treino** |
| 3️⃣ | Temperatura fora da faixa física | → `NaN` → imputação |
| 4️⃣ | Linha sem o alvo | remove a linha |
| 5️⃣ | Outlier extremo do alvo | detectado por razão (`alvo / capacidade` ou `alvo / nº cabeças`); remove 3 (Cirque) / 4 (Gado) linhas |

> ⚠️ A imputação é **ajustada apenas dentro do treino**, via `Pipeline` + `ColumnTransformer`, para não vazar informação do teste.

**Resultado da limpeza:** Cirque `290 → 280` linhas · Gado `342 → 332` linhas.

### 🏗️ Engenharia de atributos

| Feature | Fórmula | Por quê |
|---|---|---|
| `ano` | `data.year` | tendência de crescimento ao longo dos anos (modelo linear extrapola) |
| `mes_sin` / `mes_cos` | codificação cíclica do mês | sazonalidade sem quebrar a vizinhança dez↔jan |
| `taxa_ocupacao` 🎪 | ingressos até quarta / capacidade | quanto do evento já está vendido |
| `ingressos_por_sessao` 🎪 | ingressos até quarta / sessões | normaliza a demanda pelo nº de sessões |
| `densidade_cabecas` 🐄 | nº cabeças / área de pastagem | menos pasto por animal → mais ração |
| `biomassa_total` 🐄 | nº cabeças × peso médio | proxy da demanda alimentar agregada |
| `chuva_acumulada_4sem` 🐄 | soma de chuva das 4 semanas anteriores | pasto depende da chuva recente acumulada |
| `racao_comprada_kg_lag1` 🐄 | compra da semana anterior (`shift(1)`) | ancora o nível de uma série que muda devagar |

Ganhos de R² de validação com feature engineering:
- 🎪 Cirque: `LinearRegression` **0.55 → 0.67**
- 🐄 Gado: `LinearRegression` **0.44 → 0.58** (sazonais) → **0.67** de teste com `lag1`

### ⏳ Validação temporal

Os dados têm estrutura temporal real e o uso em produção seria prever períodos **futuros**. Por isso:

- 🔀 Split **temporal 80/20** (não `train_test_split` aleatório)
- 📏 `KFold(shuffle=True)` para features estáticas
- 🕰️ `TimeSeriesSplit` assim que entram features de janela (`lag1`, média móvel) — nenhum fold de treino enxerga semanas futuras
- 🌳 As **árvores memorizam o treino** (R² ≈ 1.0) mas não extrapolam a tendência de `ano` → perdem para o modelo linear na validação temporal

### 🏆 Modelos finais

| Problema | Modelo final | R² Treino | R² Teste |
|---|---|:---:|:---:|
| 🎪 Cirque du Soleil | `Ridge` (Linear + L2, α=1) | 0.7549 | **0.7108** |
| 🐄 Gado — Ração | `LinearRegression` | 0.7939 | **0.6676** |
| | **R² médio** | | **🎯 0.6892** |

**Variáveis mais importantes**
- 🎪 `capacidade_total`, `taxa_ocupacao`, `ano` — eventos maiores e com venda antecipada forte exigem mais gente
- 🐄 `racao_comprada_kg_lag1`, `chuva_semana_mm`, `mes_sin` — a compra anterior ancora a série; menos chuva → menos pasto → mais ração

---

## ▶️ Como executar

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

```bash
jupyter notebook checkpoint_regressao.ipynb
```

Rode as células na ordem (`Run All`). `RANDOM_STATE = 42` garante reprodutibilidade. Os dois problemas são independentes — não há estado compartilhado além dos imports.

<p align="center"><sub>Disciplina 2TSCPF · FIAP · avaliação por R² médio</sub></p>
