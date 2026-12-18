---
navigation.title: 'Производительность Nuxt'
title: Производительность Nuxt
description: Рекомендации по повышению производительности приложений Nuxt.
---

В Nuxt есть встроенные возможности для повышения производительности и улучшения [Core Web Vitals](https://web.dev/articles/vitals). Есть и модули ядра Nuxt для точечной оптимизации. В этом разделе — рекомендации по производительности.

## Встроенные возможности

Nuxt предоставляет несколько встроенных возможностей для оптимизации. Понимание их работы важно для достижения высокой скорости.

### Ссылки

[`<NuxtLink>`](/docs/api/components/nuxt-link) заменяет и `<RouterLink>` Vue Router, и обычный `<a>`. Компонент определяет внутренняя ссылка или внешняя и рендерит её с учётом оптимизаций (префетч, атрибуты по умолчанию и т.д.)

```html
<template>
  <NuxtLink to="/about">О странице</NuxtLink>
</template>

<!-- Рендерится в ссылку с Vue Router и умным префетчем -->
<a href="/about">О странице</a>
```

В Nuxt по умолчанию включён умный префетч: когда ссылка попадает в зону видимости (по умолчанию — вьюпорт или при скролле), подгружается JavaScript целевой страницы, чтобы при клике она открывалась быстрее.

Можно включить префетч по взаимодействию:

```ts
export default defineNuxtConfig({
  experimental: {
    defaults: {
      nuxtLink: {
        prefetchOn: {
          interaction: true,
          visibility: false,
        },
      },
    },
  },
})
```

:read-more{title="NuxtLink" to="/docs/api/components/nuxt-link"}

### Подсказки ресурсов

Чтобы ускорить клиентскую навигацию, Nuxt добавляет подсказки ресурсов (resource hints) для JavaScript- и CSS-чанков, которые разрешает запрос. `<link rel="preload">` (или `modulepreload`) помечает чанки, нужные самой странице, а `<link rel="prefetch">` помечает чанки, которые лениво импортируют точка входа и отрендеренные компоненты, чтобы они были прогреты, если пользователь позже перейдёт к ним.

Подсказки preload начинают действовать, как только HTML разобран. Подсказки prefetch рендерятся внутри элемента `<template>`, поэтому браузер игнорирует их, пока Nuxt не активирует их, когда приложение будет готово (см. [`onNuxtReady`](/docs/api/utils/on-nuxt-ready)). Они также не попадают в заголовок ответа `Link` и в 103 Early Hints. Так они не конкурируют с собственными ресурсами страницы, пока она загружается. Это можно отключить с помощью [`experimental.deferPrefetchHints`](/docs/guide/going-further/experimental-features#deferprefetchhints). При включённом режиме экономии трафика или соединении 2G они не активируются вовсе. У маршрутов, отдаваемых с [`noScripts`](/docs/guide/going-further/features#noscripts), нет клиента, который их активирует, поэтому их подсказки prefetch для не-скриптовых ресурсов не откладываются.

В большом приложении набор префетченных чанков может вырасти сверх того, что странице действительно нужно. Публичная страница и приложение для авторизованных пользователей часто делят один entry-чанк, поэтому пререндеренная публичная страница может префетчить чанки, которые использует только приложение после входа, расходуя трафик на чанки, которые посетитель никогда не загрузит.

Чтобы прекратить префетч чанка, установите `prefetch` в `false` в его записи манифеста в хуке [`build:manifest`](/docs/api/advanced/hooks#nuxt-hooks-build-time):

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  hooks: {
    'build:manifest': (manifest) => {
      for (const chunk of Object.values(manifest)) {
        if (chunk.src?.startsWith('pages/app/')) {
          chunk.prefetch = false
        }
      }
    },
  },
})
```

Это убирает подсказку `rel="prefetch"` для каждого чанка, исходник которого лежит в `pages/app/`, сохраняя чанки в бандле и подсказки `preload` и `modulepreload` без изменений. Настройте префикс в `startsWith` под директорию, чьи чанки не должны префетчиться с публичных страниц.

Также можно предзагружать конкретные компоненты или маршруты из своего кода с помощью [`preloadComponents`](/docs/api/utils/preload-components), [`preloadRouteComponents`](/docs/api/utils/preload-route-components) и [`prefetchComponents`](/docs/api/utils/prefetch-components).

### Гибридный рендеринг

В сложных приложениях может понадобиться гибко управлять тем, как рендерится приложение: часть страниц — при сборке, часть — на клиенте.

Гибридный рендеринг задаёт разные правила кэширования по маршрутам через Route Rules:

```ts
export default defineNuxtConfig({
  routeRules: {
    '/': {
      prerender: true,
    },
    '/products/**': {
      swr: 3600,
    },
    '/blog': {
      isr: 3600,
    },
    '/admin/**': {
      ssr: false,
    },
  },
})
```

Nuxt автоматически регистрирует соответствующие middleware и оборачивает маршруты обработчиками кэша Nitro.

:read-more{title="Гибридный рендеринг" to="/docs/guide/concepts/rendering#hybrid-rendering"}

### Ленивая загрузка компонентов

Чтобы подгружать компонент динамически (lazy-loading), добавьте префикс `Lazy` к имени компонента. Это полезно, когда компонент нужен не всегда.

```html
<script setup lang="ts">
const show = ref(false)
</script>

<template>
  <div>
    <h1>Горы</h1>
    <LazyMountainsList v-if="show" />
    <button v-if="!show" @click="show = true">Показать список</button>
  </div>
</template>
```

Префикс `Lazy` откладывает загрузку кода компонента до нужного момента и помогает уменьшить размер JavaScript-бандла.

:read-more{title="Ленивая загрузка компонентов" to="/docs/directory-structure/app/components#dynamic-imports"}

### Ленивая гидрация

Не всегда нужно гидратировать все компоненты при первой загрузке. Ленивая гидрация позволяет контролировать, когда компонент станет интерактивным, и улучшить время до интерактивности. В Nuxt (с v3.16) можно задать момент гидрации.

```html
<template>
  <div>
    <LazyMyComponent hydrate-on-visible />
  </div>
</template>
```

Так можно отложить гидрацию части компонентов до появления в зоне видимости или до завершения более важных задач в браузере.

:read-more{title="Ленивая гидрация" to="/docs/directory-structure/app/components#delayed-or-lazy-hydration"}

Для контентных и маркетинговых сайтов, которым нужно мало клиентской интерактивности или она не нужна вовсе, можно пойти дальше и совместить пререндер, правило маршрута `noScripts`, [серверные компоненты](/docs/guide/concepts/server-components) и ленивую гидрацию, чтобы отдавать почти ноль JavaScript.

:read-more{title="Почти статические сайты" to="/docs/guide/recipes/mostly-static-sites"}

### Получение данных

Чтобы не запрашивать одни и те же данные дважды (на сервере и на клиенте), в Nuxt есть [`useFetch`](/docs/api/composables/use-fetch) и [`useAsyncData`](/docs/api/composables/use-async-data). Они передают данные с сервера клиенту в payload вместо повторного запроса.

:read-more{title="Получение данных" to="/docs/getting-started/data-fetching"}

## Модули ядра Nuxt

Помимо встроенных возможностей, команда Nuxt поддерживает модули для дополнительной оптимизации: изображения, шрифты, сторонние скрипты.

### Изображения

Неоптимизированные изображения сильно влияют на производительность и метрику [Largest Contentful Paint (LCP)](https://web.dev/articles/lcp).

В Nuxt можно использовать модуль [Nuxt Image](https://image.nuxt.com/) — оптимизация изображений из коробки: изменение размера и преобразования через встроенный оптимизатор или ваш CDN.

:video-accordion{title="Видео от LearnVue про Nuxt Image" videoId="_UBff2eqGY0"}

[`<NuxtImg>`](/docs/api/components/nuxt-img) заменяет тег `<img>` и добавляет:

* Оптимизацию локальных и удалённых изображений через встроенный провайдер
* Преобразование `src` в оптимизированные URL (WebP, Avif и др.)
* Автоматическое изменение размера по `width` и `height`
* Генерацию адаптивных `sizes` при указании опции sizes
* Нативный `lazy loading` и остальные атрибуты `<img>`

Изображения можно разделить по важности: те, что нужны сразу (LCP), и те, что можно подгрузить позже:

```html
<template>
  <!-- 🚨 Нужно загрузить как можно раньше -->
  <NuxtImg
    src="/hero-banner.jpg"
    format="webp"
    :preload="{ fetchPriority: 'high' }"
    loading="eager"
    width="200"
    height="100"
  />

  <!-- 🐌 Можно загрузить позже -->
  <NuxtImg
    src="/facebook-logo.jpg"
    format="webp"
    loading="lazy"
    fetchpriority="low"
    width="200"
    height="100"
  />
</template>
```

:read-more{title="Nuxt Image" to="https://image.nuxt.com/usage/nuxt-img"}

### Шрифты

[Nuxt Fonts](https://fonts.nuxt.com/) оптимизирует шрифты (включая кастомные) и убирает лишние сетевые запросы для лучшей производительности и приватности.

Модуль автоматически хостит шрифты (через [fontaine](https://github.com/unjs/fontaine)), что уменьшает сдвиги верстки при загрузке веб-шрифтов.

:video-accordion{title="Доклад Daniel Roe о Nuxt Fonts" videoId="D3F683UViBY"}

Nuxt Fonts обрабатывает CSS и при объявлении `font-family` автоматически:

1. **Находит шрифты** — ищет файлы в public/, затем провайдеры (Google, Bunny, Fontshare).
2. **Генерирует @font-face** — подставляет правила загрузки из нужных источников.
3. **Проксирует и кэширует** — перенаправляет URL на `/_fonts`, скачивает и кэширует локально.
4. **Создаёт метрики fallback** — подстраивает системные шрифты под веб-шрифты, снижая [CLS](https://web.dev/articles/cls).
5. **Включает шрифты в сборку** — добавляет в проект с хешированием имён и длинным кэшем.

Поддерживаются несколько провайдеров, их можно расширять и заменять.

### Скрипты

Сторонние ресурсы (аналитика, виджеты, карты, соцсети) улучшают функциональность, но могут сильно ухудшать [Interaction to Next Paint (INP)](https://web.dev/articles/inp) и LCP.

[Nuxt Scripts](https://scripts.nuxt.com/) загружает сторонние скрипты с лучшей производительностью, приватностью и безопасностью.

:video-accordion{title="Видео Alex Lichter про Nuxt Scripts" videoId="sjMqUUvH9AE"}

Nuxt Scripts даёт слой поверх сторонних скриптов с поддержкой SSR и типизацией, сохраняя контроль над способом загрузки.

```ts
const { onLoaded, proxy } = useScriptGoogleAnalytics(
  {
    id: 'G-1234567',
    scriptOptions: {
      trigger: 'manual',
    },
  },
)
// ставить события в очередь до загрузки ga
proxy.gtag('config', 'UA-123456789-1')
// или дождаться загрузки ga
onLoaded((gtag) => {
  // скрипт загружен
})
```

:read-more{title="Nuxt Scripts" to="https://scripts.nuxt.com/scripts"}

## Инструменты профилирования

Чтобы улучшать производительность, её нужно измерять: сначала в разработке, затем на продакшене.

### Nuxi Analyze

[Команда](/docs/api/commands/analyze) `nuxi` позволяет анализировать продакшен-бандл приложения Nuxt. Используется `vite-bundle-visualizer` (аналог `webpack-bundle-analyzer`) для визуализации бандла и поиска самых тяжёлых частей.

Крупные блоки на диаграмме часто указывают на возможность оптимизации: разбиение, ленивая загрузка или замена библиотеки. Большие блоки из многих элементов можно уменьшить, импортируя только нужные части; отдельные крупные блоки — вынести в lazy loading.

### Nuxt DevTools

[Nuxt DevTools](/modules/devtools) даёт представление о приложении Nuxt, помогает находить узкие места и управлять конфигурацией.

![Пример Nuxt DevTools](https://user-images.githubusercontent.com/11247099/217670806-fb39aeff-3881-44e5-b9c8-6c757f5925fc.png)

Возможности для оценки производительности:
1. **Timeline** — время на рендеринг, обновление и инициализацию компонентов.
2. **Assets** — размеры файлов (например, изображений) без преобразований.
3. **Render Tree** — связи между компонентами Vue, скриптами и стилями для оптимизации загрузки.
4. **Inspect** — список файлов приложения с размерами и временем выполнения.

### Chrome DevTools

В Chrome DevTools полезны вкладки **Performance** и **Lighthouse**.

В [Performance](https://developer.chrome.com/docs/devtools/performance/overview) сразу видны **LCP** и **CLS** для текущей страницы (хорошо / нужно улучшить / плохо). При взаимодействии с страницей фиксируется **INP** — картина Core Web Vitals с учётом устройства и сети.

![Панель Performance в Chrome DevTools](https://developer.chrome.com/static/docs/devtools/performance/image/cpu-throttling_856.png)

[Lighthouse](https://developer.chrome.com/docs/devtools/lighthouse) проверяет производительность, доступность, SEO, PWA и лучшие практики и формирует отчёт. Неуспешные проверки подсказывают, что улучшить.

![Lighthouse](https://developer.chrome.com/static/docs/lighthouse/images/lighthouse-overview_720.png)

У каждой проверки есть документация: зачем она нужна и как исправить проблемы.

### PageSpeed Insights

[PageSpeed Insights (PSI)](https://developers.google.com/speed/docs/insights/v5/about) оценивает опыт пользователя на мобильных и десктопах и даёт рекомендации по улучшению.

Есть лабораторные и полевые данные: лабораторные помогают отлаживать в контролируемых условиях, полевые отражают реальный опыт пользователей.

### Web Page Test

[WebPageTest](https://www.webpagetest.org/) — инструмент для детальной диагностики производительности страницы в разных условиях.

Тесты можно запускать из разных регионов, в реальных браузерах и при настраиваемых условиях сети.

## Типичные проблемы

В более сложных приложениях Nuxt часто встречаются перечисленные ниже проблемы. Их понимание и исправление улучшает производительность.

### Перебор с плагинами

**Проблема**: много плагинов или плагины с тяжёлой инициализацией замедляют гидрацию и ухудшают UX.

**Решение**: проверьте, можно ли часть логики перенести в композабл или утилиту.

### Неиспользуемый код и зависимости

**Проблема**: со временем в проекте накапливаются неиспользуемые зависимости и код, увеличивая размер бандла.

**Решение**: проверьте `package.json` на лишние зависимости и код на неиспользуемые утилиты, композаблы и функции.

### Игнорирование рекомендаций Vue по производительности

**Проблема**: в [документации Vue](https://vuejs.org/guide/best-practices/performance) описаны приёмы оптимизации, применимые и в Nuxt, но разработчики часто фокусируются только на Nuxt и забывают про Vue.

**Решение**: используйте `shallowRef`, `v-memo`, `v-once` и другие приёмы из документации Vue.

### Отход от принятых паттернов

**Проблема**: в больших командах каждый может тянуть свои подходы из других проектов, что ведёт к конфликтам и проблемам с производительностью.

**Решение**: зафиксируйте правила и паттерны, например [Good practices and Design Patterns for Vue Composables](https://dev.to/jacobandrewsky/good-practices-and-design-patterns-for-vue-composables-24lk).

### Загрузка всего сразу

**Проблема**: без явного порядка загрузки всё запрашивается одновременно, что замедляет страницу и ухудшает UX.

**Решение**: используйте прогрессивное улучшение: сначала основной контент, затем дополнительные слои по мере возможностей браузера и сети.

## Полезные материалы

1. [Apply instant loading with the PRPL pattern](https://web.dev/articles/apply-instant-loading-with-prpl)
2. [Perceived performance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/Perceived_performance)
3. [Understanding Critical Rendering Path](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Critical_rendering_path)
