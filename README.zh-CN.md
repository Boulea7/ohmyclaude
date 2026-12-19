# OhMyClaude

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

OhMyClaude 按预设配置 Claude Code。也可以指定输出目录，生成 Claude 插件、Codex 项目配置或 Gemini CLI 扩展。

**Python 3.10+** · [MIT](LICENSE) · [贡献与测试](CONTRIBUTING.md)

## 安装并检查一个 Codex 项目

需要 Python 3.10 或更高版本。下面三种方式任选一种。要使用当前仓库的代码，请在虚拟环境中从源码安装。`omc` 和 `ohmyclaude` 是同一个命令行工具的两个入口。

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

在 POSIX 兼容的 Shell 中运行以下命令。`render` 会实际写入文件，可能覆盖已有内容，请在各工具的用户配置目录之外新建临时目录。

```bash
preview="$(mktemp -d)" &&
  omc render --target codex-project --preset standard --output "$preview" &&
  omc doctor --target codex-project --path "$preview"
```

逐项查看 `AGENTS.md`、`config.toml`、角色和技能的检查结果。`doctor` 检查本地文件和目录。退出码为零也可能有缺项，客户端能否加载还需另行确认。

## 选择输出目标

| 目标 | 相对于目标根目录的主要文件 |
| --- | --- |
| `claude-home` | `settings.json`, `CLAUDE.md`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `claude-plugin` | `.claude-plugin/plugin.json`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `codex-project` | `AGENTS.md`, `.codex/config.toml`, `.codex/agents/`, `.agents/skills/` |
| `gemini-extension` | `gemini-extension.json`, `GEMINI.md`, `commands/`, `hooks/`, `agents/`, `skills/` |

检查时沿用生成时的 `--target`，用 `doctor --path` 指向输出根目录。省略 `--path` 时，claude-home 默认检查 `~/.claude`，其余目标默认检查当前目录。

Claude 插件和 Gemini 扩展只包含可移植的部分钩子，需要自行在客户端注册。OhMyClaude 不会合并 Gemini 全局设置。

## 选择 Claude 预设

| 预设 | MCP 组 | Claude 模板 |
| --- | --- | --- |
| [starter](templates/presets/starter.yaml) | `basic` | 3 条命令、2 个智能体，不含技能 |
| [standard](templates/presets/standard.yaml) | `basic`, `reasoning`, `code`, `codex` | 4 条命令、5 个智能体、内联钩子 |
| [full](templates/presets/full.yaml) | 7 组默认启用，3 组可选 | 7 条命令、10 个智能体、12 项技能、8 个钩子脚本 |

`codex` 组供 Claude 调用 Codex CLI。需要原生项目文件时请选择 `codex-project`。启用预设前请检查钩子和外部工具。

## 写入配置

以下命令会修改实际的 `~/.claude`，请留意交互提示。预览时可先用 `render` 搭配 `--target claude-home` 输出到新的临时目录。

```bash
omc setup --preset standard
omc doctor
```

指定安装位置时，`install` 根据预设重新生成文件，必须传入 `--confirm`。它可能覆盖同名文件，并移除先前受管理但新预设不再包含的文件。下面的示例单独生成 Gemini 扩展，启用备份并在失败时尝试恢复。

```bash
dest="$(mktemp -d)" &&
  omc install --target gemini-extension --preset standard --dest "$dest" \
    --confirm --backup --restore-on-failure &&
  omc doctor --target gemini-extension --path "$dest"
```

## 其他命令

- `omc init --status` — 查看 Shell 集成状态。用 `omc init` 添加，用 `omc init --remove` 移除。
- `omc switch --list`, `omc switch glm` — 列出服务商后切换。仅在明确指定 `--sync-codex-auth` 时同步 Codex 认证信息。
- `omc provider list`, `show`, `add`, `remove` — 管理自定义服务商。
- `omc export config.tar.gz`, `omc import config.tar.gz` — 导出或导入 Claude 配置。请妥善保管归档文件。
- `omc update` — 检查更新。

## 开发与参考

[预设](templates/presets/) · [MCP 清单](templates/mcp/mcp_packages.yaml) · [模板](src/ohmyclaude/templates/)

[贡献与测试](CONTRIBUTING.md) · [更新日志](CHANGELOG.md) · [安全策略](SECURITY.md) · [发布指南](RELEASE_GUIDE.md)

## 鸣谢

- [obra/superpowers](https://github.com/obra/superpowers) — 强工作流约束、设计先行、技能驱动
- [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) — 分层 rules / skills / hooks / troubleshooting 组织方式
- [Claude Code Docs](https://code.claude.com/docs/en) — 当前官方 hooks、plugins、memory、subagents 能力
- [OpenAI Codex Docs](https://developers.openai.com/codex/) — 当前官方 `AGENTS.md`、skills、subagents、config 能力
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — 当前 Gemini CLI 的 extension、commands、skills、context 模式
