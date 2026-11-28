# 🐳 Контейнеризация веб-приложений и PostgreSQL с помощью Docker Compose

Учебный проект по развёртыванию многоконтейнерных веб-приложений с реляционной базой данных **PostgreSQL 16** в изолированной среде **Docker**.

---

## 🎯 Цель работы
Освоить сборку пользовательских Docker-образов (`Dockerfile`), оркестрацию связанных сервисов (`docker-compose.yml`), настройку переменных окружения, проверку состояния контейнеров (`healthcheck`) и сохранение данных в томах (`volumes`).

---

## 📦 Состав репозитория

В рамках домашней работы развёрнуты и протестированы два проекта:

1. **`my-docker-app/`** — REST-сервис на **Python (Flask + Gunicorn)** с подключением к PostgreSQL через `psycopg2`.
2. **`shop-docker/`** — веб-приложение интернет-магазина на **C# (ASP.NET Core MVC + ADO.NET)** с подключением к PostgreSQL через `Npgsql`.

---

## 1️⃣ Проект `my-docker-app` (Python + Flask + PostgreSQL)

### Архитектура и файлы
```text
my-docker-app/
├── .dockerignore        # Исключения при сборке образа
├── .env                 # Конфигурация подключения к БД и окружения
├── app.py               # Веб-сервер Flask и логика работы с таблицей visits
├── docker-compose.yml   # Описание сервисов web и db, сети и тома postgres_data
├── Dockerfile           # Сборка образа на базе python:3.12-slim
├── init.sql             # SQL-скрипт автоматического создания таблицы visits
└── requirements.txt     # Зависимости Python (Flask, psycopg2-binary, gunicorn)
```

### Запуск и проверка
```bash
cd my-docker-app
docker compose up --build
```

После запуска приложение доступно на порту **`8089`**:
* `http://localhost:8089/` — регистрация нового посещения в БД и вывод JSON со счётчиком визитов.
![alt text](image.png)
* `http://localhost:8089/visits` — вывод списка последних записей из таблицы `visits`.
![alt text](image-1.png)
* `http://localhost:8089/health` — проверка готовности сервиса и соединения с PostgreSQL.
![alt text](image-2.png)

---

## 2️⃣ Проект `shop-docker` (ASP.NET Core MVC + ADO.NET + PostgreSQL)

### Архитектура и файлы
```text
shop-docker/
├── Controllers/
│   └── ProductsController.cs   # Обработка HTTP-запросов (список, детали, добавление, покупка)
├── Data/
│   └── DbHelper.cs             # Работа с PostgreSQL через чистый ADO.NET (Npgsql)
├── Models/
│   └── Product.cs              # Модель товара
├── Views/
│   └── Products/               # Razor-представления интерфейса магазина
├── appsettings.json            # Строка подключения к PostgreSQL
├── docker-compose.yml          # Оркестрация контейнеров сайта и БД (том pgdata)
├── Dockerfile                  # Многоэтапная сборка .NET SDK -> ASP.NET Runtime
├── Program.cs                  # Точка входа и инициализация БД с механизмом retry
└── ShopApp.csproj              # Конфигурация проекта и пакет Npgsql
```

### Запуск и проверка
```bash
cd shop-docker
docker compose up --build
```
![alt text](image-3.png)
После запуска веб-интерфейс магазина доступен на порту **`8080`**:
* `http://localhost:8080/` — главная страница каталога товаров с возможностью добавления новых позиций и оформления покупки (атомарное уменьшение остатка на складе).

---

## ⚙️ Реализованные практики Docker и БД
* **Ожидание готовности БД (`healthcheck`):** веб-контейнеры стартуют только после успешного прохождения проверки `pg_isready` со стороны PostgreSQL.
* **Персистентность данных (`volumes`):** данные базы сохраняются в именованных томах (`postgres_data` и `pgdata`) и не теряются при перезапуске контейнеров.
* **Безопасность и изоляция:** в Python-контейнере используется отдельный непривилегированный пользователь `appuser`, а в C#-проекте все SQL-запросы выполнены с параметризацией для защиты от SQL-инъекций.

---

## 🛑 Остановка контейнеров
Для остановки сервисов используйте команду в директории соответствующего проекта:
```bash
docker compose down
```
