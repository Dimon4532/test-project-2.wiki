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