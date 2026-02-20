# 🌎 Climate Analysis & Machine Learning: Brazil (INMET)

Análise climática abrangente e modelagem preditiva utilizando dados meteorológicos históricos do **INMET** (Instituto Nacional de Meteorologia). Este projeto combina Engenharia de Dados, Estatística e Machine Learning para entender as mudanças climáticas no Brasil.

---

## 📌 Objetivos do Projeto

Este projeto foi desenvolvido para:
- **Analisar a evolução térmica**: Mapear o aquecimento das regiões brasileiras ao longo das décadas.
- **Engenharia de Features**: Implementar *Time-Lags* e *Rolling Statistics* para séries temporais.
- **Detecção de Anomalias**: Filtrar ruídos e falhas de sensores usando **Z-Score** e **IQR**.
- **Modelagem Preditiva**: Treinar um regressor para estimar temperaturas futuras.
- **Clusterização**: Agrupar estados por perfis climáticos (K-Means).
- **Visualização Avançada**: Dashboards interativos e mapas coropléticos com GeoJSON.

---

## 📊 Dataset

- **Fonte**: INMET (via KaggleHub)
- **Abrangência**: Cobertura nacional (todas as estações automáticas).
- **Variáveis Principais**:
  - Temperatura (Média, Máxima, Mínima)
  - Precipitação (Chuva Acumulada)
  - Umidade e Velocidade do Vento
  - Metadados das Estações (Latitude, Longitude, Estado)

---

## 🧠 Metodologia e Pipeline

1. **ETL & Data Cleaning**: 
   - Merge automático de arquivos anuais e metadados de estações.
   - Remoção de outliers via **Z-Score** ($|Z| < 3$).
   - Normalização Min-Max para criação de índices compostos.
2. **Feature Engineering**: 
   - Criação de variáveis de atraso (*Lags*) de 1 e 7 dias.
   - Cálculo de média móvel semanal para suavização de ruído.
3. **Análise Estatística**: 
   - Decomposição Sazonal (Trend, Seasonal, Residue) via `statsmodels`. 
   
   - Teste de regressão linear para taxa de aquecimento (°C/ano).
4. **Machine Learning**: 
   - **K-Means Clustering**: Agrupamento vetorial (Temp vs Umidade). 
   
   - **Random Forest Regressor**: Modelo de predição de curto prazo com análise de importância de atributos (*Feature Importance*).

---

## 🔥 Principais Insights

| Insight | Descrição Técnica |
| :--- | :--- |
| **Tendência de Aquecimento** | Inclinação positiva estatisticamente relevante na temperatura média anual ($R^2$ calculado). |
| **Independência do Vento** | A correlação de Pearson confirmou que a velocidade do vento atua de forma independente da temperatura na escala macro. |
| **Clusterização** | O modelo K-Means identificou 4 perfis climáticos distintos no território nacional. |
| **Memória Temporal** | Lags de $T-1$ e $T-7$ foram os preditores mais influentes na predição de temperatura. |

---

## 🗺️ Insights Visuais

### Distribuição Térmica com Jitter (Boxplot)
Visualização da densidade e quartis por estado, evidenciando a variância regional.

### Mapa Coroplético – Índice Climático por Estado
Distribuição espacial utilizando GeoJSON para mapeamento de siglas brasileiras (IBGE).

### Decomposição de Série Temporal
Isolamento da tendência real de aquecimento após remoção da sazonalidade cíclica.

---

## 📈 Tecnologias Utilizadas

- **Linguagem**: Python 3.10+
- **Data Prep**: `Pandas`, `NumPy`
- **ML/Stats**: `Scikit-Learn`, `SciPy`, `StatsModels`
- **Visualização**: `Plotly`, `Seaborn`, `Matplotlib`
- **Data Sourcing**: `KaggleHub`

---

## ⚙️ Como Executar

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/seu-usuario/analise-climatica-brazil.git