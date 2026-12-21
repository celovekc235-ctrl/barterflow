# BarterFlow

Веб-приложение для автоматизации бартерного инфлюенс-маркетинга и учёта рекламных интеграций с блогерами для брендов, локальных производств и селлеров маркетплейсов (Ozon, Wildberries).

## Документация проекта

- [Техническое задание](Техническое%20задание.md) — подробное описание архитектуры, моделей данных и план задач по спринтам.
- [Пошаговая инструкция по GitHub и сдаче спринтов](GITHUB_WORKFLOW_GUIDE.md) — порядок создания веток, Issues, Milestones и Pull Requests.
- [Материалы к защите и ретроспектива](docs/Защита_и_ретроспектива.md) — краткая сводка проекта для итоговой защиты.

## Стек технологий

- **Backend:** PHP 8.3+, Laravel 11
- **База данных:** SQLite (по умолчанию для локального запуска и тестов) / PostgreSQL / MySQL
- **Frontend:** Blade Templates, HTML5, CSS3, Vite (NodeJS LTS 22+)
- **Менеджеры пакетов:** Composer, npm
- **Тестирование:** PHPUnit (Laravel Feature Tests)
- **Контроль версий:** Git, GitHub (Issues, Milestones, Pull Requests)

## Состав команды

| Группа | ФИО | Логин GitHub | Роль |
| :--- | :--- | :--- | :--- |
| ЭУ-212 | Ярославцев Владимир Алексеевич | `celovekc235-ctrl` | Fullstack / Backend-разработчик |

> **Преподаватель (ревьюер):** Сальков Михаил Сергеевич — GitHub: `@Laggon`

## Функциональность приложения

- **3 связанные Eloquent-модели:** `Blogger` (блогеры), `Product` (товары для бартера), `BarterCampaign` (бартерные кампании / интеграции с учётом токенов ЕРИР).
- **2 CRUD через REST API:**
  - `/api/bloggers` — полный CRUD для управления базой блогеров.
  - `/api/products` — полный CRUD для управления каталогом товаров под бартер.
- **1 CRUD через HTML-формы:**
  - `/campaigns` — создание, просмотр, редактирование и удаление бартерных кампаний через веб-интерфейс с CSRF-защитой и валидацией.
- **Вывод всех сущностей в HTML:**
  - `/` — сводный дашборд;
  - `/bloggers` — таблица всех блогеров;
  - `/products` — таблица всех товаров;
  - `/campaigns` — таблица и управление всеми бартерными кампаниями.
- **Автоматические тесты:** Feature-тесты PHPUnit для обоих API CRUD (`BloggerApiTest`, `ProductApiTest`) и веб-интерфейса (`CampaignWebTest`).

## Инструкция по запуску проекта

### Требования к окружению

- PHP 8.3+ (с расширениями `pdo_sqlite`, `mbstring`, `openssl`, `xml`, `ctype`, `fileinfo`)
- Composer 2.x
- NodeJS LTS 22+ и npm

### Установка и запуск (способ 1 — поверх чистого Laravel 11)

```bash
# 1. Создайте базовый каркас Laravel 11 (если ещё не создан)
composer create-project laravel/laravel barterflow
cd barterflow

# 2. Скопируйте файлы из репозитория BarterFlow поверх проекта
#    (app/, bootstrap/app.php, database/, resources/, routes/, tests/, README.md, Техническое задание.md)

# 3. Установите JS-зависимости (при необходимости сборки ассетов)
npm install

# 4. Настройте .env и сгенерируйте ключ приложения
cp .env.example .env
php artisan key:generate

# 5. Создайте файл SQLite (если отсутствует) и выполните миграции с тестовыми данными
touch database/database.sqlite
php artisan migrate --seed

# 6. Запустите локальный сервер разработки
php artisan serve
```

После запуска приложение доступно по адресу `http://127.0.0.1:8000`.

### Запуск тестов

```bash
php artisan test
```

### Основные маршруты

| Метод | URL | Назначение |
| :--- | :--- | :--- |
| `GET` | `/` | Главная страница (дашборд всех сущностей) |
| `GET` | `/bloggers` | Вывод списка блогеров в HTML |
| `GET` | `/products` | Вывод списка товаров в HTML |
| `GET / POST / PUT / DELETE` | `/campaigns` | Полный CRUD бартерных кампаний через HTML-формы |
| `GET / POST / PUT / DELETE` | `/api/bloggers` | REST API CRUD #1 — Блогеры |
| `GET / POST / PUT / DELETE` | `/api/products` | REST API CRUD #2 — Товары |
