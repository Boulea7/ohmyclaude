# OhMyClaude

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

OhMyClaude configures Claude Code from a preset. You can also generate a Claude plugin, a Codex project or a Gemini CLI extension in a directory of your choice.

**Python 3.10+** · [MIT](LICENSE) · [Contributing and tests](CONTRIBUTING.md)

## Install and inspect a Codex project

Use Python 3.10+ and choose one installation method. To follow the examples against this checkout, use the source option in a virtual environment. Both `omc` and `ohmyclaude` run the same CLI.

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

Run the following in a POSIX shell. `render` writes files and can overwrite existing ones, so start in a fresh directory outside the tools’ home directories.

```bash
preview="$(mktemp -d)" &&
  omc render --target codex-project --preset standard --output "$preview" &&
  omc doctor --target codex-project --path "$preview"
```

Check the rows for `AGENTS.md`, `config.toml`, roles and skills. `doctor` checks local files and directories. A successful exit alone does not tell you whether every row passed or the client can load the bundle.

## Choose a target

| Target | Key files relative to the destination |
| --- | --- |
| `claude-home` | `settings.json`, `CLAUDE.md`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `claude-plugin` | `.claude-plugin/plugin.json`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `codex-project` | `AGENTS.md`, `.codex/config.toml`, `.codex/agents/`, `.agents/skills/` |
| `gemini-extension` | `gemini-extension.json`, `GEMINI.md`, `commands/`, `hooks/`, `agents/`, `skills/` |

Pass the same `--target` and point `doctor --path` at the bundle root. Without `--path`, `doctor` uses `~/.claude` for claude-home and the current directory otherwise.

Claude plugins and Gemini extensions include a portable subset of hooks. Register them separately in the client. OhMyClaude does not merge global Gemini settings.

## Choose a Claude preset

| Preset | MCP groups | Claude templates |
| --- | --- | --- |
| [starter](templates/presets/starter.yaml) | `basic` | 3 commands, 2 agents, no skills |
| [standard](templates/presets/standard.yaml) | `basic`, `reasoning`, `code`, `codex` | 4 commands, 5 agents, inline hooks |
| [full](templates/presets/full.yaml) | 7 included, 3 optional | 7 commands, 10 agents, 12 skills, 8 hook scripts |

The `codex` MCP group lets Claude call the Codex CLI. Use `codex-project` for native project files. Review the hooks and external tools in the preset before enabling them.

## Write configuration

To change your real `~/.claude`, run the following and review the prompts. For a preview, use `render` with `--target claude-home` in a fresh directory first.

```bash
omc setup --preset standard
omc doctor
```

For an explicit destination, `install` rebuilds the bundle from the preset. It requires `--confirm` and can replace files or remove previously managed files omitted by the new preset. This example creates a separate Gemini bundle and requests a backup and recovery attempt on failure.

```bash
dest="$(mktemp -d)" &&
  omc install --target gemini-extension --preset standard --dest "$dest" \
    --confirm --backup --restore-on-failure &&
  omc doctor --target gemini-extension --path "$dest"
```

## Other commands

- `omc init --status` — Inspect shell integration, add it with `omc init` or remove it with `omc init --remove`.
- `omc switch --list`, `omc switch glm` — List providers before switching. Codex authentication changes only with explicit `--sync-codex-auth`.
- `omc provider list`, `show`, `add`, `remove` — Manage custom providers.
- `omc export config.tar.gz`, `omc import config.tar.gz` — Export or import Claude configuration. Keep archives private.
- `omc update` — Check for updates.

## Development and references

[Presets](templates/presets/) · [MCP registry](templates/mcp/mcp_packages.yaml) · [Templates](src/ohmyclaude/templates/)

[Contributing and tests](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Release guide](RELEASE_GUIDE.md)

## Acknowledgements

- [obra/superpowers](https://github.com/obra/superpowers) — workflow discipline, design-first thinking, skill-driven execution
- [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) — layered rules / skills / hooks / troubleshooting organization
- [Claude Code Docs](https://code.claude.com/docs/en) — current hooks, plugins, memory, and subagent capabilities
- [OpenAI Codex Docs](https://developers.openai.com/codex/) — current `AGENTS.md`, skills, subagents, and config capabilities
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — current Gemini CLI extension, command, skill, and project context patterns
