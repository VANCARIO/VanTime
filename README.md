# VanTime

![Platform](https://img.shields.io/badge/platform-Android%20TV%205.0%2B-3DDC84?logo=android&logoColor=white)
[![Version](https://img.shields.io/badge/version-1.0-blue)](https://github.com/VANCARIO/VanTime/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Clock, date and weather overlay for Android TV**

[Русский](#русский) · [English](#english)

> **Android TV only.** Built for TVs, remotes and large screens — not intended for phones or tablets.
>
> **Только для Android TV.** Сделано для телевизоров, пультов и больших экранов — для телефонов и планшетов не подходит.

---

## English

A lightweight **Android TV clock and weather overlay widget** (APK): clock,
date, current weather and city shown on top of YouTube, Media Station X and
other apps. Download this Android TV clock and weather widget for Google TV,
Android TV boxes and remotes — a native Java app with no third-party libraries.
Requires **Android TV / Google TV 5.0+ (API 21)** and is controlled with a remote.

### Screenshots

Widget overlay on top of a Google TV ambient mode picture (Russian UI):

[![VanTime widget over a Google TV ambient slideshow](docs/screenshots/vantime-widget-ambient-ru.png)](docs/screenshots/vantime-widget-ambient-ru.png)

All settings on one long screenshot (Russian UI):

[![VanTime settings — all sections on one screenshot](docs/screenshots/vantime-settings-ru.png)](docs/screenshots/vantime-settings-ru.png)

### Features

- **Overlay widget** drawn through a foreground service
  (`TYPE_APPLICATION_OVERLAY`), with clock, date, weather icon, temperature and city.
- **Display modes:** never hide, timer (interval 10 s – 1 h, duration 1–60 s,
  always at least 1 s shorter than the interval), or hidden by default with
  manual/volume-key invocation.
- **Volume-key trigger** (optional accessibility service): pressing Volume+ or
  Volume− shows the widget for 5 seconds. The overlay is attached ~220 ms after
  the key event, so firmware volume control changes by one step per press.
  30-second cooldown; the keys are never intercepted and volume keeps working
  normally.
- **Show for 20 seconds** button for quick checks and manual invocation.
- **Four corners**, base margin 6 dp, widget scale 40–200 %, separate background
  and text transparency.
- **Palette and effects:** green, red, cyan, purple, blue, yellow and white;
  independent clock/date/weather colours; adjustable text glow (0–100 %); fade
  in/out; animated weather icons; anti-burn-in shift in “never hide” mode.
- **Live preview** in settings: clock ticks in real time; weather and city update
  when the city changes or fresh weather arrives.
- **Cities:** search with transliteration and country names, current and recent
  cities.
- **Weather:** Gismeteo (primary), Open-Meteo (fallback) and AccuWeather (last
  attempt). Auto refresh every 30 minutes, retry after ~60 s on failure, refresh
  when network returns or after wake-up. The last successful reading is kept
  when all sources fail. Weather status time is shown in the selected city's
  timezone.
- **Reliable wake-up:** handles `SCREEN_ON`, `SCREEN_OFF`, `DREAMING_STOPPED` and
  `USER_PRESENT`; re-attaches a fresh overlay on screensaver exit without
  dropping a working window on failure; keeps an active volume/forced preview
  alive across re-attach; health check every 10 s while awake and 30 s in
  sleep mode, plus a 15-minute watchdog alarm.
- **Autostart** after boot (`BOOT_COMPLETED`, `QUICKBOOT_POWERON`) and after APK
  update (`MY_PACKAGE_REPLACED`).
- **RU / EN interface** with independent 12/24-hour clock format and adaptive
  layout for Full HD and 4K TVs; remote-friendly focus highlights.

### Download and install

**➡️ [Download VanTime-v1.0.apk](https://github.com/VANCARIO/VanTime/releases/download/v1.0.0/VanTime-v1.0.apk)** · [GitHub Releases](https://github.com/VANCARIO/VanTime/releases)

Debug-signed APK, 139 244 bytes, `versionCode 1`, `versionName 1.0`, `minSdk 21`,
`targetSdk 34`. SHA-256:
`EF75BB1B1C53792F9EC97C71B38066F82622FF5AD743CAB9FF5939D2A448C85A`.
The source code is private; the ready-to-install APK is attached to the release.

1. Copy `VanTime-v1.0.apk` to the TV and open it, or install over ADB:

   ```bash
   adb install -r VanTime-v1.0.apk
   ```

2. Open **VanTime**, allow **Display over other apps** and (on Android 13+)
   notifications.
3. Optionally enable **Call widget with volume buttons**: tick the checkbox and
   enable the **VanTime volume trigger** service in system Accessibility
   settings. The service requires manual enabling by Android.
4. Open the app once after installation so the boot receiver can start it after
   a reboot.

### Notes

- The APK is debug-signed. Some TV firmwares hide the overlay when an app
  requests `HIDE_OVERLAY_WINDOWS` (for example YouTube); this is an Android
  limitation for ordinary overlay windows.
- Some firmwares do not forward volume keys to accessibility services. In that
  case use the **Show widget for 20 seconds** button.
- On some TVs “Display over other apps” is under *Settings → Apps → Special
  access*.
- Gismeteo and AccuWeather pages may change their markup; Open-Meteo is used as
  an independent fallback. Review the providers' terms before commercial use.
- Android 14+ declares the service with foreground type `specialUse`.

### License

MIT © 2026 VANCARIO. Idea by IVANCARDAN. Started by DeepSeek 1017, improved
by DeepSeek 1214.

---

## Русский

Лёгкий **виджет часов и погоды для Android TV** (APK): часы, дата, текущая
погода и город поверх YouTube, Media Station X и других приложений. Скачать
виджет часов и погоды для Android TV и Google TV можно одним APK — это нативное
приложение на Java без сторонних библиотек, рассчитанное на телевизоры,
приставки и управление пультом. Нужен **Android TV / Google TV 5.0+ (API 21)**.

### Скриншоты

Виджет поверх заставки Google TV (режим ожидания, русский интерфейс):

[![Виджет VanTime поверх заставки Google TV](docs/screenshots/vantime-widget-ambient-ru.png)](docs/screenshots/vantime-widget-ambient-ru.png)

Все настройки на одном длинном скриншоте (русский интерфейс):

[![Настройки VanTime — все разделы на одном скриншоте](docs/screenshots/vantime-settings-ru.png)](docs/screenshots/vantime-settings-ru.png)

### Возможности

- **Оверлей-виджет** через foreground-службу (`TYPE_APPLICATION_OVERLAY`):
  часы, дата, иконка погоды, температура и город.
- **Режимы показа:** «Не исчезать», по таймеру (интервал 10 с – 1 ч, длительность
  1–60 с, всегда минимум на 1 с меньше интервала) или скрыт по умолчанию с
  ручным вызовом и по кнопкам громкости.
- **Вызов кнопками громкости** (служба специальных возможностей, по желанию):
  нажатие Volume+ или Volume− показывает виджет на 5 секунд. Оверлей
  подключается примерно через 220 мс после события клавиши, поэтому громкость
  меняется ровно на один шаг за нажатие. Кулдаун 30 секунд; клавиши не
  перехватываются, громкость работает как обычно.
- **Кнопка «Показать виджет на 20 секунд»** для быстрой проверки и ручного вызова.
- **Четыре угла**, базовый отступ 6 dp, масштаб виджета 40–200 %, раздельная
  прозрачность фона и текста.
- **Палитра и эффекты:** зелёный, красный, голубой, фиолетовый, синий, жёлтый и
  белый; независимые цвета часов, даты и погоды; регулировка свечения текста
  (0–100 %); плавное появление и исчезновение; анимированные погодные иконки;
  защита от выгорания экрана в режиме «Не исчезать».
- **Живое превью** в настройках: часы идут в реальном времени, погода и город
  обновляются сразу после смены города или получения свежих данных.
- **Города:** поиск с транслитерацией и названиями стран, текущий и недавние
  города.
- **Погода:** Gismeteo (основной источник), Open-Meteo (резерв) и AccuWeather
  (последняя попытка). Автообновление раз в 30 минут, повтор примерно через
  60 с при сбое, обновление при возврате сети и после пробуждения. Последние
  успешные данные сохраняются, если все источники недоступны. Время обновления
  показывается в часовом поясе выбранного города.
- **Надёжное пробуждение:** обработка `SCREEN_ON`, `SCREEN_OFF`,
  `DREAMING_STOPPED` и `USER_PRESENT`; пересоздание оверлея после заставки без
  потери рабочего окна при неудачном подключении; активный показ по громкости
  или кнопке «Показать» не сбрасывается при переподключении; health-check каждые
  10 с при включённом экране и 30 с в режиме сна, плюс watchdog-тревога раз в
  15 минут.
- **Автозапуск** после включения ТВ (`BOOT_COMPLETED`, `QUICKBOOT_POWERON`) и после
  обновления APK (`MY_PACKAGE_REPLACED`).
- **Интерфейс RU / EN** с независимым форматом 12/24 часа, адаптивная вёрстка для
  Full HD и 4K, подсветка фокуса для пульта.

### Скачать и установить

**➡️ [Скачать VanTime-v1.0.apk](https://github.com/VANCARIO/VanTime/releases/download/v1.0.0/VanTime-v1.0.apk)** · [GitHub Releases](https://github.com/VANCARIO/VanTime/releases)

APK с отладочной подписью, 139 244 байта, `versionCode 1`, `versionName 1.0`,
`minSdk 21`, `targetSdk 34`. SHA-256:
`EF75BB1B1C53792F9EC97C71B38066F82622FF5AD743CAB9FF5939D2A448C85A`.
Исходный код закрыт; готовый APK прикреплён к релизу.

1. Скопируйте `VanTime-v1.0.apk` на телевизор и откройте или установите через ADB:

   ```bash
   adb install -r VanTime-v1.0.apk
   ```

2. Откройте **VanTime**, разрешите **«Поверх всех окон»** и (на Android 13+)
   уведомления.
3. При желании включите **«Вызов кнопками громкости»**: поставьте галочку и
   включите службу **VanTime volume trigger** в системных настройках
   «Специальные возможности». Android требует включать её вручную.
4. После установки запустите приложение хотя бы раз, чтобы автозапуск после
   перезагрузки работал.

### Примечания

- APK собран с отладочной подписью. Некоторые прошивки скрывают оверлеи, если
  приложение запрашивает `HIDE_OVERLAY_WINDOWS` (например, YouTube); это
  ограничение Android для обычных оверлей-окон.
- Некоторые прошивки не передают кнопки громкости службам специальных
  возможностей — тогда используйте кнопку **«Показать виджет на 20 секунд»**.
- На части телевизоров «Поверх всех окон» находится в разделе
  *Настройки → Приложения → Специальный доступ*.
- Разметка страниц Gismeteo и AccuWeather может меняться; независимый резерв —
  Open-Meteo. Перед коммерческим использованием проверьте условия провайдеров.
- На Android 14+ служба объявлена с типом foreground `specialUse`.

### Лицензия

MIT © 2026 VANCARIO. Идея — IVANCARDAN. Начато DeepSeek 1017, доработано
DeepSeek 1214.
