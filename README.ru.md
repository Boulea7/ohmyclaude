# OhMyClaude

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

OhMyClaude настраивает Claude Code по готовому профилю. В отдельном каталоге можно создать плагин Claude, файлы проекта Codex или расширение Gemini CLI.

**Python 3.10+** · [MIT](LICENSE) · [Участие и тесты](CONTRIBUTING.md)

## Установка и проверка проекта Codex

Нужен Python 3.10 или новее. Выберите один из трёх способов установки. Чтобы попробовать код из этой ветки, установите пакет из исходников в виртуальном окружении. Команды `omc` и `ohmyclaude` запускают одну и ту же программу.

```bash
pipx install ohmyclaude
```

```bash
python -m pip install ohmyclaude
```

```bash
git clone https://github.com/Boulea7/ohmyclaude.git
cd ohmyclaude
python -m pip install -e .
```

Пример рассчитан на оболочку, совместимую с POSIX. Команда `render` записывает файлы на диск и может перезаписать существующие. Создайте временный каталог за пределами пользовательских каталогов настроек.

```bash
preview="$(mktemp -d)" &&
  omc render --target codex-project --preset standard --output "$preview" &&
  omc doctor --target codex-project --path "$preview"
```

Проверьте строки `AGENTS.md`, `config.toml`, ролей и навыков. Команда `doctor` проверяет локальные файлы и каталоги. Даже при нулевом коде выхода некоторые компоненты могут отсутствовать. Загрузку в клиенте нужно проверить отдельно.

## Форматы вывода

| Цель | Пути относительно корня каталога |
| --- | --- |
| `claude-home` | `settings.json`, `CLAUDE.md`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `claude-plugin` | `.claude-plugin/plugin.json`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `codex-project` | `AGENTS.md`, `.codex/config.toml`, `.codex/agents/`, `.agents/skills/` |
| `gemini-extension` | `gemini-extension.json`, `GEMINI.md`, `commands/`, `hooks/`, `agents/`, `skills/` |

Укажите тот же `--target` и передайте корневой каталог через `doctor --path`. Без `--path` для claude-home проверяется `~/.claude`, а для остальных целей — текущий каталог.

Плагин Claude и расширение Gemini включают только часть хуков, которые можно переносить между системами. Зарегистрируйте их в клиенте вручную. OhMyClaude не объединяет глобальные настройки Gemini.

## Профили Claude

| Профиль | Группы MCP | Шаблоны Claude |
| --- | --- | --- |
| [starter](templates/presets/starter.yaml) | `basic` | 3 команды, 2 агента, без навыков |
| [standard](templates/presets/standard.yaml) | `basic`, `reasoning`, `code`, `codex` | 4 команды, 5 агентов, встроенные хуки |
| [full](templates/presets/full.yaml) | 7 основных и 3 дополнительных | 7 команд, 10 агентов, 12 навыков, 8 скриптов для хуков |

Группа `codex` позволяет вызывать Codex CLI из Claude. Для файлов самого проекта Codex выберите `codex-project`. Перед включением профиля проверьте хуки и внешние инструменты.

## Запись настроек

Следующая команда изменяет содержимое `~/.claude`. Следите за запросами программы. Для предварительного просмотра используйте `render` с `--target claude-home` и новым временным каталогом.

```bash
omc setup --preset standard
omc doctor
```

Команда `install` заново создаёт файлы по профилю в указанном каталоге и требует флага `--confirm`. Она может перезаписать одноимённые файлы и удалить ранее установленные файлы, которых нет в новом профиле. В примере расширение Gemini создаётся отдельно. Включены резервное копирование и попытка восстановления при сбое.

```bash
dest="$(mktemp -d)" &&
  omc install --target gemini-extension --preset standard --dest "$dest" \
    --confirm --backup --restore-on-failure &&
  omc doctor --target gemini-extension --path "$dest"
```

## Другие команды

- `omc init --status` — Проверить интеграцию с оболочкой. Для подключения выполните `omc init`, для отключения — `omc init --remove`.
- `omc switch --list`, `omc switch glm` — Посмотреть список и сменить провайдера. Данные авторизации Codex синхронизируются только с флагом `--sync-codex-auth`.
- `omc provider list`, `show`, `add`, `remove` — Управлять собственными провайдерами.
- `omc export config.tar.gz`, `omc import config.tar.gz` — Экспортировать или импортировать настройки Claude. Храните архивы в закрытом доступе.
- `omc update` — Проверить наличие обновлений.

## Разработка и справочные материалы

[Профили](templates/presets/) · [Список MCP](templates/mcp/mcp_packages.yaml) · [Шаблоны](src/ohmyclaude/templates/)

[Участие и тесты](CONTRIBUTING.md) · [История изменений](CHANGELOG.md) · [Безопасность](SECURITY.md) · [Публикация версий](RELEASE_GUIDE.md)

## Благодарности

- [obra/superpowers](https://github.com/obra/superpowers)
- [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)
- [Claude Code Docs](https://code.claude.com/docs/en)
- [OpenAI Codex Docs](https://developers.openai.com/codex/)
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
