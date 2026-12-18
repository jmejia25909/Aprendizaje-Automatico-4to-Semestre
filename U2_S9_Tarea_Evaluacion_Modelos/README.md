# U2_S9 Tarea: Evaluación y optimización de modelos de clasificación

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jmejia25909/Aprendizaje-Automatico-4to-Semestre/blob/main/U2_S9_Tarea_Evaluacion_Modelos/U2%20S9%20Tarea%20Evaluacion%20y%20Optimizacion%20Jhon%20Mejia.ipynb)

**Estudiante:** Jhon Franklin Mejía Castro

**Docente:** Ing. Darwin Rodríguez Merchán, MSc.

**Asignatura:** Aprendizaje Automático, Universidad de Guayaquil

Clasificación de tumores de mama (maligno o benigno) con regresión logística y el dataset `breast_cancer` de scikit-learn. La clase positiva es el tumor **maligno**.

## Contenido del notebook
1. Exploración de los datos
2. Modelo de regresión logística
3. Matriz de confusión
4. Precisión, Recall, F1-Score y AUC-ROC
5. Validación cruzada con k = 5 y k = 10
6. GridSearchCV y RandomizedSearchCV
7. Ajuste del umbral de decisión
8. Características con más peso
9. Resumen de resultados

## Resultados en prueba (143 casos, 53 malignos)

| Modelo | Precisión | Recall | F1-Score | AUC-ROC | Malignos no detectados |
|---|:---:|:---:|:---:|:---:|:---:|
| Base, umbral 0.50 | 0.980 | 0.925 | 0.951 | 0.996 | 4 |
| Optimizado, umbral 0.50 | 0.980 | 0.943 | 0.962 | 0.997 | 3 |
| **Optimizado, umbral 0.34** | **0.981** | **0.981** | **0.981** | **0.997** | **1** |

## Gráficos principales

### Curva ROC y curva Precisión-Recall
![Curva ROC y curva Precisión-Recall del modelo base](imagenes/curvas_roc_pr.png)

### Efecto del umbral
Al bajar el umbral sube el recall y normalmente baja la precisión.

![Precisión, recall y F1 según el umbral](imagenes/ajuste_umbral.png)

### Antes y después de ajustar el umbral
![Matrices de confusión con umbral 0.50 y 0.34](imagenes/matrices_umbral.png)

### Características que usa el modelo
![Coeficientes del modelo optimizado](imagenes/caracteristicas.png)

## Requisitos
Python 3 con numpy, pandas, matplotlib, scipy y scikit-learn. Se ejecutó con scikit-learn 1.6.1.
