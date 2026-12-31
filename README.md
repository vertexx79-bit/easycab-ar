# EasyCab AR

Просмотр шкафа из EasyCab в дополненной реальности: модель встаёт на пол в масштабе 1:1.

Адрес: https://vertexx79-bit.github.io/easycab-ar/

Шкаф передаётся в ссылке (после `#`). Без параметров открывается пример.
Работает в Chrome на Android с поддержкой Google ARCore и в Safari на iPhone.

Страница собирается из `shkaf.html` скриптом `ar/build.js`, поэтому модель всегда совпадает с редактором.

## Проба без метки: `slam/`

https://vertexx79-bit.github.io/easycab-ar/slam/ — AR без сервисов Google и без листа-метки, на открытом визуальном SLAM
[AlvaAR](https://github.com/alanross/AlvaAR) (GPL-3.0, файлы `slam/alva_ar.js`, `imu.js`, `utils.js`, лицензия в `slam/ALVAAR_LICENSE.txt`).
Масштаб — по высоте планшета над полом, вертикаль — по акселерометру. Параметры: `?fov=68` (угол камеры по длинной стороне), `?glb=<ссылка>`, `?debug`.
