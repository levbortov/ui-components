# UI Components

Экспериментальная UI-библиотека. Архитектура: [#20](https://github.com/levbortov/ui-components/issues/20), [#21](https://github.com/levbortov/ui-components/issues/21).

## Статус

Технический фундамент проверен в рамках [#22](https://github.com/levbortov/ui-components/issues/22). Точные версии и package-lock.json зафиксированы. [Проверка GitHub Actions](https://github.com/levbortov/ui-components/actions/runs/47058783643) подтвердила чистую установку, разрешение SDK, проверку типов (0 ошибок и предупреждений), сборку и запуск dev/production в Chromium. Подтверждены 50 CSS-токенов, объявление порядка слоёв и базовая типографика. Диагностическое поле использует SDK непосредственно, не является реализацией библиотечного компонента.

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

Установка из зафиксированного lockfile выполняется через npm ci. Для проверки production-сборки: npm run preview. Проверка поведения, доступности и производительности компонентов — следующий этап. Одноразовая проверка выполнялась в отдельной диагностической ветке; постоянный workflow в main не добавлен.

## Структура

- src/lib/index.ts — публичные экспорты (пока пуст).
- src/lib/styles/index.css — общая CSS-точка входа; tokens.css содержит 50 токенов, base.css — opt-in Typography.
- src/lib/components/ — будущие компоненты; папка появится с первой реализацией, без пустых заготовок.
- src/App.svelte и src/main.ts — диагностическое демонстрационное приложение, не часть API библиотеки.

Подключать общую CSS-точку входа до компонентов. Потребитель управляет внешней компоновкой. Поведение SDK не переопределяется.
