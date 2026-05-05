# Effective Mobile Docker Compose App

Простое веб-приложение, доступное через nginx reverse proxy.

## Использованные технологии

- Docker и Docker Compose
- Python `http.server`
- Официальный образ `python:3.12-alpine`
- Официальный образ `nginx:1.27-alpine`
- Отдельная Docker-сеть для связи контейнеров

## Структура проекта

```text
.
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── app.py
├── nginx/
│   └── nginx.conf
├── .env
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Запуск

1. Убедитесь, что Docker запущен.
2. Соберите и запустите контейнеры:

```bash
docker compose up --build
```

## Проверка

Выполните:

```bash
curl http://localhost
```

Ожидаемый ответ:

```text
Hello from Effective Mobile!
```

## Схема работы

```text
Пользователь
    |
    | curl http://localhost
    v
nginx container
    |
    | proxy_pass http://backend:8080
    v
backend container
```

`nginx` публикует порт `80` на хосте и принимает внешние HTTP-запросы.
Backend-сервис слушает порт `8080`, но не публикует его наружу. Он доступен только внутри Docker-сети `effective-mobile-net` по имени сервиса `backend`.

## Конфигурация

Порт nginx на хосте задаётся в файле `.env`:

```env
NGINX_HOST_PORT=80
```

Если порт `80` занят, можно временно указать другой порт, например:

```env
NGINX_HOST_PORT=8088
```

После этого проверка будет выполняться так:

```bash
curl http://localhost:8088
```

## Остановка

```bash
docker compose down
```
