**Ссылка на код API**: https://github.com/Svetlana184/FactoryAPI/tree/main/FactoryAPI

# Алгоритм действий для создания API

### Проверить настройку vs codium
1. Установить расширения **C#** и **.NET Install Tool**
2. Скачать SDK: вверху в поисковой строке выбрать **Show and Run Commands** -> **.NET Install Tool: Install the .NET SDK System-Wide**
3. **Проверить, работают ли подсказки**

### Создание проектов

Открыть терминал: **ctrl + ~** или **view -> terminal**

В терминале:
```
dotnet new webapi -controllers -o MyApp 
```

**Пока не удалять тестовые файлы с weather forecast, пригодятся**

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
Библиотека для работы со swagger
```
dotnet add package Swashbuckle.AspNetCore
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

### Настроить строку подключения

В appsettings.json
```
"AllowedHosts": "*",
"ConnectionStrings": {"DefaultConnection": "Host=localhost;Port=5432;Database=postgres;Username=postgres;Password=1234"}
```
### Создать класс AuthOptions.cs
```
using System;
using System.Collections.Generic;
using System.Text;
using Microsoft.IdentityModel.Tokens;

namespace FactoryAPI;

public partial class AuthOptions
{
    public const string ISSUER = "AuthServer";
    public const string AUDIENCE = "Client";
    const string KEY = "super_secret_key!123";
    public static SymmetricSecurityKey GetSymmetricSecurityKey() =>
        new(Encoding.UTF8.GetBytes(KEY));
}
```
### Написать Program.cs

После **var builder = WebApplication.CreateBuilder(args);**
```
builder.Services.AddCors(o => o.AddPolicy("CorsPolicy", p => p.AllowAnyMethod()
.AllowCredentials().SetIsOriginAllowed(_ => true).AllowAnyHeader()));


builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddDbContext<PostgresContext>(options => 
    options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));

```

После **var app = builder.Build();**

```
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseRouting();
app.UseCors("CorsPolicy");
app.UseHttpsRedirection();
app.UseAuthorization();
app.UseAuthentication();
app.MapControllers();
```

В самом конце **app.Run();**

### Настройка авторизации

### Контроллеры