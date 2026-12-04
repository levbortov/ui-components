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


## Компоненты обратной связи (#28)

- `Alert`, `AlertTitle`, `AlertDescription`: нативные контейнеры и свободные snippets; `variant="neutral" | "success" | "warning" | "danger"`. Статические сообщения не получают live role автоматически. Для динамического несрочного сообщения используйте `role="status"`, для срочного — заранее существующий контейнер `role="alert"`; не назначайте alert всем красным сообщениям. Передавайте явный текст статуса.
- `Progress`: нативный `progress`, `max` по умолчанию 100, `value` в диапазоне 0..max; отсутствие value означает неизвестный прогресс. Обязательно доступное имя через label/for или aria-label. Неизвестный прогресс — пустой контрастный пунктирный трек без ложного заполнения; сопровождайте видимым текстом о неопределённости. Оформление WebKit/Blink и Firefox отдельно, без SDK.
- `Spinner`: CSS-индикатор 16px, currentColor, 800ms linear infinite; reduced-motion оставляет статичный знак. По умолчанию видимый `label="Loading…"` в role=status; `decorative` скрывает от accessibility tree и оставляет только знак. Для вложения в Button используйте decorative и доступный текст/отдельный status. Пример сохраняет место под индикатор, отключает повторное действие только на время активной операции, не меняет Button API. Состояние загрузки контролирует приложение, а не библиотека.

Все компоненты передают class/style и применимые нативные атрибуты. Примеры — раздел Feedback; прогресс и проверка локально симулируются кнопками, без внешних запросов.

[Проверка #28](https://github.com/levbortov/ui-components/actions/runs/47198580077): npm ci, проверка типов (0 ошибок/предупреждений), build, 18/18 сценариев в Chromium и Firefox. Проверены статические и динамические сообщения, нативный progress, движение и reduced-motion, forced-colors, стабильность размера Button, переопределение CSS и регрессия существующих компонентов.


## Компоненты управления и ввода (#29)

- `Textarea`: SDK textarea, `bind:value`, `defaultValue`, rows, readOnly, disabled, required, Field; минимальная высота 80px, вертикальное изменение размера. Автоизменение размера не включено по умолчанию.
- `RadioGroup` и `Radio`: SDK radio, `bind:value`/defaultValue, name, required, disabled; Radio получает value и доступное имя (например, через label); внутренний RadioIndicator уже оформлен. Группа именуется через Field или aria-label/aria-labelledby.
- `Switch`: SDK switch, `bind:checked`/defaultChecked, name, value, disabled; SwitchThumb встроен. Передавайте доступное имя через label или aria-label. Нативная форма обрабатывается SDK.
- `Slider`, `SliderControl`, `SliderTrack`, `SliderIndicator`, `SliderThumb`, `SliderValue`: SDK slider; композиция Control > Track > Indicator + Thumb, Value внутри Slider. В эксперименте проверяется один горизонтальный thumb; min/max/step, defaultValue и bind:value (SDK принимает number или number[]), name; имя через Field или aria-label на SliderThumb. Не заменять встроенные позиционирование, range input, обработчики и form integration. Диапазоны с несколькими ручками и вертикальная ориентация вне обязательного объёма проверки.

Все визуальные части передают class/style и штатные SDK props; логика остаётся в SDK. Демонстрация — Controls and input, форма Workspace preferences, основные состояния.

[Проверка #29](https://github.com/levbortov/ui-components/actions/runs/47202849951): npm ci, check (0 ошибок/предупреждений), build и 20/20 браузерных сценариев в Chromium/Firefox. Проверены семантика, привязки, значения FormData, сброс, клавиатура, перетаскивание Slider, визуальная геометрия, узкий экран, forced-colors и регрессия пилота.


## Навигация и всплывающие элементы (#30)

- `Tabs`, `TabsList`, `TabsTab`, `TabsPanel`: корень SDK, одинаковые value вкладки и панели, defaultValue или bind:value. Именуйте список через aria-label/aria-labelledby. Выбор отмечается устойчивой линией 2px; клавиатурная навигация и скрытие панелей принадлежат SDK.
- `Menu`, `MenuTrigger`, `MenuContent`, `MenuItem`: меню действий, onSelect на пункте, disabled; не использовать для выбора значения формы вместо Select. Пример использует presentation="popover".
- `Popover`, `PopoverTrigger`, `PopoverContent`, `PopoverTitle`, `PopoverDescription`, `PopoverClose`: интерактивная область с именем и описанием, штатные позиционирование и закрытие SDK; пример включает Input и вложенное Menu.
- `Tooltip`, `TooltipTrigger`, `TooltipContent`: короткий неинтерактивный текст, hover/focus, Escape. Для подписанной кнопки используйте type="description"; пример — задержка 250ms.

Корни переэкспортируются из SDK, визуальные части передают props/class/style. SDK container позволяет выбрать место портала; локальные токены наследуются только по фактическому DOM, при переносе в body переопределяйте их явно на контенте. Сложные варианты (подменю, sheet, data menu) не входят в обязательный объём эксперимента. Примеры — Navigation and overlays.

[Проверка #30](https://github.com/levbortov/ui-components/actions/runs/47267777000): npm ci, проверка типов (0 ошибок/предупреждений), production build, 16/16 сценариев Chromium/Firefox. Недоступная вкладка SDK может получать фокус, но не выбирается; это штатное поведение. Проверены автоматическая и ручная активация вкладок, действия меню, вложенные области, Escape, возврат фокуса, клик за пределами Popover, Tooltip по hover/focus, порталы и узкий экран. Диагностические workflow не включены в main.
