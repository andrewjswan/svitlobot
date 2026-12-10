---
title: ESPHome SvitloBot | Andrew J.Swan
description: SvitloBot просте та зручне рішення для інтеграції з системою СвітлоБот, що дозволяє автоматично повідомляти про наявність світла.
---

![Logo](img/logo_light.png#only-dark){ loading=lazy style="width:70%" }
![Logo](img/logo_dark.png#only-light){ loading=lazy style="width:70%" }

[![esphome_badge](https://img.shields.io/static/v1?label=ESPHome&message=Config&color=blue&logo=esphome)](https://esphome.io/)
[![svitlobot_badge](https://img.shields.io/badge/Svitlo-Bot-orange.svg)](https://svitlobot.in.ua/)
[![Build](https://github.com/andrewjswan/svitlobot/actions/workflows/test_build.yaml/badge.svg)](https://github.com/andrewjswan/svitlobot/actions/workflows/build.yaml)
[![GitHub](https://img.shields.io/github/license/andrewjswan/svitlobot?color=blue)](https://github.com/andrewjswan/svitlobot/blob/main/LICENSE)
[![GitHub release (latest SemVer including pre-releases)](https://img.shields.io/github/v/release/andrewjswan/svitlobot?include_prereleases)](https://github.com/andrewjswan/svitlobot/releases)
[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/downloads-pre/andrewjswan/svitlobot/latest/total?label=release@downloads)](https://github.com/andrewjswan/svitlobot/releases)
[![StandWithUkraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://github.com/vshymanskyy/StandWithUkraine/blob/main/docs/README.md)

## 💡 Ідея
Ідея **Svitlo**Bot полягає у створенні простого та зручного рішення для інтеграції з системою [**Світло**Бот](https://svitlobot.in.ua/), що дозволяє автоматично повідомляти про наявність світла.

!!! note "**Світло**Бот"
    [**Світло**Бот](https://svitlobot.in.ua/) - проект ентузіастів для моніторингу статусу світла у вашому будинку, який створила група учнів із ліцею [«Наукова&#160;Зміна»](https://naukova-zmina.org.ua/) - **Чигарьови [Дмитро](https://github.com/DimChig) і Артем**. Суть проекту полягає в тому, аби підключивши вдома або в офісі бота на базі **ESP32** | **ESP8266** або підключивши в розетку на зарядку старенький або непотрібний смартфон/планшет (Android) та налаштувавши його згідно інструкції, ви зможете отримувати сповіщення у свій створений телеграм-канал повідомлення про наявність/відсутність світла на підставі того, йде зарядка цього смартфону чи ні.  Він допомагає тисячам українців оперативно дізнаватися про статус електромережі у себе вдома чи в офісі.

## Ключові можливості
* **Миттєві сповіщення:** Прямі повідомлення у ваш телеграм-канал.
* **Універсальність:** Підтримка будь-яких плат **ESP32** та **ESP8266**.
* **Просте встановлення:** Прошивка в один клік через браузер.
* **Гнучкість:** Можливість інтеграції з **Home Assistant** або робота як автономного пристрою.

## Як це працює

Принцип роботи **ESPHome SvitloBot** повністю повторює логіку оригінального проекту для [смартфонів](https://svitlobot.in.ua/#how_it_works), але реалізований на базі енергоефективного мікроконтролера.

### Аналогія зі смартфоном

Працює це максимально просто:

* **Контролер як "сенсор":** Ви вмикаєте **ESP32** | **ESP8266** у розетку через звичайний блок живлення (як смартфон на зарядку).
* **Статус "Є світло":** Коли в мережі з'являється напруга, контролер вмикається, підключається до Wi-Fi та надсилає сигнал про те, що він "в мережі". Ви отримуєте повідомлення **"Світло є!"**.
* **Статус "Немає світла":** Як тільки живлення зникає, пристрій миттєво вимикається. Система фіксує припинення передачі сигналу та сповіщає про відсутність електрики. Ви отримуєте повідомлення **"Світло зникло"**

#### Схематичне зображення роботи

<div style="max-width: 500px; margin: 1.5rem auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 255" width="100%" height="100%">
  <defs>
    <filter id="sh-c" x="-10%" y="-10%" width="120%" height="130%">
      <feDropShadow dx="0" dy="4" stdDeviation="6" flood-color="#000" flood-opacity="0.12"/>
    </filter>
    <filter id="sh-t" x="-10%" y="-10%" width="120%" height="130%">
      <feDropShadow dx="0" dy="6" stdDeviation="10" flood-color="#000" flood-opacity="0.18"/>
    </filter>
  </defs>
  <style>
    svg {
      --c-bg: #fff; --t-bg: #fff; --b-off: #fecaca; --b-on: #bbf7d0;
      --bdg: #fef3c7; --bdg-t: #d97706; --txt1: #1e293b; --txt2: #64748b;
      --w: #cbd5e1; --p1: #475569; --p0: #94a3b8; --mon: #e0f2fe; --lnk: #0284c7;
    }
    [data-md-color-scheme="slate"] svg {
      --c-bg: #1e2129; --t-bg: #252932; --b-off: #7f1d1d; --b-on: #14532d;
      --bdg: rgba(245,158,11,0.15); --bdg-t: #fbbf24; --txt1: #f1f5f9; --txt2: #94a3b8;
      --w: #334155; --p1: #cbd5e1; --p0: #475569; --mon: #0c4a6e; --lnk: #38bdf8;
    }
    .f { font-family: system-ui, -apple-system, sans-serif; }
    .bdg { fill: var(--bdg); stroke: #f59e0b; stroke-width: 1.5; }
    .bdg-t { fill: var(--bdg-t); font-size: 11px; font-weight: 700; }
    .card { fill: var(--c-bg); stroke: #f59e0b; stroke-width: 2; }
    .t-off { fill: var(--t-bg); stroke: var(--b-off); stroke-width: 1.5; }
    .t-on { fill: var(--t-bg); stroke: var(--b-on); stroke-width: 1.5; }
    .t1 { fill: var(--txt1); font-size: 14px; font-weight: 700; }
    .t2 { fill: var(--txt2); font-size: 12px; }
    .ft { fill: var(--txt2); font-size: 13px; }
    .w { stroke: var(--w); stroke-width: 2; stroke-dasharray: 5 5; fill: none; }
    .p1 { fill: var(--p1); } .s1 { stroke: var(--p1); }
    .p0 { fill: var(--p0); } .s0 { stroke: var(--w); }
    .mon { fill: var(--mon); } .lnk { fill: var(--lnk); }
  </style>
  <g transform="translate(165, 12)">
    <rect class="bdg" width="130" height="24" rx="12"/>
    <text class="f bdg-t" x="65" y="16" text-anchor="middle">HEARTBEAT MODE</text>
  </g>
  <g transform="translate(24, 54)">
    <g>
      <animate attributeName="opacity" values="1;1;0;0;1;1" keyTimes="0;0.20;0.22;0.56;0.58;1" dur="14s" repeatCount="indefinite"/>
      <path d="M12 2L7 10h4v6l5-8h-4V2z" fill="#f59e0b"/>
      <rect class="p1" x="8" y="18" width="8" height="6" rx="1.5"/>
      <line class="s1" x1="12" y1="24" x2="12" y2="32" stroke-width="2"/>
    </g>
    <g opacity="0">
      <animate attributeName="opacity" values="0;0;1;1;0;0" keyTimes="0;0.20;0.22;0.56;0.58;1" dur="14s" repeatCount="indefinite"/>
      <path d="M7 4l10 10M17 4L7 14" stroke="#ef4444" stroke-width="2.5" stroke-linecap="round"/>
      <rect class="p0" x="8" y="18" width="8" height="6" rx="1.5"/>
      <line class="s0" x1="12" y1="24" x2="12" y2="32" stroke-width="2"/>
    </g>
  </g>
  <path class="w" d="M 36 86 V 139 H 90"/>
  <g>
    <animate attributeName="opacity" values="1;1;0;0;1;1" keyTimes="0;0.20;0.21;0.57;0.59;1" dur="14s" repeatCount="indefinite"/>
    <circle r="3.5" fill="#f59e0b">
      <animateMotion path="M 36 86 V 139 H 90" dur="1.4s" repeatCount="indefinite"/>
    </circle>
    <circle r="3.5" fill="#f59e0b">
      <animateMotion path="M 36 86 V 139 H 90" dur="1.4s" begin="0.7s" repeatCount="indefinite"/>
    </circle>
  </g>
  <g transform="translate(90, 78)" filter="url(#sh-c)">
    <rect class="card" width="120" height="122" rx="14"/>
    <g transform="translate(42, 18)">
      <rect x="6" y="6" width="24" height="24" rx="4" fill="#334155"/>
      <rect x="11" y="11" width="14" height="14" rx="2" fill="#f59e0b"/>
      <path d="M12 2v4M18 2v4M24 2v4M12 30v4M18 30v4M24 30v4M2 12h4M2 18h4M2 24h4M30 12h4M30 18h4M30 24h4" stroke="#64748b" stroke-width="2" stroke-linecap="round"/>
    </g>
    <text class="f t1" x="60" y="76" text-anchor="middle">Плата ESP</text>
    <text class="f t2" x="60" y="96" text-anchor="middle">надсилає пінг</text>
  </g>
  <line class="w" x1="210" y1="139" x2="315" y2="139"/>
  <g>
    <animate attributeName="opacity" values="1;1;0;0;1;1" keyTimes="0;0.20;0.21;0.57;0.59;1" dur="14s" repeatCount="indefinite"/>
    <circle cx="210" cy="139" r="4.5" fill="#0284c7">
      <animate attributeName="cx" values="210;315" dur="1.8s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.15;0.85;1" dur="1.8s" repeatCount="indefinite"/>
    </circle>
    <circle cx="210" cy="139" r="4.5" fill="#0284c7">
      <animate attributeName="cx" values="210;315" dur="1.8s" begin="0.9s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.15;0.85;1" dur="1.8s" begin="0.9s" repeatCount="indefinite"/>
    </circle>
  </g>
  <g transform="translate(315, 78)" filter="url(#sh-c)">
    <rect class="card" width="120" height="122" rx="14"/>
    <g transform="translate(42, 18)">
      <rect class="mon" x="4" y="5" width="28" height="20" rx="3" stroke="#0284c7" stroke-width="2"/>
      <line x1="12" y1="30" x2="24" y2="30" stroke="#64748b" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="18" y1="25" x2="18" y2="30" stroke="#64748b" stroke-width="2.5"/>
    </g>
    <text class="f t1" x="60" y="76" text-anchor="middle">Сервер</text>
    <text class="f t2" x="60" y="96" text-anchor="middle">отримує сигнал</text>
  </g>
  <text class="f ft" x="230" y="236" text-anchor="middle">Пристрій пінгує сервер кожні 55 секунд</text>
  <g opacity="0" filter="url(#sh-t)">
    <animate attributeName="opacity" values="0;0;1;1;0;0" keyTimes="0;0.30;0.34;0.51;0.55;1" dur="14s" repeatCount="indefinite"/>
    <animateTransform attributeName="transform" type="translate" values="45,195;45,195;45,174;45,174;45,185;45,185" keyTimes="0;0.30;0.34;0.51;0.55;1" dur="14s" repeatCount="indefinite"/>
    <rect class="t-off" width="370" height="68" rx="12"/>
    <circle cx="32" cy="34" r="14" fill="#ef4444"/>
    <text class="f lnk" x="60" y="25" font-size="11.5" font-weight="600">@svitlobot_channel</text>
    <text class="f t2" x="352" y="25" font-size="11" text-anchor="end">23:17</text>
    <text class="f t1" x="60" y="43" font-size="13.5">Дім — Немає світла</text>
    <text class="f t2" x="60" y="59" font-size="11.5">Світло було: 3 год 42 хв</text>
  </g>
  <g opacity="0" filter="url(#sh-t)">
    <animate attributeName="opacity" values="0;0;1;1;0;0" keyTimes="0;0.65;0.69;0.89;0.94;1" dur="14s" repeatCount="indefinite"/>
    <animateTransform attributeName="transform" type="translate" values="45,195;45,195;45,174;45,174;45,185;45,185" keyTimes="0;0.65;0.69;0.89;0.94;1" dur="14s" repeatCount="indefinite"/>
    <rect class="t-on" width="370" height="68" rx="12"/>
    <circle cx="32" cy="34" r="14" fill="#22c55e"/>
    <text class="f lnk" x="60" y="25" font-size="11.5" font-weight="600">@svitlobot_channel</text>
    <text class="f t2" x="352" y="25" font-size="11" text-anchor="end">01:30</text>
    <text class="f t1" x="60" y="43" font-size="13.5">Дім — Світло з'явилося</text>
    <text class="f t2" x="60" y="59" font-size="11.5">Світла не було: 2 год 13 хв</text>
  </g>
</svg>
</div>

### Переваги перед смартфоном

На відміну від старого телефона, використання ESP-контролера з цією прошивкою:

* **Більш безпечно:** Немає акумулятора, який може здутися від постійної зарядки.
* **Компактно:** Весь "пристрій" розміром із сірникову коробку.
* **Надійно:** Контролер споживає мінімум енергії та розрахований на роботу 24/7 роками.

## Варіанти прошивки

Виберіть конфігурацію, яка найкраще відповідає вашим потребам:

| Версія | Опис | Для кого | Функціонал |
| :--- | :--- | :--- | :--- |
| **Svitlo**Bot | Базова версія **(Рекомендовано)** | Для всіх користувачів | Сповіщення в телеграм-канал від системи [**Світло**Бот](https://svitlobot.in.ua/) при зміні стану живлення. |
| **Health**Сheck | Моніторинг зв'язку | Для досвідчених | "Сигнали життя" (heartbeat) на [**Health**сhecks.io](https://healthchecks.io). Сповістить, якщо пристрій офлайн. |
| **Custom**URL | Індивідуальний моніторинг  | Для досвідчених | "Сигнали життя" (heartbeat) на будь-який сервіс, URL вказується в налаштуваннях. |
| **All**-in-**One** | Комбінована прошивка | Для просунутих | **Svitlo**Bot + **Health**Сheck + **Custom**URL. Поєднує сповіщення в телеграм-канал від системи [**Світло**Бот](https://svitlobot.in.ua/) при зміні стану живлення та зовнішній моніторинг доступності. |

!!! tip "Яку версію обрати?"
    * **SvitloBot** (Базова) — рекомендована для більшості користувачів. Вона проста у налаштуванні та ідеально підходить для звичайного моніторингу світла.
    * **Healthcheck**, **Custom URL** або **All-in-One** — версії для просунутих користувачів, які розуміють принципи роботи зовнішнього моніторингу та потребують додаткового контролю доступності пристрою.

!!! info "Період надсилання HeartBeat"
    Період надсилання "сигналу життя" (heartbeat) в поточній прошивці дорівнює 55с.

## Швидкий старт

### Прошивка

Встановити прошивку можна двома способами:

1. **Web Installer (Рекомендовано):** Скористайтеся [**SvitloBot - ESP Web Tools**](firmware.md). Це найпростіший шлях — просто підключіть **ESP32** | **ESP8266** до **USB** та натисніть **Connect** у браузері.
2. **ESPHome:** Використовуйте готові `.yaml` конфігурації з цього репозиторію для самостійної збірки.

!!! tip "ESP Web Tools"
    [Документація та приклади використання](esp-web-tools.md)

### Отримайте ключ

Створіть бот у Telegram, скопіюйте з нього **"ключ для смартфона"** та вставте його у WEB-інтерфейс у поле **SvitloBot Key**.

!!! success "Готово!"
    Тепер ваш **ESP32** | **ESP8266** працює і надсилає сповіщення про світло.

## Відео інструкція

![type:video](https://www.youtube.com/embed/qwtNtQ2xhjc)

## Скріншоти

Темна                        |  Світла
:---------------------------:|:-------------------------:
![](img/screenshot/dark.jpg) |  ![](img/screenshot/light.jpg)

!!! info "Скріншоти"
    Приклад скріншотів для пристрою на базі [M5Stack Atom Lite](svitlobot_m5stack_atom_lite.md)

## Спільнота та підтримка

- **Співпраця**: Знайшли помилку? Маєте нові ідеї? Хочете допомогти? Перейдіть до розділу [підтримки](contributing.md)
- **Підтримка в Telegram**: [@SvitloBotAdmin](https://t.me/SvitloBotAdmin)
- **Новини спільноти**: [@svitlobot_news](https://t.me/svitlobot_news)
- **Офіційний сайт**: [svitlobot.in.ua](https://svitlobot.in.ua)
- **SvitloBot**: [GitHub](https://github.com/DimChig/SvitloBot)

*[ESP32]: Серія мікроконтролерів типу «система на кристалі» китайського виробника Espressif, що мають інтегровані контролери Wi-Fi і Bluetooth, низьке енергоспоживання і невисоку ціну.
*[ESP8266]: Мікроконтролер китайського виробника Espressif з інтерфейсом Wi-Fi. Наприклад, NodeMCU або Wemos D1 Mini.
*[USB]: (Universal Serial Bus, Універсальна Послідовна Шина) — стандарт роз'ємів і кабелів для передачі даних та живлення невеликих пристроїв.
*[heartbeat]: "Сигнал життя" - Регулярний запит від вашої системи, що підтверджує її коректну роботу, або сповіщає про збій у разі відсутності сигналу.
