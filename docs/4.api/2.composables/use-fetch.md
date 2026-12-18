---
title: 'useFetch'
description: 'Получение данных из эндпоинта API с помощью SSR-композабла.'
links:
  - label: Исходный код
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/fetch.ts
    size: xs
---

Этот композабл — удобная обёртка над [`useAsyncData`](/docs/api/composables/use-async-data) и [`$fetch`](/docs/api/utils/$fetch).
Он сам строит ключ из URL и параметров запроса, подсказывает типы для URL по серверным маршрутам и выводит тип ответа API.

::note
`useFetch` вызывают напрямую в `setup`, плагине или прослойке маршрута (middleware). Он возвращает реактивные ссылки и кладёт ответ в payload Nuxt, чтобы при гидратации не запрашивать те же данные на клиенте повторно.
::

## Использование

```vue [pages/modules.vue]
<script setup lang="ts">
const { data, status, error, refresh, clear } = await useFetch('/api/modules', {
  pick: ['title'],
})
</script>
```

::tip{to="/docs/guide/recipes/custom-usefetch#recipe-api-client-with-auth"}
Нужен кастомный `useFetch` с заданными по умолчанию опциями (например, `baseURL` или заголовками авторизации)? Используйте `createUseFetch`, чтобы создать полностью типизированный кастомный композабл.
::

::note
`data`, `status` и `error` — это ref из Vue; к ним следует обращаться через `.value` внутри `<script setup>`, а `refresh`/`execute` и `clear` — обычные функции.
::

::note
`await` для `useFetch` не обязателен. На сервере Nuxt в любом случае ждёт разрешения промиса перед рендером, поэтому HTML всегда содержит данные. `await` влияет на то, что происходит после вызова: с ним выполнение приостанавливается, пока `data` не заполнится, и клиентская навигация блокируется до готовности данных; без него выполнение продолжается сразу, `data` начинается со значения по умолчанию до завершения запроса, а при клиентской навигации состояния загрузки и ошибки обрабатываются самостоятельно через ref-ы `status` и `error`. Эффект похож на опцию [`lazy`](#parameters), хотя `lazy` — явный способ включить неблокирующую навигацию.
::

Используя свойство `query`, вы можете добавить параметры поиска в запрос. Эта опция расширена из [unjs/ofetch](https://github.com/unjs/ofetch) и использует [unjs/ufo](https://github.com/unjs/ufo) для создания URL. Объекты автоматически превращаются в строку.

::note
URL запроса, ответ, а также `body`, `query` или `headers`, которые валидирует соответствующий обработчик, типизируются по маршрутам, которые обслуживает ваш сервер. Путь, собранный во время выполнения, разрешается в `unknown`, а указание типа ответа (`useFetch<Todo[]>(url)`) переопределяет то, что вывел Nuxt. Подробнее о [типизированных маршрутах](/docs/getting-started/data-fetching#typed-routes).
::

```ts [app/pages/index.vue]
const param1 = ref('value1')
const { data, status, error, refresh } = await useFetch('/api/modules', {
  query: { param1, param2: 'value2' },
})
```

В результате приведённого выше примера получится `https://api.nuxt.com/modules?param1=value1&param2=value2`.

Вы также можете использовать [перехватчики](/docs/api/utils/$fetch#interceptors):

```ts
const { data, status, error, refresh, clear } = await useFetch('/api/auth/login', {
  onRequest ({ request, options }) {
    // Устанавливает заголовки запроса
    options.headers.set('Authorization', '...')
  },
  onRequestError ({ request, options, error }) {
    // Обрабатывает ошибки запроса
  },
  onResponse ({ request, response, options }) {
    // Обрабатывает данные ответа
    localStorage.setItem('token', response._data.token)
  },
  onResponseError ({ request, response, options }) {
    // Обрабатывает ошибки ответа
  },
})
```

### Реактивный URL и общее состояние

URL может быть `computed`, обычным `ref` или функцией — данные обновятся при смене адреса:

```vue [pages/[id\\].vue]
<script setup lang="ts">
const route = useRoute()
const id = computed(() => route.params.id)

// При смене маршрута и обновлении id данные перезапросятся автоматически
const { data: post } = await useFetch(() => `/api/posts/${id.value}`)
</script>
```

Автоматически сгенерированный ключ уникален для каждого места вызова, поэтому `useFetch` с одинаковым URL и опциями в разных компонентах **не** будет делить состояние: каждый вызов выполняет свой запрос. Несколько экземпляров одного компонента состояние делят, так как используют одно место вызова. Чтобы разделить ref-ы `data`, `error` и `status` между разными компонентами, передайте каждому вызову один и тот же явный `key`:

::code-group

```vue [app/components/ComponentA.vue]
<script setup lang="ts">
// делит данные с ComponentB — выполняется только один запрос
const { data } = await useFetch('/api/random', { key: 'random' })
</script>
```

```vue [app/components/ComponentB.vue]
<script setup lang="ts">
// делит данные с ComponentA — выполняется только один запрос
const { data } = await useFetch('/api/random', { key: 'random' })
</script>
```

::

::tip
Состояние с ключом из `useFetch` доступно в приложении через [`useNuxtData`](/docs/api/composables/use-nuxt-data).
::

::warning
`useFetch` — зарезервированное имя, которое обрабатывает компилятор; свою функцию так называть нельзя. Чтобы создать кастомный вариант с заданными опциями, используйте [`createUseFetch`](/docs/api/composables/create-use-fetch).
::

::warning
Если вы столкнулись с тем, что переменная `data`, деструктурированная из `useFetch`, возвращает строку, а не разобранный JSON-объект, убедитесь, что ваш компонент не включает оператор импорта, подобный `import { useFetch } from '@vueuse/core'`.
::

:video-accordion{title="Видео Александра Лихтера: как не ошибаться с useFetch" videoId="njsGVmcWviY"}

:read-more{to="/docs/getting-started/data-fetching"}

### Реактивные опции запроса

Опции запроса могут быть реактивными: `computed`, `ref` и [вычисляемые геттеры](https://vuejs.org/guide/essentials/computed). При изменении реактивной опции выполняется повторный запрос с актуальным значением.

```ts
const searchQuery = ref('initial')
const { data } = await useFetch('/api/search', {
  query: { q: searchQuery },
})
// повторный запрос: /api/search?q=new%20search
searchQuery.value = 'new search'
```

Отключить это поведение можно через `watch: false`:

```ts
const searchQuery = ref('initial')
const { data } = await useFetch('/api/search', {
  query: { q: searchQuery },
  watch: false,
})
// повторного запроса не будет
searchQuery.value = 'new search'
```

## Тип

```ts [Signature]
export function useFetch<ResT, ErrorT = NuxtError<unknown>, DataT = ResT> (
  url: string | Request | Ref<string | Request> | (() => string | Request),
  options?: UseFetchOptions<ResT, DataT>,
): AsyncData<DataT, ErrorT> & Promise<AsyncData<DataT, ErrorT>>

type UseFetchOptions<ResT, DataT = ResT> = {
  key?: MaybeRefOrGetter<string>
  method?: MaybeRefOrGetter<string>
  query?: MaybeRefOrGetter<SearchParams>
  body?: MaybeRefOrGetter<RequestInit['body'] | Record<string, any>>
  headers?: MaybeRefOrGetter<Record<string, string> | [key: string, value: string][] | Headers>
  baseURL?: MaybeRefOrGetter<string>
  cache?: false | 'default' | 'force-cache' | 'no-cache' | 'no-store' | 'only-if-cached' | 'reload'
  server?: boolean
  lazy?: boolean
  immediate?: boolean
  getCachedData?: (key: string, nuxtApp: NuxtApp, ctx: AsyncDataRequestContext) => DataT | undefined
  deep?: boolean
  dedupe?: 'cancel' | 'defer'
  timeout?: number
  enabled?: MaybeRefOrGetter<boolean>
  serialize?: boolean
  middleware?: AsyncDataMiddleware<ResT>[]
  default?: () => DataT | Ref<DataT>
  transform?: (input: ResT) => DataT | Promise<DataT>
  pick?: string[]
  $fetch?: typeof globalThis.$fetch
  watch?: MultiWatchSources | false
}

type AsyncDataRequestContext = {
  /** Причина этого запроса данных */
  cause: 'initial' | 'refresh:manual' | 'refresh:hook' | 'watch'
}

type AsyncData<DataT, ErrorT> = {
  data: Ref<DataT | undefined>
  pending: Ref<boolean>
  refresh: (opts?: AsyncDataExecuteOptions) => Promise<void>
  execute: (opts?: AsyncDataExecuteOptions) => Promise<void>
  clear: () => void
  error: Ref<ErrorT | undefined>
  status: Ref<AsyncDataRequestStatus>
}

interface AsyncDataExecuteOptions {
  dedupe?: 'cancel' | 'defer'
  timeout?: number
  signal?: AbortSignal
}

type AsyncDataRequestStatus = 'idle' | 'pending' | 'success' | 'error'
```

## Параметры

- `URL` (`string | Request | Ref<string | Request> | () => string | Request`): URL или объект `Request`. Может быть строкой, `Request`, ref Vue или функцией; поддерживается реактивность.

- `options` (object): настройки запроса. Принимает все [опции `$fetch`](/docs/api/utils/$fetch#options), такие как `retry`, `responseType` или перехватчики, а также [`AsyncDataOptions`](/docs/api/composables/use-async-data#parameters). Любая опция может быть константой, `ref` или `computed`.

| Опция | Тип | По умолчанию | Описание |
| ---| --- | --- | --- |
| `key` | `MaybeRefOrGetter<string>` | авто | Уникальный ключ дедупликации; если не задан — из URL, опций и места вызова в исходном коде. |
| `method` | `string` | `'GET'` | HTTP-метод. |
| `query` | `object` | - | Параметры строки запроса. Поддержка ref/computed. |
| `body` | `RequestInit['body'] \| Record<string, any>` | - | Тело запроса; объекты сериализуются. Поддержка ref/computed. |
| `headers` | `Record<string, string> \| [key, value][] \| Headers` | - | Заголовки. |
| `baseURL` | `string` | - | Базовый URL. |
| `timeout` | `number` | - | Таймаут в мс до отмены запроса. |
| `cache` | `false \| string` | - | Кэш: `false` отключает или значения Fetch API: `default`, `no-store` и т.д. |
| `server` | `boolean` | `true` | Выполнять ли запрос на сервере. |
| `lazy` | `boolean` | `false` | При `true` — после загрузки маршрута (не блокирует навигацию). |
| `immediate` | `boolean` | `true` | При `false` запрос не стартует сразу. |
| `default` | `() => DataT` | - | Значение `data` до завершения асинхронной части. |
| `transform` | `(input: DataT) => DataT \| Promise<DataT>` | - | Преобразование результата после получения. |
| `getCachedData`| `(key, nuxtApp, ctx) => DataT \| undefined` | - | Возврат кэшированных данных; см. значение по умолчанию ниже. |
| `pick` | `string[]` | - | Оставить в результате только перечисленные ключи. |
| `watch` | `MultiWatchSources \| false` | - | Реактивные источники для автообновления; `false` отключает. |
| `deep` | `boolean` | `false` | Глубокий `ref`; при `false` — поверхностный (`shallow`), быстрее, если глубокая реактивность не нужна. |
| `dedupe` | `'cancel' \| 'defer'` | `'cancel'` | Не дублировать запросы с одним ключом. |
| `enabled` :badge[v4.5]{color="info" size="xs" class="align-middle"} | `boolean` | `true` | Барьер, разрешающий или блокирующий запуск запроса. При `false` блокируются все вызовы (начальная загрузка, `execute`/`refresh` и срабатывания `watch`); при переключении `true` → `false` текущий запрос отменяется без очистки `data`. Повторное включение само по себе не перезапрашивает данные. |
| `serialize` :badge[v4.6]{color="info" size="xs" class="align-middle"} | `boolean` | `true` | Сохранять ли разрешённые данные в payload Nuxt (`__NUXT_DATA__`). При `false` данные, загруженные на сервере, не попадают в payload, и клиент перезапросит их после гидрации, если компонент их рендерит. Используйте вместе с [ленивой гидрацией](/docs/guide/best-practices/performance#lazy-hydration), чтобы избежать несоответствий гидрации и лишних клиентских запросов. |
| `middleware` :badge[v4.6]{color="info" size="xs" class="align-middle"} | `AsyncDataMiddleware[]` | - | Функции, оборачивающие выполнение запроса. Каждая получает `next`, запускающий остальную цепочку и разрешающийся в данные, и контекст обработчика (`{ signal }`). Первый элемент — самая внешняя обёртка. Вызовите `next()`, чтобы продолжить, или бросьте ошибку, чтобы прервать. |
| `$fetch` | `typeof globalThis.$fetch` | - | Своя реализация `$fetch`. См. [Custom useFetch in Nuxt](/docs/guide/recipes/custom-usefetch). |

::note
Любую опцию можно задать через `computed` или `ref` — при изменении выполнится новый запрос.
::

**Значение `getCachedData` по умолчанию:**

```ts
const getDefaultCachedData = (key, nuxtApp, ctx) => nuxtApp.isHydrating
  ? nuxtApp.payload.data[key]
  : nuxtApp.static.data[key]
```
Кэширование срабатывает только при включённом `experimental.payloadExtraction` в `nuxt.config`.

## Возвращаемое значение

| Имя | Тип | Описание |
| --- | --- |--- |
| `data` | `Ref<DataT \| undefined>` | Результат асинхронного запроса. |
| `refresh` | `(opts?: AsyncDataExecuteOptions) => Promise<void>` | Ручное обновление. По умолчанию Nuxt ждёт завершения текущего `refresh` перед следующим вызовом. |
| `execute` | `(opts?: AsyncDataExecuteOptions) => Promise<void>` | Синоним `refresh`. |
| `error` | `Ref<ErrorT \| undefined>` | Ошибка, если запрос не удался. |
| `status` | `Ref<'idle' \| 'pending' \| 'success' \| 'error'>` | Статус запроса (см. ниже). |
| `pending` | `Ref<boolean>` | `true`, пока запрос выполняется. С [`experimental.pendingWhenIdle`](/docs/guide/going-further/experimental-features#pendingwhenidle) также `true`, когда `status` равен `idle` и кэшированных данных нет. |
| `clear` | `() => void` | Сброс `data` в `undefined` (или `options.default()`), `error` в `undefined`, `status` в `idle`, отмена ожидающих запросов. |

### Значения `status`

- `idle`: запрос ещё не начался (например, `{ immediate: false }` или `{ server: false }` при SSR)
- `pending`: запрос выполняется
- `success`: успех
- `error`: ошибка

::note
Если на сервере данные не запрашивались (например, с `server: false`), они _не_ загрузятся до завершения гидратации. Даже при `await useFetch` на клиенте в `<script setup>` значение `data` останется `undefined`.
::

### Примеры

:link-example{to="/docs/examples/advanced/use-custom-fetch-composable"}

:link-example{to="/docs/examples/features/data-fetching"}
