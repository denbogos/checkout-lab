<div align="center">

<img src="./icon-192.png" width="96" height="96" alt="Checkout Lab">

# Checkout Lab

**Счётчик и калькулятор для дартса в стиле ТВ-трансляции**<br>
301 / 501, Cricket, турниры, бот 5 уровней, студийная озвучка RU/EN, подсказки закрытий 2–170 и полноценный офлайн-режим.

[![Открыть сайт](https://img.shields.io/badge/checkoutlab.ru-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D1%8C-c9a24a?style=for-the-badge)](https://checkoutlab.ru/)
[![English](https://img.shields.io/badge/English-version-3a414c?style=for-the-badge)](https://checkoutlab.ru/en/)
[![Таблица закрытий](https://img.shields.io/badge/%D0%97%D0%B0%D0%BA%D1%80%D1%8B%D1%82%D0%B8%D1%8F-2%E2%80%93170-b8423a?style=for-the-badge)](https://checkoutlab.ru/checkout-table.html)

[![Version](https://img.shields.io/badge/version-3.8.0-c9a24a)](https://github.com/denbogos/checkout-lab)
[![Quality](https://github.com/denbogos/checkout-lab/actions/workflows/quality.yml/badge.svg)](https://github.com/denbogos/checkout-lab/actions/workflows/quality.yml)
![PWA](https://img.shields.io/badge/PWA-%D0%BE%D1%84%D0%BB%D0%B0%D0%B9%D0%BD-45c08f)
![Vanilla JS](https://img.shields.io/badge/Vanilla%20JS-0%20dependencies-3a414c)
![Languages](https://img.shields.io/badge/RU%20%7C%20EN-300%20indexed%20pages-4e79a7)

<br>

<img src="./docs/screenshots/match-desktop.webp" alt="Checkout Lab — экран матча на компьютере" width="100%">

</div>

<p align="center">
  <a href="#возможности">Возможности</a> ·
  <a href="#скриншоты">Скриншоты</a> ·
  <a href="#как-пользоваться">Как пользоваться</a> ·
  <a href="#страницы-и-справочник">Справочник</a> ·
  <a href="#технологии-и-структура">Технологии</a> ·
  <a href="#разработка">Разработка</a> ·
  <a href="#english-summary">English</a>
</p>

---

## Возможности

### Игровые режимы и турниры
| | |
|---|---|
| 🎯 **301 / 501 и свой счёт** | старт от 2 до 5001, Double Out (Bull разрешён), Double In, леги (1–7) и сеты |
| 🏏 **Cricket** | табло отметок `/`, `X`, `Ⓧ` на 15–20 и Bull, очки и живой MPR |
| 🕐 **Around the Clock** | по кругу от 1 до 20 и Bull — соло или в компании |
| 🎲 **Shanghai и Killer** | быстрая игра на 7 раундов с мгновенной победой и выбывание с жизнями |
| 🏆 **Турнир (3–16 игроков)** | сетка плей-офф или круговой формат, победители проходят дальше автоматически |
| 🤖 **Бот 5 уровней** | средний ≈35…95 в 301/501 и Cricket, бросает по реальной геометрии мишени |

### Умный счётчик, подсказки и статистика
| | |
|---|---|
| 🧭 **Подсказки закрытий 2–170** | основной маршрут, запасные варианты, план по дротикам и контрастная мишень с пинами `1/2/3` и интерактивной подсветкой сектора |
| 🧮 **Калькулятор в матче** | выдвижная панель: посчитает сумму дротиков (с подстановкой в подход) и найдёт закрытие |
| 📺 **Табло как в трансляции** | плавный индикатор хода, строка телеметрии (`Avg`, последний подход, дротики, `180 / Закр.`), компактный вид на 4 игроков без скролла |
| 📊 **Статистика и профиль** | `3-Dart Avg`, `First 9 Avg`, `Checkout %`, 100+/180, график подходов, прогресс по неделям и 13 достижений |
| 🎉 **События 180 / BUST / LEG** | прокрутка счёта, вспышка сцены и искры на `180`, Undo / Redo, правка последнего подхода, проверка невозможных сумм |
| 🗂️ **История и экспорт** | локальное хранение всех матчей, экспорт/импорт в файл, карточка результата для Telegram и мессенджеров |

### Голос, интерфейс и офлайн
| | |
|---|---|
| 🎙️ **Студийная озвучка RU / EN** | 187 записанных клипов **RU** (Yandex SpeechKit, голос `ermil`) и 187 **EN** (Piper `en-GB alan`) |
| 🗣️ **Ввод голосом и по дротикам** | скажите «сто сорок» или переключайтесь на поодиночный ввод секторов `S / D / T / 25 / BULL` |
| 📴 **Офлайн и PWA** | устанавливается на телефон и ПК, работает без интернета, экран не гаснет (`Wake Lock API`) |
| 🌗 **Две темы и два языка** | тёмная и светлая тема, мгновенное переключение RU / EN |

## Скриншоты

<table>
  <tr>
    <td width="30%" valign="top"><img src="./docs/screenshots/match-mobile.webp" alt="Матч на телефоне"><br><sub><b>Телефон</b> — весь матч на одном экране, крупная клавиатура</sub></td>
    <td valign="top">
      <img src="./docs/screenshots/setup.webp" alt="Новая игра"><br><sub><b>Новая игра</b> — режим, игроки, бот и число легов</sub><br><br>
      <img src="./docs/screenshots/stats.webp" alt="Статистика"><br><sub><b>Статистика</b> — 3-Dart Avg, First 9, Checkout % и график подходов</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2"><img src="./docs/screenshots/table.webp" alt="Таблица закрытий"><br><sub><b>Таблица закрытий 2–170</b> — мгновенный поиск по остатку, основной маршрут и варианты</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="./docs/screenshots/match-light.webp" alt="Светлая тема"><br><sub><b>Светлая тема</b></sub></td>
  </tr>
</table>

## Как пользоваться

1. Откройте [checkoutlab.ru](https://checkoutlab.ru/), выберите **301**, **501**, **Cricket** или свой счёт.
2. Добавьте от 1 до 8 игроков (или выберите бота), укажите число легов/сетов и нажмите **«Начать матч»**.
3. Вводите сумму трёх дротиков после каждого подхода — или включите ввод по каждому дротику.

- **Компьютер:** цифры + <kbd>Enter</kbd>; <kbd>Ctrl</kbd> + <kbd>Z</kbd> отменяет подход, <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> возвращает.
- **Телефон:** крупная клавиатура и быстрые суммы (`26, 41, 45, 60, 81, 85, 100, 140, 180`). Тап по игроку открывает его выход на закрытие. Режим **«У мишени»** разворачивает матч на весь экран и не даёт экрану гаснуть.

### Обозначения

| Метка | Значение |
|---|---|
| `S20` | одиночный сектор 20 (20 очков) |
| `D20` | удвоение 20 (40 очков) |
| `T20` | утроение 20 (60 очков) |
| `25` | внешний Bull (зелёное кольцо, 25 очков) |
| `BULL` | внутренний Bull (50 очков, считается удвоением) |

В маршрутах с двумя утроениями первым идёт большее (`T20 › T19 › D20`).
Остатки **169, 168, 166, 165, 163, 162, 159** (*bogey numbers*) нельзя закрыть за три дротика — приложение подсказывает подготовку следующего подхода.

## Страницы и справочник

Всего на сайте **300 индексируемых URL** в `sitemap.xml` на русском и английском (`canonical`, `hreflang`, JSON-LD `FAQPage` / `BreadcrumbList` / `HowTo`, авто-ping **IndexNow**):

| Русский | English |
|---|---|
| [Счётчик 301 / 501 / Cricket](https://checkoutlab.ru/) | [Online darts scorer](https://checkoutlab.ru/en/) |
| [Таблица закрытий 2–170](https://checkoutlab.ru/checkout-table.html) | [Checkout table 2–170](https://checkoutlab.ru/en/checkout-table.html) |
| [Калькулятор закрытий](https://checkoutlab.ru/checkout-calculator.html) | [Checkout calculator](https://checkoutlab.ru/en/checkout-calculator.html) |
| [Счётчик 501](https://checkoutlab.ru/darts-501.html) · [301](https://checkoutlab.ru/darts-301.html) | [501 scorer](https://checkoutlab.ru/en/darts-501.html) · [301 scorer](https://checkoutlab.ru/en/darts-301.html) |
| [Правила дартса 501](https://checkoutlab.ru/darts-rules.html) · [Double Out](https://checkoutlab.ru/double-out.html) | [501 rules](https://checkoutlab.ru/en/darts-rules.html) · [Double Out](https://checkoutlab.ru/en/double-out.html) |
| [Для начинающих](https://checkoutlab.ru/darts-for-beginners.html) · [Очки на мишени](https://checkoutlab.ru/darts-scoring.html) | [How to play darts](https://checkoutlab.ru/en/darts-for-beginners.html) · [Dartboard scoring](https://checkoutlab.ru/en/darts-scoring.html) |
| [Калькулятор 3-Dart Avg](https://checkoutlab.ru/darts-average.html) · [Крикет](https://checkoutlab.ru/darts-cricket.html) | [3-Dart Average calculator](https://checkoutlab.ru/en/darts-average.html) · [Cricket darts](https://checkoutlab.ru/en/darts-cricket.html) |
| [Тренировки](https://checkoutlab.ru/darts-training.html) · [Игры для компании](https://checkoutlab.ru/darts-games.html) | [Practice games](https://checkoutlab.ru/en/darts-training.html) · [Party games](https://checkoutlab.ru/en/darts-games.html) |
| [Турнирная сетка](https://checkoutlab.ru/darts-tournament.html) · [Термины](https://checkoutlab.ru/darts-terms.html) | [Tournament bracket](https://checkoutlab.ru/en/darts-tournament.html) · [Darts glossary](https://checkoutlab.ru/en/darts-terms.html) |
| [Размеры и высота мишени](https://checkoutlab.ru/darts-board-size.html) | [Dartboard height & distance](https://checkoutlab.ru/en/darts-board-size.html) |
| [Как выбрать мишень](https://checkoutlab.ru/darts-board-choose.html) · [Выбор дротиков](https://checkoutlab.ru/darts-choose.html) | [How to choose a dartboard](https://checkoutlab.ru/en/darts-board-choose.html) · [Choosing darts](https://checkoutlab.ru/en/darts-choose.html) |
| [Закрытие 170](https://checkoutlab.ru/checkout/170.html) … [2](https://checkoutlab.ru/checkout/2.html) (169 страниц) | [170 checkout](https://checkoutlab.ru/en/checkout/170.html) … [2](https://checkoutlab.ru/en/checkout/2.html) (169 pages) |

## Технологии и структура

Ноль фреймворков и сборщиков — сайт работает прямо из файлов репозитория на **GitHub Pages**.

- **HTML, CSS, Vanilla JS** (0 runtime-зависимостей)
- **Service Worker** и Web App Manifest — полноценный офлайн и установка на домашний экран
- **Screen Wake Lock API**, **Web Audio API**, **Vibration API**, Speech Recognition (голосовой ввод)
- Локальные шрифты **Oswald** и **Roboto Condensed** (SIL OFL) — загружаются без сторонних CDN
- Озвучка: **RU** — [Yandex SpeechKit](https://yandex.cloud/services/speechkit) (`ermil`), **EN** — [Piper](https://github.com/rhasspy/piper) (`en-GB alan`)
- CI: тесты логики и статического сайта (`quality.yml`), генерация озвучки (`caller-voice.yml`), отправка изменений в Яндекс/Bing (`indexnow.yml`)

```text
├── index.html            приложение (RU), en/index.html — EN
├── app.js                логика матчей, бота, турниров, калькулятора и UI
├── styles.css            дизайн-система: тёмная/светлая темы, ТВ-табло, мобильный UI
├── i18n.js               локализация интерфейса (RU / EN)
├── audio-engine.js       воспроизведение звуков и голоса диктора
├── audio/                студийная озвучка (ru/ и en/, по 187 mp3)
├── sw.js                 Service Worker и офлайн-кэш
├── checkout-table.html   таблица закрытий 2–170 (+ en/)
├── *.html + seo.css      справочник, калькуляторы и гайды (+ en/)
├── checkout/             169 страниц закрытий 2–170 (+ en/checkout/)
├── tools/                генератор SEO-страниц, sitemap.xml, озвучки и IndexNow
├── tests/                тесты игровой логики и SEO/PWA-инвариантов
└── docs/                 скриншоты и SEO-план
```

## Разработка

```bash
# локальный сервер
npx http-server -c-1 .

# пересобрать страницы закрытий, гайды, словарь и sitemap.xml
npm run build:seo

# прогон тестов и проверки синтаксиса
npm test
node --check app.js && node --check sw.js && node --check i18n.js && node --check audio-engine.js
```

> При изменении стилей, скриптов или кэшируемых файлов обновите версию `CACHE` в `sw.js` и в `tests/static-site.test.mjs`, чтобы у пользователей сразу обновился офлайн-кэш.

## Развёртывание

Публикуется из ветки **`main`** через **GitHub Pages** на домене **[checkoutlab.ru](https://checkoutlab.ru/)**.
Изменения вносятся через защищённые ветки и Pull Request. Корневые файлы `CNAME`, `robots.txt`, `sitemap.xml`, `llms.txt` и файлы подтверждения поисковиков должны оставаться на месте.

## Поддержать проект

Если Checkout Lab помогает вашим матчам и тренировкам — можно поддержать разработку:
- **Карта / СБП (CloudTips):** [pay.cloudtips.ru/p/e2533622](https://pay.cloudtips.ru/p/e2533622)
- Внутри приложения также есть кнопка **«Поддержать проект»** с QR-кодами USDT (TRC20 / TON).

---

<h2 id="english-summary">English Summary</h2>

**Checkout Lab** ([checkoutlab.ru/en/](https://checkoutlab.ru/en/)) is a zero-dependency, offline-first PWA darts score keeper built with plain HTML, CSS and Vanilla JavaScript:

- **Modes:** 301 / 501 / custom score (Double Out, Double In, legs & sets), Cricket (MPR), Around the Clock, Shanghai, Killer, Knockout & Round-Robin tournaments (3–16 players), and a realistic 5-level computer opponent.
- **Practice & Stats:** Bob's 27, 121 Checkout, doubles round, checkout quiz, live 3-Dart Average, First 9 Avg, Checkout %, history & JSON export.
- **Extras:** In-match dart calculator, voice input, studio caller packs (RU & EN), interactive target diagrams with numbered `1/2/3` pins for checkouts 2–170, broadcast telemetry & motion, dark/light themes, 300 indexed bilingual SEO pages.

---

<div align="center">

**Checkout Lab** — бросай, мы посчитаем. 🎯

</div>
