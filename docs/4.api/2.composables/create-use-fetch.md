---
title: 'createUseFetch'
description: Фабричная функция для создания кастомного композабла useFetch с заданными опциями по умолчанию.
minimalVersion: "4.4"
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/fetch.ts
    size: xs
---

`createUseFetch` создаёт кастомный композабл [`useFetch`](/docs/api/composables/use-fetch) с заданными опциями. Результат полностью типизирован и ведёт себя как `useFetch`, но с вашими значениями по умолчанию.

::note
`createUseFetch` — макрос компилятора. Его нужно использовать как **экспортируемое** объявление в каталоге `composables/` (или в любом каталоге, сканируемом компилятором Nuxt). Nuxt автоматически подставляет ключи дедупликации на этапе сборки.
::

## Использование

```ts [app/composables/useAPI.ts]
export const useAPI = createUseFetch({
  baseURL: 'https://api.nuxt.com',
})
```

```vue [app/pages/modules.vue]
<script setup lang="ts">
const { data: modules } = await useAPI('/modules')
</script>
```

Получившийся композабл `useAPI` имеет ту же сигнатуру и тип возврата, что и [`useFetch`](/docs/api/composables/use-fetch); вызывающий код может использовать или переопределять любые опции.

## Тип

```ts [Signature]
function createUseFetch (
  options?: Partial<UseFetchOptions> & { addons?: UseFetchAddon[] },
): typeof useFetch

function createUseFetch (
  options: (callerOptions: UseFetchOptions) => Partial<UseFetchOptions>,
): typeof useFetch

// where the client declares the routes it serves
function createUseFetch<Routes> (
  options: Partial<UseFetchOptions> & { routes: Routes, addons?: UseFetchAddon[] },
): DeclaredUseFetch<Routes>
```

Возвращаемый композабл в своей сигнатуре включает кастомные опции и расширения возвращаемого значения, добавленные [аддонами](#addons).

## Опции

`createUseFetch` принимает те же опции, что и [`useFetch`](/docs/api/composables/use-fetch#parameters): `baseURL`, `headers`, `query`, `onRequest`, `onResponse`, `server`, `lazy`, `transform`, `getCachedData` и другие.

Полный список опций см. в [документации useFetch](/docs/api/composables/use-fetch#parameters).

## Типизация стороннего API

По умолчанию композабл, созданный через `createUseFetch`, типизируется по маршрутам, которые обслуживает ваш собственный сервер, поэтому запрос к другому API разрешается в `unknown`. Передайте `routes`, чтобы описать, что обслуживает этот API, и каждый запрос композабла будет разрешаться по нему:

```ts [app/composables/usePetStore.ts]
import type { DynamicParam, Endpoint } from 'nuxt/app'

interface Pet { id: number, name: string }

interface PetStoreRoutes {
  '/pets': {
    [Endpoint]: {
      GET: { response: Pet[], query: { limit?: number } }
      POST: { response: Pet, body: { name: string } }
    }
    // a path parameter, matched positionally
    [DynamicParam]: {
      [Endpoint]: { GET: { response: Pet } }
    }
  }
}

export const usePetStore = createUseFetch({
  baseURL: 'https://api.example.com',
  routes: {} as PetStoreRoutes,
})
```

```ts
const { data: pets } = await usePetStore('/pets')
//      ^? Pet[]
const { data: pet } = await usePetStore('/pets/42')
//      ^? Pet
await usePetStore('/pets', { method: 'post', body: { name: 'Rex' } })

await usePetStore('/pats')
//                ^ no GET route matches '/pats'
await usePetStore('/pets', { method: 'put' })
//                          ^ no PUT route matches '/pets'
await usePetStore('/pets', { method: 'post' })
//                          ^ body is required
```

Только тип `routes` читается, поэтому передавайте `{} as Routes`; значение отбрасывается до выполнения запроса. Объявленные пути сопоставляются **как написано**, поскольку это пути, которые документирует API. Не добавляйте к ним префикс `baseURL`. Путь, собранный во время выполнения, разрешается в `unknown`.

::note
Маршруты, которые объявляет клиент, принадлежат ему самому. Они не добавляются в набор маршрутов вашего приложения, поэтому обычные `$fetch` и `useFetch` не затрагиваются, и этот клиент не будет принимать пути вашего сервера.
::

::tip
Интерфейс выше соответствует форме, которую использует [`fetchdts`](https://github.com/unjs/fetchdts) и которую Nuxt генерирует для ваших серверных маршрутов. Поэтому модуль может сгенерировать такой интерфейс из описания API — например, из документа OpenAPI — с помощью `compileRoutes` из `fetchdts/compiler` и передать готовый интерфейс в `routes`.
::

## Режим по умолчанию и режим переопределения

### Режим по умолчанию (обычный объект)

При передаче обычного объекта опции фабрики выступают как **значения по умолчанию**. Вызывающий код может переопределить любую опцию:

```ts [app/composables/useAPI.ts]
export const useAPI = createUseFetch({
  baseURL: 'https://api.nuxt.com',
  lazy: true,
})
```

```ts
// Используется baseURL по умолчанию
const { data } = await useAPI('/modules')

// Вызывающий переопределяет baseURL
const { data } = await useAPI('/modules', { baseURL: 'https://other-api.com' })
```

### Режим переопределения (функция)

При передаче функции опции фабрики **переопределяют** опции вызывающего. Функция получает опции вызывающего аргументом, так что по ним можно вычислить свои переопределения:

```ts [app/composables/useAPI.ts]
// baseURL всегда задаётся фабрикой, независимо от того, что передал вызывающий
export const useAPI = createUseFetch(callerOptions => ({
  baseURL: 'https://api.nuxt.com',
}))
```

Это удобно для жёсткой настройки заголовков авторизации или базового URL, которые не должны меняться вызывающим кодом.

## Совместное использование с кастомным `$fetch`

В `createUseFetch` можно передать кастомный экземпляр `$fetch`:

```ts [app/composables/useAPI.ts]
export const useAPI = createUseFetch(callerOptions => ({
  $fetch: useNuxtApp().$api as typeof $fetch,
  ...callerOptions,
}))
```

::important
Здесь нужна **сигнатура-функция** (режим переопределения), чтобы [`useNuxtApp()`](/docs/api/composables/use-nuxt-app) вызывался в контексте setup (в месте вызова композабла), а не в области модуля, где экземпляр Nuxt недоступен.
::

## Аддоны

Помимо опций `useFetch`, `createUseFetch` принимает массив `addons` :badge[v4.6]{color="info" size="xs" class="align-middle"}. Аддоны — переиспользуемые единицы поведения, определяемые через [`defineUseFetchAddon`](/docs/api/utils/define-use-fetch-addon). Они могут объявлять кастомные опции на месте вызова, выполнять middleware вокруг обработчика, расширять возвращаемый объект и подключать свою логику к композаблу.

Например, аддон, который обновляет данные, когда окно снова получает фокус, под управлением кастомной опции `refreshOnFocus`, так что вызывающий код включает его для каждого вызова отдельно:

```ts [app/composables/useCustomFetch.ts]
import { useWindowFocus } from '@vueuse/core'

const refreshOnFocus = defineUseFetchAddon({
  // augment the call-site options for the custom useFetch instance 👇
  setup: (options: UseFetchAddonOptions<{ refreshOnFocus?: boolean }>) => {
    // 👈 run code *before* calling `useAsyncData` in `useFetch`
    if (import.meta.server || !options.refreshOnFocus) { return }

    return (asyncData) => {
      // 👈 run code *after* calling `useAsyncData` in `useFetch`
      const focused = useWindowFocus()
      watch(focused, (focused) => {
        if (focused) { asyncData.refresh() }
      })

      return { focused } // 👈 extend the returned object with a new property
    }
  },
})

export const useCustomFetch = createUseFetch({ addons: [refreshOnFocus] })
```

```vue [app/pages/index.vue]
<script setup lang="ts">
// `refreshOnFocus` is typed on the created composable
const { data } = await useCustomFetch(
  'https://api.nuxtjs.dev/mountains',
  { refreshOnFocus: true },
)
</script>
```

:read-more{to="/docs/api/utils/define-use-fetch-addon"}

:read-more{to="/docs/guide/recipes/custom-usefetch"}
