---
title: 'createUseAsyncData'
description: Фабричная функция для создания кастомного композабла useAsyncData с заданными опциями по умолчанию.
minimalVersion: "4.4"
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/asyncData.ts
    size: xs
---

`createUseAsyncData` создаёт кастомный композабл [`useAsyncData`](/docs/api/composables/use-async-data) с заданными опциями. Результат полностью типизирован и ведёт себя как `useAsyncData`, но с вашими значениями по умолчанию.

::note
`createUseAsyncData` — макрос компилятора. Его нужно использовать как **экспортируемое** объявление в каталоге `composables/` (или в любом каталоге, сканируемом компилятором Nuxt). Nuxt автоматически подставляет ключи дедупликации на этапе сборки.
::

## Использование

```ts [app/composables/useCachedData.ts]
export const useCachedData = createUseAsyncData({
  getCachedData (key, nuxtApp) {
    return nuxtApp.payload.data[key] ?? nuxtApp.static.data[key]
  },
})
```

```vue [app/pages/index.vue]
<script setup lang="ts">
const { data: mountains } = await useCachedData(
  'mountains',
  () => $fetch('https://api.nuxtjs.dev/mountains'),
)
</script>
```

Получившийся композабл имеет ту же сигнатуру и тип возврата, что и [`useAsyncData`](/docs/api/composables/use-async-data); вызывающий код может использовать или переопределять любые опции.

## Тип

```ts [Signature]
function createUseAsyncData<
  FResT,
  FDataT = FResT,
  FPickKeys extends KeysOf<FDataT> = KeysOf<FDataT>,
  FDefaultT = undefined,
  const FAddons extends ReadonlyArray<UseAsyncDataAddon<any, any>> = [],
> (
  options?: Partial<AsyncDataOptions<FResT, FDataT, FPickKeys, FDefaultT>> & { addons?: FAddons },
): UseAsyncData<FResT, FDataT, FPickKeys, FDefaultT, MergedAddonsOptions<FAddons>, MergedAddonsExtensions<FAddons>>

function createUseAsyncData<
  FResT,
  FDataT = FResT,
  FPickKeys extends KeysOf<FDataT> = KeysOf<FDataT>,
  FDefaultT = undefined,
> (
  options: (callerOptions: AsyncDataOptions<unknown>) => Partial<AsyncDataOptions<FResT, FDataT, FPickKeys, FDefaultT>>,
): UseAsyncData<FResT, FDataT, FPickKeys, FDefaultT>
```

Возвращаемый композабл в своей сигнатуре включает кастомные опции и расширения возвращаемого значения, добавленные [аддонами](#addons).

## Опции

`createUseAsyncData` принимает те же опции, что и [`useAsyncData`](/docs/api/composables/use-async-data#parameters): `server`, `lazy`, `immediate`, `default`, `transform`, `pick`, `getCachedData`, `deep`, `dedupe`, `timeout`, `watch` и другие.

Полный список опций см. в [документации useAsyncData](/docs/api/composables/use-async-data#parameters).

## Режим по умолчанию и режим переопределения

### Режим по умолчанию (обычный объект)

При передаче обычного объекта опции фабрики выступают как **значения по умолчанию**. Вызывающий код может переопределить любую опцию:

```ts [app/composables/useLazyData.ts]
export const useLazyData = createUseAsyncData({
  lazy: true,
  server: false,
})
```

```ts
// Используются значения по умолчанию (lazy: true, server: false)
const { data } = await useLazyData('key', () => fetchSomeData())

// Вызывающий переопределяет server в true
const { data } = await useLazyData('key', () => fetchSomeData(), { server: true })
```

### Режим переопределения (функция)

При передаче функции опции фабрики **переопределяют** опции вызывающего. Функция получает опции вызывающего аргументом:

```ts [app/composables/useStrictData.ts]
// deep всегда принудительно false
export const useStrictData = createUseAsyncData(callerOptions => ({
  deep: false,
}))
```

## Аддоны

Помимо опций `useAsyncData`, `createUseAsyncData` принимает массив `addons` :badge[v4.6]{color="info" size="xs" class="align-middle"}. Аддоны — переиспользуемые единицы поведения, определяемые через [`defineUseAsyncDataAddon`](/docs/api/utils/define-use-async-data-addon). Они могут объявлять кастомные опции на месте вызова, выполнять middleware вокруг обработчика, расширять возвращаемый объект и подключать свою логику к композаблу.

Например, аддон, который обновляет данные, когда окно снова получает фокус, под управлением кастомной опции `refreshOnFocus`, так что вызывающий код включает его для каждого вызова отдельно:

```ts [app/composables/useCustomAsyncData.ts]
import { useWindowFocus } from '@vueuse/core'

const refreshOnFocus = defineUseAsyncDataAddon({
  // augment the call-site options for the custom useAsyncData instance 👇
  setup: (options: UseAsyncDataAddonOptions<{ refreshOnFocus?: boolean }>) => {
    // 👈 run code *before* creating the `useAsyncData` instance
    if (import.meta.server || !options.refreshOnFocus) { return }

    return (asyncData) => {
      // 👈 run code *after* creating the `useAsyncData` instance
      const focused = useWindowFocus()
      watch(focused, (focused) => {
        if (focused) { asyncData.refresh() }
      })

      return { focused } // 👈 extend the returned object with a new property
    }
  },
})

export const useCustomAsyncData = createUseAsyncData({ addons: [refreshOnFocus] })
```

```vue [app/pages/index.vue]
<script setup lang="ts">
// `refreshOnFocus` is typed on the created composable
const { data } = await useCustomAsyncData(
  'mountains',
  () => $fetch('https://api.nuxtjs.dev/mountains'),
  { refreshOnFocus: true },
)
</script>
```

:read-more{to="/docs/api/utils/define-use-async-data-addon"}

:read-more{to="/docs/guide/recipes/custom-usefetch"}
