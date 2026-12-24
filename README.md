# Разработка системы анализа медицинских изображений для эпидемиологического мониторинга COVID-19

В [ноутбуке](analysis.ipynb) анализируем метаданные 866 рентгеновских снимков грудной клетки. Изучаем распределение диагнозов, возраст и пол пациентов, проекции и число снимков по месяцам

- PySpark — обработка пропусков и унификация диагнозов
- Spark SQL — пять аналитических запросов
- Matplotlib и Seaborn — четыре графика

[Презентация с выводами](big-data-presentation.pdf)

## Данные

Данные из датасета [COVID-19](https://github.com/ieee8023/covid-chestxray-dataset/blob/master/metadata.csv)

## Запуск

Запустите ноутбук в [Google Colab](https://colab.research.google.com/) и загрузите [metadata.csv](metadata.csv) через Upload
