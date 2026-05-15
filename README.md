# Effective Mobile - тестовое задание

## Стек

- Python 3.12 (библиотека http.server)
- Nginx (минимальная версия alpine)
- Docker / Docker Compose

## Архитектура

Хост:80 -> nginx(контейнер) -> backend(контейнер):8080

## Запуск

### Требования:

- Docker
- Docker Compose

### Запуск проекта:


```bash
git clone git@gitlab.com:Fenriq/effective-mobile-test-task.git
cd effective-mobile-test-task
docker compose up -d
```

Результат должен быть:
```bash
curl http://localhost
# -> Hello from Effective Mobile!
```

Остановка:
```bash
docker compose down
```
