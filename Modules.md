# 📦 Модули проекта

## Producer Service

### Описание
Сервис-производитель, отвечающий за создание и отправку событий о сотрудниках в Kafka.

### Основные классы

#### Models
- `Employee` (abstract) - базовый класс сотрудника
- `Developer` - разработчик
- `Manager` - менеджер
- `TeamLead` - тимлид
- `Designer` - дизайнер
- `QAEngineer` - QA инженер
- `HRManager` - HR менеджер

#### Services
- `EmployeeService` - бизнес-логика работы с сотрудниками
- `KafkaProducerService` - отправка сообщений в Kafka

#### Controllers
- `EmployeeController` - REST API endpoints

### API Endpoints
```http 
POST /api/employees 
# Создать сотрудника 

GET /api/employees/{id} 
# Получить сотрудника 

GET /api/employees 
# Список всех сотрудников 

PUT /api/employees/{id}
# Обновить сотрудника 

DELETE /api/employees/{id} 
# Удалить сотрудника
```

### Конфигурация
- Port: 8080
- Context Path: `/`

---

## Consumer Service

### Описание
Сервис-потребитель, принимающий события из Kafka и обрабатывающий их.

### Основные компоненты

#### Listeners
- `EmployeeEventListener` - слушатель событий о сотрудниках

#### Services
- `EmployeeProcessingService` - обработка полученных событий

### Конфигурация
- Port: 8081
- Kafka Topics: `employee-events`
- Consumer Group: `employee-consumers`

---

## Validator Service

### Описание
Сервис валидации бизнес-правил для данных сотрудников.

### Валидации
- Проверка диапазона зарплаты
- Валидация email
- Проверка уникальности ID
- Валидация департамента

---

## Analytics Service

### Описание
Сервис аналитики и формирования отчетов.

### Возможности
- Статистика по департаментам
- Отчеты по зарплатам
- Метрики производительности

---

## Contracts Module

### Описание
Общий модуль с контрактами и DTO для всех сервисов.

### Содержимое
- DTO классы
- Event модели
- Общие интерфейсы
- Enums (Department, etc.)

### Зависимости
Все остальные модули зависят от `contracts`.