# Создание нового проекта

Для начала вы должны узнать, что мы пользуемся bun и экосистемой tanstack. Поэтому, если что-то уже реализовано в tanstack, то смело берем его, а не конкурента.

```sh
take my-awesome-project # создаем и переходим в пустую папку проекта
bun create @tanstack/start@latest
┌  Let's configure your TanStack Start application
│
◇  What would you like to name your project?
│  .
│
◇  Would you like to use Tailwind CSS?
│  Yes
│
◇  Select toolchain
│  Biome
│
◇  Select deployment adapter
│  Nitro (agnostic)
│
◇  What add-ons would you like for your project?
│  Drizzle, Form, Shadcn, Query
│
◇  Would you like any examples?
│  none
│
◇  Drizzle: Database Provider
│  PostgreSQL
│
◇  Initialized git repository
│
◇  Installed dependencies
│
◇  Installed additional shadcn components
│
└  Your TanStack Start app is ready in 'greed-island'.

Use the following commands to start your app:
% cd .
% bun --bun run dev

Please check the README.md for information on testing, styling, adding routes, etc.
```

Выбираем Shadcn, Query, остальное опционально.

# Настроим bun
https://bun.com/docs/guides/ecosystem/tanstack-start
https://github.com/bun-templates/bun-tanstack-start

Немного поменяем скрипты, чтоб гарантированно выполнялось всё через bun

```json
{
  "scripts": {
    "dev": "bun --bun vite dev", 
    "build": "bun --bun vite build", 
    "serve": "bun --bun vite preview"
  }
}
```
ну и добавляем нюансы с nitro


# Настройка biome
Ставим его форматтером по умолчанию и скачиваем плагин biomejs (для vscode)


# Настройка тестов


# Подготоавливаем проект
