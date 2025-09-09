# QA Python - Linter Homework

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white) 
![Flake8](https://img.shields.io/badge/Linter-Flake8-brightgreen) 
![Fix](https://img.shields.io/badge/Status-Fixed-success)

## Описание
В этом репозитории находится файл **fix_me.py**, в котором изначально были ошибки. С помощью линтера **flake8** они были найдены и исправлены.

## Как запустить проверку линтером
1. Активировать виртуальное окружение `.venv` (если используется).
2. Установить зависимости:
pip install flake8

3. Запустить проверку файла:
flake8 fix_me.py

## Какие ошибки нашёл линтер
- `F821` — undefined name 'numbers'
- `F841` — переменная `average` объявлена, но не используется
- `E305` — ожидалось 2 пустые строки после определения функции
- `F821` — undefined name 'calculat_average'
- `F821` — undefined name 'Print'
- `W292` — отсутствует пустая строка в конце файла

## После исправления
Все ошибки устранены, и **flake8** больше не выдает замечаний.

## Состав репозитория
- `fix_me.py` — исправленный файл с кодом.
- `README.md` — описание проекта и инструкции по запуску.
- `.gitignore` — список файлов, которые не должны попадать в репозиторий.