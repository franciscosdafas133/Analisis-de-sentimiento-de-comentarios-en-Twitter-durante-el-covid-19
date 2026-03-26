# Análisis de Sentimiento en Twitter - Vacunas COVID-19

Usé NLP (BERT) para analizar miles de tweets entre 2020 y 2022 y ver qué opinaba la gente en el mundo sobre las vacunas.

- **Datos originales:** [Dataset de Kaggle](https://www.kaggle.com/datasets/kaushiksuresh147/covidvaccine-tweets/)
- **Mi perfil:** [franciscosdafas133](https://github.com/franciscosdafas133)

## Qué contiene el repo
1. `limpieza_de_datos.ipynb`: Preparación de los datos.
2. `analisis_sentimiento.ipynb`: Implementación del modelo BERT con PyTorch.
3. `insights_y_graficos.ipynb`: Análisis exploratorio y gráficas (Plotly/Matplotlib).
4. `sentiment_dashboard.py`: App en Streamlit con un mapa interactivo de los resultados.
5. `tweets_resumen_mensual.csv`: Dataset ya procesado para alimentar la app.

## Cómo correrlo local

Clona el repo e instala lo básico:
```bash
git clone [https://github.com/franciscosdafas133/Analisis-de-sentimiento-de-comentarios-en-Twitter-durante-el-covid-19.git](https://github.com/franciscosdafas133/Analisis-de-sentimiento-de-comentarios-en-Twitter-durante-el-covid-19.git)
cd Analisis-de-sentimiento-de-comentarios-en-Twitter-durante-el-covid-19
pip install -r requirements.txt
