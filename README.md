# UI Components

Экспериментальная UI-библиотека общего назначения в эстетике технологичного олдскула: системная типографика, компактные прямоугольные компоненты, чёткие границы, нейтральная палитра и функциональный цвет. Цель — современное поведение при минимальной собственной реализации.

Реализованы все 22 компонента: 13 на UI SDK, 9 на HTML/CSS; 64 публичных экспорта и CSS-контракт Typography. Исходники и общая демонстрация находятся в `main`. Эксперимент завершён 04.12.2026: итоговая регрессия успешна, все 10 критериев подтверждены в согласованном объёме, заключение утверждено в [#35](https://github.com/levbortov/ui-components/issues/35).

Основания: [ТЗ #12](https://github.com/levbortov/ui-components/issues/12), [карта #15](https://github.com/levbortov/ui-components/issues/15), [визуальная система #17–#19](https://github.com/levbortov/ui-components/issues/19), [архитектура #20](https://github.com/levbortov/ui-components/issues/20) и [#21](https://github.com/levbortov/ui-components/issues/21).

## Запуск

Требуются Git, npm и Node.js `^20.19.0 || >=22.12.0` (для воспроизведения проверок рекомендуется Node.js 22). Версии закреплены в package.json и package-lock.json: Svelte 5.59.2, @ui-sdk/core и @ui-sdk/svelte 0.1.0-beta.19, TypeScript 5.9.3, Vite 7.3.8, @sveltejs/vite-plugin-svelte 6.2.1, svelte-check 4.7.9. Отдельные backend, API-ключи и переменные окружения не нужны.

```sh
git clone https://github.com/levbortov/ui-components.git
cd ui-components
npm ci
npm run check
npm run build
npm run dev
```

Откройте адрес Vite из терминала (обычно http://localhost:5173/). Для просмотра production-сборки остановите dev-сервер и выполните `npm run preview` (обычно http://localhost:4173/). Команда `npm ls @ui-sdk/core @ui-sdk/svelte svelte --all` позволяет сверить разрешённые версии.

Workspace console содержит настройки, предпочтения, обзор/активность, действия, заметку, локальный сценарий проверки и индекс Component catalog со всеми 22 позициями. Обе формы при Reset возвращают сохранённые значения и очищают валидацию. Dialog Apply сохраняет имя и доступ, Cancel отбрасывает изменения; сохранённые уведомления остаются неизменными. Демонстрационные данные только в памяти и теряются при перезагрузке.

## Использование исходников

- `src/lib/index.ts` — публичная точка входа (64 экспорта).
- `src/lib/styles/index.css` — общая CSS-точка входа: tokens.css и base.css.
- `src/lib/components/` — нативные компоненты, тонкие Svelte-обёртки SDK и их CSS.
- `src/App.svelte`, `src/main.ts` — демонстрационное приложение, не библиотечный API.

Подключите общую CSS-точку входа один раз до компонентов (в `src/main.ts` она уже подключена). Например, в Svelte-файле внутри `src/`:

```svelte
<script lang="ts">
  import { Field, FieldLabel, Input, FieldError, Button } from './lib';
  let name = $state('');
</script>

<form class="ui-typography" onsubmit={(event) => event.preventDefault()}>
  <Field name="name">
    <FieldLabel>Name</FieldLabel>
    <Input bind:value={name} required />
    <FieldError match="valueMissing">Enter a name.</FieldError>
  </Field>
  <Button variant="primary" type="submit">Save</Button>
</form>
```

Пример демонстрирует композицию и привязку значения, а не сохранение на сервер. Разметка, внешняя компоновка, данные и состояние операций принадлежат приложению. Визуальные части принимают штатные props, class/style и применимое содержимое; поведение SDK не подменяется.

## Каталог и точки входа

| Группа / компонент | Основа | Публичные экспорты или CSS |
|---|---|---|
| Button | HTML | Button |
| Input | SDK | Input |
| Textarea | SDK | Textarea |
| Checkbox | SDK | Checkbox |
| Radio Group | SDK | RadioGroup, Radio |
| Switch | SDK | Switch |
| Select | SDK | Select, SelectTrigger, SelectValue, SelectContent, SelectItem |
| Slider | SDK | Slider, SliderControl, SliderTrack, SliderIndicator, SliderThumb, SliderValue |
| Field | SDK | Field, FieldLabel, FieldDescription, FieldError |
| Tabs | SDK | Tabs, TabsList, TabsTab, TabsPanel |
| Dropdown Menu | SDK | Menu, MenuTrigger, MenuContent, MenuItem |
| Dialog | SDK | Dialog, DialogTrigger, DialogBackdrop, DialogContent, DialogTitle, DialogDescription, DialogClose |
| Popover | SDK | Popover, PopoverTrigger, PopoverContent, PopoverTitle, PopoverDescription, PopoverClose |
| Tooltip | SDK | Tooltip, TooltipTrigger, TooltipContent |
| Typography | CSS | .ui-typography, .ui-text-small, .ui-text-muted, .ui-text-numeric |
| Separator | HTML | Separator |
| Badge | HTML | Badge |
| Table | HTML | Table, TableCaption, TableHeader, TableBody, TableRow, TableHead, TableCell |
| Card | HTML | Card, CardHeader, CardContent, CardFooter |
| Alert | HTML | Alert, AlertTitle, AlertDescription |
| Progress | HTML | Progress |
| Spinner | CSS | Spinner |

### Контракты использования

**Управление и ввод.** Button — primary/secondary, нативные type/disabled; по умолчанию secondary и type=button. Для загрузки используйте декоративный Spinner с текстом/статусом, сохраняйте ширину кнопки, блокируйте повторное действие по необходимости. Input/Textarea: bind:value, defaultValue, required, readonly/disabled; Textarea — вертикальное изменение размера, без обязательного autoResize. Field связывает label, описание и ошибку с контролом, включая required. Звёздочка обязательности может входить в доступное имя; required/aria-required также передаётся SDK. Checkbox: bind:checked, defaultChecked, включая indeterminate. RadioGroup: bind:value/defaultValue, Radio value и доступное имя; Switch: bind:checked/defaultChecked, name/value и label. Для Select используйте одинаковые значения и штатные Trigger/Value/Content/Item; для Slider — Control > Track > Indicator + Thumb, Value внутри Slider, min/max/step, defaultValue/bind:value и имя через Field или aria-label. Проверенный объём Slider — одна горизонтальная ручка.

**Навигация и перекрытия.** Tabs: одинаковые value у Tab и Panel, defaultValue/bind:value; именуйте TabsList. Недоступная вкладка SDK может получать фокус, но не выбирается. Menu — действия (onSelect, disabled), не замена Select. Dialog — модальная область с Title, Description, Close, Backdrop; SDK обеспечивает фокус и закрытие, CSS — центрирование и внутреннюю прокрутку. Popover — интерактивный контент с именем/описанием; Menu/Popover в демонстрации используют presentation="popover". Tooltip — короткий неинтерактивный текст по hover/focus; type="description" для уже именованной кнопки. Escape и возврат фокуса принадлежат SDK. Корни Select, Dialog, Tabs, Menu, Popover, Tooltip переэкспортируются из SDK.

**Информация.** Typography — opt-in CSS для семантической разметки; внешние интервалы задаёт потребитель. Separator: orientation horizontal/vertical, decorative для чисто визуального разделения. Badge: neutral/success/warning/danger, явный текст статуса. Table: нативная семантика, caption и scope; numeric на Head/Cell выравнивает числа и включает tabular-nums. Для широких данных — именованная прокручиваемая область `<div class="ui-table-scroll" tabindex="0" role="region" aria-label="...">`. Card — свободная композиция; используйте нативные заголовки и при необходимости role/aria-labelledby для региона.

**Обратная связь.** Alert: neutral/success/warning/danger; статическим сообщениям не нужен live role, несрочным динамическим — role=status, срочным — заранее существующий role=alert. Progress: нативный progress, max=100 по умолчанию, value от 0 до max; отсутствие value означает неопределённость, требуется доступное имя и понятный текст. Spinner: CSS 16px, currentColor, 800ms, статичный знак при reduced-motion; по умолчанию видимый label и role=status, decorative скрывает индикатор от accessibility tree. Состояние загрузки контролирует приложение.

## Стилизация и дизайн-токены

50 CSS custom properties определены в `src/lib/styles/tokens.css`. Слои: ui-sdk → ui-base → ui-components. CSS вне слоёв потребителя и inline style могут переопределять библиотечные значения. Например, подключённый после общего CSS файл приложения:

```css
:root {
  --ui-accent: #246B45;
  --ui-space-8: 3rem;
}
```

В проверенных сценариях это меняет акцент и минимальный размер соответствующих контролов без редактирования их исходников. Для локального варианта задайте переменные на контейнере; при переносе popup через SDK container в body учитывайте наследование по реальному DOM и при необходимости задавайте токены на самом popup. Размеры в rem зависят от корневого шрифта. Базовая геометрия: контрол 32px, индикатор 16px, target 24px при root=16px; focus 2px + offset 2px; Arial 14/20. Invalid имеет приоритет над hover для границы, open и dragging сохраняют выбранную заливку; disabled подавляет интерактивные состояния.

## Ресурсы

Основной production JS/CSS после исправлений #34: 132556/5043 B gzip (137599 B суммарно); отдельный sheet JS — 14027 B gzip, не загружался при проверенных первых открытиях и действиях Dialog/Menu/Popover. Сжатие gzip level 9; полный отчёт [#33](https://github.com/levbortov/ui-components/issues/33) и повторные размеры [#34](https://github.com/levbortov/ui-components/issues/34).

Tree shaking JavaScript работает; Vite может сохранять CSS других экспортируемых компонентов через общий barrel. Если приложение использует лишь небольшой набор компонентов, при работе с исходниками возможен прямой импорт уже существующего файла вместо общего barrel:

```ts
import './lib/styles/index.css';
import Button from './lib/components/button.svelte';
```

В [диагностике #33](https://github.com/levbortov/ui-components/actions/runs/47274130389) одинаковый Button-only пример: CSS 4383 → 1312 B gzip (−70,1%), JS 18518 → 18486 B. Это локальная оптимизация частичного потребления, не уменьшение полной демонстрации. Для составных SDK-компонентов используйте штатный корень SDK и необходимые визуальные части; не подменяйте поведение. Новые entry points, зависимости и принудительное разбиение бандла не вводились.

## Проверки и ограничения

Проверенная версия кода: [782b8bc](https://github.com/levbortov/ui-components/commit/782b8bcdce13d6759552863588ff88ab12c53908). [Итоговый прогон #34](https://github.com/levbortov/ui-components/actions/runs/47276577616): npm ci, npm ls, check (0 ошибок/предупреждений), build, dev и preview; 54/54 автоматизированных сценария (27 Chromium, 27 Firefox), 8 axe-core сканирований по выбранным WCAG A/AA правилам без violations/incomplete. Проверены 22 позиции, 64 экспорта, 50 токенов, формы, сочетания состояний, композиция, клавиатура, фокус, контраст, forced-colors/reduced-motion, 320/390px при 200% root font-size. [Матрица каталога #32](https://github.com/levbortov/ui-components/issues/32), [производительность и доступность #33](https://github.com/levbortov/ui-components/issues/33), [исправления #34](https://github.com/levbortov/ui-components/issues/34), [итоговое заключение #35](https://github.com/levbortov/ui-components/issues/35).

Ограничения: независимый ручной интерактивный проход всех компонентов не проводился. По явно согласованной редакции K3 автоматизированные браузерные взаимодействия и визуальная оценка достаточны для приёмки эксперимента; они не выдаются за ручное тестирование. Не проверены реальные экранные дикторы, Safari/WebKit, физический touch, native zoom, полевые метрики и все комбинации props. Не заявляется полное соответствие WCAG. Лабораторная производительность #33 измерена на предыдущем коммите, размеры ресурсов после #34 измерены отдельно. Подменю, sheet-варианты, data menu, multi-thumb/vertical Slider вне обязательного объёма проверки.

Проект — один визуальный язык и один frontend-фреймворк. Нет публикации npm-пакета, второго headless-слоя, Storybook, постоянного CI/CD и автоматизации релизов. Временные тестовые workflow и инструменты находятся вне main. Итоговая приёмка завершена; утверждённые критерии и доказательства — в #12 и #35.

## Статическая демонстрация

Сборка с `npm run build -- --base=/ui-components/` проверена по целевому пути и сохранена в [gh-pages](https://github.com/levbortov/ui-components/tree/gh-pages). [Прогон сборки и smoke test](https://github.com/levbortov/ui-components/actions/runs/47277930034). Для публикации через GitHub Pages требуется активировать Deploy from a branch → gh-pages → / (root), если это ещё не сделано. Целевой адрес: https://levbortov.github.io/ui-components/. Доступность публичного URL на момент подготовки сборки не была подтверждена; локальная демонстрация проверена. Публикация не является дополнительным критерием K9.
