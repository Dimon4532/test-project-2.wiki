# 📦 Установка и запуск

## Требования

### Минимальные требования:
- **JDK 21** или выше
- **Maven 3.9+**
- **Docker 20.10+** и **Docker Compose 2.0+**
- **Git**

### Рекомендуемые инструменты:
- IntelliJ IDEA 2024+
- Postman или любой HTTP клиент
- DBeaver для работы с БД

## Установка

### 1. Клонирование репозитория

```bash
 git clone https://github.com/your-username/test-project-2.git 
 cd test-project-2
```

### 2. Сборка проекта

```bash
# Сборка всех модулей
mvn clean install

# Сборка без тестов (быстрее)
mvn clean install -DskipTests
```

### 3. Запуск через Docker Compose

```bash
# Запуск всех сервисов
docker-compose up -d

# Просмотр логов
docker-compose logs -f

# Остановка
docker-compose down
```