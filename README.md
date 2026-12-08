# ML для группы 3П1

Материалы по Machine Learning: квиз для занятий и уроки. Каждый урок лежит в своей папке.

| Что | Ссылка |
|---|---|
| 🎯 Квиз для студентов | https://scr1ptg.github.io/ml_for_3p1/ |
| 🧑‍🏫 Экран преподавателя | https://scr1ptg.github.io/ml_for_3p1/quiz/host.html |

## Уроки
| Папка | Тема | Презентация | Практика в Colab |
|---|---|---|---|
| [`01-video`](01-video) | Видео и OpenCV: картинка → кадр → видео | [slides](https://scr1ptg.github.io/ml_for_3p1/01-video/slides.html) | [открыть в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/01-video/lesson.ipynb) |
| [`02-video-production`](02-video-production) | Что такое видео: кадры, FPS, сжатие, цвет + свой видео-продакшн | [slides](https://scr1ptg.github.io/ml_for_3p1/02-video-production/slides.html) | [открыть в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/02-video-production/lesson.ipynb) |
| [`03-faces`](03-faces) | Находим лица на видео: каскад Хаара, несколько лиц, видео из лиц | [slides](https://scr1ptg.github.io/ml_for_3p1/03-faces/slides.html) | [открыть в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/03-faces/lesson.ipynb) |
| [`04-colorize`](04-colorize) | Раскрашиваем чёрно-белое видео: Lab, автоэнкодер на PyTorch, аугментация | [slides](https://scr1ptg.github.io/ml_for_3p1/04-colorize/slides.html) | [открыть в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/04-colorize/lesson.ipynb) |
| [`05-control`](05-control) | Контрольная работа по работе с видео: камера, клавиши, каналы, поворот | — | [открыть в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/05-control/control.ipynb) |
| [`06-text`](06-text) | Текст: токены, one-hot, мешок слов, TF-IDF, word2vec; классификация твитов | [пара 1](https://scr1ptg.github.io/ml_for_3p1/06-text/slides.html) · [пара 2](https://scr1ptg.github.io/ml_for_3p1/06-text/slides2.html) | [открыть в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/06-text/lesson.ipynb) |
| [`07-segment`](07-segment) | Текст: сегментация, BIO, Conv1d, гиперпараметры, F1 | [слайды](https://scr1ptg.github.io/ml_for_3p1/07-segment/slides.html) · [Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/07-segment/lesson.ipynb) |
| [`08-text-exam`](08-text-exam) | Зачётная работа: BoW и Embedding на своём датасете | [Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/08-text-exam/exam.ipynb) |
| [`09-rnn`](09-rnn) | Текст: рекуррентные сети, RNN и LSTM на новостях | [слайды](https://scr1ptg.github.io/ml_for_3p1/09-rnn/slides.html) · [Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/09-rnn/lesson.ipynb) |
| [`10-textgen`](10-textgen) | Текст: генерация, Т9, температура, Seq2Seq-чат-бот | [слайды](https://scr1ptg.github.io/ml_for_3p1/10-textgen/slides.html) · [Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/10-textgen/lesson.ipynb) |
| [`review`](review) | Большое повторение: изображения, видео, текст. Расчёты, сборка кода, ползунки, секундомер | [открыть тест](https://scr1ptg.github.io/ml_for_3p1/review/review.html) | — |
| [`11-tabular`](11-tabular) | Повторение ML на таблице: EDA, Pipeline, линейные модели, дерево, лес, кросс-валидация; цена и риск автомобиля | — | [открыть в Colab](https://colab.research.google.com/github/Scr1ptG/ml_for_3p1/blob/main/11-tabular/lesson.ipynb) |

## Устройство репозитория
* `quiz/` — сайт квиза (общий для всех уроков). Формат вопросов — в [quiz/README.md](quiz/README.md).
* `shared/` — движок HTML-презентаций.
* `NN-тема/` — папка урока: `slides.html` (презентация), `lesson.ipynb` (практика), `quiz.json` (вопросы квиза).
* `index.html` в корне перенаправляет на квиз, чтобы студентам вводить короткий адрес.
