---
title: 'Структура директорий Nuxt'
description: 'Узнайте о структуре директорий приложения Nuxt и о том, как её использовать.'
navigation: false
---

У приложений Nuxt есть определённая структура директорий, которая используется для организации кода. Эта структура сделана понятной и единообразной.

## Корневая директория

Корневая директория приложения Nuxt — это директория, в которой находится файл `nuxt.config.ts`. Этот файл служит для настройки приложения Nuxt.

## Директория app

Директория `app/` — основная директория приложения Nuxt. В ней находятся поддиректории:
- [`assets/`](/docs/directory-structure/app/assets): ресурсы сайта, которые обрабатывает сборщик (Vite или webpack)
- [`components/`](/docs/directory-structure/app/components): Vue-компоненты приложения
- [`composables/`](/docs/directory-structure/app/composables): ваши Vue-композаблы
- [`layouts/`](/docs/directory-structure/app/layouts): Vue-компоненты-обёртки для страниц, избегают повторного рендеринга между страницами
- [`middleware/`](/docs/directory-structure/app/middleware): выполнение кода перед переходом на маршрут
- [`pages/`](/docs/directory-structure/app/pages): файловая маршрутизация для создания маршрутов в приложении
- [`plugins/`](/docs/directory-structure/app/plugins): Vue-плагины и другое при создании приложения Nuxt
- [`utils/`](/docs/directory-structure/app/utils): функции, доступные в компонентах, композаблах и страницах

В этой директории также есть отдельные файлы:
- [`app.config.ts`](/docs/directory-structure/app/app-config): реактивная конфигурация приложения
- [`app.vue`](/docs/directory-structure/app/app): корневой компонент приложения Nuxt
- [`error.vue`](/docs/directory-structure/app/error): страница ошибки приложения Nuxt
- [`spa-loading-template.html`](/docs/directory-structure/app/spa-loading-template): экран загрузки, показываемый при инициализации страницы с клиентским рендерингом (`ssr: false`)

## Директория public

Директория [`public/`](/docs/directory-structure/public) содержит публичные файлы приложения Nuxt. Файлы из неё отдаются по корневому пути и не обрабатываются сборкой.

Подходит для файлов, которым нужно сохранить имя (например, `robots.txt`) _или_ которые редко меняются (например, `favicon.ico`).

## Директория server

Директория [`server/`](/docs/directory-structure/server) содержит серверный код приложения Nuxt. В ней находятся поддиректории:
- [`api/`](/docs/directory-structure/server/api): API-маршруты приложения с префиксом `/api`
- [`routes/`](/docs/directory-structure/server/routes): серверные маршруты приложения без префикса (например, сгенерированный `/sitemap.xml`)
- [`middleware/`](/docs/directory-structure/server/middleware): код, выполняемый на каждом запросе к серверным маршрутам или страницам до их обработки
- [`plugins/`](/docs/directory-structure/server/plugins): регистрируют плагины Nitro, которые выполняются один раз при старте сервера
- [`utils/`](/docs/directory-structure/server/utils): функции, автоматически импортируемые в серверном коде
- [`types/`](/docs/directory-structure/server/types): типы, автоматически импортируемые в серверном коде
- [`tasks/`](/docs/directory-structure/server/tasks): задачи Nitro, выполняемые по запросу или по расписанию
- [`assets/`](/docs/directory-structure/server/assets): файлы, входящие в сборку сервера, которые серверный код может читать во время выполнения

## Директория shared

Директория [`shared/`](/docs/directory-structure/shared) содержит общий код для приложения Nuxt и сервера Nitro. Этот код можно использовать и во Vue-приложении, и на сервере Nitro.

## Директория test

Директория [`test/`](/docs/directory-structure/test) — рекомендуемое место для тестов приложения (юнит-тестов, тестов Nuxt runtime и end-to-end). Подробнее о структуре и настройке см. [Организация тестов](/docs/getting-started/testing#organizing-your-tests).

## Директория content

Директория [`content/`](/docs/directory-structure/content) подключается модулем [Nuxt Content](https://content.nuxt.com). Используется для файлового CMS на основе Markdown.

## Директория modules

Директория [`modules/`](/docs/directory-structure/modules) содержит локальные модули приложения Nuxt. Модули расширяют функциональность приложения.

## Директория layers

Директория [`layers/`](/docs/directory-structure/layers) позволяет организовывать и переиспользовать код, компоненты, композаблы и конфигурации. Слои из этой директории автоматически подключаются в проекте.

## Файлы Nuxt

- Файл [`nuxt.config.ts`](/docs/directory-structure/nuxt-config) — основная конфигурация приложения Nuxt
- Файл [`.nuxtrc`](/docs/directory-structure/nuxtrc) — альтернативный синтаксис конфигурации (удобен для глобальных настроек)
- Файл [`.nuxtignore`](/docs/directory-structure/nuxtignore) — исключение файлов из корня на этапе сборки
