## Основные команды GIT

Посмотреть настройки конфигурации (выход - q)
```
git config --list
```
Настроить имя и почту
```
git config --global user.name your-name
git config --global user.email your-email
```
Инициализировать репозиторий
```
git init
```
Добавить файлы в индекс (подготовить коммит)
```
git add .
```
Создать новый коммит
```
git commit -m "message"
```
Связать локальнеый репозиторий с удаленным
```
git remote add origin your-url
```
Переименовать ветку
```
git branch -m your-branch-name
```
Отправить ветку с локального репозитория в удаленный
```
git push origin your-branch-name
```