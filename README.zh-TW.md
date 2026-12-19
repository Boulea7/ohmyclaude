# OhMyClaude

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

OhMyClaude 可依預設方案設定 Claude Code。你也可以指定輸出目錄，產生 Claude 外掛程式、Codex 專案設定或 Gemini CLI 擴充功能。

**Python 3.10+** · [MIT](LICENSE) · [貢獻與測試](CONTRIBUTING.md)

## 安裝並檢查 Codex 專案

需要 Python 3.10 以上版本。請從以下三種安裝方式擇一。若要使用目前儲存庫的版本，請在虛擬環境中從原始碼安裝。`omc` 和 `ohmyclaude` 都會啟動同一個命令列工具。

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

在相容於 POSIX 的 Shell 中執行下列指令。`render` 會寫入檔案，可能覆寫現有內容。請在各工具的使用者設定目錄以外建立暫存目錄。

```bash
preview="$(mktemp -d)" &&
  omc render --target codex-project --preset standard --output "$preview" &&
  omc doctor --target codex-project --path "$preview"
```

逐項查看 `AGENTS.md`、`config.toml`、角色與技能的檢查結果。`doctor` 會檢查本機檔案和目錄。即使結束代碼為零，仍可能缺少檔案，也要另外確認用戶端能否載入。

## 選擇輸出目標

| 目標 | 相對於目標根目錄的主要檔案 |
| --- | --- |
| `claude-home` | `settings.json`, `CLAUDE.md`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `claude-plugin` | `.claude-plugin/plugin.json`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `codex-project` | `AGENTS.md`, `.codex/config.toml`, `.codex/agents/`, `.agents/skills/` |
| `gemini-extension` | `gemini-extension.json`, `GEMINI.md`, `commands/`, `hooks/`, `agents/`, `skills/` |

檢查時沿用產生檔案時的 `--target`，並用 `doctor --path` 指定輸出根目錄。省略 `--path` 時，claude-home 預設檢查 `~/.claude`，其餘目標則檢查目前目錄。

Claude 外掛程式與 Gemini 擴充功能只包含可移植的部分掛鉤，需自行在用戶端註冊。OhMyClaude 不會合併 Gemini 全域設定。

## 選擇 Claude 預設方案

| 方案 | MCP 群組 | Claude 範本 |
| --- | --- | --- |
| [starter](templates/presets/starter.yaml) | `basic` | 3 個指令、2 個代理程式，不含技能 |
| [standard](templates/presets/standard.yaml) | `basic`, `reasoning`, `code`, `codex` | 4 個指令、5 個代理程式、內嵌掛鉤 |
| [full](templates/presets/full.yaml) | 預設 7 組，另有 3 組可選 | 7 個指令、10 個代理程式、12 項技能、8 個掛鉤指令碼 |

`codex` 群組供 Claude 呼叫 Codex CLI。若需要原生專案檔案，請選擇 `codex-project`。啟用前請檢查方案中的掛鉤和外部工具。

## 寫入設定

下列指令會修改實際的 `~/.claude`，請留意操作提示。如需預覽，可先用 `render` 搭配 `--target claude-home` 輸出到新的暫存目錄。

```bash
omc setup --preset standard
omc doctor
```

指定安裝位置時，`install` 會依方案重新產生檔案，必須加上 `--confirm`。它可能覆寫同名檔案，並移除先前受管理但新方案不再包含的檔案。以下範例會另外產生 Gemini 擴充功能，啟用備份並在失敗時嘗試還原。

```bash
dest="$(mktemp -d)" &&
  omc install --target gemini-extension --preset standard --dest "$dest" \
    --confirm --backup --restore-on-failure &&
  omc doctor --target gemini-extension --path "$dest"
```

## 其他指令

- `omc init --status` — 檢查 Shell 整合狀態。用 `omc init` 新增，用 `omc init --remove` 移除。
- `omc switch --list`, `omc switch glm` — 列出服務提供者後切換。只有明確指定 `--sync-codex-auth` 才會同步 Codex 驗證資訊。
- `omc provider list`, `show`, `add`, `remove` — 管理自訂服務提供者。
- `omc export config.tar.gz`, `omc import config.tar.gz` — 匯出或匯入 Claude 設定。請妥善保管封存檔。
- `omc update` — 檢查更新。

## 開發與參考資料

[預設方案](templates/presets/) · [MCP 清單](templates/mcp/mcp_packages.yaml) · [範本](src/ohmyclaude/templates/)

[貢獻與測試](CONTRIBUTING.md) · [更新紀錄](CHANGELOG.md) · [安全政策](SECURITY.md) · [發布指南](RELEASE_GUIDE.md)

## 致謝

- [obra/superpowers](https://github.com/obra/superpowers) — 強工作流約束、設計先行、技能驅動
- [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) — 分層 rules / skills / hooks / troubleshooting 組織方式
- [Claude Code Docs](https://code.claude.com/docs/en) — 當前官方 hooks、plugins、memory、subagents 能力
- [OpenAI Codex Docs](https://developers.openai.com/codex/) — 當前官方 `AGENTS.md`、skills、subagents、config 能力
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — 當前 Gemini CLI 的 extension、commands、skills、context 模式
