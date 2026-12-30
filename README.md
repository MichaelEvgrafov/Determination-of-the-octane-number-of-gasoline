# Determination-of-the-octane-number-of-gasoline
Developing a machine learning model for predicting the octane number of gasoline/Создание модели машинного обучения для прогнозирования октанового числа бензина

В данном проекте была смоделирована модель линейной регрессии для предсказания октановго числа бензина по его спектру. Данные, представляющие собой спектры бензинов с разными октановыми числами в среднем ИК диапазоне(1100-1550 нм), являются объединением датасета от CAMO Software и датасета импортированного из бибилиотеки pls в R. Они взяты из репозитория на github: https://github.com/gustavovelascoh/octane-NIR/tree/master .

В датасете от CAMO Software имеются аномальные данные: в 6 образцов бензина добавлен алкоголь. Информация об аномальных данных получена из репозитория: https://github.com/mlesnoff/JchemoData.jl .

Для лучшего обучения аномальные данные были удалены из датасета. Для уменьшения размерности признаков были использованы методы: PCA, PLS, итегрирование(метод Симпсона и трапеций).

<img width="1000" height="600" alt="Спектр бензина полный" src="https://github.com/user-attachments/assets/c3e7bab5-9f8b-465c-9701-cd3de0d3fc78" />

После обучения были получены следющие метрики:

### R²

| Метод | Train | Test |
| :--- | :---: | :---: |
| Метод трапеций | 0.93 | 0.93 |
| Метод Симпсона | 0.93 | 0.93 |
| PCA | 0.95 | 0.98 |
| PLS | 0.97 | 0.98 |

### MAE

| Метод | Train | Test |
| :--- | :---: | :---: |
| Метод трапеций | 0.40 | 0.47 |
| Метод Симпсона | 0.40 | 0.47 |
| PCA | 0.34 | 0.25 |
| PLS | 0.23 | 0.24 |

### MSE

| Метод | Train | Test |
| :--- | :---: | :---: |
| Метод трапеций | 0.24 | 0.38 |
| Метод Симпсона | 0.24 | 0.38 |
| PCA | 0.17 | 0.08 |
| PLS | 0.09 | 0.11 |

### RMSE

| Метод | Train | Test |
| :--- | :---: | :---: |
| Метод трапеций | 0.49 | 0.61 |
| Метод Симпсона | 0.49 | 0.62 |
| PCA | 0.41 | 0.29 |
| PLS | 0.30 | 0.33 |


In this project, a linear regression model was developed to predict the octane number of gasoline based on its spectrum. The data—consisting of gasoline spectra with varying octane numbers in the near-infrared (NIR) range (1100–1550 nm) combine a dataset from CAMO Software with a dataset imported from the pls library in R. These data were sourced from a GitHub repository: //github.com/gustavovelascoh/octane-NIR/tree/master .

The dataset from CAMO Software contains anomalous data: alcohol has been added to 6 of the gasoline samples. Information regarding these anomalies was obtained from the repository: https://github.com/mlesnoff/JchemoData.jl .

To improve model training, anomalous data were removed from the dataset.

To reduce the dimensionality of the features, the following methods were used: PCA, PLS, and integration (Simpson’s method and the trapezoidal method).

Metrics:

### R²

| Метод | Train | Test |
| :--- | :---: | :---: |
| Trapezoidal method | 0.93 | 0.93 |
| Simpson’s method | 0.93 | 0.93 |
| PCA | 0.95 | 0.98 |
| PLS | 0.97 | 0.98 |

### MAE

| Метод | Train | Test |
| :--- | :---: | :---: |
| Trapezoidal method | 0.40 | 0.47 |
| Simpson’s method | 0.40 | 0.47 |
| PCA | 0.34 | 0.25 |
| PLS | 0.23 | 0.24 |

### MSE

| Метод | Train | Test |
| :--- | :---: | :---: |
| Trapezoidal method | 0.24 | 0.38 |
| Simpson’s method | 0.24 | 0.38 |
| PCA | 0.17 | 0.08 |
| PLS | 0.09 | 0.11 |

### RMSE

| Метод | Train | Test |
| :--- | :---: | :---: |
| Trapezoidal method | 0.49 | 0.61 |
| Simpson’s method | 0.49 | 0.62 |
| PCA | 0.41 | 0.29 |
| PLS | 0.30 | 0.33 |
