**Ссылка на код настольного приложения:** https://github.com/Svetlana184/FactoryDesktop

# Алгоритм действий для создания настольного приложения

### Проверить настройку vs codium
1. Установить расширения **C#**, **.NET Install Tool**, **Avalonia for VSCode**, **C# Dev Tools**
2. Скачать SDK: вверху в поисковой строке выбрать **Show and Run Commands** -> **.NET Install Tool: Install the .NET SDK System-Wide**
3. В терминале:
```
dotnet new install Avalonia.Templates
```
4. **Проверить, работают ли подсказки**

### Создание проектов

Открыть терминал: **ctrl** **+** **~** или **view -> terminal**

В терминале:
```
dotnet new avalonia.mvvm -o MyApp
```
Переход в проект
```
cd MyApp
```

### Установка зависимостей
Библиотека для таблиц
```
dotnet add package Avalonia.Controls.DataGrid
```
Библиотека для реализации MVVM
```
dotnet add package CommunityToolkit.Mvvm
```
Библиотека с готовыми модальными окнами
```
dotnet add package MessageBox.Avalonia
```