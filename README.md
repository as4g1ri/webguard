# Статический анализатор безопасности для Flask

Этот проект является практической частью НИР по теме защиты веб-приложений.
Он включает AST/regex-гибридный статический анализатор и демонстрационные уязвимые Flask-приложения
для проверки его работы.

## Структура проекта

- `analyzer/` - консольный статический анализатор.
- `analyzer/rules/python_flask.py` - AST-правила для Python/Flask.
- `analyzer/rules/templates.py` - regex-правила для Jinja/HTML-шаблонов.
- `vulnerable_app/` - демонстрационное Flask-приложение с преднамеренными уязвимостями.
- `web_interface/` - локальный браузерный интерфейс для загрузки исходников и ZIP-архивов.
- `tests/` - модульные тесты анализатора.
- `reports/` - рекомендуемая папка для сохранения отчетов.

## Что ищет анализатор

- SQL-инъекции в динамических SQL-запросах, передаваемых в `execute` или `executemany`.
- Отраженные XSS в HTML-ответах, `Markup` и `render_template_string`.
- Отсутствие CSRF-проверок в Flask-маршрутах, изменяющих состояние.
- Опасные шаблонные конструкции Jinja: `|safe`, отключенный autoescaping, переменные внутри `script`.
- Риски внедрения команд через shell API.
- Небезопасную десериализацию через `pickle` и небезопасный `yaml.load`.
- Использование путей к файлам, управляемых пользователем.
- Запуск Flask с `debug=True`.

## Запуск анализатора

```powershell
python -m analyzer vulnerable_app
```

Если `python` недоступен в `PATH`, используйте любой установленный интерпретатор Python 3.10+ явно.
В текущем окружении Codex доступен встроенный интерпретатор:

```powershell
& 'C:\Users\nazar\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe' -m analyzer vulnerable_app
```

Сгенерировать отчеты в JSON и HTML:

```powershell
python -m analyzer vulnerable_app --format json --output reports/scan_result.json
python -m analyzer vulnerable_app --format html --output reports/scan_result.html
```

Завершить команду с ошибкой, если найдены проблемы высокого уровня риска:

```powershell
python -m analyzer vulnerable_app --fail-on high
```

## Запуск тестов

```powershell
python -m unittest discover -s tests
```

## Запуск демо-приложения

Сначала установите зависимости. Локальная целевая папка помогает изолировать учебное окружение:

```powershell
python -m pip install --target .deps -r requirements.txt
```

Затем выполните:

```powershell
$env:PYTHONPATH = (Resolve-Path .deps).Path
python vulnerable_app/app.py
```

Демо-приложение намеренно содержит уязвимый код и должно использоваться только локально
для исследования и тестирования.

## Запуск интерфейса загрузки

Браузерный интерфейс использует те же правила анализатора и принимает ZIP-архивы или отдельные
файлы `.py`, `.html`, `.htm`, `.jinja` и `.jinja2`.

```powershell
$env:PYTHONPATH = ((Resolve-Path .deps).Path + ';' + (Resolve-Path .).Path)
python -m web_interface.app
```

Откройте:

```text
http://127.0.0.1:8000/
```
