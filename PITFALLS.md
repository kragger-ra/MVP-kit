# Common Pitfalls & Solutions

Real problems you'll encounter. How to fix them.

---

## 1. AI Generates Placeholder Code

**Problem:** 
```python
def process_data(data):
    # TODO: implement
    pass
```

**Solution:**
```
Промпт: "Полная реализация. Никаких TODO, pass, или placeholder. Рабочий код."
```

---

## 2. AI Removes Error Handling

**Problem:** AI удаляет проверки чтобы код "работал"

**Example:**
```python
# AI может убрать это
if not user:
    raise ValueError("User not found")
```

**Solution:**
```
Промпт: "Сохрани все проверки. Обработка ошибок обязательна."
```

---

## 3. Over-engineering

**Problem:** Просил простой TODO — получил enterprise architecture

**Signs:**
- 10+ файлов для простой задачи
- Абстрактные фабрики для одного класса
- Dependency injection без необходимости

**Solution:**
```
Промпт: "Минимальная реализация. Один файл если < 300 строк. Без лишних абстракций."
```

---

## 4. Context Loss in Long Sessions

**Problem:** AI забывает что делал раньше

**Signs:**
- Повторяет ошибки
- Создаёт несовместимый код
- Игнорирует установленные паттерны

**Solution:**
```
/clear между задачами
Или краткое напоминание: "Мы работаем над [X]. Стек: [Y]. Текущий файл: [Z]."
```

---

## 5. Fake Data Instead of Errors

**Problem:** AI генерирует фейковые данные вместо обработки отсутствующих

**Example:**
```python
def get_user(id):
    # Вместо ошибки возвращает фейк
    return {"id": id, "name": "Test User"}
```

**Solution:**
```
Промпт: "Если данных нет — возвращай ошибку или None. Не создавай фейковые данные."
```

---

## 6. Wrong Language/Framework

**Problem:** Просил Python — получил JavaScript

**Solution:**
```
Явно в промпте: "Python. FastAPI. Не JavaScript."
В CLAUDE.md: первая строка "Primary: Python 3.11"
```

---

## 7. Dependencies Not Installed

**Problem:** Код использует библиотеки которых нет

**Solution:**
```
Промпт: "Сначала pip install [libraries]. Покажи команду установки."
После /mvp: "Создай requirements.txt"
```

---

## 8. Code Doesn't Run

**Problem:** Синтаксические ошибки, неправильные импорты

**Solution:**
```
Всегда требуй: "Запусти и покажи результат"
Не принимай код без проверки выполнения
```

---

## 9. Breaks Existing Functionality

**Problem:** Новая фича ломает старый код

**Solution:**
```
После /feature: "Проверь что [старый функционал] всё ещё работает"
Держи тесты: /tests после каждого значительного изменения
```

---

## 10. Hardcoded Configuration

**Problem:** Секреты и настройки прямо в коде

**Example:**
```python
API_KEY = "sk-12345..."  # В коде!
```

**Solution:**
```
Промпт: "Конфигурация через переменные окружения. Создай .env.example."
```

---

## 11. No Input Validation

**Problem:** API принимает любой мусор

**Solution:**
```
/feature валидация: проверка типов, обязательных полей, границ значений. Понятные сообщения об ошибках.
```

---

## 12. SQL Injection Vulnerable

**Problem:**
```python
query = f"SELECT * FROM users WHERE id = {user_id}"  # Опасно!
```

**Solution:**
```
Всегда параметризованные запросы:
cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
```

---

## Prevention Checklist

Before accepting code:

- [ ] Запустил и работает?
- [ ] Нет TODO/placeholder?
- [ ] Обработка ошибок на месте?
- [ ] Нет хардкода секретов?
- [ ] Старый функционал работает?
- [ ] Код читаем?

---

## Quick Fixes

| Проблема | Команда |
|----------|---------|
| Не запускается | `/fix [error message]` |
| Сломался после изменений | `git checkout .` + повторить иначе |
| Нужны тесты | `/tests` |
| Нужна документация | `/readme` |
| Код грязный | `/refactor` |
