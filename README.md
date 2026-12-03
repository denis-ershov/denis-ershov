# Денис Ершов

**Senior Full-Stack & AI Systems Engineer**  
`Production AI Systems · Backend Architecture · Business Automation`

Проектирую и довожу до продакшена сложные цифровые продукты полного цикла — от системной архитектуры, БД и очередей до прикладных AI-пайплайнов, веб-интерфейсов и эксплуатации.

[Telegram](https://t.me/den1s_ershov) · [Email](mailto:dns.esv@gmail.com) · Москва (`UTC+3`) · Remote · International Collaboration · B2B · Full-time

---

## Engineering Focus

| Направление | Специализация |
| :--- | :--- |
| **System Architecture** | Асинхронные backend-системы, изоляция данных и очередей, отказоустойчивые воркеры и production-инфраструктура |
| **Applied AI Engineering** | Каскадные LLM-пайплайны, AI-агенты (`ReAct`, `MCP`, `Tool Calling`), RAG, семантическая обработка и Quality Engineering |
| **Product & B2B Engineering** | Full-cycle разработка, интеграции маркетплейсов и CRM, аналитика и автоматизация бизнес-процессов |

---

## Production & Commercial Systems (Private)

Основная часть коммерческой разработки ведётся в приватных репозиториях. Ниже — ключевые системы в эксплуатации.

### 1. FAYFO — AI-платформа полного цикла для контента и мультиканальной дистрибуции
`Solo / Lead Full-Stack & AI Systems Engineer` · `С нуля до Production` · `Private Repo`

Единая платформа автоматизации контентного цикла: агрегация, семантическая фильтрация, многошаговая LLM-обработка, генерация визуала, контроль качества, автопостинг и SEO-аналитика. Архитектура, разработка и production-сопровождение платформы — зона единоличной инженерной ответственности.

**Масштаб и характеристики эксплуатации:**
- **7 типов источников контента** · **5 каналов автоматической публикации** + публичные RSS-ленты
- **3 изолированные базы PostgreSQL** (`PgBouncer`) и **4 контура Redis**
- **160+ файлов автоматизированных тестов** (`pytest`) и **98 версионированных SQL-миграций**

<details>
<summary><b>Технические детали архитектуры FAYFO</b></summary>

- **Бэкенд и эксплуатация:** `Python 3.12+`, `FastAPI` (`Core API /api/core/v1`, `BFF /api/bff/v1`, `WebSocket`), `SQLAlchemy 2.0 (asyncpg)`, `Pydantic v2`, `RBAC`, `APScheduler`, долгоживущие сервисы под `systemd` + `Nginx`, архитектурная документация (`docs/*_ARCHITECTURE.md`) и runbook'и интеграций.
- **Изоляция данных и очередей:**
  - **PostgreSQL (3 БД):** разделение основной бизнес-БД, контура сырого парсинга и контура рерайта для изоляции конкурирующих нагрузок и независимого масштабирования.
  - **Redis (4 контура):** изоляция кеша/локов админки, векторных эмбеддингов, очередей парсинга и раздельных очередей рерайта (Стандарт / Турбо).
- **Парсинг и дедупликация:** сайты, RSS, Telegram, X (Twitter), Facebook, Threads, PDF + Турбо-режим; гибридное извлечение (HTTP/RSS, headless-браузеры `Camoufox` / `Playwright`, LLM-экстракция), ротация прокси с `circuit breaker`; дедупликация на эмбеддингах (Redis / `pgvector`) и хеш-индексах.
- **LLM, визуал и Quality Engine:** каскадные промпты с версионированием, переменными, diff-историей и веб-обогащением (Perplexity / search-модели), пакетный `Dump Rewrite`, редакционный аудит и AI-детекторы с Telegram-алертами; T2I/I2I-генерация (Runware Seedream, Ideogram, GPT-Image, FLUX, Replicate) + фотобанк с переиспользованием семантически похожих изображений.
- **OAuth-публикация и аналитика:** Telegram, X (`OAuth 2.0 PKCE` с синхронизацией одноразовых refresh-токенов), Facebook Pages, Threads, Instagram (фото и карусели); шифрование токенов (`Fernet`) и проактивное продление Meta-токенов каждые 12 ч под `PG advisory lock`; интеграция Google Search Console (Web / News / Discover, URL Inspection API).
- **Фронтенд:** `React 19`, `TypeScript`, `Vite 7`, `Tailwind CSS v4`, `Radix UI`, `TanStack Query / Table / Virtual`, `TipTap`, `Recharts`, `i18next (ru/en)`, `PWA` + `Web Push (VAPID)`.

</details>

### 2. Платформа консолидации и аналитики маркетплейсов (Ozon · Wildberries · Яндекс.Маркет)
`Backend & Full-Stack Engineer` · `Commercial` · `Private Repo`

Автоматизация сбора и нормализации данных **3 маркетплейсов** в единую БД и выгрузки в Google Sheets (GAS) вместо ручной сводки отчётов: финансы, реклама, воронки продаж, остатки, платное хранение и отправления FBO/FBS.

- `FastAPI` + `PostgreSQL` + `Celery / Redis` с разделением очередей `default` и `bulk` под долгие асинхронные отчёты, `Task Reaper` с graceful fallback.
- Шифрование API-токенов (`Fernet`), аудит HTTP-запросов и автоматические алерты в Telegram / Web Push при изменении схем API маркетплейсов.

### 3. B2B-интеграции CRM, аналитики и извлечения данных
`Backend Engineer` · `Commercial` · `Private Repo`

Инкрементальные пайплайны синхронизации между AmoCRM, отраслевыми CRM/ERP, PostgreSQL, Yandex DataLens и Google Sheets, плюс автоматизированное извлечение структурированных данных из коммерческих PDF-документов.

- Идемпотентная загрузка с автоматической очисткой устаревших сущностей за период, CLI-режимы пересчёта и регламентное выполнение по расписанию.

---

## Selected Open Source (Public)

Публичные репозитории, по которым можно оценить архитектуру, качество кода, типизацию и тесты.

### [c2pax](https://github.com/denis-ershov/c2pax)
`Python · Pydantic v2 · FastAPI · C2PA v1.3 / v2.0`

Строго типизированный Python SDK и CLI для инспекции и криптографической верификации происхождения медиа и AI-контента.
- Разделение декларативных данных и криптографического доверия (`inspect` vs `verify`)
- Граф происхождения (`Provenance DAG`) с защитой от циклов, политики `TrustStore`, `mypy strict`

### [Ozon-Delivery-for-Tilda](https://github.com/denis-ershov/Ozon-Delivery-for-Tilda)
`TypeScript · Fastify · Next.js · PostgreSQL · Redis`

`SDK-first` e-commerce монорепозиторий для интеграции Ozon Logistics с интернет-магазинами на Tilda.
- Multi-tenant архитектура с разделением `Gateway API`, кабинета продавца (`Dashboard`) и автономного `IIFE`-виджета выбора ПВЗ
- Адаптер логистического провайдера (`Ozon Logistics`) с retry/backoff, кешированием и логированием webhook-событий

### [OpenStream-Engine](https://github.com/denis-ershov/OpenStream-Engine)
`Rust · Linux nftables · OpenWrt · Shell`

Кроссплатформенный движок декларативной маршрутизации сетевого трафика (Policy-Based Routing).
- Нативное Rust-ядро (`openstream-core`): `Zero-Alloc Reverse Suffix Trie`, `LPM`, **~2.8 МБ VmRSS в простое** (замер на OpenWrt GL-MT6000)
- Единый декларативный формат правил и интеграция с системным сетевым стеком Linux / OpenWrt

### [weeek-to-linear](https://github.com/denis-ershov/weeek-to-linear)
`TypeScript · Fastify · SSE · Vitest`

CLI и Web UI инструмент миграции рабочих пространств из WEEEK в Linear.
- Перенос иерархии проектов, задач, многоуровневых подзадач, статусов и комментариев
- Безопасный перезапуск (`state.json`), симуляция `dry-run` и `SSE`-стриминг прогресса

### [dashflow](https://github.com/denis-ershov/dashflow)
`React 19 · TypeScript · Tailwind v4 · WXT · Vitest`

Расширяемый браузерный дашборд (Chrome MV3 / Firefox XPI).
- Модульная архитектура (`React.lazy`, 21 виджет), интеграция с 6 трекерами (Linear, Jira, Notion, Trello, Asana, YouGile)
- Локальный MCP-хаб для ИИ-агентов и **953 автотеста**

---

## Technical Stack

| Слой | Ключевые технологии |
| :--- | :--- |
| **Backend & Data** | `Python 3.12+` · `FastAPI` · `SQLAlchemy 2.0 (asyncpg)` · `Pydantic v2` · `Celery` · `Node.js` · `Fastify` · `PostgreSQL` · `Redis` · `SQLite (WAL)` |
| **AI & Automation** | `LLM Pipelines` · `AI Agents (ReAct / MCP / Tool Calling)` · `RAG & Embeddings` · `Multi-provider Routing` · `Playwright / Camoufox` |
| **Frontend** | `TypeScript` · `React 19` · `Next.js (App Router)` · `Tailwind CSS v4` · `TanStack Query / Table / Virtual` · `Vite` · `PWA` |
| **Systems & Infra** | `Rust` · `Docker / Compose` · `Nginx` · `Caddy` · `PgBouncer` · `Linux (systemd, nftables)` · `GitHub Actions` · `Pytest` · `Vitest` |

---

## Формат сотрудничества

- **Senior / Lead Full-Stack & AI Engineer** — в продуктовую команду или технологический стартап (архитектура и развитие бэкенда, AI-контуров и веб-платформы).
- **B2B-разработка и автоматизация под ключ:**
  - консолидация и аналитика маркетплейсов (Ozon, Wildberries, Яндекс.Маркет);
  - прикладные AI-пайплайны, парсинг, обработка документов и внутренние сервисы;
  - интеграции CRM, BI-витрин, Telegram-ботов и личных кабинетов.

---

## Контакты

<p align="left">
  <a href="https://t.me/den1s_ershov" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-@den1s__ershov-0f172a?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <a href="mailto:dns.esv@gmail.com">
    <img src="https://img.shields.io/badge/Email-dns.esv@gmail.com-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
