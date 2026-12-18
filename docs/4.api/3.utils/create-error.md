---
title: 'createError'
description: "Создание объекта ошибки с дополнительными метаданными."
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/error.ts
    size: xs
---

Функция создаёт объект ошибки с дополнительными метаданными. Используется и во Vue-части приложения, и в серверном коде; объект предназначен для выброса через `throw`. В серверном коде импортируйте её из `nuxt/server` (см. [Ошибки сервера](/docs/4.x/api/server/errors)).

## Параметры

- `err`: `string | { cause, data, message, name, stack, status, statusText, fatal }` — строка или объект. Строка задаёт `message`, `status` по умолчанию `500`. В объекте можно задать `status`, `message` и другие поля ошибки.

## Во Vue-приложении

При выбросе ошибки, созданной через `createError`:

- на сервере отображается полноэкранная страница ошибки (сброс — `clearError`);
- на клиенте выбрасывается некритичная ошибка для обработки. Чтобы показать полноэкранную страницу ошибки на клиенте, передайте `fatal: true`.

### Пример

```vue [app/pages/movies/[slug\\].vue]
<script setup lang="ts">
const route = useRoute()
const { data } = await useFetch(`/api/movies/${route.params.slug}`)
if (!data.value) {
  throw createError({ status: 404, statusText: 'Страница не найдена' })
}
</script>
```

### Причины ошибок (cause)

При создании ошибки можно передать `cause`, чтобы сохранить исходную ошибку, которую вы оборачиваете:

```ts
try {
  await fetchMovie(route.params.slug)
} catch (cause) {
  throw createError({
    status: 500,
    message: 'Could not load movie',
    cause,
  })
}
```

В режиме разработки цепочка причин доступна на [странице ошибки](/docs/4.x/getting-started/error-handling#error-page) через свойство `cause`, сериализованное как `{ name, message, stack, cause }` (примитивные причины передаются как есть; остальные значения опускаются). В production причины никогда не включаются в ответы об ошибках и в payload страницы ошибки.

## В серверном коде

В серверном коде импортируйте `createError` из `nuxt/server` и выбрасывайте её из обработчика. Ответ с ошибкой отправляется с `status`, `statusText` и `headers` из ошибки.

### Пример

```ts [server/api/error.ts]
import { createError, defineHandler } from 'nuxt/server'

export default defineHandler(() => {
  throw createError({
    status: 404,
    statusText: 'Страница не найдена',
  })
})
```

Используйте свойство `data`, чтобы передать данные обратно на клиент. При обработке ошибки через `useFetch` пользовательские данные доступны в `error.value.data.data`. Всё, что лежит в `data`, попадает на клиент. Не подставляйте в сообщение динамический пользовательский ввод — это может быть небезопасно.

::read-more{to="/docs/api/server/errors"}
Узнайте больше о `createError`, `isNuxtError` и типах ошибок в серверном коде.
::

:read-more{to="/docs/getting-started/error-handling"}
