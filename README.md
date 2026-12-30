# Determination-of-the-octane-number-of-gasoline
Developing a machine learning model for predicting the octane number of gasoline/Создание модели машинного обучения для прогнозирования октанового числа бензина

В данном проекте была смоделирована модель линейной регрессии для предсказания октановго числа бензина по его спектру. Данные, представляющие собой спектры бензинов с разными октановыми числами в среднем ИК диапазоне(1100-1550 нм), являются объединением датасета от CAMO Software и датасета импортированного из бибилиотеки pls в R. Они взяты из репозитория на github: https://github.com/gustavovelascoh/octane-NIR/tree/master .

В датасете от CAMO Software имеются аномальные данные: в 6 образцов бензина добавлен алкоголь. Информация об аномальных данных получена из репозитория: https://github.com/mlesnoff/JchemoData.jl .

Для лучшего обучения аномальные данные были удалены из датасета. Для уменьшения размерности признаков были использованы методы: PCA, PLS, итегрирование(метод Симпсона и трапеций).

<img width="1000" height="600" alt="Спектр бензина полный" src="https://github.com/user-attachments/assets/c3e7bab5-9f8b-465c-9701-cd3de0d3fc78" />

После обучения были получены следющие метрики:
__________________________________________
|__________________R2_____________________|
|Метод трапеций | Train: 0.93 | Test: 0.93|
__________________________________________
|Метод Симпсона | Train: 0.93 | Test: 0.93|
__________________________________________
|PCA            | Train: 0.95 | Test: 0.98|
__________________________________________
|PLS            | Train: 0.97 | Test: 0.98|
__________________________________________
|_________________MAE_____________________|
|Метод трапеций | Train: 0.40 | Test: 0.47|
__________________________________________
|Метод Симпсона | Train: 0.40 | Test: 0.47|
__________________________________________
|PCA            | Train: 0.34 | Test: 0.25|
__________________________________________
|PLS            | Train: 0.23 | Test: 0.24|
__________________________________________
|_________________MSE_____________________|
|Метод трапеций | Train: 0.24 | Test: 0.38|
__________________________________________
|Метод Симпсона | Train: 0.24 | Test: 0.38|
__________________________________________
|PCA            | Train: 0.17 | Test: 0.08|
__________________________________________
|PLS            | Train: 0.09 | Test: 0.11|
__________________________________________
|_________________RMSE____________________|
|Метод трапеций | Train: 0.49 | Test: 0.61|
__________________________________________
|Метод Симпсона | Train: 0.49 | Test: 0.62|
__________________________________________
|PCA            | Train: 0.41 | Test: 0.29|
__________________________________________
|PLS            | Train: 0.30 | Test: 0.33|
__________________________________________

In this project, a linear regression model was developed to predict the octane number of gasoline based on its spectrum. The data—consisting of gasoline spectra with varying octane numbers in the near-infrared (NIR) range (1100–1550 nm) combine a dataset from CAMO Software with a dataset imported from the pls library in R. These data were sourced from a GitHub repository: //github.com/gustavovelascoh/octane-NIR/tree/master .

The dataset from CAMO Software contains anomalous data: alcohol has been added to 6 of the gasoline samples. Information regarding these anomalies was obtained from the repository: https://github.com/mlesnoff/JchemoData.jl .

To improve model training, anomalous data were removed from the dataset.

To reduce the dimensionality of the features, the following methods were used: PCA, PLS, and integration (Simpson’s method and the trapezoidal method).

Metrics:

__________________________________________
|__________________R2_____________________|
|trapezoidal method|Train: 0.93|Test: 0.93|
__________________________________________
|Simpson’s method |Train: 0.93 |Test: 0.93|
__________________________________________
|PCA            | Train: 0.95 | Test: 0.98|
__________________________________________
|PLS            | Train: 0.97 | Test: 0.98|
__________________________________________
|_________________MAE_____________________|
|trapezoidal method|Train: 0.40|Test: 0.47|
__________________________________________
|Simpson’s method |Train: 0.40 |Test: 0.47|
__________________________________________
|PCA            | Train: 0.34 | Test: 0.25|
__________________________________________
|PLS            | Train: 0.23 | Test: 0.24|
__________________________________________
|_________________MSE_____________________|
|trapezoidal method|Train: 0.24|Test: 0.38|
__________________________________________
|Simpson’s method |Train: 0.24 |Test: 0.38|
__________________________________________
|PCA            | Train: 0.17 | Test: 0.08|
__________________________________________
|PLS            | Train: 0.09 | Test: 0.11|
__________________________________________
|_________________RMSE____________________|
|trapezoidal method|Train: 0.49|Test: 0.61|
__________________________________________
|Simpson’s method |Train: 0.49 |Test: 0.62|
__________________________________________
|PCA            | Train: 0.41 | Test: 0.29|
__________________________________________
|PLS            | Train: 0.30 | Test: 0.33|
__________________________________________
