# Prompt Templates

Quick-start prompts for common project types. Copy, adapt, ship.

---

## Web Applications

### Task Manager
```
/mvp Веб-приложение для управления задачами: создание задачи с названием и описанием, отметка выполнения, удаление. FastAPI + Jinja2, один файл main.py.
```

### URL Shortener
```
/mvp Сервис сокращения ссылок: POST /shorten принимает URL возвращает короткий код, GET /{code} редиректит на оригинал. FastAPI, один файл.
```

### Notes App
```
/mvp Приложение для заметок: создание с заголовком и текстом, список всех заметок, просмотр отдельной, удаление. FastAPI + Jinja2.
```

---

## Telegram Bots

### Expense Tracker
```
/mvp Telegram бот для учёта расходов: /start приветствие, /add <сумма> <категория> добавить расход, /total сумма за всё время, /stats статистика по категориям. python-telegram-bot, один файл.
```

### Reminder Bot
```
/mvp Telegram бот напоминаний: /remind <время> <текст> создать напоминание, /list показать активные, /cancel <id> отменить. python-telegram-bot.
```

### Weather Bot
```
/mvp Telegram бот погоды: /weather <город> показывает текущую погоду. Использовать wttr.in API (curl wttr.in/City?format=j1). python-telegram-bot.
```

---

## CLI Tools

### File Organizer
```
/mvp CLI утилита для организации файлов: сканирует папку, группирует по расширению, перемещает в подпапки (images/, docs/, videos/). argparse, один файл.
```

### CSV Analyzer
```
/mvp CLI для анализа CSV: загрузка файла, вывод статистики (строк, колонок, типы данных), фильтрация по колонке, экспорт результата. pandas + argparse.
```

### Git Stats
```
/mvp CLI для статистики git-репозитория: количество коммитов, топ авторов, активность по дням недели. subprocess для git команд, argparse.
```

---

## APIs

### Bookmarks API
```
/api закладки: title, url, tags[], created_at. Эндпоинты для CRUD + поиск по тегам GET /api/bookmarks?tag=python
```

### Inventory API
```
/api инвентарь: name, quantity, price, category. CRUD + GET /api/inventory/low-stock для товаров с quantity < 10
```

---

## Feature Additions

### Add Database
```
/db [сущность]: id, [поля]. Миграция текущих данных из памяти в SQLite.
```

### Add Authentication
```
/feature простая авторизация: POST /login принимает username/password, возвращает токен. Middleware проверяет токен в заголовке Authorization.
```

### Add Pagination
```
/feature пагинация для списков: параметры ?page=1&limit=20, ответ включает total, page, pages, items.
```

### Add Search
```
/feature поиск: GET /api/[resource]/search?q=текст ищет по [полям]. Case-insensitive, частичное совпадение.
```

### Add Export
```
/feature экспорт данных: GET /api/[resource]/export?format=csv возвращает файл. Поддержка csv и json.
```

---

## UI Improvements

### Basic Styling
```
/ui — Tailwind CSS, чистый современный дизайн, адаптивность для мобильных.
```

### Dark Mode
```
/feature тёмная тема: переключатель в хедере, сохранение в localStorage, Tailwind dark: классы.
```

---

## Quality

### Add Tests
```
/tests — покрытие основных сценариев: создание, чтение, обновление, удаление, обработка ошибок.
```

### Prepare for Deploy
```
/deploy railway — Procfile, requirements.txt, переменные окружения задокументированы.
```
