---
title: 'Nitro'
description: 'Используйте возможности, которые предоставляет только Nitro, и узнайте, как Nuxt настраивает Nitro за вас.'
navigation.title: 'Обзор'
---

:badge[Nitro]{color="neutral" size="xs" class="align-middle"} Страницы этого раздела описывают возможности, которые существуют, только когда Nuxt работает на [Nitro](https://nitro.build) — серверном движке серверного сборщика по умолчанию. Они не относятся к `@nuxt/vite-server`, который не обслуживает каталог `server/`.

## Возможности, доступные только в Nitro

Утилиты из [`nuxt/server`](/docs/guide/going-further/server-imports) не привязаны к Nitro, а серверные маршруты и серверный middleware работают на обоих серверных сборщиках Nitro. Некоторые возможности существуют только в Nitro:

- [Хранилище KV](/docs/guide/nitro/storage)
- [Кэшируемые обработчики и функции](/docs/guide/nitro/cache) и правила маршрутов кэширования, с которыми они делят кэш
- [WebSockets](/docs/guide/nitro/websocket)
- [SQL-базы данных](/docs/guide/nitro/database)
- [Собственные обработчики ошибок](/docs/guide/nitro/error-handler) и runtime-хук `error`
- [Метаданные маршрутов и генерация OpenAPI](/docs/guide/nitro/route-meta)
- [Задачи](/docs/directory-structure/server/tasks)
- [Серверные ассеты](/docs/directory-structure/server/assets)
- [Серверные плагины](/docs/directory-structure/server/plugins) и runtime-хуки Nitro
- [Пресеты развёртывания](/docs/getting-started/deployment)
- [Параметры пререндера, доступные только в Nitro](#prerendering), в `nitro.prerender`, например `ignoreStatusCodes`

Предпочитайте `nuxt/server`, когда его хватает для ваших задач. Импорты из `nitro` и `nitro/*`, а также большинство опций под ключом `nitro` привязывают ваш код к Nitro, а иногда и к конкретной мажорной версии Nitro:

| Серверный сборщик | Nitro | Возможности, доступные только в Nitro |
| --- | --- | --- |
| `@nuxt/nitro-server` (по умолчанию) | Nitro v3 | Импортируются из `nitro` и `nitro/*`, как показано на этих страницах |
| `@nuxt/nitropack-server` | Nitro v2 | Импортируются из `nitropack/runtime`, с именами для Nitro v2, отмеченными на каждой странице |
| `@nuxt/vite-server` (экспериментальный) | Нет | Недоступны, так как `server/` не обслуживается |

::tip
Если вы пишете модуль, см. [Совместимость с сервером](/docs/guide/modules/server-compatibility) о том, как писать серверный код, работающий на любом серверном сборщике.
::

## Ключ `nitro`

Ключ `nitro` в `nuxt.config` позволяет задавать опции Nitro напрямую. Его тип зависит от используемого серверного сборщика: опции Nitro v3 с `@nuxt/nitro-server` и опции Nitro v2 с `@nuxt/nitropack-server`. `@nuxt/vite-server` читает только `nitro.output.dir`, `nitro.static` и `nitro.prerender`.

::warning
Это продвинутая опция. Собственная конфигурация может повлиять на production-развёртывания, так как интерфейс конфигурации может меняться со временем при обновлении Nitro в semver-minor версиях Nuxt.
::

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  nitro: {
    preset: 'node-server',
  },
})
```

Nuxt сам задаёт ряд опций Nitro, они описаны в разделе [Как Nuxt настраивает Nitro](#how-nuxt-configures-nitro). Об остальных опциях см. [справочник конфигурации Nitro](https://nitro.build/config).

Модуль может изменить конфигурацию Nitro в хуке [`nitro:config`](/docs/api/advanced/hooks#nuxt-hooks-build-time) и получить доступ к экземпляру Nitro в хуке `nitro:init` или через [`useNitro()`](/docs/api/kit/server).

## Выбор мажорной версии Nitro

По умолчанию Nuxt собирается с Nitro v3. Серверный сборщик выбирается по рантайму, установленному в проекте:

| Установленный рантайм | Серверный сборщик | Мажорная версия Nitro |
| --- | --- | --- |
| `nitro` | `@nuxt/nitro-server`, поставляется вместе с `nuxt` | Nitro v3 |
| `nitropack` | `@nuxt/nitropack-server`, устанавливаете вы | Nitro v2 |
| ни тот ни другой | `@nuxt/nitro-server` | Nitro v3 |

Рантайм считается установленным, когда его объявляет в `package.json` ваш проект, пакет, который его содержит, или корень workspace. Копия, являющаяся только зависимостью другого пакета, не считается. Если установлены оба, побеждает `nitro`. Задайте [`server.builder`](/docs/api/nuxt-config#builder-1), чтобы выбрать явно.

:read-more{to="/docs/getting-started/upgrade#choosing-the-nitro-major" title="Выбор мажорной версии Nitro"}

## Сборщик Nitro

Сборщик Nitro собирает ваш сервер. Этот раздел относится к Nitro v3. В `@nuxt/nitropack-server` Nitro v2 всегда собирает сервер через Rollup отдельной от приложения сборкой и не имеет опции `nitro.builder`.

Со сборщиком приложения Vite Nitro v3 собирается как окружение Vite в той же сборке Vite, что и приложение, а `nitro.builder` игнорируется с предупреждением.

С другим сборщиком приложения Nitro по умолчанию собирает сервер через [Rolldown](https://rolldown.rs). Выберите другой сборщик Nitro через `nitro.builder` (или переменную окружения `NITRO_BUILDER`): `rolldown`, `rollup`, `rspack` или `bun`. Например, чтобы собрать приложение через [Rsbuild](https://rsbuild.rs) (с установленным `@nuxt/rsbuild-builder`), а сервер через [Rspack](https://rspack.rs):

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  builder: 'rsbuild',
  nitro: {
    builder: 'rspack',
  },
})
```

Если `@rspack/core` разрешается из вашего сборщика приложения, сборщик Nitro `rspack` использует эту копию.

::warning
Сборщики Nitro `rspack` и `bun` экспериментальные. Для `bun` нужно запускать Nitro под Bun.
::

## Как Nuxt настраивает Nitro {#how-nuxt-configures-nitro}

Nuxt создаёт экземпляр Nitro из вашей конфигурации Nuxt. Опции ниже задаёт сам Nuxt, поэтому задавайте их через опцию Nuxt, а не в `nitro`.

### Runtime-конфигурация

Nitro читает верхнеуровневый [`runtimeConfig`](/docs/guide/going-further/runtime-config), поэтому `useRuntimeConfig()` в серверных маршрутах возвращает ту же конфигурацию, что и в Vue-приложении при серверном рендеринге. В браузере Vue-приложение получает только `public` и `app`. `nitro.runtimeConfig` устарел: Nuxt сливает его в `runtimeConfig`, и его значения побеждают.

В рантайме переменные окружения с префиксом `NUXT_` переопределяют значения runtime-конфигурации. Переменные с префиксом `NITRO_` тоже применяются и побеждают, когда заданы обе.

### Правила маршрутов

Nitro читает верхнеуровневый [`routeRules`](/docs/guide/concepts/rendering#route-rules). `nitro.routeRules` устарел: маршрут, заданный там, заменяет тот же маршрут в `routeRules`.

Nuxt подготавливает правила маршрутов до того, как их прочитает Nitro, включая добавленные модулями в хуке `nitro:config`:

- В Nitro v3 `redirect.statusCode` применяется как `redirect.status`, с предупреждением. Nitro v2 читает `redirect.statusCode` и игнорирует `redirect.status`.
- В Nitro v3 шаблон маршрута может содержать только один catch-all (`*`, `**` или именованный параметр с `*` или `+`, например `:path+`), иначе сборка завершается ошибкой.
- При [`router.options.sensitive: false`](/docs/guide/recipes/custom-routing#route-rules-with-case-insensitive-routing) правила маршрутов сопоставляются и с запросом, путь которого отличается только регистром.
- При включённом извлечении payload (по умолчанию) маршруты с правилами кэширования, редиректа, прокси, заголовков или CORS получают соответствующее правило для URL их `_payload.json`. См. [Payload кэшированных страниц](/docs/guide/nitro/cache#payloads-of-cached-pages).

### Пререндеринг {#prerendering}

Верхнеуровневая опция [`prerender`](/docs/getting-started/prerendering) содержит опции, которые читает каждый серверный сборщик: `routes`, `ignore` и `crawlLinks`. Опции, управляющие работой пререндерера, задаются в `nitro.prerender`. `@nuxt/vite-server` тоже читает оттуда `concurrency`, `interval`, `failOnError` и `autoSubfolderIndex`, тогда как опции вроде `ignoreUnprefixedPublicAssets` действуют только в Nitro, а `ignoreStatusCodes` — только в Nitro v3.

`nitro.prerender.routes`, `nitro.prerender.ignore` и `nitro.prerender.crawlLinks` устарели. Если задать `routes` или `ignore` в обоих местах, Nuxt объединяет два списка и выводит предупреждение.

Nuxt меняет некоторые значения Nitro по умолчанию: `failOnError` равен `true`, поэтому маршрут, который не удалось пререндерить, проваливает сборку (в Nitro v3 — если только его статус не указан в `nitro.prerender.ignoreStatusCodes`), а `concurrency` равна числу ядер CPU, умноженному на четыре.

### Серверные автоимпорты

В Nuxt 5 утилиты, предоставляемые Nitro и h3, не автоимпортируются в серверный код. Импортируйте их из `nuxt/server`, а для возможностей, доступных только в Nitro, — из `nitro/*` в Nitro v3 и `nitropack/runtime` в Nitro v2. Чтобы автоимпортировать их на время миграции, включите `experimental.nitroAutoImports`.

Ваши собственные экспорты из файлов непосредственно в `server/utils/` и `shared/utils/`, а также типы в `server/types/` и `shared/types/` по-прежнему автоимпортируются в серверный код. Установите `nitro.imports` в `false`, чтобы отключить это.

:read-more{to="/docs/getting-started/upgrade#server-auto-imports-are-now-opt-in" title="Серверные автоимпорты теперь включаются явно"}

### Серверный каталог и слои

Nitro сканирует каталог, заданный опцией Nuxt [`serverDir`](/docs/api/nuxt-config#serverdir) (`server/` по умолчанию), в поисках API-маршрутов, маршрутов, middleware, плагинов и задач. Nuxt добавляет серверный каталог каждого [слоя](/docs/getting-started/layers) в `scanDirs` Nitro, чтобы слои тоже могли предоставлять серверный код.

### Что регистрирует Nuxt

Nuxt также регистрирует:

- **Рендерер страниц** как рендерер Nitro, чтобы запрос, который не обработал ни один серверный маршрут, рендерился Vue-приложением.
- **Обработчик ошибок**, который возвращает JSON-ответы с ошибками для серверных маршрутов и серверного middleware. Установка `nitro.errorHandler` заменяет его. См. [Обработку ошибок](/docs/guide/nitro/error-handler).
- **Серверные плагины**, которые применяют переменные окружения к runtime-конфигурации и валидируют её при старте сервера, а также задают `cache-control` в ответах с ошибками. В режиме разработки дополнительные плагины пересылают серверные логи и ошибки в браузер.
- **Публичные ресурсы**: каталог `public/` каждого слоя и клиентская сборка в `app.buildAssetsDir`, которая в production отдаётся с `max-age` в один год.
- **Монтирования KV**: `root` и `src` — монтирования только для чтения корня проекта и серверного каталога, в разработке и при пререндере. При пререндере Nuxt также монтирует `internal:nuxt:prerender`, чтобы кэшировать данные между пререндеренными страницами. См. [Хранилище KV](/docs/guide/nitro/storage#mounts-nuxt-uses).
