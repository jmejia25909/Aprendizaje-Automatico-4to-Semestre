# U2_S9 Tarea: Evaluación y optimización de modelos de clasificación

**Estudiante:** Jhon Franklin Mejía Castro
**Asignatura:** Aprendizaje Automático, Universidad de Guayaquil

Clasificación de tumores de mama (maligno o benigno) con regresión logística y el dataset `breast_cancer` de scikit-learn.

## Contenido del notebook
1. Exploración de los datos
2. Modelo de regresión logística
3. Matriz de confusión
4. Precisión, Recall, F1-Score y AUC-ROC
5. Validación cruzada con k = 5 y k = 10
6. GridSearchCV y RandomizedSearchCV
7. Ajuste del umbral de decisión
8. Resumen de resultados

## Resultados en prueba (143 casos, 53 malignos)

| Modelo | Precisión | Recall | F1-Score | AUC-ROC |
|---|---|---|---|---|
| Base, umbral 0.50 | 0.980 | 0.925 | 0.951 | 0.996 |
| Optimizado, umbral 0.50 | 0.980 | 0.943 | 0.962 | 0.997 |
| Optimizado, umbral 0.34 | 0.981 | 0.981 | 0.981 | 0.997 |

## Requisitos
Python 3 con numpy, pandas, matplotlib, scipy y scikit-learn. Se ejecutó con scikit-learn 1.6.1.
