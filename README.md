# Vue Boilerplate (Vite + Node.js dev-server + Nginx production)

Этот репозиторий — **минимальный boilerplate** для быстрого развертывания «голого» Vue + Vite в Docker. Проект рассчитан на скаффолдер `npm create vite@latest -- --template vue` — **без Vue Router, Pinia, Vitest, ESLint/Prettier**. Сделан по образу и подобию Laravel-стартера (`laravel-starter-nginx-uds`): та же структура `docker/`, те же имена compose-файлов и единый «язык команд» через `Makefile`.

> **Когда брать этот вариант, а когда [`vue-starter`](../vue-starter)?**
> - **`vue-starter-vite` (этот):** виджеты, embed-приложения, learning-проекты, простые статические страницы — когда хочется самому собрать стек. Здесь **нет** таргетов `make lint` / `test` / `format` / `type-check`.
> - **`vue-starter`:** полноценные SPA (админки, дашборды) со всем стеком — Vue Router, Pinia, Vitest, ESLint, Prettier (опционально TypeScript). Большинство реальных проектов идут именно туда.

## 🚀 Основные возможности

*   **Современный стек:**
    *   **Node.js 24 (Alpine)** — dev-сервер Vite с поддержкой **Hot Module Replacement (HMR)**.
    *   **Nginx 1.31 (Alpine)** — отдача собранной статики (`dist/`) в production.
*   **Разделение окружений:** готовые конфигурации для **Development** (монтирование кода + HMR) и **Production** (multi-stage сборка, иммутабельный образ со статикой внутри).
*   **SPA-ready:** конфиг Nginx с поддержкой Vue Router в history mode (`try_files … /index.html`), gzip и кешированием хешированных ассетов.
*   **Makefile** — автоматизация всех рутинных операций (установка, запуск, логи, npm-команды).
*   **Frontend-only:** никаких Postgres/Redis/Queue — это чистый фронтенд-стартер. Если SPA общается с API, бэкенд живёт отдельным сервисом.

## 🤔 Нужен ли Nginx? (Node vs Nginx)

Короткий ответ: **в development — нет, в production — да.**

*   **Development:** используется встроенный dev-сервер **Vite** (на Node). Он даёт HMR, мгновенную пересборку модулей и удобную отладку. Заменять его на Nginx в dev бессмысленно.
*   **Production:** dev-сервер Vite использовать **нельзя** — он не предназначен для боевой нагрузки. Стандартный индустриальный подход: `npm run build` собирает статику в `dist/`, которую отдаёт **Nginx** — самый эффективный способ раздачи статических файлов (gzip, кеширование, нулевой оверхед Node-рантайма). Именно так делает большинство Vue/Vite-проектов.

> Можно было бы отдавать статику и через Node (например, `serve`), но Nginx — это стандарт де-факто для статики и легко расширяется (TLS, проксирование на API, rate limiting).

## 📂 Структура проекта

*   `docker/` — Dockerfiles и конфигурационные файлы для Node и Nginx.
*   `docker-compose.yml` — Базовая конфигурация и разработка (Vite HMR).
*   `docker-compose.prod.yml` — Прод-конфигурация (для деплоя, без проброса портов).
*   `docker-compose.prod.local.yml` — добавка для запуска production на своей машине.
*   `Makefile` — Главный пульт управления проектом.

## 🛠 Быстрый старт (Development)

1.  Создайте Vue-проект (или используйте существующий):
    ```bash
    npm create vite@latest my-vue-app -- --template vue
    cd my-vue-app
    ```
2.  Скопируйте в корень проекта содержимое boilerplate (папку `docker/`, compose-файлы, `Makefile`, `.dockerignore`, `.env.docker`, `.env.production.example`).
3.  Создайте `.env`:
    ```bash
    cp .env.docker .env
    ```
4.  Запустите полную инициализацию:
    ```bash
    make setup
    ```
    Эта команда соберёт образ, запустит контейнер, установит зависимости и поднимет Vite dev-server.

## 💻 Основные команды (Makefile)

*   `make up` — Запустить проект в dev-режиме (Vite HMR на порту `5173`).
*   `make up-prod` — Запустить production-сборку локально (Nginx на порту `8060`).
*   `make down` — Остановить контейнеры.
*   `make setup` — Полная инициализация проекта.
*   `make npm-require PACKAGE=axios` — Установить npm-пакет в контейнере.
*   `make npm-build` — Собрать production-статику.
*   `make shell-node` — Войти в консоль Node-контейнера.
*   `make info` — Показать информацию о портах и сервисах.
*   `make logs` — Просмотр логов всех сервисов.

## 🔗 Доступы (Default)

*   **Vite dev-server (HMR):** [http://localhost:5173](http://localhost:5173)
*   **Nginx (prod local):** [http://localhost:8060](http://localhost:8060)

---
*Подробная инструкция по установке и настройке находится в [SETUP.md](SETUP.md).*
