# Klethos

Страница приложения «Klethos — мысль дня»: https://donorsapiens.github.io/klethos-app/

Обычные HTML и CSS, без сборки, скриптов и сторонних сервисов. Публикуется через GitHub Pages из ветки `main`.

- `index.html`, `style.css` — страница; цвета и шрифты те же, что в приложении.
- `en/` — то же по-английски, со своими картинками в `en/img/`.
- `privacy.html`, `terms.html` и такие же в `en/` — на них ведут ссылки из приложения и магазинов.
- `img/`, `en/img/` — экраны приложения (версия 0.8.0) и превью ссылок `og.jpg`. Их рисует само приложение: в репозитории klethos `flutter test --no-pub tool/store/screens_test.dart`, затем `python tool/store/finish.py <папка сайта>`.
- `fonts/` — Cormorant Garamond и Golos Text, лицензия OFL (тексты лицензий рядом).

Фото Лаокоона: [Wilfredo Rodríguez, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Laoco%C3%B6n_and_his_sons_group.jpg), CC0.
