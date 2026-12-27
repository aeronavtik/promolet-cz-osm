# Promolet.cz OSM export (Czech Republic)

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://promolet.cz/prodejny/) сайта Promolet.cz: магазины чешских сетей
(список — `chains.json`), торговые центры и ориентиры (вокзалы, автовокзалы, рынки, радницы, больницы, почта, костёлы, музеи).

Раз в неделю, в субботу вечером (запасной запуск — во вторник), GitHub Actions скачивает выгрузку Чехии с [Geofabrik](https://download.geofabrik.de/europe/czech-republic.html),
отбирает нужные объекты утилитой [osmium](https://osmcode.org/osmium-tool/), обрезает по границе страны (14 краёв, admin_level=6),
`build.php` пишет файлы в формате ответа Overpass API (`food.json`, `other.json`, `places.json`, `meta.json`) и публикует их на GitHub Pages.
Магазинам без номера дома дописывается адрес здания.

Список сетей меняется в коде сайта: `app/Stores/Import/Seed.php` → `php docs/osm-export-cz/chains.php` → `chains.json` сюда.
В `meta.json` поле `missed` — самые частые бренды вне списка.

Данные © участники [OpenStreetMap](https://www.openstreetmap.org/copyright), лицензия ODbL.
