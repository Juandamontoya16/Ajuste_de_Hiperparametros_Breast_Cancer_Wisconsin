# Ajuste de Hiperparámetros - Breast Cancer Wisconsin (Diagnostic)

## Autor: Juan David Montoya

## Descripción del proyecto
Este trabajo práctico consistió en implementar y comparar modelos de clasificación para predecir la malignidad de tumores de mama utilizando el dataset **Breast Cancer Wisconsin (Diagnostic) Dataset**. Se exploró el ajuste de hiperparámetros mediante búsqueda aleatoria (Random Search) y optimización Bayesiana (Optuna) sobre un modelo baseline de Random Forest, evaluando el desempeño mediante ROC AUC en entrenamiento y prueba.

## Dataset
El dataset contiene **569 observaciones** con **30 variables numéricas** que describen propiedades de los núcleos celulares extraídas de imágenes digitalizadas de aspiraciones con aguja fina. La variable objetivo es `diagnosis` (1 = maligno, 0 = benigno).  
Las variables miden aspectos como tamaño y forma del núcleo (radio, área, perímetro), textura, suavidad, compacidad, concavidad, simetría y dimensión fractal. Para cada característica se registran tres tipos de medidas: `mean`, `se` (error estándar) y `worst` (valor máximo).

## Pipeline de trabajo
1. **Carga y limpieza de datos:** Eliminación de la columna `id` y codificación de la variable `diagnosis`.  
2. **Partición del dataset:** Separación en conjuntos de entrenamiento (80%) y prueba (20%).  
3. **Modelo baseline:** Random Forest con hiperparámetros por defecto.  
4. **Ajuste de hiperparámetros:**  
   - Random Search: definición de un espacio de hiperparámetros y búsqueda aleatoria.  
   - Optuna: optimización Bayesiana usando ROC AUC como métrica objetivo.  
5. **Evaluación:** Comparación de los tres modelos en entrenamiento (CV) y prueba mediante ROC AUC.  

## Principales hallazgos
- **Modelo baseline:** ROC AUC ≈ 0.986 (entrenamiento CV) y 0.994 (prueba), mostrando ya un desempeño excelente.  
- **Random Search:** ROC AUC ≈ 0.990 (entrenamiento CV) y 0.9944 (prueba). Hiperparámetros óptimos: `n_estimators=500`, `max_depth=5`, `min_samples_split=2`, `min_samples_leaf=2`.  
- **Optuna:** ROC AUC ≈ 0.9908 (entrenamiento CV) y 0.9940 (prueba). Hiperparámetros óptimos: `n_estimators=487`, `max_depth=13`, `min_samples_split=4`, `min_samples_leaf=1`.  
- Todos los modelos generalizan muy bien y presentan mínima posibilidad de sobreajuste, confirmando que las variables del dataset son altamente discriminativas.  
- El ajuste de hiperparámetros ofrece mejoras pequeñas pero consistentes, optimizando la capacidad de clasificación de tumores malignos y benignos.

## Conclusión
Un Random Forest bien parametrizado es suficiente para lograr una clasificación casi perfecta en este dataset, y técnicas de ajuste de hiperparámetros como Random Search y Optuna permiten refinar ligeramente el desempeño del modelo. Este trabajo demuestra la importancia de las variables bien definidas y de la selección cuidadosa de hiperparámetros en problemas de clasificación médica.
