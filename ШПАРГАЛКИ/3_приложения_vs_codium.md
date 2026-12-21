## Алгоритм действий для настройки vs codium и команды для работы с проектами

### Настройка vs codium
1. Установить расширения **C#** и **.NET Install Tool**
2. Скачать SDK: вверху в поисковой строке выбрать **Show and Run Commands** -> **.NET Install Tool: Install the .NET SDK System-Wide**

### Создание проектов

Консольное приложение
```
dotnet new console -o MyApp
```

API
```
dotnet new webapi -controllers -o MyApp 
```

### Переход в проект
```
cd MyApp
```

### Установка зависимостей

Для работы с базой данных
```
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
```
Библиотеки для работы с токенами
```
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer 
dotnet add package Microsoft.AspNetCore.Mvc.NewtonsoftJson   
```

### Установление связи с БД
Создать папку Models

Скачать dotnet-ef
```
dotnet tool install --global dotnet-ef
```
Перенос бд в код
```
dotnet ef dbcontext scaffold "Host=localhost;Port=5432;Database=postgres;Username=postgres;Password=1234" Npgsql.EntityFrameworkCore.PostgreSQL --schema schema_name
```
Перенести новые классы в папку Models
