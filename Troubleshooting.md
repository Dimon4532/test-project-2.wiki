# 🔧 Troubleshooting

## Частые проблемы

### 1. Kafka не запускается

**Проблема**: `Connection refused: localhost/127.0.0.1:9092`

**Решение**:
```bash
# Проверьте статус Kafka
docker-compose ps kafka

# Перезапустите Kafka
docker-compose restart kafka zookeeper

# Проверьте логи
docker-compose logs kafka
```

---

### 2. База данных недоступна

**Проблема**: `Connection to localhost:5432 refused`

**Решение**:
```bash
# Проверьте PostgreSQL
docker-compose ps postgres

# Проверьте логи
docker-compose logs postgres

# Подключитесь вручную
docker exec -it postgres psql -U admin -d employees_db
```

---

### 3. Порт уже занят

**Проблема**: `Port 8080 is already in use`

**Решение**:
```bash
# Найдите процесс
netstat -ano | findstr :8080  # Windows
lsof -i :8080                 # Linux/Mac

# Измените порт в application.yml
server:
  port: 8081
```

---

### 4. OutOfMemoryError

**Проблема**: `java.lang.OutOfMemoryError: Java heap space`

**Решение**:
```bash
# Увеличьте память для JVM
export MAVEN_OPTS="-Xmx1024m"

# Или в Docker Compose
environment:
  - JAVA_OPTS=-Xmx512m
```

---

### 5. Тесты падают

**Проблема**: Тесты не проходят локально

**Решение**:
```bash
# Очистите кэш Maven
mvn clean

# Пересоберите проект
mvn clean install -U

# Пропустите тесты (временно)
mvn install -DskipTests
```

---

## Логи

### Включить DEBUG логирование

```yaml
logging:
  level:
    ru.learning.java: DEBUG
    org.springframework.kafka: DEBUG
```

### Просмотр логов Docker

```bash
# Все сервисы
docker-compose logs -f

# С фильтром
docker-compose logs -f | grep ERROR
```