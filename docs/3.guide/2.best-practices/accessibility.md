---
navigation.title: 'Доступность'
title: Доступность в Nuxt
description: Рекомендации по доступности приложений Nuxt.
---

Большая часть того, что делает приложение доступным, не связана именно с Nuxt: цветовой контраст, семантика форм и ARIA работают здесь так же, как в любом приложении на Vue или чистом HTML, и [ресурсы](#useful-resources) в конце этого руководства хорошо их покрывают.

Что Nuxt действительно меняет, так это навигацию. После гидрации приложения маршрутизация идёт на клиенте, поэтому документ больше не перезагружается, и браузер перестаёт объявлять новую страницу и сбрасывать фокус за вас. В Nuxt есть возможности, закрывающие часть этого пробела, а остальное покрывают несколько соглашений. В этом руководстве описаны лучшие практики для такого случая.

::tip
[`@nuxt/a11y`](https://github.com/nuxt/a11y) выявляет проблемы доступности в ваших компонентах во время разработки, в дополнение к практикам ниже. Он в альфе, так что его API может меняться.
::

## Объявление маршрутов {#route-announcements}

Скринридеры сами объявляют полную загрузку страницы, но никак не могут узнать, что произошла клиентская навигация. [`<NuxtRouteAnnouncer>`](/docs/api/components/nuxt-route-announcer) решает это: рендерит скрытую live region и после каждой навигации записывает в неё заголовок новой страницы:

```vue [app.vue]
<template>
  <NuxtRouteAnnouncer />
  <NuxtPage />
</template>
```

Анонсер читает заголовок, отрендеренный Unhead, поэтому он полезен ровно настолько, насколько хороши ваши заголовки. Если у двух маршрутов одинаковый `<title>`, пользователь ничего не услышит при переходе между ними.

Когда нужно объявить что-то другое или изменить срочность объявления, используйте [`useRouteAnnouncer`](/docs/api/composables/use-route-announcer):

```vue [app/pages/search.vue]
<script setup lang="ts">
const { set } = useRouteAnnouncer()
const { data: results } = await useFetch('/api/search')

watch(results, (results) => {
  set(`${results?.length ?? 0} results found`)
})
</script>
```

:read-more{title="NuxtRouteAnnouncer" to="/docs/api/components/nuxt-route-announcer"}

Для обновлений в пределах страницы, которые не являются навигацией, например ошибок валидации формы или тостов, используйте [`<NuxtAnnouncer>`](/docs/api/components/nuxt-announcer) вместе с [`useAnnouncer`](/docs/api/composables/use-announcer).

## Заголовки страниц

Поскольку анонсер маршрутов ориентируется на заголовок документа, дать каждому маршруту уникальный заголовок — самое ценное, что можно сделать. Задайте глобальный шаблон в `app.vue`, а каждая страница пусть подставляет свою часть:

```vue [app.vue]
<script setup lang="ts">
useHead({
  titleTemplate: title => title ? `${title} - Nuxt` : 'Nuxt',
})
</script>
```

```vue [app/pages/about.vue]
<script setup lang="ts">
useHead({
  title: 'About us',
})
</script>
```

Если заголовки берутся из метаданных маршрута, а не из самой страницы, можно читать значения [`definePageMeta`](/docs/directory-structure/app/pages#page-metadata) из [`useRoute`](/docs/api/composables/use-route) в макете.

:read-more{title="SEO и мета-теги" to="/docs/getting-started/seo-meta#dynamic-title"}

## Ссылки {#links}

Используйте [`<NuxtLink>`](/docs/api/components/nuxt-link) для навигации внутри приложения. Он рендерит настоящий `<a href="...">`: такой элемент получает фокус, попадает в порядок табуляции и работает с кликом средней кнопкой мыши и «открыть в новой вкладке» — всё это пришлось бы заново реализовывать на `<div>` с обработчиком `@click`, вызывающим `navigateTo`.

```vue
<template>
  <NuxtLink to="/about">About page</NuxtLink>
</template>
```

В меню или хлебных крошках ссылка, совпадающая с текущим маршрутом, уже выставляет `aria-current="page"`, так что вспомогательные технологии понимают, где вы находитесь. Там, где связь лучше описывает другое значение, например шаг в многостраничной форме, задайте [`ariaCurrentValue`](/docs/api/components/nuxt-link#routerlink):

```vue
<template>
  <NuxtLink
    to="/checkout/payment"
    aria-current-value="step"
  >Payment</NuxtLink>
</template>
```

Vue Router определяет совпадение ссылки по маршруту и его параметрам, [а не по query](https://router.vuejs.org/guide/essentials/active-links.html), поэтому ссылка, отличающаяся от текущей страницы только query, тоже помечается как текущая: набор фильтров или список строк `?edit=<id>` разом объявят «текущая страница». Текущим должен быть только один элемент в наборе, поэтому задайте таким ссылкам собственный `aria-current`. Он имеет приоритет над значением роутера, а `undefined` удаляет атрибут:

```vue
<script setup lang="ts">
const route = useRoute()
</script>

<template>
  <NuxtLink
    :to="{ query: { status: 'open' } }"
    :aria-current="route.query.status === 'open' ? 'true' : undefined"
  >Open</NuxtLink>
</template>
```

Если ссылки переключают панели одной и той же страницы, [паттерн табов](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/), с `role="tab"` и `aria-selected`, может подойти лучше, чем `aria-current`.

Ссылки на файлы в каталоге `public/` или на другое приложение на том же origin не являются маршрутами, известными Vue Router. Пометьте их как [`external`](/docs/api/components/nuxt-link#handling-static-file-and-cross-app-links), чтобы браузер выполнил настоящую навигацию, а не пытался сопоставить маршрут.

:read-more{title="NuxtLink" to="/docs/api/components/nuxt-link"}

## Управление фокусом

После клиентской навигации фокус остаётся там, где был, обычно на ссылке, которую пользователь только что активировал. Vue Router его не перемещает, и Nuxt тоже, поэтому пользователь клавиатуры может снова пройти табом через весь хедер, чтобы добраться до изменившегося контента.

Обычное решение — skip link первым пунктом табуляции в приложении; он помогает и при начальной загрузке страницы:

```vue [app.vue]
<template>
  <a
    class="skip-link"
    href="#main"
  >Skip to main content</a>
  <AppHeader />
  <main id="main">
    <NuxtPage />
  </main>
</template>

<style>
.skip-link {
  position: absolute;
  left: -9999px;
}
.skip-link:focus {
  position: static;
}
</style>
```

Переход по ссылке на `#main` перемещает точку начала последовательной навигации фокуса браузера на `<main>`, хотя сам `<main>` не фокусируемый, поэтому в современных браузерах следующий <kbd>Tab</kbd> переходит к первому фокусируемому элементу после этой точки: внутрь `<main>`, если там такой есть, иначе мимо него.

Если это подходит приложению, можно пойти дальше и перемещать фокус в основную область из плагина при каждом изменении пути навигацией. Скрипт может сфокусировать `<main>`, только если у него есть `tabindex="-1"`. Используйте `-1`, а не положительное значение, которое переместило бы элемент в порядке табуляции и всех бы удивило:

```vue [app.vue]
<template>
  <!-- ... -->
  <main
    id="main"
    tabindex="-1"
  >
    <NuxtPage />
  </main>
</template>
```

Навигация, меняющая только query или хеш, например ссылка-фильтр или сам skip link, оставляет фокус на месте:

```ts [app/plugins/focus-main.client.ts]
export default defineNuxtPlugin(() => {
  useRouter().afterEach((to, from) => {
    if (to.path === from.path) {
      return
    }
    nextTick(() => document.getElementById('main')?.focus())
  })
})
```

::note
При `tabindex="-1"` клик внутри `<main>` по контенту, который не находится внутри другого фокусируемого элемента, может сфокусировать сам `<main>`: браузер фокусирует ближайшего фокусируемого предка кликнутого элемента. Учитывайте это, если приложение возвращает фокус на ранее сфокусированный элемент, например при закрытии диалога.
::

::tip
Попробуйте пройти по приложению, используя только клавиатуру. Табуляция от skip link в `<main>` после пары навигаций быстро выявит большинство проблем с фокусом.
::

## Поведение прокрутки

Nuxt прокручивает наверх при переходе на новый маршрут, восстанавливает прежнюю позицию при возврате назад и прокручивает к хеш-целям. Если нужно иное поведение, например плавная прокрутка или другой отступ, настройте [`scrollBehaviorType`](/docs/guide/recipes/custom-routing#scroll-behavior-for-hash-links) или напишите собственный `scrollBehavior` в [`router.options.ts`](/docs/guide/recipes/custom-routing#router-options). Учтите, что плавная прокрутка должна уважать настройку пользователя `prefers-reduced-motion`.

:read-more{title="Кастомная маршрутизация" to="/docs/guide/recipes/custom-routing"}

## Полезные ресурсы {#useful-resources}

- [Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/)
- [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [Understanding WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/)
