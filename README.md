# Trino Iceberg Sandbox

Песочница для работы с Apache Iceberg, Trino и MinIO. Проект предоставляет готовое окружение для экспериментов с Data Lake архитектурой на базе современных open-source инструментов.

## Архитектура

```
┌─────────────────────────────────────────────────────────────────┐
│                        iceberg_net (сеть)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐     ┌──────────────────┐     ┌──────────────┐ │
│  │   PostgreSQL │────▶│  Iceberg REST    │◀────│    Trino     │ │
│  │   (порт 5435)│     │  Catalog (8181)  │     │  (порт 8082) │ │
│  └──────────────┘     └──────────────────┘     └──────────────┘ │
│         ▲                      │                      │         │
│         │                      ▼                      ▼         │
│         │              ┌──────────────────┐    ┌──────────────┐ │
│         │              │      MinIO       │◀───│ MinIO Setup  │ │
│         │              │ (9000 API, 9001) │    │  (инициация)  │ │
│         │              └──────────────────┘    └──────────────┘ │
│         │                      ▲                                │
│         └──────────────────────┘                                │
│              (S3-совместимое хранилище)                          │
└─────────────────────────────────────────────────────────────────┘
```

## Компоненты

### 1. PostgreSQL 17.4
- **Образ:** `postgres:17.4`
- **Порт:** 5435 (внешний) → 5432 (внутренний)
- **Назначение:** Хранение метаданных Iceberg REST Catalog
- **База данных:** `iceberg`
- **Учетные данные:** `postgres/postgres`

### 2. Iceberg REST Catalog
- **Образ:** `apache/iceberg-rest-fixture:1.10.1` (кастомный с PostgreSQL драйвером)
- **Порт:** 8181
- **Назначение:** REST API каталог Apache Iceberg для управления метаданными таблиц
- **Хранилище:** S3 (MinIO) бакет `warehouse`

### 3. MinIO
- **Образ:** `minio/minio:RELEASE.2025-04-22T22-12-26Z`
- **Порты:** 
  - 9000 — S3 API
  - 9001 — Web Console
- **Назначение:** S3-совместимое объектное хранилище для данных Iceberg
- **Учетные данные:** `minioadmin/miniopass`
- **Бакет:** `warehouse`

### 4. MinIO Setup (mc)
- **Образ:** `minio/mc:RELEASE.2025-04-16T18-13-26Z`
- **Назначение:** Инициализация MinIO (создание бакета `warehouse`)

### 5. Trino
- **Образ:** `trinodb/trino:469`
- **Порт:** 8082 (внешний) → 8080 (внутренний)
- **Назначение:** SQL движок для выполнения аналитических запросов к Iceberg таблицам
- **Конфигурация:** Подключение к Iceberg REST Catalog

## Предварительные требования

- Docker Engine 20.10+
- Docker Compose 2.0+
- Минимум 8 GB RAM

## Пошаговая инструкция

### Шаг 1: Сборка кастомного образа Iceberg REST

```bash
docker build -t iceberg-rest-pg ./docker-compose-iceberg/
```

### Шаг 2: Запуск окружения

```bash
docker-compose -f docker-compose-iceberg.yml up -d
```

### Шаг 3: Проверка статуса контейнеров

```bash
docker-compose -f docker-compose-iceberg.yml ps
```

Все контейнеры должны быть в статусе `running` или `exited (0)` для `minio-setup`.

### Шаг 4: Подключение к Trino

#### Вариант A: Через CLI

```bash
docker exec -it trino trino
```

#### Вариант B: Через JDBC/ODBC

Подключение: `jdbc:trino://localhost:8082/iceberg/default`

### Шаг 5: Создание тестовой таблицы

```sql
-- Подключение к каталогу iceberg
USE iceberg.default;

-- Создание таблицы
CREATE TABLE test_table (
    id INTEGER,
    name VARCHAR,
    created_at TIMESTAMP
) WITH (
    format = 'PARQUET',
    compression = 'SNAPPY'
);

-- Вставка данных
INSERT INTO test_table VALUES 
    (1, 'Test 1', CURRENT_TIMESTAMP),
    (2, 'Test 2', CURRENT_TIMESTAMP);

-- Проверка данных
SELECT * FROM test_table;
```

### Шаг 6: Доступ к MinIO Console

Откройте браузер: http://localhost:9001

- **Логин:** `minioadmin`
- **Пароль:** `miniopass`

В консоли можно просмотреть файлы Parquet в бакете `warehouse`.

## Полезные команды

### Остановка окружения

```bash
docker-compose -f docker-compose-iceberg.yml down
```

### Полная очистка с удалением томов

```bash
docker-compose -f docker-compose-iceberg.yml down -v
```

### Просмотр логов

```bash
# Все сервисы
docker-compose -f docker-compose-iceberg.yml logs -f

# Конкретный сервис
docker-compose -f docker-compose-iceberg.yml logs -f trino
```

### Перезапуск отдельного сервиса

```bash
docker-compose -f docker-compose-iceberg.yml restart trino
```

## Конфигурация Trino Iceberg Catalog

Файл [`trino-iceberg.properties`](trino-iceberg.properties) содержит настройки подключения:

| Параметр | Значение | Описание |
|----------|----------|----------|
| `connector.name` | `iceberg` | Тип коннектора |
| `iceberg.catalog.type` | `rest` | REST Catalog |
| `iceberg.rest-catalog.uri` | `http://iceberg-rest:8181` | URL REST Catalog |
| `iceberg.rest-catalog.warehouse` | `s3://warehouse/` | Расположение данных |
| `fs.native-s3.enabled` | `true` | Нативная поддержка S3 |
| `s3.endpoint` | `http://minio:9000` | Endpoint MinIO |
| `s3.path-style-access` | `true` | Path-style доступ |

## Структура проекта

```
trino-iceberg-sandbox/
├── docker-compose-iceberg.yml    # Основной compose-файл
├── trino-iceberg.properties      # Конфигурация Trino Iceberg Catalog
├── docker-compose-iceberg/
│   └── Dockerfile                # Кастомный образ Iceberg REST с PostgreSQL
└── README.md                     # Документация
```

## Возможные проблемы

### Контейнер iceberg-rest не запускается

Проверьте, что образ `iceberg-rest-pg` собран:
```bash
docker images | grep iceberg-rest-pg
```

### Ошибка подключения к MinIO

Убедитесь, что бакет `warehouse` создан. Проверьте логи `minio-setup`:
```bash
docker logs mc
```

### Trino не видит каталог iceberg

Проверьте, что файл конфигурации примонтирован:
```bash
docker exec trino ls -la /etc/trino/catalog/
```

## Дополнительные ресурсы

- [Apache Iceberg Documentation](https://iceberg.apache.org/docs/latest/)
- [Trino Documentation](https://trino.io/docs/current/)
- [MinIO Documentation](https://min.io/docs/minio/linux/operations/welcome.html)

## Лицензия

MIT
