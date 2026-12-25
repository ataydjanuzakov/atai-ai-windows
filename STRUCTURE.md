# Карта: метод ATAI AI для Windows

**Что это.** ATAI AI для Windows 10 и 11 на базе `korobeinikov-ai/method-windows` (коммит b44f215 от 06.12.2026). Версия для Mac - `ataydjanuzakov/atai-ai`.

## Главные файлы
- `README.md` - страница для людей, `CLAUDE.md` - инструкция для Claude, `install.ps1` - установщик (Windows PowerShell 5.1 и 7).
- `.claude-plugin/marketplace.json` - полка `atai-ai-windows`: пакеты `osnova` и `stroka`.
- `plugins/osnova/hooks/` - охрана, `rules/` - правила и `WINDOWS.md`, `skills/` - навыки, `skelet/` - заготовка проекта.
- Добавлено к основе: навыки `pervaya-zadacha`, `maket`, `novyi-chat`; установщик выключает метод-основу, если она стоит.
- `tests/` и `.github/workflows/windows.yml` - проверки на настоящей Windows, идут на каждую отправку.

## Правила
- Отправка в `main` приходит всем, у кого стоит метод: сначала зелёная проверка в другой ветке.
- Правила вместе с `WINDOWS.md` - до 9000 знаков. Прежние имена в `baza.sh` и в запрете на папку `.config` оставлены намеренно.
- Ключей, личных данных и путей чужих компьютеров в файлах нет.
