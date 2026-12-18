---
title: 'defineUseFetchAddon'
description: 'Определение переиспользуемого аддона, расширяющего composables, созданные через createUseFetch.'
minimalVersion: "4.6"
links:
  - label: Исходники
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/addons.ts
    size: xs
---

`defineUseFetchAddon` определяет переиспользуемое расширение для composables `useFetch`, созданных через [`createUseFetch`](/docs/api/composables/create-use-fetch).

Аддон может объявлять собственные опции места вызова, оборачивать обработчик в middleware, добавлять собственную реактивную логику или расширять возвращаемый объект.

## Использование

Передавайте аддоны в `createUseFetch` через массив `addons`.

Этот аддон добавляет собственную логику: watcher, который обновляет данные при возврате фокуса окну, и включает его только при заданной опции `refreshOnFocus`:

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
const { data } = await useCustomFetch('/some-endpoint', { refreshOnFocus: true })
</script>
```

Функция `setup` аддона выполняется при каждом вызове composable и получает объединённые опции (значения фабрики по умолчанию плюс опции вызывающего кода).

::note
Аддоны выполняются в порядке массива `addons`, а middleware первого аддона оказывается самой внешней обёрткой. Если один и тот же объект аддона указан несколько раз, он выполняется только один раз.
::

## Собственные опции

Объявляйте собственные опции, аннотировав параметр `options` функции `setup` как `UseFetchAddonOptions<{ ... }>`. Опции становятся частью сигнатуры созданного composable и полностью типизированы для вызывающего кода:

```ts [app/composables/useCustomFetch.ts]
const auth = defineUseFetchAddon({
  setup: (options: UseFetchAddonOptions<{ auth?: MaybeRefOrGetter<boolean> }>) => {
    const { token } = useTokenStore()
    options.auth ??= true
    options.onRequest.push(({ options: fetchOptions }) => {
      if (!toValue(options.auth)) { return }
      fetchOptions.headers.set('Authorization', `Bearer ${token.value}`)
    })
  },
})

export const useCustomFetch = createUseFetch({ addons: [auth] })
```

```vue [app/pages/index.vue]
<script setup lang="ts">
// `auth` is typed
const { data } = await useCustomFetch('/public-endpoint', { auth: false })
</script>
```

Собственные опции остаются в объединённом объекте опций, поэтому они вместе с опциями запроса передаются и в `$fetch`, а `$fetch` игнорирует незнакомые ключи.

## Расширение возвращаемого значения

Если `setup` возвращает функцию, она вызывается с экземпляром async data. Любой возвращённый ею объект сливается с возвращаемым значением composable:

```ts
const timestamps = defineUseFetchAddon({
  setup: () => {
    const refreshedAt = ref<Date>()

    return (asyncData) => {
      watch(asyncData.status, (status) => {
        if (status === 'success') { refreshedAt.value = new Date() }
      }, { immediate: true })

      return { refreshedAt: readonly(refreshedAt) }
    }
  },
})

export const useCustomFetch = createUseFetch({ addons: [timestamps] })
```

```vue [app/pages/index.vue]
<script setup lang="ts">
// `refreshedAt` is typed
const { data, refreshedAt } = await useCustomFetch('/modules')
</script>
```

## Middleware

Middleware оборачивает выполнение обработчика запроса. Вызовите `next()`, чтобы продолжить цепочку (и получить разрешённые данные), или бросьте исключение, чтобы прервать. Middleware первого аддона — самая внешняя обёртка:

```ts
const minDuration = defineUseFetchAddon({
  setup: (options: UseFetchAddonOptions<{ minDuration?: number }>) => {
    options.middleware.push(async (next) => {
      const [result] = await Promise.all([
        next(),
        new Promise(resolve => setTimeout(resolve, toValue(options.minDuration) ?? 300)),
      ])
      return result
    })
  },
})
```

## Участие в автогенерируемом ключе

Собственные опции по умолчанию **не** входят в автогенерируемый ключ. Если собственная опция влияет на ответ, предоставьте резолвер `key`, чтобы вызовы с разными значениями не делили одну кэшированную запись. Возвращайте сериализуемое значение или `undefined`, чтобы ничего не добавлять:

```ts
const scoped = defineUseFetchAddon({
  setup: (options: UseFetchAddonOptions<{ scope?: string }>) => {
    options.scope ??= 'default'
    // ...
  },
  key: options => toValue(options.scope),
})
```

::warning
Объявляйте `setup` до `key`. TypeScript выводит собственные опции из аннотации параметра `setup`, а резолвер `key`, записанный до `setup`, возвращающего функцию-расширение, проверяется первым и типизируется пустыми опциями.
::

## Оборачивание `then`, `catch` и `finally`

Как продвинутый механизм обхода, объект расширения может включать функции `then`, `catch` или `finally`. Они не сливаются с экземпляром. Вместо этого они оборачивают соответствующий метод ожидаемого промиса, получая исходный метод первым аргументом.

::note
Когда несколько аддонов оборачивают один и тот же метод, обёртки компонуются в порядке массива `addons`: обёртка первого аддона оборачивает все последующие, как и его middleware.
::

## Тип

```ts [Signature]
function defineUseFetchAddon<Opts extends Record<string, any> = {}, Ext = {}> (addon: {
  setup: (options: UseFetchAddonOptions<Opts>) => ((asyncData: AsyncDataAddonInstance) => Ext | void) | void
  key?: (options: UseFetchAddonOptions<Opts>) => SerializableValue
}): UseFetchAddon<Opts, Ext>
```

::note
`middleware`, `onRequest`, `onRequestError`, `onResponse` и `onResponseError` всегда нормализуются в массивы, поэтому интерсепторы вызывающего кода и других аддонов сохраняются.
::
