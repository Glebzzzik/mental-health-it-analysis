# Разделение ноутбуков для построения графиков

В этой папке построение графиков вынесено в отдельные Jupyter Notebook-файлы. Каждый ноутбук устроен одинаково:

1. считывает входной CSV-файл;
2. выполняет необходимую подготовку данных для конкретного графика;
3. сохраняет изображение в папку `graphics/`.

## Данные

- `data/raw/survey.csv` — исходный набор данных;
- `data/processed/mental_health_clean.csv` — итоговый очищенный набор данных после предобработки.

## Ноутбуки визуализации

| Notebook | Входной файл | Выходной файл |
|---|---|---|
| `01_missing_values_raw.ipynb` | `data/raw/survey.csv` | `graphics/missing_values_raw.png` |
| `02_country_distribution_top15.ipynb` | `data/raw/survey.csv` | `graphics/country_distribution_top15.png` |
| `03_age_distribution_raw.ipynb` | `data/raw/survey.csv` | `graphics/age_distribution_raw.png` |
| `04_age_group_distribution.ipynb` | `data/raw/survey.csv` | `graphics/age_group_distribution.png` |
| `05_treatment_distribution.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/treatment_distribution.png` |
| `06_family_history_vs_treatment.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/family_history_treatment_stacked_percent.png` |
| `07_work_interfere_vs_treatment.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/work_interfere_treatment_stacked_percent.png` |
| `08_benefits_vs_treatment.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/benefits_treatment_stacked_percent.png` |
| `09_correlation_matrix.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/correlation_matrix.png` |
| `10_correlation_with_treatment.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/correlation_with_treatment.png` |
| `11_model_accuracy_comparison.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/model_accuracy_comparison.png` |
| `12_confusion_matrix.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/confusion_matrix.png` |
| `13_roc_curve.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/roc_curve.png` |
| `14_feature_importance_top10.ipynb` | `data/processed/mental_health_clean.csv` | `graphics/feature_importance_top10.png` |

## Рекомендуемый порядок запуска

Сначала нужно выполнить ноутбуки предобработки данных, чтобы получить `data/processed/mental_health_clean.csv`. После этого ноутбуки визуализации можно запускать независимо друг от друга.
