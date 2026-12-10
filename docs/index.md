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
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 310" width="100%" height="100%">
  <defs>
    <filter id="card-shadow" x="-10%" y="-10%" width="120%" height="130%">
      <feDropShadow dx="0" dy="4" stdDeviation="6" flood-color="#000000" flood-opacity="0.12"/>
    </filter>
    <filter id="toast-shadow" x="-10%" y="-10%" width="120%" height="130%">
      <feDropShadow dx="0" dy="8" stdDeviation="12" flood-color="#000000" flood-opacity="0.22"/>
    </filter>
  </defs>
  <style>
    svg {
      --bg-card: #ffffff;
      --bg-toast: #ffffff;
      --border-toast-off: #fecaca;
      --border-toast-on: #bbf7d0;
      --bg-badge: #fef3c7;
      --text-badge: #d97706;
      --text-primary: #1e293b;
      --text-secondary: #64748b;
      --wire-color: #cbd5e1;
      --plug-color: #475569;
      --plug-off: #94a3b8;
      --monitor-screen: #e0f2fe;
      --channel-link: #0284c7;
    }
    @media (prefers-color-scheme: dark) {
      svg {
        --bg-card: #1e2129;
        --bg-toast: #252932;
        --border-toast-off: #7f1d1d;
        --border-toast-on: #14532d;
        --bg-badge: rgba(245, 158, 11, 0.15);
        --text-badge: #fbbf24;
        --text-primary: #f1f5f9;
        --text-secondary: #94a3b8;
        --wire-color: #334155;
        --plug-color: #cbd5e1;
        --plug-off: #475569;
        --monitor-screen: #0c4a6e;
        --channel-link: #38bdf8;
      }
    }
    [data-md-color-scheme="slate"] svg {
      --bg-card: #1e2129;
      --bg-toast: #252932;
      --border-toast-off: #7f1d1d;
      --border-toast-on: #14532d;
      --bg-badge: rgba(245, 158, 11, 0.15);
      --text-badge: #fbbf24;
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --wire-color: #334155;
      --plug-color: #cbd5e1;
      --plug-off: #475569;
      --monitor-screen: #0c4a6e;
      --channel-link: #38bdf8;
    }
    .font-main { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    .badge-bg { fill: var(--bg-badge); stroke: #f59e0b; stroke-width: 1.5; }
    .badge-text { fill: var(--text-badge); font-size: 11px; font-weight: 700; letter-spacing: 0.5px; }
    .card-bg { fill: var(--bg-card); stroke: #f59e0b; stroke-width: 2; }
    .toast-bg-off { fill: var(--bg-toast); stroke: var(--border-toast-off); stroke-width: 1.5; }
    .toast-bg-on { fill: var(--bg-toast); stroke: var(--border-toast-on); stroke-width: 1.5; }
    .title { fill: var(--text-primary); font-size: 14px; font-weight: 700; }
    .subtitle { fill: var(--text-secondary); font-size: 12px; }
    .footer-text { fill: var(--text-secondary); font-size: 13px; }
    .wire { stroke: var(--wire-color); stroke-width: 2; stroke-dasharray: 5 5; fill: none; }
    .plug-active { fill: var(--plug-color); }
    .plug-line-active { stroke: var(--plug-color); }
    .plug-inactive { fill: var(--plug-off); }
    .plug-line-inactive { stroke: var(--wire-color); }
    .monitor-bg { fill: var(--monitor-screen); }
    .link-text { fill: var(--channel-link); }
    @keyframes power-on-anim {
      0%, 20% { opacity: 1; }
      22%, 56% { opacity: 0; }
      58%, 100% { opacity: 1; }
    }
    @keyframes power-off-anim {
      0%, 20% { opacity: 0; transform: scale(0.8); }
      22%, 56% { opacity: 1; transform: scale(1); }
      58%, 100% { opacity: 0; transform: scale(0.8); }
    }
    @keyframes packet-move {
      0% { transform: translateX(0px); opacity: 0; }
      15% { opacity: 1; }
      85% { opacity: 1; }
      100% { transform: translateX(132px); opacity: 0; }
    }
    @keyframes packets-visibility {
      0%, 20% { opacity: 1; }
      21%, 57% { opacity: 0; }
      59%, 100% { opacity: 1; }
    }
    @keyframes toast-off-anim {
      0%, 30% { opacity: 0; transform: translateY(18px); }
      34%, 51% { opacity: 1; transform: translateY(0px); }
      55%, 100% { opacity: 0; transform: translateY(10px); }
    }
    @keyframes toast-on-anim {
      0%, 65% { opacity: 0; transform: translateY(18px); }
      69%, 89% { opacity: 1; transform: translateY(0px); }
      94%, 100% { opacity: 0; transform: translateY(10px); }
    }
    .state-on { animation: power-on-anim 14s infinite ease-in-out; }
    .state-off {
      animation: power-off-anim 14s infinite ease-in-out;
      transform-origin: 105px 62px;
    }
    .packets-group { animation: packets-visibility 14s infinite linear; }
    .packet-1 { animation: packet-move 1.8s infinite linear; }
    .packet-2 { animation: packet-move 1.8s infinite linear; animation-delay: 0.9s; }
    .toast-off { animation: toast-off-anim 14s infinite cubic-bezier(0.16, 1, 0.3, 1); }
    .toast-on { animation: toast-on-anim 14s infinite cubic-bezier(0.16, 1, 0.3, 1); }
  </style>
  <g transform="translate(165, 12)">
    <rect class="badge-bg" width="130" height="24" rx="12"/>
    <text class="font-main badge-text" x="65" y="16" text-anchor="middle">HEARTBEAT MODE</text>
  </g>
  <g class="state-on" transform="translate(93, 46)">
    <path d="M12 2L7 10h4v6l5-8h-4V2z" fill="#f59e0b"/>
    <rect class="plug-active" x="8" y="18" width="8" height="6" rx="1.5"/>
    <line class="plug-line-active" x1="12" y1="24" x2="12" y2="32" stroke-width="2"/>
  </g>
  <g class="state-off" transform="translate(93, 46)">
    <path d="M7 4l10 10M17 4L7 14" stroke="#ef4444" stroke-width="2.5" stroke-linecap="round"/>
    <rect class="plug-inactive" x="8" y="18" width="8" height="6" rx="1.5"/>
    <line class="plug-line-inactive" x1="12" y1="24" x2="12" y2="32" stroke-width="2"/>
  </g>
  <line class="wire" x1="165" y1="139" x2="295" y2="139"/>
  <g class="packets-group">
    <circle class="packet-1" cx="164" cy="139" r="4.5" fill="#f59e0b"/>
    <circle class="packet-2" cx="164" cy="139" r="4.5" fill="#f59e0b"/>
  </g>
  <g transform="translate(45, 78)" filter="url(#card-shadow)">
    <rect class="card-bg" width="120" height="122" rx="14"/>
    <g transform="translate(42, 18)">
      <rect x="6" y="6" width="24" height="24" rx="4" fill="#334155"/>
      <rect x="11" y="11" width="14" height="14" rx="2" fill="#f59e0b"/>
      <path d="M12 2v4M18 2v4M24 2v4M12 30v4M18 30v4M24 30v4M2 12h4M2 18h4M2 24h4M30 12h4M30 18h4M30 24h4" stroke="#64748b" stroke-width="2" stroke-linecap="round"/>
    </g>
    <text class="font-main title" x="60" y="76" text-anchor="middle">Плата ESP</text>
    <text class="font-main subtitle" x="60" y="96" text-anchor="middle">надсилає пінг</text>
  </g>
  <g transform="translate(295, 78)" filter="url(#card-shadow)">
    <rect class="card-bg" width="120" height="122" rx="14"/>
    <g transform="translate(42, 18)">
      <rect class="monitor-bg" x="4" y="5" width="28" height="20" rx="3" stroke="#0284c7" stroke-width="2"/>
      <line x1="12" y1="30" x2="24" y2="30" stroke="#64748b" stroke-width="2.5" stroke-linecap="round"/>
      <line x1="18" y1="25" x2="18" y2="30" stroke="#64748b" stroke-width="2.5"/>
    </g>
    <text class="font-main title" x="60" y="76" text-anchor="middle">Сервер</text>
    <text class="font-main subtitle" x="60" y="96" text-anchor="middle">отримує сигнал</text>
  </g>
  <text class="font-main footer-text" x="230" y="288" text-anchor="middle">Пристрій пінгує сервер кожні 55 секунд</text>
  <g class="toast-off" transform="translate(35, 192)" filter="url(#toast-shadow)">
    <rect class="toast-bg-off" width="390" height="68" rx="12"/>
    <circle cx="32" cy="34" r="14" fill="#ef4444"/>
    <text class="font-main link-text" x="60" y="25" font-size="11.5" font-weight="600">@svitlobot_channel</text>
    <text class="font-main subtitle" x="372" y="25" font-size="11" text-anchor="end">23:17</text>
    <text class="font-main title" x="60" y="43" font-size="13.5">Дім — Немає світла</text>
    <text class="font-main subtitle" x="60" y="59" font-size="11.5">Світло було: 3 год 42 хв</text>
  </g>
  <g class="toast-on" transform="translate(35, 192)" filter="url(#toast-shadow)">
    <rect class="toast-bg-on" width="390" height="68" rx="12"/>
    <circle cx="32" cy="34" r="14" fill="#22c55e"/>
    <text class="font-main link-text" x="60" y="25" font-size="11.5" font-weight="600">@svitlobot_channel</text>
    <text class="font-main subtitle" x="372" y="25" font-size="11" text-anchor="end">01:30</text>
    <text class="font-main title" x="60" y="43" font-size="13.5">Дім — Світло з'явилося</text>
    <text class="font-main subtitle" x="60" y="59" font-size="11.5">Світла не було: 2 год 13 хв</text>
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
