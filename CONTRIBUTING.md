# Contributing to OhMyClaude

Thanks for your interest in contributing.

## Development Setup

```bash
git clone https://github.com/Boulea7/ohmyclaude.git
cd ohmyclaude
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]" types-PyYAML
```

## Development Workflow

### Run checks

```bash
ruff check src/ tests/
python -m mypy src/ohmyclaude
pytest tests/ -v --cov=ohmyclaude
```

### Before opening a PR

- keep changes focused
- update public docs when public behavior changes
- avoid committing local AI notes, private indexes, or personal environment files
- prefer temporary directories or patched paths in tests instead of real home-directory mutation

## Where to start

- Both CLI names dispatch to [cli/main.py](src/ohmyclaude/cli/main.py). Cover option parsing and exit behavior in [test_cli.py](tests/integration/test_cli.py).
- For bundle changes, follow [targets.py](src/ohmyclaude/core/targets.py) from rendering through manifest handling. Test fresh writes, a second install with a smaller preset, preservation of unrelated files and recovery after a failed write in [test_targets.py](tests/unit/test_targets.py).
- Check [presets](templates/presets/) against the [MCP definitions](templates/mcp/mcp_packages.yaml) and [packaged templates](src/ohmyclaude/templates/). For packaging changes run `python -m pip wheel . --no-deps -w dist` and inspect the wheel for both YAML directories under `ohmyclaude/templates/`.

Use temporary destinations for manual checks. `render` rejects the corresponding tool’s real configuration directory, but it writes files elsewhere. For a provider test, patch home paths before invoking `switch` even when Codex auth sync is off.

In the PR, identify affected targets and presets, list checks run and describe any change to generated paths or overwrite behavior. Keep the five README editions aligned. This checkout tracks files under `docs/` and the root agent guides. Keep private notes outside the checkout and inspect the staged diff for machine-specific data.

## Commit Style

Use [Conventional Commits](https://www.conventionalcommits.org/) where practical.

| Type | Description |
|------|-------------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation update |
| `chore:` | Build or tool update |
| `refactor:` | Internal code cleanup |
| `test:` | Test update |
| `style:` | Formatting-only change |

## Issue Reports

When opening an issue, include:

- operating system and Python version
- OhMyClaude version
- steps to reproduce
- expected vs actual behavior
- relevant error messages

## License

By contributing, you agree that your contributions are released under the [MIT License](LICENSE).
