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
    const string KEY = "mysupersecret_secretsecretsecretkey!123";
    public static SymmetricSecurityKey GetSymmetricSecurityKey() =>
        new(Encoding.UTF8.GetBytes(KEY));
}
```
### Написать Program.cs

После **var builder = WebApplication.CreateBuilder(args);**

Политика для взаимодействия с браузером:
```
builder.Services.AddCors(o => o.AddPolicy("CorsPolicy", p => p.AllowAnyMethod()
.AllowCredentials().SetIsOriginAllowed(_ => true).AllowAnyHeader()));
```
Добавление контроллеров, описания АПИ и сваггера
```
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
```
Добавление связи с бд
```
builder.Services.AddDbContext<PostgresContext>(options => 
    options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));

```

Настройка аутентификации

```
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer( o =>
    {
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = AuthOptions.ISSUER,
            ValidateAudience = true,
            ValidAudience = AuthOptions.AUDIENCE,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = AuthOptions.GetSymmetricSecurityKey()
        };
    });
```

После **var app = builder.Build();**

Обработка статус-кодов ошибок
```
app.UseStatusCodePages(async res =>
{
    var response = res.HttpContext.Response;
    if (response.HasStarted) return;

    response.ContentType = "application/json";
    var status = response.StatusCode;
    var message = status switch
    {
        400 => "Некорректный запрос",
        401 => "Требуется авторизация",
        403 => "Доступ запрещён",
        404 => "Ресурс не найден",
        405 => "Метод не поддерживается",
        409 => "Конфликт данных",
        _   => "Ошибка запроса"
    };

    await response.WriteAsJsonAsync(new { success = false, status, error = message });
});
```

Подключение сваггера для работы в режиме разработки
```
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```
Подключение маршрутизации, cors policy, аутентификации и т.п.
```
app.UseRouting();
app.UseCors("CorsPolicy");
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```
### Добавляем проверку
```
app.MapGet("/", () => "Hello World!");
```

### Добавляем эндпоинт для логина

```
app.MapPost("/api/login", async (User us, PostgresContext db) =>
{
    User? user = await db.Users.FirstOrDefaultAsync(p => p.Email == us.Email && 
        p.HashPassword == us.HashPassword);

    if (user == null || !user.Status) return Results.Unauthorized();

    var claims = new List<Claim> { new Claim(ClaimTypes.Email, us.Email) };
    var jwt = new JwtSecurityToken(
            issuer: AuthOptions.ISSUER,
            audience: AuthOptions.AUDIENCE,
            claims: claims,
            expires: DateTime.UtcNow.Add(TimeSpan.FromMinutes(10)),
            signingCredentials: new SigningCredentials(AuthOptions.GetSymmetricSecurityKey(), 
            SecurityAlgorithms.HmacSha256));

    var encoderJWT = new JwtSecurityTokenHandler().WriteToken(jwt);
    var role = user.IdRole is null ? null : await db.Roles.FindAsync(user.IdRole);
    var workshop = user.IdWorkshop is null ? null : await db.Workshops.FindAsync(user.IdWorkshop);
    var response = new
    {
        access_token = encoderJWT,
        email = user.Email,
        first_name = user.Name,
        middle_name = user.MiddleName,
        surname = user.Surname,
        role = role?.Name,
        workshop = workshop?.Name
    };
    return Results.Json(response);
});
```

В самом конце **app.Run();**
### Редактируем классы
Над всеми virtual полями пишем [JsonIgnore]
```
public partial class Workshop
{
    public int IdWorkshop { get; set; }

    public string Name { get; set; } = null!;
    [JsonIgnore]
    public virtual ICollection<BrigadesXWorkshop> BrigadesXWorkshops { get; set; } = new List<BrigadesXWorkshop>();
    [JsonIgnore]
    public virtual ICollection<Equipment> Equipment { get; set; } = new List<Equipment>();
    [JsonIgnore]
    public virtual ICollection<User> Users { get; set; } = new List<User>();
}
```
### Контроллеры

Список контроллеров:

1. Цеха
    - получить все цеха
    - получить цех по id
2. Оборудование
    - получить все оборудование
    - получить оборудование по id
    - добавить оборудование
    - изменить оборудование
    - удалить оборудование
3. Заявки
    - получить все заявки
4. График ТО
    - получить все ТО
5. Материалы
    - получить все материалы
6. Бригады
    - получить все бригады

### Контроллер EquipmentController

```
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace FactoryAPI.Controllers;

[ApiController]
[Authorize]
[Route("api/equipment")]
public class EquipmentController : ControllerBase
{
    private readonly PostgresContext _db;
    public EquipmentController(PostgresContext db) => _db = db;

    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var query = await _db.Equipments.ToListAsync();
        return Ok(query);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(string id)
    {
        var eq = await _db.Equipments.FindAsync(id);
        return eq is null ? NotFound() : Ok(eq);
    }

    [HttpGet("{id}/orders")]
    public async Task<IActionResult> GetHistoryOrders(string id)
    {
        if (!await _db.Equipments.AnyAsync(e => e.EquipmentNumber == id))
            return NotFound("Оборудование не найдено");

        var data = await _db.WorkOrders
            .Where(o => o.EquipmentNumber == id)
            .ToListAsync();
        return Ok(data);
    }

    [HttpGet("{id}/schedule")]
    public async Task<IActionResult> GetHistorySchedule(string id)
    {
        if (!await _db.Equipments.AnyAsync(e => e.EquipmentNumber == id))
            return NotFound("Оборудование не найдено");

        var data = await _db.Schedules
            .Where(s => s.EquipmentNumber == id)
            .ToListAsync();
        return Ok(data);
    }

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] Equipment eq)
    {
        if (await _db.Equipments.AnyAsync(e => e.EquipmentNumber == eq.EquipmentNumber))
            return Conflict("Оборудование с таким инвентарным номером уже существует");

        _db.Equipments.Add(eq);
        await _db.SaveChangesAsync();
        return Ok();
    }

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(string id, [FromBody] Equipment dto)
    {
        var eq = await _db.Equipments.FindAsync(id);
        if (eq is null) return NotFound();

        eq.Name = dto.Name;
        eq.Model = dto.Model;
        eq.ZavodNumber = dto.ZavodNumber;
        eq.CommissionDate = dto.CommissionDate;
        eq.WorkDate = dto.WorkDate;
        eq.WorkshopId = dto.WorkshopId;
        eq.Status = dto.Status;
        eq.PassportLink = dto.PassportLink;
        eq.Manufacturer = dto.Manufacturer;
        eq.GarantiaDate = dto.GarantiaDate;

        await _db.SaveChangesAsync();
        return Ok(eq);
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(string id)
    {
        var eq = await _db.Equipments.FindAsync(id);
        if (eq is null) return NotFound();

        if (await _db.WorkOrders.AnyAsync(o => o.EquipmentNumber == id))
            return Conflict("Оборудование нельзя удалить, так как у него есть связанные заявки");
        if (await _db.Schedules.AnyAsync(o => o.EquipmentNumber == id))
            return Conflict("Оборудование нельзя удалить, так как у него есть связанное расписание");

        _db.Equipments.Remove(eq);
        await _db.SaveChangesAsync();
        return NoContent();
    }
}
```

### Удаляем WeatherForecast класс и контроллер