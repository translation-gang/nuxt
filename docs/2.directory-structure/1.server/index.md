---
title: server
head.title: 'server/'
description: Директория server/ используется для регистрации API-маршрутов, серверных маршрутов, мидлвара и другого серверного кода приложения.
navigation.title: Обзор
navigation.icon: i-vscode-icons-folder-type-server
---

Nuxt сканирует директорию `server/`, чтобы зарегистрировать серверные маршруты, мидлвар и другой серверный код приложения, и перезагружает их при изменениях в режиме разработки.

```bash [Структура каталогов]
-| server/
---| api/
-----| hello.ts      # /api/hello
---| routes/
-----| bonjour.ts    # /bonjour
---| middleware/
-----| log.ts        # логирование всех запросов
---| plugins/
-----| setup.ts      # выполняется при запуске сервера
---| utils/
-----| format.ts     # автоимпортируется в серверном коде
---| types/
-----| todo.ts       # автоимпортируемые типы для серверного кода
---| tasks/
-----| db/
-------| seed.ts     # задача `db:seed`
---| assets/
-----| data.json     # включается в сборку сервера, читается в рантайме
```

```ts twoslash [server/api/hello.ts]
import { defineHandler } from 'nuxt/server'

export default defineHandler((event) => {
  return {
    hello: 'world',
  }
})
```

Теперь этот API можно вызывать из страниц и компонентов, на сервере и в браузере:

```vue [app/pages/index.vue]
<script setup lang="ts">
const { data } = await useFetch('/api/hello')
</script>

<template>
  <pre>{{ data }}</pre>
</template>
```

::read-more{to="/docs/guide/going-further/server-imports"}
`nuxt/server` — поверхность импорта для серверных утилит. Она не привязана к конкретной версии h3 или Nitro.
::

## Серверные сборщики

Директорию `server/` обслуживают серверные сборщики на базе Nitro: `@nuxt/nitro-server` (по умолчанию, работает на Nitro v3) и `@nuxt/nitropack-server` (Nitro v2). Некоторые возможности директории, например [серверные плагины](/docs/directory-structure/server/plugins), [задачи](/docs/directory-structure/server/tasks) и [серверные ассеты](/docs/directory-structure/server/assets), существуют только на Nitro и помечены соответствующим образом.

Экспериментальный сборщик `@nuxt/vite-server` не обслуживает директорию `server/` и предупреждает, если она есть в проекте.

:read-more{to="/docs/guide/going-further/builders#serving-server-handlers"}

## Код Vue-приложения и серверный код

::important
Не импортируйте код Vue-приложения (компоненты, composables и другие утилиты, доступные только приложению) в серверные маршруты или утилиты, и не импортируйте серверный код во Vue-приложение.
::

Vue-приложение и сервер собираются отдельно и работают в разных контекстах. Код, нужный обоим, должен находиться в директории [`shared/`](/docs/directory-structure/shared).

:read-more{to="/docs/directory-structure/shared#vue-app-and-server-code" title="Код Vue-приложения и серверный код"}

## Серверный алиас :badge[v4.3]{color="info" size="xs" class="align-middle"}

Можно использовать алиас `#server` для импорта файлов из любой части директории `server/`, независимо от расположения импортирующего файла.

```ts [server/api/users/[id\\]/profile.ts]
import { defineHandler, getRouterParam } from 'nuxt/server'
import { formatUser } from '#server/utils/formatUser'

export default defineHandler((event) => {
  return formatUser(getRouterParam(event, 'id'))
})
```

::note
Алиас `#server` можно использовать только внутри директории `server/`. Импорт из `#server` во Vue-приложении ломает сборку.
::

## TypeScript

Серверный код выполняется в другом контексте, чем Vue-приложение, со своими автоимпортами и типами. Nuxt генерирует `.nuxt/tsconfig.server.json`, который покрывает директорию `server/`, а [`tsconfig.json`](/docs/directory-structure/tsconfig) в корне проекта ссылается на него. Чтобы изменить его настройки, используйте `typescript.serverTsConfig` в `nuxt.config`.

:read-more{to="/docs/guide/concepts/typescript#project-references"}

## Серверные маршруты

Файлы в `server/api/` регистрируются как маршруты с префиксом `/api`, а файлы в `server/routes/` — как маршруты без префикса.

::card-group
  ::card{icon="i-vscode-icons-folder-type-api" title="server/api/" to="/docs/directory-structure/server/api"}
  API-маршруты, параметры маршрутов, HTTP-методы и типовые рецепты запросов и ответов.
  ::
  ::card{icon="i-vscode-icons-folder-type-route" title="server/routes/" to="/docs/directory-structure/server/routes"}
  Серверные маршруты без префикса `/api`, например сгенерированный `/sitemap.xml`.
  ::
::

## Серверный мидлвар

Файлы в `server/middleware/` выполняются при каждом запросе, до подходящего серверного маршрута или страницы.

:read-more{to="/docs/directory-structure/server/middleware"}

## Серверные плагины

Файлы в `server/plugins/` регистрируются как плагины Nitro, которые выполняются один раз при запуске сервера.

:read-more{to="/docs/directory-structure/server/plugins"}

## Серверные утилиты

Экспорты файлов из `server/utils/` автоимпортируются в серверном коде.

:read-more{to="/docs/directory-structure/server/utils"}

## Серверные типы

Типы, экспортируемые из файлов в `server/types/`, автоимпортируются в серверном коде.

:read-more{to="/docs/directory-structure/server/types"}

## Серверные задачи

Файлы в `server/tasks/` определяют задачи Nitro, которые выполняются по запросу или по расписанию.

:read-more{to="/docs/directory-structure/server/tasks"}

## Серверные ассеты

Файлы в `server/assets/` включаются в сборку сервера, который может читать их в рантайме.

:read-more{to="/docs/directory-structure/server/assets"}

## Конфигурация Nitro

При серверном сборщике на базе Nitro ключ `nitro` в `nuxt.config` напрямую настраивает Nitro, включая его KV-хранилище.

::read-more{to="/docs/guide/nitro"}
Подробнее о конфигурации Nitro, сборщиках Nitro и хранилище — в руководстве по Nitro.
::
