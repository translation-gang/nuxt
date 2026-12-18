---
title: 'defineUseAsyncDataAddon'
description: Определяет переиспользуемый аддон, расширяющий композаблы, созданные через createUseAsyncData.
minimalVersion: "4.6"
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/addons.ts
    size: xs
---

`defineUseAsyncDataAddon` определяет переиспользуемое расширение для композаблов `useAsyncData`, созданных через [`createUseAsyncData`](/docs/api/composables/create-use-async-data).

Аддон может объявлять кастомные опции на месте вызова, оборачивать обработчик в middleware, подключать свою реактивную логику или расширять возвращаемый объект.

:read-more{to="/docs/api/utils/define-use-fetch-addon" title="defineUseFetchAddon: аддоны для useAsyncData работают так же, как аддоны useFetch"}

## Использование

Например, аддон, добавляющий опцию `pollEvery`, которая обновляет данные через интервал:

```ts [app/composables/usePolledAsyncData.ts]
const polling = defineUseAsyncDataAddon({
  setup: (options: UseAsyncDataAddonOptions<{ pollEvery?: number }>) => {
    if (import.meta.server || !options.pollEvery) { return }
    return (asyncData) => {
      const interval = setInterval(() => asyncData.refresh(), options.pollEvery)
      onScopeDispose(() => clearInterval(interval))
    }
  },
})

export const usePolledAsyncData = createUseAsyncData({ addons: [polling] })
```

```vue [app/pages/index.vue]
<script setup lang="ts">
// refreshes the data every 30 seconds
const { data } = await usePolledAsyncData(
  'mountains',
  () => $fetch('https://api.nuxtjs.dev/mountains'),
  { pollEvery: 30_000 },
)
</script>
```

::note
Аддоны выполняются в порядке массива `addons`, причём middleware первого аддона становится внешней обёрткой. Повторное указание одного и того же объекта аддона выполняет его только один раз.
::

## Тип

```ts [Signature]
function defineUseAsyncDataAddon<Opts extends Record<string, any> = {}, Ext = {}> (addon: {
  setup: (options: UseAsyncDataAddonOptions<Opts>) => ((asyncData: AsyncDataAddonInstance) => Ext | void) | void
}): UseAsyncDataAddon<Opts, Ext>
```
