---
title: "onNuxtReady"
description: Композабл onNuxtReady позволяет выполнить коллбэк после завершения инициализации вашего приложения.
minimalVersion: "3.1"
links:
  - label: Исходники
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/ready.ts
    size: xs
---

::important
`onNuxtReady` выполняется только на клиенте. :br
Это идеально для выполнения кода, который не должен блокировать начальный рендеринг вашего приложения.
::

```ts [app/plugins/ready.client.ts]
export default defineNuxtPlugin(() => {
  onNuxtReady(async () => {
    const myAnalyticsLibrary = await import('my-big-analytics-library')
    // сделать что-то с myAnalyticsLibrary
  })
})
```

Это «безопасно» запускать даже после того, как ваше приложение будет инициализировано. В этом случае код будет зарегистрирован для выполнения в следующем idle-коллбэке.

## Тип

```ts [Signature]
export function onNuxtReady (callback: () => any, options?: OnNuxtReadyOptions): void

interface OnNuxtReadyOptions {
  timeout?: number
  signal?: AbortSignal
}
```

### `callback`

**Тип**: `() => any`

Функция, которая выполнится, когда приложение завершит инициализацию, а браузер станет простаивать.

### `options` (необязательно)

**Тип**: `OnNuxtReadyOptions`

- `timeout` (необязательно)

  **Тип**: `number`

  Максимальное время ожидания простоя браузера в миллисекундах после готовности приложения. Передаётся в [`requestIdleCallback`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback#timeout). Без него коллбэк может задержаться на несколько секунд, если браузер не запланирует период простоя, что бывает в headless-браузерах.

```ts [app/plugins/ready.client.ts]
export default defineNuxtPlugin(() => {
  onNuxtReady(() => {
    // выполнится, когда браузер простаивает, или примерно через 2 секунды после готовности приложения — что наступит раньше
  }, { timeout: 2000 })
})
```

- `signal` (необязательно)

  **Тип**: `AbortSignal`

  Пропускает коллбэк, если сигнал прерван до его выполнения. Полезно при вызове `onNuxtReady` из компонента, который может размонтироваться до готовности приложения.

```vue [app/components/MyComponent.vue]
<script setup lang="ts">
const controller = new AbortController()

onMounted(() => {
  onNuxtReady(() => {
    // не выполнится, если компонент размонтируется раньше
  }, { signal: controller.signal })
})

onBeforeUnmount(() => controller.abort())
</script>
```
