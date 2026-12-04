---
status: "accepted"
date: 2026-12-04
decision-makers: Коньков Я. А. (Архитектор системы / Исполнитель)
consulted: Кузьминчук М. Ю. (Заказчик)
informed: Внук О. М. (Преподаватель)
---

# Статические диаграммы UML выполняются в формате XML draw.io и связываются с SDD и ADR

## Контекст и постановка задачи

В лабораторной работе № 5 описание дизайна ([SDD версии 0.4](../../sdd/FootballCalendar/sdd.md)) было дополнено моделью динамического поведения на языке UML 2.5.1 (представления `DV-07`–`DV-10`, [ADR-0006](0006-uml-behavior-models-drawio.md)), включая сценарий входа в программу «Футбольный календарь» (инициализация профиля ОС, проверка локального кэша `SQLite` и стартовая синхронизация с `football-data.org`).

Для завершения объектно-ориентированного анализа и проектирования (ООАП) в соответствии с заданием лабораторной работы № 6 необходимо смоделировать **статическую структуру** системы тремя диаграммами UML:
1. **Диаграмма классов** (`DV-11`) — уровень классов и интерфейсов C++17 / Qt 6;
2. **Диаграмма компонентов** (`DV-12`) — модульное разбиение на подсистемы, порты и контракты «шар – гнездо»;
3. **Диаграмма развёртывания** (`DV-13`) — физические узлы, исполняемые артефакты дистрибутива Windows x64 и их манифестация в компоненты.

Как организовать разработку, хранение, оформление и сквозную трассировку статических моделей с поведенческими диаграммами (`DV-07`–`DV-10`), описанием дизайна `SDD` и требованиями `SRS v0.2`?

Связанные требования: `C-1`…`C-5`, `REQ-INT-001`…`003`, `REQ-FUNC-001`, `010`…`015`, `REQ-PERF-001`, `002`, `REQ-REL-001`, `002`, `REQ-SEC-001`, `002`, `REQ-OBS-001`, `REQ-COMP-001`…`003`.

## Драйверы решения

* **Точность нотации UML 2.5.1:** необходимость явно отобразить все шесть типов связей между классами, порты и соединители сборки «шар – гнездо» (ball-and-socket) на диаграмме компонентов, а также вложенные папки/библиотеки и отношения манифестации `«manifest»` на диаграмме развёртывания.
* **Текстовое версионирование в Git:** исходники диаграмм должны храниться в читаемом текстовом формате XML для рецензирования в Pull Request.
* **Единый инструмент без платных лицензий:** бесплатный кроссплатформенный редактор (`REQ-COMP-001`, нулевой бюджет).
* **Векторный и растровый экспорт:** PDF без потери качества для отчёта по СТП 01–2024 и PNG для отображения в `sdd.md` на GitHub.

## Рассмотренные варианты

* **Текстовый генератор PlantUML**
* **Коммерческие CASE-инструменты (Enterprise Architect, Visual Paradigm)**
* **Редактор draw.io (diagrams.net) в несжатом XML (`.drawio`) с экспортом в PDF и PNG**

## Итог решения

Выбранный вариант: **Редактор draw.io (diagrams.net) в несжатом XML (`.drawio`) с экспортом в PDF и PNG**.

### Механизмы построения и связи моделей статической структуры

1. **Диаграмма классов (`DV-11`, [Диаграмма классов.drawio](../../uml/FootballCalendar/Диаграмма%20классов.drawio)):**
   - Цветовое разделение по эталонному образцу: библиотечные классы и интерфейсы (`Qt::QMainWindow`, `«interface» ICacheRepository`, `IFootballApiClient`, `INotificationService`) выделены бледно-голубой заливкой (`#E8F4F8`), прикладные классы `FootballCalendar` (`MainWindow`, `CalendarController`, `ConflictDetector`, `SettingsManager`, `Logger`, `SqliteCacheRepository`, `FootballDataApiClient`, `RateLimiter`, `TrayNotifier`) — белой (`#FFFFFF`).
   - В каждом классе указаны три секции (имя со стереотипом, атрибуты с видимостью `-`/`#`/`+` и типами, операции с параметрами, типами возврата, конструкторами `«create»` и модификатором `{final}`).
   - Зафиксированы все ключевые связи UML:
     - **обобщение (наследование):** `MainWindow` → `Qt::QMainWindow`;
     - **реализация интерфейса:** `SqliteCacheRepository` ⇢ `ICacheRepository`, `FootballDataApiClient` ⇢ `IFootballApiClient`, `TrayNotifier` ⇢ `INotificationService`;
     - **композиция (`◆`):** `CalendarController` ◆→ `ConflictDetector`, `FootballDataApiClient` ◆→ `RateLimiter`;
     - **агрегация (`◇`):** `MainWindow` ◇→ `CalendarController`, `CalendarController` ◇→ `ICacheRepository` / `IFootballApiClient` / `INotificationService`;
     - **зависимость (`«use»`):** обращения `CalendarController` и `MainWindow` к `SettingsManager` и `Logger`.
2. **Диаграмма компонентов (`DV-12`, [Диаграмма компонентов.drawio](../../uml/FootballCalendar/Диаграмма%20компонентов.drawio)):**
   - Внутри системной рамки `«system» Футбольный календарь (FootballCalendar)` выделены три подсистемы (`«subsystem»`): «Интерфейс и ОС (UI & System)», «Прикладное ядро (Core & Export)» и «Данные и сеть (Storage & Network)».
   - На границах подсистем размещены **порты**, соединители делегирования к внутренним компонентам (`:MainWindow`, `:SettingsDialog`, `:TrayNotifier`, `:CalendarController`, `:ConflictDetector`, `:SettingsLogger`, `:ExportModule`, `:SqliteCacheRepository`, `:FootballDataApiClient`, `:RateLimiter`) и сборочные коннекторы «шар – гнездо» для контрактов `ICalendarCtrl`, `INotificationService`, `ICacheRepository`, `IFootballApiClient`, а также внешние порты к `SQLite3` и `HTTPS API v4`.
3. **Диаграмма развёртывания (`DV-13`, [Диаграмма развёртывания.drawio](../../uml/FootballCalendar/Диаграмма%20развёртывания.drawio)):**
   - Отражает два физических узла (`«device»`): **«ПК пользователя (Windows 10/11 x64)»** со средой исполнения `«execution environment» Qt 6 Runtime (windeployqt, LGPL v3) & WinAPI` и внешний **«Сервер football-data.org»** (`REST API v4`), соединённые каналом `«HTTPS / TLS» X-Auth-Token`.
   - Показывает реальные артефакты (`«artifact» FootballCalendar-1.0-win64.exe` и `%LOCALAPPDATA%\FootballCalendar\`), вложенные папки (`bin/`, `lib/qt6/`, `translations/`, `data/`, `logs/`, `exports/`), библиотеки (`icalendar_exporter.dll`, `Qt6*.dll`, `qsqlite.dll`), файлы данных (`cache.db`, `settings.ini`, `app.log 3 × 5 МБ`, `*.ics / *.md / *.csv`) и отношения манифестации `«manifest»` к исполняемым компонентам.
4. **Сквозная трассировка:** каждое представление `DV-11`–`DV-13` связано в `sdd.md` v0.5 с требованиями `SRS v0.2`, прецедентами `UC-01`–`UC-14`, поведенческими диаграммами `DV-07`–`DV-10` и записями `ADR-0001`–`ADR-0007`.

## Последствия

### PlantUML

* Хорошо, потому что диаграмма описывается чистым кодом.
* Плохо, потому что автоматическая компоновка не позволяет точно расставить порты, сборочные соединители «шар – гнездо» и вложенные папки/артефакты развёртывания по образцу задания.

### Коммерческие CASE-инструменты

* Хорошо, потому что поддерживают генерацию заготовок кода.
* Плохо, потому что требуют платных лицензий (`REQ-COMP-001`) и хранят модели в бинарных форматах.

### draw.io XML + PDF/PNG

* Хорошо, потому что бесплатно, хранится в открытом XML для Git и обеспечивает 100 % контроль нотации UML 2.5.1.
* Нейтрально, потому что требует поддерживать синхронность файлов `.drawio`, `.pdf` и `.png` при правках.

## Дополнительная информация

* Связанные представления SDD: `DV-11` ([class.png](../../uml/FootballCalendar/images/class.png)), `DV-12` ([component.png](../../uml/FootballCalendar/images/component.png)), `DV-13` ([deployment.png](../../uml/FootballCalendar/images/deployment.png)) в [sdd.md](../../sdd/FootballCalendar/sdd.md).
* Связанные поведенческие модели (ЛР № 5): `DV-07`–`DV-10`, [ADR-0006](0006-uml-behavior-models-drawio.md).
* Связанные архитектурные решения: `ADR-0001`–`ADR-0005`.
