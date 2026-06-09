# Практическая работа №3: Docker - контейнеризация приложения

Простое Flask-приложение, упакованное в Docker.

## Структура проекта

```
docker_flask_app/
├── app.py                 # Flask приложение
├── requirements.txt       # Зависимости Python
├── Dockerfile             # Основной Dockerfile
├── Dockerfile.optimized   # Оптимизированная версия (multi-stage + alpine)
├── docker-compose.yml     # Docker Compose конфигурация
└── README.md
```

## Задача 1-3: Создание и запуск контейнера

### 1. Сборка образа

```bash
docker build -t flask-docker-app .
```

### 2. Запуск контейнера

```bash
docker run -d -p 5000:5000 --name flask-app flask-docker-app
```

Проверьте в браузере: **http://localhost:5000**

Должно появиться: `Hello, Docker!`

### 3. Использование docker-compose

```bash
docker-compose up -d
```

Проверить работающие контейнеры:

```bash
docker ps
```

Остановить:

```bash
docker-compose down
```

## Задача 4: Оптимизация Dockerfile

В проекте есть два варианта:

| Файл                  | Размер образа (примерно) | Описание                          |
|-----------------------|---------------------------|-----------------------------------|
| `Dockerfile`          | ~180-220 MB              | Простой на `python:3.11-slim`    |
| `Dockerfile.optimized`| ~45-60 MB                | Multi-stage + `python:3.11-alpine` |

**Как использовать оптимизированный:**

```bash
docker build -f Dockerfile.optimized -t flask-docker-app:optimized .
```


