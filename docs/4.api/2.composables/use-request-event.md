---
title: 'useRequestEvent'
description: 'Доступ к объекту входящего запроса (event).'
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/ssr.ts
    size: xs
---

В [контексте Nuxt](/docs/guide/going-further/nuxt-app#the-nuxt-context) композабл `useRequestEvent` даёт доступ к объекту входящего запроса.

```ts
// объект события запроса
const event = useRequestEvent()

// Получить путь входящего запроса
const path = event?.url.pathname

// Прочитать заголовок запроса
const userAgent = event?.req.headers.get('user-agent')
```

::tip
В браузере `useRequestEvent` возвращает `undefined`.
::

## Тип

```ts
function useRequestEvent (nuxtApp?: NuxtApp): NuxtRequestEvent | undefined
```

`NuxtRequestEvent` — это событие в той форме, которую предоставляет настроенный [server builder](/docs/guide/going-further/builders). С `@nuxt/nitro-server` по умолчанию это `H3Event` из h3.

Когда ни один server builder не предоставляет тип события, событие сводится к `RequestEvent` — веб-стандартной части, которую предоставляет любой серверный рантайм:

| Свойство  | Тип                                                           | Описание                                                                    |
| --------- | ------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `req`     | `Request`                                                     | Входящий запрос, включая его `headers`, `method` и тело.                     |
| `url`     | `URL`                                                         | Разобранный URL запроса.                                                     |
| `res`     | `{ status?, statusText?, headers }`                           | Статус и заголовки ответа, которые будут отправлены.                         |
| `context` | `RequestEventContext`                                         | Состояние на время запроса, включая собственное состояние Nuxt в `context.nuxt`. |

Код, который должен работать при любом настроенном server builder (например, серверный обработчик модуля), должен читать только эти свойства.

::read-more{to="/docs/guide/going-further/server-imports"}
Подробнее о написании переносимого серверного кода с `nuxt/server`.
::
