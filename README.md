# MVP Kit

Набор инструментов для быстрого создания production-ready проектов с Claude Code.

## Использование шаблона

### Вариант 1: Кнопка "Use this template" (рекомендуется)

1. Нажми **"Use this template"** → **"Create a new repository"**
2. Введи имя нового проекта
3. Клонируй свой новый репозиторий

```powershell
git clone https://github.com/[username]/[new-project].git
cd [new-project]
claude
```

### Вариант 2: Клонирование

```powershell
git clone https://github.com/[username]/mvp-kit.git my-project
cd my-project
rm -rf .git
git init
git add -A
git commit -m "Initial commit"
```

## Быстрый старт

```powershell
# 1. Клонировать
git clone https://github.com/[username]/mvp-kit.git
cd mvp-kit

# 2. Запустить Claude Code
claude

# 3. Создать проект
/mvp [описание проекта]
```

## Команды

| Команда | Описание |
|---------|----------|
| `/plan` | Спланировать архитектуру |
| `/mvp` | Создать первую версию |
| `/feature` | Добавить функциональность |
| `/db` | Добавить SQLite persistence |
| `/api` | Создать REST API |
| `/ui` | Применить Tailwind CSS |
| `/tests` | Написать тесты |
| `/fix` | Исправить баг |
| `/refactor` | Улучшить код |
| `/readme` | Создать документацию |
| `/deploy` | Подготовить к деплою |
| `/commit` | Git commit |

## Структура

```
mvp-kit/
├── .claude/
│   ├── commands/      # Slash-команды
│   └── settings.json  # Разрешения
├── CLAUDE.md          # Конфигурация Claude
├── WORKFLOW.md        # Процесс разработки
├── TEMPLATES.md       # Готовые промпты
├── PITFALLS.md        # Типичные проблемы
├── PLANNER_PROMPT.md  # Промпт для планирования
├── PROJECTS.md        # Проекты для практики
└── SETUP.md           # Установка
```

## Workflow

1. **Plan** — определить scope
2. **MVP** — минимальная рабочая версия
3. **Iterate** — добавлять фичи по одной
4. **Quality** — тесты и рефакторинг
5. **Ship** — документация и деплой

## Документация

- [SETUP.md](SETUP.md) — установка и настройка
- [WORKFLOW.md](WORKFLOW.md) — процесс разработки
- [TEMPLATES.md](TEMPLATES.md) — готовые промпты
- [PITFALLS.md](PITFALLS.md) — решение проблем
- [PROJECTS.md](PROJECTS.md) — проекты для практики

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- Git
- Python 3.10+ или Node.js 18+

## License

MIT
