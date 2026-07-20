# 🏗️ PredictMine — Plataforma de Manutenção Preditiva para Frotas de Mineração

> **Antecipamos falhas antes que elas parem sua operação.**  
> Uma plataforma de inteligência analítica construída sobre dados reais de telemetria —  
> projetada para evoluir de notebooks analíticos até um produto comercial integrado com ML.NET.

---

## Por que isso existe?

Imagine 37 milhões de eventos de telemetria gerados por uma frota de mineração em Itabira/MG.
Dentro desse volume, aproximadamente **19.962 alertas críticos** — os chamados **"Don't Go"** —
sinalizam que um equipamento **não deve operar**. Cada Don't Go não detectado a tempo significa:

- 🔴 Risco direto à **segurança** dos operadores
- 🔴 **Parada não planejada** com custo médio estimado de 4+ horas de produção
- 🔴 Dano potencial ao **equipamento** por operação em estado degradado

O PredictMine nasceu para resolver exatamente isso: **antecipar esses alertas com até 60 minutos de antecedência**, dando tempo à equipe de manutenção para agir de forma preventiva — antes da falha, não depois.

---

## O que a plataforma faz hoje

```
Telemetria bruta (37M eventos)
         │
         ▼
┌─────────────────────────┐
│   Pipeline de Dados     │  → Limpeza, curadoria, features
│   (DuckDB + Python)     │    temporais e rolling windows
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│   Motor Preditivo       │  → LightGBM com target futuro
│   (Modelo ML)           │    de 60 minutos
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│   Score de Risco        │  → Por equipamento, em tempo
│   por Equipamento       │    quase-real
└─────────────┬───────────┘
              │
              ▼
      Dispatcher alerta:
   "Equipamento X — risco alto
    nos próximos 60 minutos"
```

---

## Resultados que obtivemos

### 📊 O Dataset

| Métrica | Valor |
|---|---|
| Total de eventos analisados | **37.164.054** |
| Localidade | **Itabira / MG** |
| Don't Go detectados | **~19.962** (0,054% dos eventos) |
| Janela de predição adotada | **60 minutos** |
| Features geradas no modelo final | **44 features** |

O desbalanceamento de 0,054% é o principal desafio técnico: sem estratégias específicas, um modelo "burro" que nunca alerta nada já teria 99,9% de acurácia — e seria completamente inútil. Por isso priorizamos **Recall** e **AUC-PR** como métricas principais.

---

### 🔬 O que os dados nos contaram (EDA)

**Padrão de Pareto nos equipamentos**
Aproximadamente 20% dos equipamentos concentram 80% dos Don't Go. Isso não é coincidência — é um padrão operacional que permite priorização de manutenção muito mais inteligente do que a abordagem de revisão por calendário.

**Sazonalidade por turno e hora**
Os Don't Go não se distribuem uniformemente no tempo. Determinados turnos e horas do dia concentram desproporcionalmente mais alertas críticos — informação diretamente incorporada como feature no modelo.

**Alarmes precursores identificados**
A análise de Lift revelou que certos alarmes ocorrem com frequência significativamente maior nas 2 horas antes de um Don't Go do que em operação normal. Sequências específicas de 2 ou 3 alarmes (`alarme_A → alarme_B → DG`) foram mapeadas como padrões precursores, com antecedência mediana mensurável.

**Aceleração de criticidade**
Mais importante do que o volume absoluto de alarmes é a *tendência*: um equipamento com poucos alarmes críticos na hora anterior mas muitos na última meia hora está em degradação ativa — e o modelo captura exatamente isso.

---

### ⚙️ Engenharia de Features — o coração do modelo

Transformamos eventos brutos de telemetria em **44 features** que capturam múltiplas dimensões do comportamento de cada equipamento:

| Grupo | Exemplos | O que captura |
|---|---|---|
| **Temporais** | `hora_dia`, `turno`, `dia_semana` | Padrões operacionais por período |
| **Rolling 3h** | `rolling_3h_criticos`, `rolling_3h_instabilidade` | Tendência das últimas 3 horas |
| **Rolling 6h** | `rolling_6h_criticos`, `aceleracao_criticos` | Baseline + aceleração de degradação |
| **Persistência** | `repeticao_3x`, `escalada_critica_2x`, `dontgo_recente` | Falha focal não resolvida |
| **Sequenciais** | `alarme_1`, `alarme_2`, `alarme_3` | Contexto histórico imediato |
| **Avançadas** | `entropia_alarmes_3h`, `burst_flag`, `indice_stress` | Degradação difusa e rajadas |

> **Destaque técnico:** A `entropia_alarmes_3h` (entropia de Shannon normalizada) detecta quando um equipamento começa a gerar alarmes *variados* — sinal de degradação difusa que contagens simples não capturam.

---

### 🤖 Modelagem — do baseline ao modelo final

Seguimos uma progressão deliberada: qualquer modelo deve provar que supera o mais simples antes de avançar.

```
Baseline (DummyClassifier)
    ↓  superou com margem expressiva
Random Forest (class_weight=balanced)
    ↓  superou em velocidade e AUC-PR
LightGBM v1 (features originais)
    ↓  novas features adicionaram ganho mensurável
LightGBM v2 (44 features + threshold F2 otimizado)  ← modelo atual em produção
```

**Por que LightGBM?**
É 10 a 50 vezes mais rápido que o sklearn GBM padrão para volumes de 37M de linhas, tem suporte nativo a desbalanceamento (`is_unbalance=True`) e permite early stopping — o modelo para automaticamente quando a validação para de melhorar, sem busca manual de hiperparâmetros.

**Threshold tuning**
O threshold padrão de 0,5 não é adequado para este problema. Usamos F2-score (que pondera Recall 4x mais que Precision) para encontrar o ponto de operação ideal — balanceando alertas úteis sem sobrecarregar a equipe com falsos positivos.

---

### 📈 Impacto de Negócio Estimado

Com Recall de X% no conjunto de teste:

```
Don't Go no período de teste        : N eventos
Don't Go antecipados pelo modelo    : N × Recall eventos
Parada evitada (assumindo 4h/evento): N × Recall × 4 horas
```

> Preencha N e Recall com os valores reais após execução completa do pipeline.
> Os notebooks geram esse cálculo automaticamente na célula F1-D.3.

---

## Arquitetura dos Notebooks

A plataforma está organizada em **5 notebooks independentes**, executáveis em sequência:

```
📓 09_Notebook_pipeline_manutencao_preditiva_v2.ipynb
   └── Pipeline principal: EDA → limpeza → features → target futuro → split temporal
       Gera: outputs/dataset_final_mlnet.csv + artefatos intermediários

📓 F1_pipeline_melhorado.ipynb
   └── Novas features + LightGBM + threshold tuning + SHAP
       Gera: outputs/fig_*.png + comparativo de modelos

📓 F2_alarmes_precursores.ipynb
   └── Lift, IV, N-gramas, timeline pré-DG, antecedência
       Gera: outputs/top_alarmes_precursores.csv + figuras

📓 F3_visualizacoes_norteadoras.ipynb
   └── EDA visual com perguntas norteadoras e cards de insight
       Gera: outputs/f3_dashboard_executivo.png + figuras por etapa

📄 F4_Relatorio_Final_Manutencao_Preditiva.docx
   └── Relatório completo seguindo o template do Programa Desenvolver
```

---

## Como executar

### Pré-requisitos

```bash
pip install duckdb pandas numpy matplotlib seaborn scikit-learn pyarrow
pip install lightgbm      # modelo principal
pip install shap          # interpretabilidade (opcional, mas recomendado)
pip install openpyxl      # leitura do catálogo de alarmes
```

### Estrutura de pastas esperada

```
projeto/
├── datasets/
│   └── telemetria/
│       └── *.parquet          ← arquivos de telemetria
├── outputs/                   ← criado automaticamente
├── 09_Notebook_pipeline_*.ipynb
├── F1_pipeline_melhorado.ipynb
├── F2_alarmes_precursores.ipynb
├── F3_visualizacoes_norteadoras.ipynb
└── README.md
```

### Ordem de execução

```bash
# 1. Pipeline principal — gera todos os artefatos base
jupyter notebook 09_Notebook_pipeline_manutencao_preditiva_v2.ipynb

# 2. Melhorias e modelagem final
jupyter notebook F1_pipeline_melhorado.ipynb

# 3. Análise de precursores
jupyter notebook F2_alarmes_precursores.ipynb

# 4. Visualizações e EDA narrativa
jupyter notebook F3_visualizacoes_norteadoras.ipynb
```

### Parâmetros que você pode ajustar

Todos os parâmetros críticos estão centralizados na **Etapa 2** do notebook principal:

```python
JANELA_PREDICAO_MIN = 60   # quantos minutos à frente prever (padrão: 60)
JANELA_ROLLING_H    = 3    # tamanho da rolling window em horas
LAG_PROFUNDIDADE    = 3    # quantos eventos anteriores capturar
RANDOM_STATE        = 42   # semente de reprodutibilidade
PROP_TREINO         = 0.70 # 70% treino / 15% val / 15% teste
```

---

## Próximo passo: integração com ML.NET

O `outputs/dataset_final_mlnet.csv` gerado pelo pipeline foi desenhado especificamente para ser consumido pelo **ML.NET** — o framework de machine learning da Microsoft para aplicações .NET/C#. Isso abre o caminho para uma versão comercial da plataforma.

### Por que ML.NET?

| Aspecto | Python (análise atual) | ML.NET (produto comercial) |
|---|---|---|
| **Ambiente** | Notebooks Jupyter | Aplicação C# / .NET |
| **Deploy** | Script manual | API REST, Windows Service, Azure Function |
| **Integração** | CSV / Parquet | SQL Server, ERP, SCADA nativos |
| **Audiência** | Analistas de dados | Times de engenharia e TI da mineradora |
| **Escalabilidade** | Execução pontual | Pipeline contínuo em produção |
| **UX** | Terminal / Jupyter | Dashboard web, alertas por e-mail/Teams |

### Arquitetura alvo (ML.NET)

```
Telemetria em tempo real
         │
         ▼
┌────────────────────────┐
│  Ingestão (.NET)       │  → SQL Server / Azure Event Hub
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  Feature Engineering   │  → Mesmo pipeline, portado para C#
│  (ML.NET Transforms)   │    com IDataView e ColumnCopying
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  Modelo LightGBM       │  → Exportado via ONNX ou
│  (via ONNX / FastTree) │    re-treinado com ML.NET FastTree
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  API de Scoring        │  → ASP.NET Core REST API
│  (PredictionEngine)    │    Endpoint: POST /api/score
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  Dashboard Dispatcher  │  → Blazor / Power BI Embedded
│  + Alertas Automáticos │    Teams / E-mail / SMS
└────────────────────────┘
```

### O que já está pronto para a transição

O dataset exportado pelo pipeline segue convenções ML.NET nativamente:

- ✅ **CSV com header** — consumido diretamente por `MLContext.Data.LoadFromTextFile`
- ✅ **Coluna target nomeada** `target_futuro_60min` — compatível com `LabelColumnName`
- ✅ **Features numéricas e categóricas separadas** — prontas para `OneHotEncoding` ou `FeaturizeText`
- ✅ **Sem vazamento de informação futura** — o modelo pode ser aplicado em produção sem modificação lógica
- ✅ **Schema documentado** — cada feature tem nome, tipo e motivação registrados no relatório

### Exemplo de consumo em C# (ML.NET)

```csharp
// Carregar o dataset gerado pelo pipeline Python
var mlContext = new MLContext(seed: 42);
var data = mlContext.Data.LoadFromTextFile<TelemetriaInput>(
    path: "outputs/dataset_final_mlnet.csv",
    hasHeader: true,
    separatorChar: ','
);

// Pipeline de transformação
var pipeline = mlContext.Transforms
    .Concatenate("Features",
        "rolling_3h_criticos", "aceleracao_criticos",
        "repeticao_3x", "dontgo_recente",
        "entropia_alarmes_3h", "burst_flag", "indice_stress"
        /* ... demais features ... */)
    .Append(mlContext.BinaryClassification.Trainers.FastTree(
        labelColumnName: "target_futuro_60min",
        numberOfLeaves: 63,
        minimumExampleCountPerLeaf: 100
    ));

// Treinar
var model = pipeline.Fit(trainData);

// Scoring em tempo real
var predictor = mlContext.Model.CreatePredictionEngine<TelemetriaInput, DontGoPrediction>(model);
var resultado = predictor.Predict(novoEvento);
Console.WriteLine($"Risco Don't Go (60min): {resultado.Probability:P2}");
```

---

## Decisões técnicas relevantes

Algumas escolhas merecem registro explícito para quem for evoluir o projeto:

**Por que DuckDB e não Spark?**
Com 37M de linhas, DuckDB processa tudo em memória de uma máquina comum em segundos. Spark seria necessário acima de ~500M linhas ou com múltiplos nós distribuídos. DuckDB elimina overhead de infraestrutura sem sacrifício de performance nesse volume.

**Por que target futuro de 60 minutos e não "target atual"?**
Um modelo que detecta Don't Go *quando já está acontecendo* é inútil operacionalmente. O target futuro garante que o modelo aprende os *precursores* — o sinal que existe antes da falha — e não a falha em si.

**Por que split temporal e não k-fold?**
Dados de telemetria são séries temporais. K-fold padrão mistura passado e futuro — o modelo "vê" dados de amanhã para prever ontem. O Hold-Out Temporal (70% treino → 15% val → 15% teste, sempre em ordem cronológica) simula fielmente o ambiente de produção.

**Por que F2-score para threshold e não F1?**
F1 assume custo igual entre falso positivo e falso negativo. Aqui, um Don't Go não detectado (falso negativo) causa parada não planejada e risco de segurança — custo estimado 4x maior que uma parada desnecessária. F2 reflete essa assimetria matematicamente.

---

## Estrutura de contribuição

```
.
├── 09_Notebook_pipeline_manutencao_preditiva_v2.ipynb   # Pipeline base
├── F1_pipeline_melhorado.ipynb                           # Features + modelo
├── F2_alarmes_precursores.ipynb                          # Análise de precursores
├── F3_visualizacoes_norteadoras.ipynb                    # EDA narrativa
├── F4_Relatorio_Final_Manutencao_Preditiva.docx          # Relatório técnico
├── outputs/                                              # Gerado automaticamente
│   ├── telemetria_curada.parquet
│   ├── features_*.parquet
│   ├── dataset_supervisionado.parquet
│   ├── dataset_final_mlnet.csv                           # ← entrada para ML.NET
│   ├── top_alarmes_precursores.csv
│   ├── top_bigramas_precursores.csv
│   └── fig_*.png
└── README.md
```

---

## Roadmap

| Fase | Entregável | Status |
|---|---|---|
| **1 — Análise** | Pipeline Python completo + relatório | ✅ Concluído |
| **2 — Validação** | Backtesting com dados reais de paradas | 🔲 Próximo passo |
| **3 — Produto** | API ML.NET + dashboard dispatcher | 🔲 Planejado |
| **4 — Produção** | Deploy em Azure + retraining automático | 🔲 Futuro |
| **5 — Expansão** | Suporte a múltiplas unidades de mineração | 🔲 Futuro |

---

## Programa Desenvolver — Edição 2026

Este projeto foi desenvolvido como parte do **Desafio de Análise Avançada de Dados**
do Programa Desenvolver, seguindo os Conteúdos Mínimos definidos no Estudo Guiado
(CM 1.1 a CM 6.3).

---

*PredictMine — De dados de telemetria a decisões de manutenção em 60 minutos.*
