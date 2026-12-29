<p align="center">
  <img src="docs/assets/hero-banner-ru.jpg" alt="FlatOut: Ultimate Carnage Нативный ПК ARM64 Порт" width="100%" />
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Русский</b> ·
  <a href="https://tsifrokayf.github.io/FlatOut-UC-PC-Android/">Сайт проекта</a> ·
  <a href="https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases/latest">Скачать APK</a> ·
  <a href="https://pay.cloudtips.ru/p/d783fec6">Поддержать порт</a>
</p>

<p align="center">
  <a href="https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases/latest"><img src="https://img.shields.io/github/v/release/Tsifrokayf/FlatOut-UC-PC-Android?style=flat-square&color=f97316&label=Релиз" alt="Последний релиз" /></a>
  <a href="https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases"><img src="https://img.shields.io/github/downloads/Tsifrokayf/FlatOut-UC-PC-Android/total?style=flat-square&color=22c55e&label=Загрузки" alt="Загрузки" /></a>
  <img src="https://img.shields.io/badge/Рендер-DXVK%20Vulkan%20%7C%20GLES%203.2-ea580c?style=flat-square" alt="DXVK Vulkan | GLES 3.2" />
  <img src="https://img.shields.io/badge/Архитектура-ARM64%20ПК%20Порт-57534e?style=flat-square" alt="ARM64 ПК Порт" />
  <img src="https://img.shields.io/badge/Моды-Workshop%20%2B%20Chloe%20v1.83-d97706?style=flat-square" alt="Workshop + Chloe v1.83" />
</p>

# FlatOut: Ultimate Carnage (Нативный ПК ARM64 Порт)

Нативный порт PC-версии **FlatOut: Ultimate Carnage** для Android (ARM64) от **Tsifrokayf** на базе **DXVK 2.4.1 (Direct3D 9 поверх Vulkan 1.3)** и резервного **OpenGL ES 3.2** с прямой загрузкой из Steam, синхронизацией Steam Cloud с ПК, встроенным Steam Workshop, 4 сетевыми режимами, нативным ARM64-патчем **Chloe Collection** и игровым ИИ-бенчмарком с динамическим Авто-60 FPS.

> **Важно:** APK не содержит файлов игры. Для запуска требуются оригинальные PC-файлы `FlatOut: Ultimate Carnage` (`Fouc.exe`, `data.bfs`, `streamed.bfs`): их можно скачать прямо через встроенный Steam-загрузчик в лаунчере (при наличии купленной игры в Steam, AppID `12360`) либо указать папку с установленной PC-копией (Steam Collector's Edition, ZOOM Platform или распакованная NoCD PC-версия).

---

## Геймплей и лаунчер

<p align="center">
  <img src="docs/assets/showcase-gameplay-ru.jpg" alt="FlatOut: Ultimate Carnage DXVK Vulkan гонка, гараж 60 FPS, лаунчер и графика" width="100%" />
</p>

---

## Steam Workshop, Steam Cloud и Chloe Collection

<p align="center">
  <img src="docs/assets/showcase-ecosystem-ru.jpg" alt="Steam Workshop в игре, синхронизация Steam Cloud и ARM64-патч Chloe Collection" width="100%" />
</p>

---

## Основные возможности

- **Нативный рендер и графика (DXVK Vulkan + OpenGL ES 3.2):**
  - **DXVK 2.4.1 (D3D9 -> Vulkan 1.3)** и резервный **OpenGL ES 3.2**.
  - Честный масштаб рендера D3D9 (`40%`-`150%`), **14 апскейлеров** (OptiScaler, SGSR v2, FSR 1.0, NIS, CAS и др.), нативный аппаратный MSAA 3D-сцены без мыла HUD, а также `2x / 3x` генерация кадров (FrameGen).
  - Расширенные настройки: карты теней до `4K`, плотность и полное отключение травы, 4 уровня качества воды, полигоны мира и машин (LOD), дальность прорисовки и пресет **«Картошка G99»** (20-30 FPS даже на бюджетных чипах уровня Helio G99).
  - Мониторинг FPS, времени кадра, CPU/GPU, температуры батареи, анти-троттлинг и **встроенный бенчмарк с динамическим Авто-60 FPS**.
- **Четыре режима мультиплеера (лицензия и пиратка):**
  - **Steam Online:** официальные лобби Steamworks CM + Valve SDR P2P (`AppID 12360`, нужна купленная игра в Steam).
  - **Xenia Netplay:** онлайн-лобби через Xenia-WebServices + STUN/NAT traversal (работает без Steam).
  - **LAN (`Zoom_Lan`)** и **XLink Kai:** локальная сеть и туннелирование (работают без Steam).
- **SteamPipe, Steam Cloud и Steam Workshop:**
  - Встроенный загрузчик **SteamPipe** (вход по QR-коду или логину/паролю) с фоновой загрузкой в шторке и докачкой при обрыве связи.
  - Полная совместимость сохранений **Steam Cloud** с ПК (`player_<gfwl_id>.sav`) с защитой от перезаписи прогресса.
  - Поиск, подписка и фоновая загрузка модов **Steam Workshop** в лаунчере и прямо внутри игры.
- **Сторонние моды и Chloe Collection (без ПК):**
  - Переключение режимов **«Сток» / «Моды» / «Chloe»** в один клик с изолированными сохранениями.
  - Встроенный нативный ARM64-патч совместимости [**Chloe Collection**](https://gaycoderprincess.github.io/project/chloe-collection) (`349` Lua-функций, `44` константы, `7` рантайм-хуков движка).
  - Встроенный потоковый распаковщик `.7z`, `.zip` и `.bfs` с автофильтром Windows `.asi / .dll / .exe`.
  - Автономная загрузка Chloe Collection v1.83 и любых модов по URL (Google Drive, Яндекс.Диск, Dropbox, HTTP/HTTPS) + пользовательские зеркала с проверкой доступности.
- **Управление, редактор HUD и внешний монитор:**
  - Полная поддержка геймпадов, виброотдачи и сенсорного управления (размер, прозрачность, скрытие LB/RB при АКПП).
  - Визуальный **редактор HUD** для перемещения и масштабирования карты, спидометра, звёзд и интерфейса.
  - Режим **внешнего монитора** (телефон как геймпад с телеметрией и картой).
- **Встроенные обновления с GitHub:**
  - Мгновенная проверка при холодном запуске, верхний баннер на всех вкладках лаунчера, 3-уровневый резерв (`update.json` -> CDN -> GitHub API) и прямая установка APK на Android 11-17.

---

## Совместимость с PC-копиями

| Версия игры на ПК | Запуск и сохранения | Steam Online / Cloud / Workshop | Xenia Netplay / LAN / XLink Kai | Патч Chloe Collection |
| --- | :---: | :---: | :---: | :---: |
| **Steam Collector's Edition** | Да | Да (после входа в Steam) | Да | Да |
| **ZOOM Platform (DRM-Free)** | Да | При входе в Steam | Да | Да |
| **Распакованный NoCD репак** | Да (авто-очистка `filesystem`/`patch`) | Нет | Да | Да |
| **Дисковый SecuROM (2008 DVD)** | Не поддерживается (лаунчер предупредит) | Нет | Нет | Нет |

---

## Требования и установка

- **ОС и CPU:** Android 11+ (API 30+), ARM64 (`arm64-v8a`)
- **GPU:** Vulkan 1.3 (для DXVK) или OpenGL ES 3.2
- **Память:** ~4 ГБ свободно для базовой игры (~12 ГБ с установленным модом Chloe Collection)

1. Скачайте **`FlatOut-UC-PC-Android.apk`** из [последнего релиза](https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases/latest) или с [сайта проекта](https://tsifrokayf.github.io/FlatOut-UC-PC-Android/).
2. В лаунчере добавьте файлы игры через **Скачать из Steam** (`AppID 12360`), **Папка...** или **ZIP-архив...**.
3. Выберите пресет графики (или запустите **Бенчмарк в игре** для Авто-60 FPS) и нажмите **Играть**.

---

## Поддержать автора

- **Автор порта:** [Tsifrokayf](https://github.com/Tsifrokayf)
- **Поддержка (CloudTips):** https://pay.cloudtips.ru/p/d783fec6
