# Карта Сургута для туристов

Одностраничный сайт с интерактивной картой Сургута (ХМАО-Югра) для туристов: достопримечательности, музеи, парки и места размещения с фильтрацией по категориям.

## Стек

- **Vue 3** (Composition API) + **Vite 6**
- **Leaflet** + **OpenStreetMap** (без API-ключей)
- Чистый CSS, без UI-фреймворков

## Возможности

- 16 проверенных объектов в 4 категориях
- Фильтр-чипы по категориям с подсчётом объектов
- Список объектов в сайдбаре с группировкой
- Клик по объекту → плавный `flyTo` на карте, открывается карточка
- Кастомные маркеры-капельки разных цветов по категориям
- Адаптивная вёрстка: десктоп (сайдбар + карта) и мобильный (полноэкранная карта + bottom-sheet)

## Локальный запуск

Требуется **Node.js 20.19+** или **22.12+**.

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production-сборка в dist/
npm run preview  # проверить production-сборку
```

## Структура

```
src/
├── App.vue                    # оркестрация состояния
├── main.js
├── data/
│   └── pois.js                # POI и категории
├── components/
│   ├── MapView.vue            # Leaflet-карта, маркеры, flyTo
│   ├── CategoryFilter.vue     # переключатели категорий
│   ├── PoiList.vue            # список объектов
│   └── PoiDetail.vue          # карточка объекта
└── styles/
    └── main.css
```

## Развёртывание

Сайт автоматически собирается и публикуется на GitHub Pages через GitHub Actions при push в `main`. Workflow: [.github/workflows/deploy.yml](.github/workflows/deploy.yml).

## Источники данных

Координаты POI получены из [OpenStreetMap](https://www.openstreetmap.org/) через Nominatim и Overpass API. Тайлы карты — © OpenStreetMap contributors.

## Лицензия

MIT
