---
title: 'Структура каталогов Nuxt'
description: 'Как устроены папки Nuxt-приложения и как ими пользоваться.'
navigation: false
---

У Nuxt есть соглашённая структура каталогов: так проще ориентироваться и держать проект единообразным.

## Корень проекта

Корень — это каталог с файлом `nuxt.config.ts`. В нём задаётся конфигурация приложения.

## Каталог приложения

Связано с универсальным (клиент+сервер) приложением:

- [`assets/`](/docs/directory-structure/assets): ресурсы, которые обрабатывает сборщик (Vite или webpack)
- [`components/`](/docs/directory-structure/components): Vue-компоненты
- [`composables/`](/docs/directory-structure/composables): композаблы Vue
- [`layouts/`](/docs/directory-structure/layouts): обёртки страниц без лишнего перемонтирования при навигации
- [`middleware/`](/docs/directory-structure/middleware): код до перехода на маршрут
- [`pages/`](/docs/directory-structure/pages): файловая маршрутизация
- [`plugins/`](/docs/directory-structure/plugins): плагины Vue и другое при старте приложения
- [`utils/`](/docs/directory-structure/utils): утилиты для компонентов, композаблов и страниц

Отдельные файлы:

- [`app.config.ts`](/docs/directory-structure/app-config): реактивная конфигурация приложения
- [`app.vue`](/docs/directory-structure/app): корневой компонент
- [`error.vue`](/docs/directory-structure/error): страница ошибок

## `public/`

[`public/`](/docs/directory-structure/public) — статика без обработки сборщиком: отдаётся с корня сайта. Подходит для `robots.txt`, `favicon.ico` и других файлов с фиксированными именами.

## `server/`

[`server/`](/docs/directory-structure/server) — серверный код:

- [`api/`](/docs/directory-structure/server#server-routes): API-маршруты
- [`routes/`](/docs/directory-structure/server#server-routes): серверные маршруты (например динамический `/sitemap.xml`)
- [`middleware/`](/docs/directory-structure/server#server-middleware): до обработки серверного маршрута
- [`plugins/`](/docs/directory-structure/server#server-plugins): при старте Nitro-сервера
- [`utils/`](/docs/directory-structure/server#server-utilities): утилиты для серверного кода

## `shared/`

[`shared/`](/docs/directory-structure/shared) — код, общий для Vue-приложения и сервера Nitro.

## `content/`

[`content/`](/docs/directory-structure/content) используется вместе с модулем [Nuxt Content](https://content.nuxt.com) — файловой CMS на Markdown.

## `modules/`

[`modules/`](/docs/directory-structure/modules) — локальные модули, расширяющие Nuxt.

## `layers/`

[`layers/`](/docs/directory-structure/layers) — переиспользуемые слои: код, компоненты, композаблы и конфигурация; слои из этой папки подключаются автоматически.

## Файлы Nuxt

- [`nuxt.config.ts`](/docs/directory-structure/nuxt-config) — основная конфигурация
- [`package.json`](/docs/directory-structure/package) — зависимости и скрипты
- [`tsconfig.json`](/docs/directory-structure/tsconfig) — настройки TypeScript (часто расширяет сгенерированный `.nuxt/tsconfig.json`)
- [`.nuxtrc`](/docs/directory-structure/nuxtrc) — альтернативный формат (удобно для глобальных настроек)
- [`.nuxtignore`](/docs/directory-structure/nuxtignore) — исключения в корне на этапе сборки
