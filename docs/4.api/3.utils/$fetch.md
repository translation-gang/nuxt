---
title: "$fetch"
description: "HTTP-хелпер `$fetch` для Vue-приложения: обработка JSON, повторы, интерсепторы и типизированные серверные маршруты."
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/core/templates.ts
    size: xs
---

`$fetch` выполняет HTTP-запросы из Vue-приложения. Он автоимпортируется в код приложения и построен на [ofetch](https://github.com/unjs/ofetch).

По сравнению с нативным `fetch`, `$fetch` сериализует JSON-тело запроса, парсит тело ответа, выбрасывает ошибку на ответах `4xx` и `5xx` и повторяет неудачные запросы.

::tip{icon="i-lucide-rocket"}
При SSR вызов `$fetch` к внутренним [API-маршрутам](/docs/directory-structure/server/api) выполняет соответствующую функцию напрямую (без реального HTTP), **без дополнительного запроса**.
::

::note{color="blue" icon="i-lucide-info"}
Использование `$fetch` в компонентах без обёртки [`useAsyncData`](/docs/api/composables/use-async-data) приводит к двойной загрузке: на сервере и снова на клиенте при гидрации, так как `$fetch` не передаёт состояние с сервера на клиент. Клиенту приходится получать данные заново, поэтому запрос выполняется с обеих сторон.
::

::note
`$fetch` не входит в `nuxt/server`. В серверных маршрутах вызывайте другой маршрут приложения через [`serverFetch`](/docs/api/server/fetch), а остальные URL — нативным `fetch`.
::

## Использование

Рекомендуется [`useFetch`](/docs/api/composables/use-fetch) или [`useAsyncData`](/docs/api/composables/use-async-data) + `$fetch`, чтобы избежать двойной загрузки данных компонента.

```vue [app/app.vue]
<script setup lang="ts">
// при SSR данные запрашиваются дважды — на сервере и на клиенте
const dataTwice = await $fetch('/api/item')

// при SSR данные запрашиваются только на сервере и передаются на клиент
const { data } = await useAsyncData('item', () => $fetch('/api/item'))

// useFetch — краткая форма useAsyncData + $fetch
const { data } = await useFetch('/api/item')
</script>
```

:read-more{to="/docs/getting-started/data-fetching"}

`$fetch` можно вызывать в методах, которые выполняются только на клиенте.

```vue [app/pages/contact.vue]
<script setup lang="ts">
async function contactForm () {
  await $fetch('/api/contact', {
    method: 'POST',
    body: { hello: 'world' },
  })
}
</script>

<template>
  <button @click="contactForm">
    Связаться
  </button>
</template>
```

::tip
В Nuxt для HTTP-запросов рекомендуется `$fetch` вместо [@nuxt/http](https://github.com/nuxt/http) и [@nuxtjs/axios](https://github.com/nuxt-community/axios-module) для Nuxt 2.
::

::note
При вызове `$fetch` к внешнему HTTPS с самоподписанным сертификатом в разработке задайте в окружении `NODE_TLS_REJECT_UNAUTHORIZED=0`.
::

## Тип

```ts
function $fetch<T> (request: string | Request, options?: FetchOptions): Promise<T>
```

## Опции

`$fetch` принимает все опции нативного [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/RequestInit), такие как `signal`, `cache` или `credentials`, а также следующие:

| Опция | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `method` | `string` | `'GET'` | HTTP-метод. Приводится к верхнему регистру перед отправкой запроса. Для маршрута приложения сверяется с методами, которые обрабатывает маршрут. |
| `query` | `Record<string, any>` | - | Query-параметры, добавляемые к URL. Одиночное значение заменяет тот же ключ, уже присутствующий в URL; массив добавляет по записи на элемент и сохраняет уже имеющиеся записи; `undefined` удаляет ключ. Объекты кодируются в JSON. |
| `body` | `BodyInit \| Record<string, any> \| any[]` | - | Тело запроса. См. [Тело запроса](#тело-запроса). |
| `headers` | `Record<string, string> \| [string, string][] \| Headers` | - | Заголовки запроса. |
| `baseURL` | `string` | - | Префикс для пути запроса. Без него Nuxt добавляет к относительным путям `app.baseURL`. См. [Base URL](#base-url). |
| `retry` | `number \| false` | `1`, или `0` для `POST`, `PUT`, `PATCH`, `DELETE` | Сколько раз повторять неудачный запрос. См. [Повторы](#повторы). |
| `retryDelay` | `number \| (context) => number` | `0` | Задержка в миллисекундах перед каждым повтором. |
| `retryStatusCodes` | `number[]` | `[408, 409, 425, 429, 500, 502, 503, 504]` | Статусы ответа, при которых выполняется повтор. |
| `timeout` | `number` | - | Миллисекунды до прерывания запроса. Складывается с `signal`, если переданы оба. |
| `responseType` | `'json' \| 'text' \| 'blob' \| 'arrayBuffer' \| 'stream'` | определяется автоматически | Как читать тело ответа. См. [Тело ответа](#тело-ответа). |
| `parseResponse` | `(text: string) => any` | `JSON.parse` | Разбирает текст ответа вместо `JSON.parse`. Если задано, тело всегда читается как текст и передаётся в эту функцию, если оно не пустое. |
| `ignoreResponseError` | `boolean` | `false` | Вернуть разобранное тело вместо ошибки при ответе `4xx` или `5xx`. |
| `onRequest` | `(context) => void \| Promise<void>` | - | Вызывается перед отправкой запроса. См. [Интерсепторы](#интерсепторы). |
| `onRequestError` | `(context) => void \| Promise<void>` | - | Вызывается, когда запрос завершается ошибкой без ответа. |
| `onResponse` | `(context) => void \| Promise<void>` | - | Вызывается после каждого ответа, когда его тело разобрано. |
| `onResponseError` | `(context) => void \| Promise<void>` | - | Вызывается после `onResponse`, когда статус ответа `4xx` или `5xx`, если не задан `ignoreResponseError`. |

Опции `params` нет в типах. Используйте `query`.

### Тело запроса

Для запросов `POST`, `PUT`, `PATCH` и `DELETE` обычный объект, массив или объект с методом `toJSON()` сериализуется через `JSON.stringify`. Затем `$fetch` устанавливает заголовки `content-type` и `accept` в `application/json`, если вы не задали их сами. Если задать `content-type` как `application/x-www-form-urlencoded`, объект вместо этого кодируется как поля формы. Метод берётся из опции `method`, поэтому при передаче объекта `Request` также передайте `method`, чтобы тело было сериализовано.

Всё остальное, например `FormData`, `URLSearchParams`, `Blob`, `ArrayBuffer` или строка, отправляется без изменений. Строковое тело всё равно получает JSON-заголовки `content-type` и `accept`, если вы их не задали, поэтому передайте `headers: { 'content-type': 'text/plain' }`, чтобы отправить обычный текст.

```ts [app/utils/upload.ts]
export async function upload (file: File) {
  const form = new FormData()
  form.append('file', file)

  return await $fetch('/api/upload', {
    method: 'POST',
    body: form,
  })
}
```

### Тело ответа

Если не задан `responseType`, тело читается согласно `content-type` ответа:

| `content-type` | Результат |
| --- | --- |
| `application/json`, `application/*+json` или нет `content-type` | Разобранный JSON или `undefined`, если тело пустое |
| `text/event-stream` | `ReadableStream` |
| `text/*` или ровно `application/xml`, `application/xhtml`, `application/html` или `image/svg` | Строка |
| Всё остальное | `Blob` |

У ответов на запросы `HEAD` и ответов со статусом `204`, `205` или `304` нет тела для чтения.

Если `responseType` задан не как `'json'`, укажите тип результата сами:

```ts [app/utils/download.ts]
export async function download (id: string) {
  return await $fetch<Blob>(`/api/files/${id}`, { responseType: 'blob' })
}
```

### Base URL

`baseURL` добавляется в начало строкового запроса, если запрос ещё не начинается с него.

Если `baseURL` не передан, `$fetch` добавляет к относительному пути [`app.baseURL`](/docs/api/nuxt-config#baseurl) приложения, поэтому `$fetch('/api/hello')` попадает в серверный маршрут, когда приложение отдаётся из подпути. Абсолютные URL и пути, уже начинающиеся с `app.baseURL`, остаются как есть. Передача `baseURL` отключает это для данного вызова. Префикс `app.baseURL` добавляется при отправке запроса, поэтому в интерсепторах `options.baseURL` остаётся `undefined`.

### Повторы

Запрос повторяется, когда статус ответа входит в `retryStatusCodes`. Запрос, завершившийся без ответа (сетевая ошибка или `timeout`), считается ответом со статусом `500`, поэтому повторяется, только пока `500` есть в `retryStatusCodes`. Запрос, прерванный через `signal`, не повторяется, если не задан `timeout`.

По умолчанию `GET` и другие методы без тела повторяются один раз. `POST`, `PUT`, `PATCH` и `DELETE` не повторяются, чтобы запрос с побочными эффектами не ушёл дважды. Значение по умолчанию зависит только от опции `method`, поэтому при передаче объекта `Request` также передайте `method` или `retry`. Укажите `retry`, чтобы включить или отключить повторы. Включайте их только для запроса, который безопасно отправить дважды, например `PUT`, задающего значение:

```ts [app/utils/cart.ts]
export async function setQuantity (itemId: string, quantity: number) {
  return await $fetch(`/api/cart/${itemId}`, {
    method: 'PUT',
    body: { quantity },
    retry: 3,
    retryDelay: 500,
    retryStatusCodes: [503],
  })
}
```

Каждый повтор снова выполняет весь запрос, включая интерсепторы, начиная с URL предыдущей попытки. Массив, который `onRequest` добавляет в `query`, поэтому получает свои элементы заново при каждом повторе, так что задавайте там одиночные значения. Повторы используют `signal` первой попытки, поэтому после истечения таймаута или отмены запроса оставшиеся повторы сразу завершаются ошибкой.

### Интерсепторы

Опции `onRequest`, `onRequestError`, `onResponse` и `onResponseError` принимают функцию или массив функций, выполняемых по порядку. Каждая получает объект контекста и может быть `async` — тогда `$fetch` ждёт её.

| Свойство | Описание |
| --- | --- |
| `request` | Запрос, переданный в `$fetch`. |
| `options` | Разрешённые опции. `options.headers` всегда объект `Headers`. Изменения, сделанные в `onRequest`, применяются к отправляемому запросу. Изменения `query` и `baseURL` применяются, только когда запрос — строка, а не объект `Request`. |
| `response` | `Response` с разобранным телом в `response._data`. Задаётся в `onResponse` и `onResponseError`. |
| `error` | Ошибка, с которой завершился запрос. Задаётся в `onRequestError`. |

```ts [app/utils/api.ts]
export const api = $fetch.create({
  baseURL: 'https://api.example.com',
  onRequest ({ options }) {
    options.headers.set('x-request-id', crypto.randomUUID())
    options.query = { ...options.query, locale: 'en' }
  },
  onRequestError ({ request, error }) {
    console.error('Request failed', request, error)
  },
  onResponse ({ response }) {
    console.log('Received', response.status, response._data)
  },
  onResponseError ({ request, response }) {
    console.warn(`${request} responded with ${response.status}`)
  },
})
```

Если интерсептор выбрасывает ошибку, запрос отклоняется с этой ошибкой.

## Обработка ошибок

`$fetch` отклоняется с `FetchError`, когда запрос завершается без ответа или когда статус ответа `4xx` или `5xx` (если не задан `ignoreResponseError`). Ошибка выбрасывается после выполнения всех повторов.

Если тело ответа не удаётся разобрать, например невалидный JSON при JSON `content-type`, `$fetch` вместо этого отклоняется с ошибкой разбора (например, `SyntaxError`). Такая ошибка не повторяется, а `onResponse` и `onResponseError` не вызываются.

| Свойство | Описание |
| --- | --- |
| `message` | Метод, URL и статус, например `[GET] "/api/todos/1": 404 Not Found`. |
| `status` / `statusCode` | Статус ответа, если ответ был. |
| `statusText` / `statusMessage` | Текст статуса ответа, если ответ был. |
| `data` | Разобранное тело ответа, например JSON-тело [ошибки, выброшенной серверным маршрутом](/docs/api/server/errors). |
| `request`, `options`, `response` | Запрос, разрешённые опции и `Response`, как в контексте интерсептора. |
| `cause` | Исходная ошибка, когда запрос завершился без ответа. |

```vue [app/pages/todo.vue]
<script setup lang="ts">
async function remove (id: number) {
  try {
    await $fetch(`/api/todos/${id}`, { method: 'DELETE' })
  } catch (error: any) {
    if (error.status === 404) {
      return
    }
    throw error
  }
}
</script>
```

## `$fetch.raw`

`$fetch.raw` принимает те же аргументы, что `$fetch`, но возвращает сам `Response` с разобранным телом в `response._data`. Используйте его, чтобы прочитать заголовки ответа или статус.

```ts [app/utils/list-todos.ts]
export async function listTodos () {
  const response = await $fetch.raw('/api/todos')

  return {
    todos: response._data,
    total: Number(response.headers.get('x-total-count')),
  }
}
```

## `$fetch.create`

`$fetch.create(defaults)` возвращает новый `$fetch` со значениями опций по умолчанию. Заголовки и query-параметры вызова накладываются на значения по умолчанию по ключам. Любая другая опция, заданная в вызове, включая интерсептор, заменяет значение по умолчанию.

Экземпляр, созданный из `$fetch`, сохраняет типизацию ваших серверных маршрутов, разрешённую относительно его `baseURL`. Заданный здесь `baseURL` также отключает [префикс `app.baseURL`](#base-url) для всех вызовов, поэтому включайте в него базовый путь приложения, если приложение отдаётся из подпути.

```ts [app/plugins/api.ts]
export default defineNuxtPlugin(() => {
  return {
    provide: {
      api: $fetch.create({
        headers: { 'x-client': 'app' },
        timeout: 10_000,
      }),
    },
  }
})
```

Затем вызывайте `useNuxtApp().$api('/api/todos')` где нужно.

::read-more{to="/docs/guide/recipes/custom-usefetch"}
Подробнее о создании своего fetcher для внешнего API.
::

## Типизированные запросы

`$fetch` типизируется по маршрутам, которые обслуживает ваш сервер, поэтому тип ответа определяется обработчиком, который на него отвечает, а тело, query или заголовки, которые обработчик валидирует, проверяются при вызове. Путь, собранный в runtime, абсолютный URL или объект `Request` дают `unknown`; указание типа ответа (`$fetch<Todo[]>(url)`) переопределяет то, что разрешил Nuxt.

::read-more{to="/docs/getting-started/data-fetching#typed-routes"}
Подробнее о типизированных маршрутах, в том числе как объявить маршрут, невидимый для Nuxt, и как отклонить путь, который не обслуживает ни один маршрут.
::

## Передача заголовков и cookies

При вызове `$fetch` в браузере заголовки пользователя (в том числе `cookie`) отправляются в API.

При SSR из соображений безопасности (SSRF, неправильное использование аутентификации) `$fetch` не подставляет cookies браузера и не передаёт cookies из ответа.

::code-group

```vue [app/pages/index.vue]
<script setup lang="ts">
// при SSR заголовки и cookies не передаются
const { data } = await useAsyncData(() => $fetch('/api/cookies'))
</script>
```

```ts [server/api/cookies.ts]
import { defineHandler, getCookie } from 'nuxt/server'

export default defineHandler((event) => {
  const foo = getCookie(event, 'foo')
  // ... работа с cookie
})
```
::

Чтобы передать заголовки и cookies на сервере, используйте `useRequestFetch`:

```vue [app/pages/index.vue]
<script setup lang="ts">
// заголовки и cookies пользователя передаются в /api/cookies
const requestFetch = useRequestFetch()
const { data } = await useAsyncData(() => requestFetch('/api/cookies'))
</script>
```

При вызове `useFetch` с относительным URL на сервере Nuxt сам использует [`useRequestFetch`](/docs/api/composables/use-request-fetch) для проброса заголовков и cookies (кроме тех, что не пробрасываются, например `host`).
