# Повторение: классический ML на таблице (цена и риск автомобиля)

| Что | Ссылка |
|---|---|
| Практика: EDA, разбиение, Pipeline, Dummy, линейные модели, дерево, лес, подбор параметров, тест, вывод (16 заданий) | [lesson.ipynb в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/11-tabular/lesson.ipynb) |

## Данные
`data/automobile.csv` — 205 автомобилей из справочника Ward's Automotive Yearbook 1985 года: 26 столбцов (числовые и текстовые признаки, есть пропуски). Две цели: `price` (регрессия) и `symboling` (оценка риска страховщиками; в уроке из неё делается класс «рискованная» / «спокойная»).

* Источник: [UCI Machine Learning Repository, Automobile](https://archive.ics.uci.edu/dataset/10/automobile), автор Jeffrey Schlimmer, DOI [10.24432/C5B01C](https://doi.org/10.24432/C5B01C).
* Лицензия: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), указана на странице набора данных.
* Файл взят без изменений (`data.csv` с UCI, пропуски записаны как `NaN`). Если файла нет рядом с ноутбуком, он скачивается из этого репозитория.
