# Инструкция по работе с Vue Boilerplate

Этот boilerplate предназначен для быстрого развертывания Vue-проекта в Docker с архитектурой **Vite dev-server (Node.js 24) для разработки + Nginx 1.31 для production**.

---

## Содержание

1. [Для каких приложений подходит](#для-каких-приложений-подходит)
2. [Node vs Nginx: зачем нужен Nginx](#node-vs-nginx-зачем-нужен-nginx)
3. [Структура проекта](#структура-проекта)
4. [Быстрый старт (Development)](#быстрый-старт-development)
5. [Работа с окружениями](#работа-с-окружениями)
6. [Команды Makefile](#команды-makefile)
7. [Production-деплой](#production-деплой)
8. [Архитектура Docker](#архитектура-docker)
9. [Переменные окружения Vite](#переменные-окружения-vite)
10. [SSL/TLS (HTTPS)](#ssltls-https)
11. [Troubleshooting](#troubleshooting)

---

## Для каких приложений подходит

### ✅ Виджеты, embed-приложения, learning-проекты
Минимальный Vue + Vite без router/store: небольшие встраиваемые приложения, прототипы, обучающие проекты, когда стек собираешь сам.

### ✅ Простые статические сайты на Vite
Любой проект, который собирается командой `npm run build` в статику (`dist/`) без маршрутизации и глобального состояния.

### ✅ Frontend для отдельного API-бэкенда (простой случай)
Небольшой SPA общается с backend по HTTP/REST/GraphQL. Бэкенд — отдельный сервис/контейнер.

**Итог:** подходит для виджетов, embed, обучения и простых статических страниц.

> **Нужны Vue Router, Pinia, Vitest, ESLint/Prettier?** Берите полный boilerplate `vue-starter` (`npm create vue@latest`) — там весь SPA-стек и таргеты `make lint` / `test` / `format` / `type-check`.

---

## Node vs Nginx: зачем нужен Nginx

Частый вопрос: «У Node свой сервер, зачем Nginx?». Ответ зависит от окружения:

| Окружение      | Сервер                | Почему                                                                                   |
|----------------|-----------------------|------------------------------------------------------------------------------------------|
| Development    | Vite dev-server (Node)| HMR, мгновенная пересборка, source maps. Nginx тут не нужен.                              |
| Production     | Nginx                 | Dev-сервер Vite не для боевой нагрузки. Nginx — стандарт раздачи статики (gzip, cache).   |

В production мы **собираем** проект (`npm run build` → `dist/`) и отдаём готовую статику через Nginx. Это самый эффективный и распространённый подход в экосистеме Vue/Vite. Node-рантайм в проде вообще не запускается — раздаётся только статика.

---

## Структура проекта

```text
├── docker/
│   ├── node.Dockerfile           # Multi-stage: node-base → development (Vite HMR)
│   ├── nginx.Dockerfile          # Multi-stage: frontend-build → nginx-base → production
│   └── nginx/
│       └── conf.d/
│           └── vue.conf          # SPA-конфиг (try_files, gzip, кеш ассетов, security headers)
├── docker-compose.yml            # Базовая конфигурация и разработка (Vite HMR)
├── docker-compose.prod.yml       # Прод-конфигурация (деплой, без проброса портов)
├── docker-compose.prod.local.yml # Добавка к prod: открытый порт на своей машине
├── .dockerignore                 # Исключения из контекста сборки
├── .env.docker                   # Шаблон Docker-переменных для .env
├── .env.production.example        # Пример production-переменных
├── Makefile                      # Автоматизация всех операций
└── README.md / SETUP.md          # Документация по проекту
```

---

## Быстрый старт (Development)

### Предварительные требования

- **Docker** ≥ 24.0 и **Docker Compose** ≥ 2.20
- **Git**
- Node.js на хосте **не требуется** — всё работает через Docker.

### Шаг 1. Создание Vue-проекта

```bash
npm create vite@latest my-vue-app -- --template vue
cd my-vue-app
```

> Если Node.js на хост ставить не хочется, проект можно сгенерировать через временный контейнер:
> ```bash
> docker run --rm -it -v "$(pwd)":/app -w /app node:24.24.0-alpine \
>   npm create vite@latest . -- --template vue
> ```

### Шаг 2. Копирование файлов boilerplate

Скопируйте в корень Vue-проекта:
- Папку `docker/` (со всеми подпапками)
- Файлы `docker-compose.yml`, `docker-compose.prod.yml`, `docker-compose.prod.local.yml`
- Файлы `Makefile`, `.dockerignore`, `.env.docker`, `.env.production.example`

### Шаг 3. Настройка .env

```bash
cp .env.docker .env
```

В `.env` при необходимости поменяйте порты и переменные:

```dotenv
VITE_PORT=5173
VITE_APP_TITLE=Vue Starter Vite
# VITE_API_BASE_URL=http://localhost:8000/api
```

### Шаг 4. (Рекомендуется) Настройка `vite.config.js` для HMR в Docker

Чтобы Hot Module Replacement стабильно работал из контейнера (особенно на Windows/macOS), добавьте блок `server`:

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    host: '0.0.0.0',
    port: 5173,
    watch: {
      usePolling: true,
    },
  },
})
```

### Шаг 5. Запуск

```bash
make setup
```

Эта команда автоматически:
1. Создаст `.env` из `.env.docker` (если его ещё нет)
2. Соберёт Docker-образ
3. Запустит контейнер Node + Vite
4. Установит зависимости (`npm ci` / `npm install`) и поднимет dev-сервер

**Готово!** Проект доступен:
- **Vite dev-server (HMR):** http://localhost:5173

---

## Работа с окружениями

### Development (по умолчанию)

```bash
make up          # Запустить
make down        # Остановить
make restart     # Перезапустить
make logs        # Логи всех сервисов
```

Особенности dev-режима:
- Код монтируется из хоста (изменения применяются мгновенно через HMR)
- `node_modules` живёт в именованном volume (не перетирается папкой с хоста)
- `CHOKIDAR_USEPOLLING=true` для стабильного HMR в Docker

### Production (локальная проверка)

```bash
cp .env.production.example .env.production
make up-prod
```

Особенности prod-режима:
- Multi-stage сборка: `npm run build` → копирование `dist/` в образ Nginx
- Иммутабельный образ — код внутрь не монтируется
- Nginx отдаёт статику с gzip и кешированием хешированных ассетов
- Поддержка Vue Router history mode (`try_files … /index.html`)

---

## Команды Makefile

### Управление контейнерами

| Команда | Описание |
|---------|----------|
| `make up` | Запустить проект (dev) |
| `make up-prod` | Запустить проект (prod, локально) |
| `make down` | Остановить dev-контейнеры |
| `make down-prod` | Остановить prod-контейнеры |
| `make restart` | Перезапустить контейнеры |
| `make build` | Собрать образы (dev) |
| `make build-prod` | Собрать образы (prod) |
| `make rebuild` | Пересобрать dev-образы без кэша |
| `make rebuild-prod` | Пересобрать prod-образы без кэша |
| `make status` | Статус контейнеров (dev) |
| `make status-prod` | Статус контейнеров (prod) |
| `make clean` | Удалить контейнеры и тома (dev) |
| `make clean-all` | Полная очистка dev (+ образы) |
| `make dev-reset` | Сброс среды разработки |
| `make clean-prod` | Удалить prod-контейнеры и тома |
| `make clean-all-prod` | Полная очистка prod (+ образы) |
| `make prod-reset` | Сброс prod-среды |

### Логи и shell

| Команда | Описание |
|---------|----------|
| `make logs` | Все dev-сервисы |
| `make logs-prod` | Все prod-сервисы |
| `make logs-node` | Node (Vite HMR) |
| `make logs-nginx-prod` | Nginx (prod) |
| `make shell-node` | Консоль Node-контейнера |
| `make shell-nginx-prod` | Консоль Nginx-контейнера (prod) |

### Зависимости и сборка

| Команда | Описание |
|---------|----------|
| `make setup` | Полная инициализация проекта |
| `make npm CMD="run lint"` | Любая npm-команда |
| `make npm-install` | `npm install` |
| `make npm-require PACKAGE=axios` | `npm install <pkg>` |
| `make npm-require-dev PACKAGE=eslint` | `npm install -D <pkg>` |
| `make npm-build` | Production-сборка (`npm run build`) |
| `make info` | Информация о проекте/портах |
| `make validate` | Проверка HTTP-доступности |

---

## Production-деплой

Минимальная последовательность для локальной проверки production-режима:

```bash
cp .env.production.example .env.production
make up-prod
make logs-prod
```

Для реального деплоя используется `docker-compose.prod.yml` (без проброса портов — порт публикует внешний reverse proxy / ingress).

Что важно проверить перед деплоем:
- Корректные значения `VITE_*` (они встраиваются в бандл при сборке!)
- Настройки внешнего reverse proxy / TLS-терминации, если HTTPS завершается вне контейнера
- Политику перезапуска и мониторинг контейнеров

---

## Архитектура Docker

### Development

```text
        ┌─────────────┐
        │   Browser   │
        └──────┬──────┘
               │ :5173 (HMR)
        ┌──────▼───────────┐
        │  Node 24 + Vite  │  ← код смонтирован с хоста (.:/app)
        │   dev-server     │
        └──────────────────┘
```

### Production

```text
        ┌─────────────┐
        │   Browser   │
        └──────┬──────┘
               │ :80 / :8060
        ┌──────▼──────┐
        │    Nginx    │  ← статика dist/ внутри образа
        │  (Alpine)   │
        └─────────────┘
```

### Ключевая идея

В development работает горячая перезагрузка через Vite. В production проект собирается в статику (`dist/`) на этапе `frontend-build` и копируется в самодостаточный образ Nginx — Node-рантайм в проде не используется.

---

## Переменные окружения Vite

В отличие от Laravel, переменные Vite (`VITE_*`) **встраиваются в бандл во время сборки** (`npm run build`), а не читаются в рантайме.

Последствия:
- Для разных окружений (staging/production) нужны **разные сборки** образа.
- Менять `VITE_*` без пересборки бесполезно — значение уже «зашито» в JS-бандл.
- В коде переменные доступны через `import.meta.env.VITE_*`.
- Новую переменную для production добавьте в три места: `.env.production`, `args` в `docker-compose.prod.yml` и `ARG` в `docker/nginx.Dockerfile`. Иначе в сборку она не попадёт.
- Секреты в `VITE_*` не кладите: их видит любой посетитель сайта.

Если нужен runtime-config без пересборки — используйте подход с подстановкой через Nginx (`sub_filter`) или внешний `config.js`, подключаемый в `index.html`.

---

## SSL/TLS (HTTPS)

По умолчанию boilerplate рассчитан на работу по HTTP. Для production HTTPS обычно завершается:
- либо на внешнем reverse proxy / ingress,
- либо на балансировщике перед контейнерами.

Если TLS нужен внутри контейнера, добавьте SSL-серверный блок в `docker/nginx/conf.d/vue.conf` и смонтируйте сертификаты.

---

## Troubleshooting

### Сайт не открывается (dev)
- Проверьте `make status`
- Проверьте `make logs-node`
- Убедитесь, что порт `VITE_PORT` (5173) свободен

### HMR не работает
- Убедитесь, что в `vite.config.js` задано `server.host = '0.0.0.0'` и `server.watch.usePolling = true`
- Проверьте, что `CHOKIDAR_USEPOLLING=true` (задаётся в `docker-compose.yml`)
- Проверьте проброс порта `5173:5173`

### `node_modules` «красные» в IDE
- Выполните один раз `npm install` на хосте (только для подсветки), или
- Настройте Node.js интерпретатор из Docker в JetBrains IDE
  (`Settings → Languages & Frameworks → Node.js`, образ `node:24.24.0-alpine`)

### Production-сборка не отдаётся / 404 при перезагрузке страницы
- Убедитесь, что `npm run build` отрабатывает без ошибок (`make npm-build`)
- SPA-маршруты обрабатываются через `try_files … /index.html` — проверьте `vue.conf`

### Новый пакет не виден в контейнере
- Устанавливайте пакеты через контейнер: `make npm-require PACKAGE=<pkg>`
- Не запускайте `npm install` на хосте под другой ОС — бинарники не запустятся в Alpine
