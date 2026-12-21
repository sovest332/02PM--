# ПМ.02 — Интеграция программных модулей

Учебный проект по производственной практике. Информационная система
заказов: каталог, корзина, заявка, оплата, авторизация, админ-панель.

## Стек
- Python 3.10+
- Flask 3.0
- SQLite (встроенная БД)
- pytest (тесты)

## Структура
- `modules/` — бизнес-модули (auth, catalog, cart, order, payment, admin)
- `database.py` — работа с БД, инициализация схемы
- `app.py` — HTTP-интерфейсы и интеграция модулей
- `tests/` — интеграционные тесты
- `templates/` — HTML-шаблоны

## Запуск
```bash
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate
pip install -r requirem# ПМ.02 — Интеграция программных модулей

Учебный проект по производственной практике. Информационная система
заказов: каталог, корзина, заявка, оплата, авторизация, админ-панель.

## Стек

- Python 3.10+
- Flask 3.0
- SQLite (встроенная БД)
- pytest (тесты)

## Структура

- `modules/` — бизнес-модули (auth, catalog, cart, order, payment, admin)
- `database.py` — работа с БД, инициализация схемы
- `app.py` — HTTP-интерфейсы и интеграция модулей
- `tests/` — интеграционные тесты
- `templates/` — HTML-шаблоны

## Запуск

```bash
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python app.pyents.txt
python app.py
