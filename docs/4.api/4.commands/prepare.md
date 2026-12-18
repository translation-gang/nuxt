---
title: "Подготовка проекта (nuxt prepare)"
description: Создаёт каталог `.nuxt` в приложении и генерирует типы.
links:
  - label: "«Исходный код»"
    icon: i-simple-icons-github
    to: https://github.com/nuxt/cli/blob/main/packages/nuxi/src/commands/prepare.ts
    size: xs
---

<!--prepare-cmd-->
```bash [Terminal]
npx nuxt prepare [ROOTDIR] [--dotenv] [--cwd=<directory>] [--logLevel=<silent|info|verbose>] [--envName] [-e, --extends=<layer-name>]
```
<!--/prepare-cmd-->

Команда `prepare` создаёт каталог [`.nuxt`](/docs/directory-structure/nuxt) и генерирует типы. Полезна в CI или как скрипт `postinstall` в [`package.json`](/docs/directory-structure/package).

## Аргументы

<!--prepare-args-->
Аргумент | Описание
--- | ---
`ROOTDIR="."` | Рабочая директория (по умолчанию: `.`)
<!--/prepare-args-->

## Опции

<!--prepare-opts-->
Опция | По умолчанию | Описание
--- | --- | ---
`--dotenv` |  | Путь к файлу `.env` для загрузки, относительно корня проекта
`--cwd=<directory>` |  | Рабочая директория; переопределяет ROOTDIR (по умолчанию: `.`)
`--logLevel=<silent\|info\|verbose>` |  | Уровень логирования при сборке
`--envName` |  | Окружение для разрешения переопределений конфигурации (для сборки по умолчанию `production`, для dev-сервера — `development`)
`-e, --extends=<layer-name>` |  | Расширение от слоя Nuxt
<!--/prepare-opts-->

::note
Эта команда устанавливает для `process.env.NODE_ENV` значение `production`.
::
