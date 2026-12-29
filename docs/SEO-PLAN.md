# План SEO — Checkout Lab

Цель: чтобы по запросам «счётчик дартса», «калькулятор дартса», «таблица закрытий дартс», «darts scorer» сайт стабильно рос в Яндексе и Google.

## Выполнено

### 7 октября — 4 декабря 2026
- Картинка превью `og-image.jpg` (1200×630), `twitter:card = summary_large_image`, canonical и `hreflang` (RU / EN / x-default).
- 338 страниц закрытий: `/checkout/2.html` … `/checkout/170.html` и `/en/checkout/…` (маршрут, SVG-схема мишени, разбор по дротикам, советы при промахах, `FAQPage`, `BreadcrumbList`, `HowTo`).
- Подключена **Яндекс Метрика** (`113542707`) и автоуведомление **IndexNow** после пуша в `main`.
- Справочники: `darts-501`, `darts-301`, `double-out`, `darts-cricket`, `darts-training`, `darts-games`, `darts-tournament`, `darts-for-beginners`, `darts-rules`, `darts-board-size`, `darts-choose`, `darts-scoring`, `darts-average`, `darts-terms`, `llms.txt`.

### 29 декабря 2026 (`v3.7.1`)
- Починен единственный семантический `<h1>` на главной (`index.html` и `en/index.html`); слоган в `app.js` вынесен в `<div class="setup-headline">` без изменения дизайна.
- Убраны дублирующиеся мета-теги (`og:image`, `twitter:image`, `twitter:card`) и `BreadcrumbList` из `checkout-table.html` (RU/EN); дополнена нижняя перелинковка всеми справочными страницами.
- Разделён `robots.txt`: `Clean-param` вынесен в `User-agent: Yandex`, служебные файлы репозитория закрыты в `User-agent: *`.
- Добавлены `BreadcrumbList` на `darts-terms.html` (RU/EN), `<link rel="preload">` шрифтов на всех справочных и checkout-страницах, выровнена длина `<title>` (≤65 симв.) и разделитель `| Checkout Lab`.
- Добавлена пропущенная секция подсчёта очков в `en/darts-rules.html`.
- Добавлена новая страница **«Как выбрать мишень для дартса»** (`darts-board-choose.html` и `en/darts-board-choose.html`).
- В `WebApplication` JSON-LD добавлены `sameAs` и `codeRepository` на GitHub; удалён устаревший `SEO-UPDATE.txt`.
- Пересобран `sitemap.xml` (**374 URL**); обновлены `llms.txt`, `sw.js` (`v3.7.1`, добавлены QR-коды и новая страница) и `tests/static-site.test.mjs`.

## Проверить владельцу сайта (нужен доступ к аккаунтам)
1. **Яндекс Вебмастер** (https://webmaster.yandex.ru, сайт подтверждён `yandex_d5470291c7978f06.html`):
   - Проверить актуальность `https://checkoutlab.ru/sitemap.xml` (374 URL) и отправить на переобход `index.html`, `checkout-table.html` и `darts-board-choose.html`.
   - Проверить регион («Россия») и ошибки индексирования.
2. **Google Search Console** (https://search.google.com/search-console):
   - Убедиться, что `checkoutlab.ru` подтверждён, `sitemap.xml` принят и нет ошибок Core Web Vitals.
3. **Яндекс Метрика** (`113542707`):
   - Срез на `28 дек 2026`: сильное вовлечение (6 м 8 с, отказы 11,76%), но низкий объём (17 визитов/день) — приоритет сейчас на росте трафика.

## Следующие шаги по росту (РФ)
- Посевы в дартс-сообществах и чатах VK / Telegram, клубах и любительских лигах.
- Коммерческие обзоры и партнёрские ссылки (Яндекс Маркет / Ozon) на `darts-choose.html` и `darts-board-choose.html`.
- Оценка упаковки PWA в Android-приложение для RuStore (базовая версия бесплатно + Pro-функции).
- Проверить Lighthouse / PageSpeed Insights после деплоя `v3.7.1`.
