# Predicción de Brotes de Dengue Grave en Loreto mediante Machine Learning

Este proyecto hace una comparación de modelos de **Machine Learning** para anticipar brotes semanales de dengue que generen casos con signos de alarma y casos graves en los distritos de Loreto, Perú. El objetivo es fortalecer la vigilancia epidemiológica y permitir una respuesta anticipada del sector salud ante el aumento de casos en temporadas de lluvia.

## 📋 Resumen
Se propone el uso de modelos predictivos que integran variables climáticas y epidemiológicas frente a la limitada eficacia de las estrategias tradicionales. Se evaluaron algoritmos como XGBoost, Random Forest y Regresión Logística.

## 🛠️ Metodología

### 1. Adquisición e Integración de Datos
El dataset (2021-2023) se construyó a partir de:
* **Datos Epidemiológicos:** Registros de vigilancia sanitaria de la Plataforma Nacional de Datos Abiertos del Perú.
* **Datos Meteorológicos:** Registros históricos de temperatura, humedad y precipitación del **SENAMHI**.

### 2. Preprocesamiento e Ingeniería de Características
* **Imputación:** Uso de la técnica **MICE** (Imputación Múltiple) para completar vacíos en las series climáticas.
* **Bio-Features diseñadas:**
    * **Lags:** Rezago de 4 semanas ($(t-4)$) para capturar la dinámica semanal del *Aedes aegypti*.
    * **Condición Incubadora:** Interacción bioclimática ($Variación térmica \times Precipitación acumulada (4 semanas)$) que favorece al mosquito.
    * **Ratio gravedad:** Indicador de si los casos leves estan escalando a greaves ($CasosLeves / CasosGraves$)

### 3. Validación: Walk-Forward
Se implementó una validación de tipo **Walk-Forward** (ventana expansiva) para evitar la fuga de datos (*data leakage*) y simular un escenario real de vigilancia operativa.

## 🚀 Benchmark Final de Modelos
Tras ejecutar el benchmark global sobre los datos de 2023, la **Regresión Logística (LR)** y el **Ensamble (LR+RF)** mostraron el mejor desempeño equilibrado.

| Modelo | AUC-ROC | AUC-PR | MCC | F2-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Regresión Logística (LR)** | 0.8492 | 0.2195 | 0.3308 | **0.4916** |
| **Ensamble (LR+RF)** | **0.8511** | 0.2075 | 0.3171 | 0.4815 |
| **Random Forest (RF)** | 0.8320 | 0.1897 | 0.3100 | 0.4717 |
| **XGBoost (XGB)** | 0.8208 | 0.1768 | 0.2884 | 0.4514 |

### Análisis de Resultados
* **Sensibilidad Operativa:** El modelo **Ensamble** alcanzó el mayor **Recall (0.8298)**, identificando 39 de los 47 brotes reales en el periodo de prueba.
* **Métrica de Negocio:** La **Regresión Logística** obtuvo el mejor **F2-Score (0.4916)** gracias a un umbral óptimo de 0.5710, ofreciendo la mejor relación entre detección y falsas alarmas.

## 📊 Importancia de Variables (Ranking Global)
El análisis de los modelos indica que la dinámica reciente de la enfermedad es el factor predictivo más potente:
1. **graves_tot2sem:** Total de casos graves en las últimas 2 semanas (Predictor dominante).
2. **leves_tot2sem:** Volumen de casos leves recientes (Inercia de contagio).
3. **Estacionalidad:** Las variables `semana_sin` y `semana_cos` confirman la fuerte dependencia con los ciclos climáticos anuales.
4. **Factores Bioclimáticos:** La variable `rango_termico` y la `precip_acum_4sem` aparecen como variables de soporte clave para el desarrollo del vector.

## 👥 Autores (Grupo 2)
* Reátegui D.
* Avila B.
* Chang R.
* Ramos W.

**Institución:** Pontificia Universidad Católica del Perú (PUCP) [cite: 2]  
**Curso:** Inteligencia Artificial (1INF24) 