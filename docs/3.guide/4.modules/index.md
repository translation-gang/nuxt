---
title: 'Руководство для авторов модулей'
titleTemplate: '%s'
description: 'Как создать модуль Nuxt для интеграции, расширения или доработки приложений.'
navigation: false
surround: false
---

[Конфигурация](/docs/api/nuxt-config) и [хуки](/docs/guide/going-further/hooks) Nuxt позволяют настраивать почти всё и добавлять интеграции: плагины Vue, CMS, серверные маршруты, компоненты, логирование и т.д.

**Модули Nuxt** — это функции, которые последовательно выполняются при запуске Nuxt в режиме разработки (`nuxt dev`) или при сборке проекта для продакшена (`nuxt build`). С помощью модулей вы можете инкапсулировать, полноценно тестировать и распространять собственные решения в виде npm-пакетов, не добавляя лишний шаблонный код в проект и не внося изменений в сам Nuxt.

::card-group{class="sm:grid-cols-1"}
  ::card{icon="i-lucide-rocket" title="Создайте первый модуль" to="/docs/guide/modules/getting-started"}
  Узнайте, как создать первый модуль Nuxt на официальном стартовом шаблоне.
  ::
  ::card{icon="i-lucide-box" title="Устройство модуля" to="/docs/guide/modules/module-anatomy"}
  Узнайте, как устроены модули Nuxt и как их описывать.
  ::
  ::card{icon="i-lucide-code" title="Плагины, компоненты и другое" to="/docs/guide/modules/recipes-basics"}
  Узнайте, как подключать из модуля плагины, компоненты, композаблы и серверные маршруты.
  ::
  ::card{icon="i-lucide-link" title="Зависимости от других модулей" to="/docs/guide/modules/module-dependencies"}
  Объявляйте зависимости от других модулей с ограничениями версий и слиянием конфигурации.
  ::
  ::card{icon="i-lucide-layers" title="Хуки и расширение типов" to="/docs/guide/modules/recipes-advanced"}
  Освойте хуки жизненного цикла, виртуальные файлы и объявления TypeScript в модулях.
  ::
  ::card{icon="i-lucide-test-tube" title="Тестирование модуля" to="/docs/guide/modules/testing"}
  Узнайте, как тестировать модуль Nuxt юнит-, интеграционными и E2E-тестами.
  ::
  ::card{icon="i-lucide-medal" title="Лучшие практики" to="/docs/guide/modules/best-practices"}
  Создавайте производительные и поддерживаемые модули Nuxt по этим рекомендациям.
  ::
  ::card{icon="i-lucide-globe" title="Публикация и обмен модулем" to="/docs/guide/modules/ecosystem"}
  Присоединяйтесь к экосистеме модулей Nuxt и публикуйте модуль в npm.
  ::
::
