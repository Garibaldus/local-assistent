# Этап 3 — Bootstrap проекта

## Цель
Подготовить инженерную основу: структура репозитория, качество кода, CI и локальный DX.

## Шаги
1. Инициализация проекта на Python 3.12 (рекомендуется `uv` или `poetry`).
2. Настройка quality gates:
   - `ruff` (lint + format),
   - `mypy` (typing),
   - `pytest`.
3. Базовая структура пакетов (`src/` layout).
4. Конфиги IDE (PyCharm), pre-commit hooks, шаблоны issue/PR.
5. GitHub Actions: lint + tests + сборка артефактов.

## Артефакты
- `pyproject.toml`
- `.pre-commit-config.yaml`
- `.github/workflows/ci.yml`
- `src/assistant/` (каркас)

## Критерий готовности
Один командный запуск проверок и воспроизводимая среда разработки на обеих ОС.
