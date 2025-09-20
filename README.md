# Predicción de Riesgo Crediticio con Machine Learning

## Descripción
Proyecto académico desarrollado en el marco de **Ampliación de Inteligencia Artificial (curso 2024/2025)**.  
El objetivo es aplicar técnicas de **Machine Learning supervisado** para analizar y predecir el riesgo crediticio de clientes a partir de un dataset con información socioeconómica y financiera.

## Tecnologías utilizadas
- **Python 3.x**  
- **scikit-learn**  
- **NumPy**  
- **Pandas**  
- **Matplotlib / Seaborn**  

## Funcionalidades principales
- **Análisis exploratorio de datos (EDA)**: distribución de variables, limpieza y transformación de datos.  
- **Preprocesamiento**: codificación de variables categóricas, normalización y división en conjuntos de entrenamiento/prueba.  
- **Modelado con scikit-learn**: entrenamiento y evaluación de distintos modelos de clasificación.  
- **Evaluación de rendimiento**: uso de métricas como *accuracy*, *precision*, *recall* y *matriz de confusión*.  

## Resultados
Se entrenaron y evaluaron distintos modelos con **validación cruzada (CV)** y búsqueda de hiperparámetros.  
Los mejores resultados obtenidos fueron:  

- **Regresión Logística** → Precisión media en validación: ~0.72  
- **Árbol de Decisión** → Precisión media en validación: ~0.67  
- **Random Forest** → Precisión media en validación: ~0.75  
- **SVM** → Precisión media en validación: ~0.73  
- **KNN** → Precisión media en validación: ~0.69  

🔹 El modelo con mejor desempeño fue **Random Forest**, alcanzando la mayor precisión en validación y en test, mostrando un buen equilibrio entre sesgo y varianza.  

## Ejecución
El proyecto está desarrollado en un **Jupyter Notebook** (`ml_predicción_riesgo_crédito.ipynb`).  
Para ejecutarlo:  

```bash
pip install scikit-learn numpy pandas matplotlib seaborn
jupyter notebook "ml_predicción_riesgo_crédito.ipynb"
