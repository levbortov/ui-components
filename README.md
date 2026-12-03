# UI Components

Экспериментальная UI-библиотека. Архитектура: [#20](https://github.com/levbortov/ui-components/issues/20), [#21](https://github.com/levbortov/ui-components/issues/21).

## Статус

Технический фундамент проверен в рамках [#22](https://github.com/levbortov/ui-components/issues/22). Точные версии и package-lock.json зафиксированы. [Проверка GitHub Actions](https://github.com/levbortov/ui-components/actions/runs/47058783643) подтвердила чистую установку, разрешение SDK, проверку типов (0 ошибок и предупреждений), сборку и запуск dev/production в Chromium. Подтверждены 50 CSS-токенов, объявление порядка слоёв и базовая типографика. Реализованы шесть пилотных компонентов: Button, Input, Field, Checkbox, Select и Dialog. [Проверка пилота](https://github.com/levbortov/ui-components/actions/runs/47062890501) подтвердила npm ci, типизацию без ошибок и предупреждений, сборку и наличие всех шести компонентов в DOM Chromium. Комплексная проверка поведения, доступности и производительности — #25.

## Требования

Node.js 20.19+ в ветке 20 либо 22.12+; npm. Для повторной проверки рекомендуется Node.js 22.

## Установка и проверка

```sh
npm ci
npm ls @ui-sdk/core @ui-sdk/svelte svelte --all
npm run check
npm run build
npm run dev
```

Установка из зафиксированного lockfile выполняется через npm ci. Для проверки production-сборки: npm run preview. Комплексная проверка поведения, доступности и производительности компонентов — #25. Одноразовая проверка выполнялась в отдельной диагностической ветке; постоянный workflow в main не добавлен.

## Структура

- src/lib/index.ts — публичные экспорты компонентов и составных частей.
- src/lib/styles/index.css — общая CSS-точка входа; tokens.css содержит 50 токенов, base.css — opt-in Typography.
- src/lib/components/ — пилотные компоненты и локальные CSS-файлы.
- src/App.svelte и src/main.ts — демонстрационное приложение, не часть API библиотеки.

Подключать общую CSS-точку входа до компонентов. Потребитель управляет внешней компоновкой. Поведение SDK не переопределяется.

## Пилот (#24)

Демонстрация: Workspace settings, форма с нативной отправкой и сбросом, отдельный диалог редактирования с вложенным Select и образцы состояний. Данные локальные, без сервера. Публичный API импортируется из `src/lib/index.ts`; управляющие корни Select и Dialog переэкспортируются напрямую из SDK, визуальные части стилизованы тонкими обёртками.

Smoke test не заменяет комплексную проверку #25. Диагностический workflow хранится только в ветке pilot-24.


## Корректировка пилота (#26)

Dialog центрируется относительно viewport, сохраняет внутреннюю прокрутку и поведение SDK. Демонстрационная форма разделяет сохранённые и редактируемые значения: Apply обновляет общие имя и уровень доступа, сохраняет ранее сохранённое состояние уведомлений, Cancel отбрасывает редактирование, Reset возвращает сохранённые значения и очищает состояние валидации. Reset и Apply пересоздают только контролы основной формы для очистки состояния Field, не переопределяя логику SDK. Образцы Button и Checkbox приведены к базовой плотности.

[Повторная проверка](https://github.com/levbortov/ui-components/actions/runs/47078245052): 14 регрессионных сценариев и 2 дополнительные проверки в Chromium/Firefox успешны; npm ci, check, build успешны. Ограничения аудита #25 сохраняются. Диагностические workflow и временные зависимости не входят в main.


## Компоненты отображения информации (#27)

После подключения общей CSS-точки входа Typography доступна через `.ui-typography` на контейнере семантической разметки (h1–h6, p, ul/ol, strong/em, code/pre, small, a, blockquote). Внутри неё доступны `.ui-text-small`, `.ui-text-muted`, `.ui-text-numeric`. Никакой JS-обёртки Typography не требуется; внешние интервалы определяет потребитель.

- `Separator`: `orientation="horizontal" | "vertical"` (horizontal по умолчанию), `decorative` (false по умолчанию). Смысловой горизонтальный — hr; смысловой вертикальный — role=separator с aria-orientation; декоративный скрыт из accessibility tree.
- `Badge`: `variant="neutral" | "success" | "warning" | "danger"` (neutral по умолчанию); передавайте явный текст статуса, не только цвет.
- `Table`, `TableCaption`, `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell` — нативные элементы; задавайте scope на заголовках и caption для доступного имени. `numeric` на TableHead/TableCell выравнивает числа по inline-end и включает tabular-nums. Для широких данных по необходимости оберните таблицу в `<div class="ui-table-scroll" tabindex="0" role="region" aria-label="...">`; не превращайте таблицу в spreadsheet.
- `Card`, `CardHeader`, `CardContent`, `CardFooter` — div-контейнеры со свободным содержимым. Заголовок задаётся нативным h2/h3 и т. п.; при необходимости именованного региона задайте role и aria-labelledby на Card.

Все части передают нативные атрибуты, class/style и children (кроме пустого Separator). Статические компоненты не добавляют интерактивные состояния или собственную JS-логику. Примеры — раздел Information display демонстрационной страницы.

[Проверка #27](https://github.com/levbortov/ui-components/actions/runs/47191631107): npm ci, check (0 ошибок/предупреждений), build, 16/16 сценариев в Chromium/Firefox, включая семантику, геометрию, переопределение стилей, узкий экран и регрессию пилота. В демонстрации намеренно сохранён tabindex=0 у именованной области горизонтальной прокрутки для клавиатурного доступа.
