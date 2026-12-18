---
title: 'clearNuxtState'
description: "Очистка закэшированного состояния useState."
minimalVersion: "3.6"
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/state.ts
    size: xs
---

::note
Удобно для инвалидации состояния, созданного через `useState`. Сбросить состояние к начальному значению можно, передав вторым аргументом `{ reset: true }`.
::

## Тип

```ts [Signature]
export function clearNuxtState (keys?: string | string[] | ((key: string) => boolean), opts?: ClearNuxtStateOptions): void
```

## Параметры

- `keys`: один ключ, массив ключей или функция `(key: string) => boolean` — ключи из [`useState`](/docs/4.x/api/composables/use-state), кэш которых удалить. Без аргумента инвалидируется **весь** state.
- `opts`: объект опций для настройки очистки.
  - `reset` :badge[v4.4]{color="info" size="xs" class="align-middle"}: при `true` состояние сбрасывается к начальному значению, заданному функцией `init` из [`useState`](/docs/4.x/api/composables/use-state), а не в `undefined`. Функция `init`, заданная компонентом, используется только пока компонент смонтирован; заданная плагином или route middleware сохраняется на всё время жизни приложения. Если функция `init` недоступна, состояние сбрасывается в `undefined`. Если параметр не указан, берётся значение `experimental.defaults.useState.resetOnClear` из конфигурации Nuxt (по умолчанию `true`).
