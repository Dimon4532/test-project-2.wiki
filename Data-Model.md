# 📊 Модель данных

## Иерархия классов Employee
Employee (abstract) 
├── Developer 
│ └── TeamLead (extends Developer) 
├── Manager 
│── HRManager 
├── QAEngineer 
└── Designer

## Структура Employee

### Основные поля

| Поле | Тип | Описание | Обязательное |
|------|-----|----------|--------------|
| id | String | Уникальный идентификатор | ✅ |
| name | String | ФИО сотрудника | ✅ |
| salary | BigDecimal | Зарплата | ✅ |
| department | Department | Департамент | ✅ |
| createdAt | LocalDateTime | Дата создания | ✅ (auto) |
| updatedAt | LocalDateTime | Дата обновления | ✅ (auto) |

## Специфичные поля по типам

### Developer
- `programmingLanguage` - основной язык программирования
- `yearsOfExperience` - годы опыта

### Manager
- `teamSize` - размер команды
- `trainingHours` - часы обучения

### TeamLead (extends Developer)
- Наследует все от Developer
- `teamMembers` - список членов команды

### Таблица `employees`

| Колонка | Тип | Описание |
|---------|-----|----------|
| id | VARCHAR(255) | PK |
| name | VARCHAR(255) | NOT NULL |
| salary | DECIMAL(10,2) | NOT NULL |
| department | VARCHAR(50) | NOT NULL |
| employee_type | VARCHAR(50) | Discriminator |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |


## Бизнес-правила

### Валидация зарплаты
- Минимум: 0
- Максимум: 50,000

### Ограничения
- ID должен быть уникальным
- Имя не может быть пустым
- Департамент должен быть из enum