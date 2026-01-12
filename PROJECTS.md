# Practice Projects

Real projects to build. Increasing complexity. Ship each one.

---

## Level 1: CLI Tools (30-45 min each)

### Project 1.1: Password Generator
```
/mvp CLI генератор паролей: --length N, --no-symbols, --no-numbers. 
Выводит случайный пароль. Копирует в буфер обмена.
```

**Iterations:**
- Save history to file
- Strength indicator
- Multiple passwords at once

---

### Project 1.2: Markdown to HTML
```
/mvp CLI конвертер: принимает .md файл, выводит .html.
Поддержка: заголовки, списки, bold/italic, ссылки.
```

**Iterations:**
- Watch mode (auto-convert on change)
- Custom CSS template
- Table of contents generation

---

### Project 1.3: Directory Stats
```
/mvp CLI анализатор папки: размер, количество файлов, топ-10 по размеру,
распределение по типам. Рекурсивный обход.
```

**Iterations:**
- Ignore patterns (.git, node_modules)
- Export to JSON/CSV
- Visual tree output

---

## Level 2: Web Applications (1-2 hours each)

### Project 2.1: Link Saver
```
/mvp Веб-приложение для сохранения ссылок: добавить URL + заголовок,
список всех ссылок, удаление. FastAPI + Jinja2.
```

**Iterations:**
- /db links: id, url, title, created_at
- /feature теги и фильтрация по ним
- /ui Tailwind styling
- /feature импорт из браузерных закладок

---

### Project 2.2: Time Tracker
```
/mvp Веб-трекер времени: старт/стоп таймера, название задачи,
список сессий за сегодня, итоговое время.
```

**Iterations:**
- /db sessions: id, task, start, end, duration
- /feature отчёт за неделю/месяц
- /feature категории задач
- /ui с живым таймером (JavaScript)

---

### Project 2.3: Poll Creator
```
/mvp Создание опросов: вопрос + варианты ответов, уникальная ссылка,
голосование, результаты в реальном времени.
```

**Iterations:**
- /db polls, options, votes
- /feature multiple choice
- /feature закрытие опроса по времени
- /ui progress bars для результатов

---

## Level 3: Telegram Bots (1-2 hours each)

### Project 3.1: Daily Standup Bot
```
/mvp Бот для стендапов: каждое утро спрашивает "что сделал / что планируешь / блокеры",
сохраняет ответы, команда /report показывает за неделю.
```

**Iterations:**
- /db standups: user_id, date, done, planned, blockers
- /feature настройка времени напоминания
- /feature групповые отчёты

---

### Project 3.2: Habit Tracker
```
/mvp Бот для привычек: /add habit, /done habit, /streak показывает серию,
/stats статистика за месяц.
```

**Iterations:**
- /db habits, completions
- /feature напоминания
- /feature визуализация (эмодзи-календарь)

---

### Project 3.3: RSS Reader Bot
```
/mvp Бот для RSS: /subscribe URL, /list подписки, 
отправляет новые статьи когда появляются.
```

**Iterations:**
- /db feeds, entries
- /feature категории
- /feature summary через AI

---

## Level 4: Full Stack (2-4 hours each)

### Project 4.1: Personal Blog
```
/mvp Блог: список постов, страница поста, markdown поддержка.
Admin: создание/редактирование постов.
```

**Iterations:**
- /db posts: id, title, content, slug, published_at
- /feature draft/published статус
- /feature теги
- /ui responsive design
- /deploy vercel

---

### Project 4.2: Invoice Generator
```
/mvp Генератор счетов: форма (клиент, услуги, цены), 
превью, экспорт в PDF.
```

**Iterations:**
- /db invoices, clients, line_items
- /feature шаблоны
- /feature история счетов
- /feature отправка на email

---

### Project 4.3: Job Board
```
/mvp Доска вакансий: список, фильтр по категории,
страница вакансии, форма подачи.
```

**Iterations:**
- /db jobs, applications
- /feature поиск
- /feature admin panel
- /feature email notifications

---

## Tracking Progress

| Project | Started | MVP Done | Iterations | Shipped |
|---------|---------|----------|------------|---------|
| 1.1 Password Gen | | | | |
| 1.2 MD to HTML | | | | |
| 1.3 Dir Stats | | | | |
| 2.1 Link Saver | | | | |
| 2.2 Time Tracker | | | | |
| 2.3 Poll Creator | | | | |
| 3.1 Standup Bot | | | | |
| 3.2 Habit Tracker | | | | |
| 3.3 RSS Reader | | | | |
| 4.1 Blog | | | | |
| 4.2 Invoice Gen | | | | |
| 4.3 Job Board | | | | |

---

## Rules

1. **Finish before moving on** — complete MVP before next project
2. **Ship something** — deploy or make it runnable by others
3. **Time yourself** — track how long each phase takes
4. **Review after** — what went well, what didn't

---

## Metrics to Track

After each project:
- Time to working MVP
- Number of prompts used
- Bugs encountered
- What you'd do differently
