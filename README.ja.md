# OhMyClaude

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

OhMyClaude はプリセットに従って Claude Code を設定する CLI です。出力先を指定して、Claude プラグイン、Codex のプロジェクト設定、Gemini CLI 拡張機能も生成できます。

**Python 3.10+** · [MIT](LICENSE) · [貢献とテスト](CONTRIBUTING.md)

## インストールして Codex の設定を確認する

Python 3.10 以上が必要です。次の方法から一つ選んでください。このリポジトリのコードを試す場合は、仮想環境でソースからインストールします。`omc` と `ohmyclaude` は同じ CLI を起動します。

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

以下は POSIX 互換シェル用の例です。`render` は実際にファイルを書き込み、既存の内容を上書きすることがあります。各ツールのユーザー設定ディレクトリの外に一時ディレクトリを作ります。

```bash
preview="$(mktemp -d)" &&
  omc render --target codex-project --preset standard --output "$preview" &&
  omc doctor --target codex-project --path "$preview"
```

`AGENTS.md`、`config.toml`、ロール、スキルの各行を確認します。`doctor` の検査対象はローカルのファイルとディレクトリです。終了コードが 0 でも項目が欠けている場合があります。クライアントでの読み込みは別途確認してください。

## 出力形式を選ぶ

| ターゲット | 出力先からの相対パス |
| --- | --- |
| `claude-home` | `settings.json`, `CLAUDE.md`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `claude-plugin` | `.claude-plugin/plugin.json`, `commands/`, `hooks/`, `agents/`, `skills/` |
| `codex-project` | `AGENTS.md`, `.codex/config.toml`, `.codex/agents/`, `.agents/skills/` |
| `gemini-extension` | `gemini-extension.json`, `GEMINI.md`, `commands/`, `hooks/`, `agents/`, `skills/` |

生成時と同じ `--target` を使い、`doctor --path` に出力先のルートを指定します。`--path` を省略すると、claude-home は `~/.claude` を、それ以外はカレントディレクトリを検査します。

Claude プラグインと Gemini 拡張機能に含まれるのは移植可能な一部のフックです。クライアントへの登録は手動で行います。Gemini のグローバル設定はマージされません。

## Claude のプリセットを選ぶ

| プリセット | MCP グループ | Claude 用テンプレート |
| --- | --- | --- |
| [starter](templates/presets/starter.yaml) | `basic` | コマンド 3 個、エージェント 2 個、スキルなし |
| [standard](templates/presets/standard.yaml) | `basic`, `reasoning`, `code`, `codex` | コマンド 4 個、エージェント 5 個、インラインフック |
| [full](templates/presets/full.yaml) | 標準 7 組、オプション 3 組 | コマンド 7 個、エージェント 10 個、スキル 12 個、フックスクリプト 8 本 |

`codex` グループは Claude から Codex CLI を呼び出すためのものです。Codex 本来のプロジェクト設定には `codex-project` を選びます。有効にする前にフックと外部ツールを確認してください。

## 設定を書き込む

以下のコマンドは実際の `~/.claude` を変更します。画面の案内を確認しながら進めてください。事前に内容を見るには `render` と `--target claude-home` を使い、新しい一時ディレクトリに出力します。

```bash
omc setup --preset standard
omc doctor
```

`install` は指定した場所にプリセットからファイルを再生成します。`--confirm` が必須です。同名のファイルを上書きしたり、新しい構成から外れた管理対象ファイルを削除したりする場合があります。以下の例では Gemini 拡張機能を別の場所に作成し、バックアップと失敗時の復元を有効にします。

```bash
dest="$(mktemp -d)" &&
  omc install --target gemini-extension --preset standard --dest "$dest" \
    --confirm --backup --restore-on-failure &&
  omc doctor --target gemini-extension --path "$dest"
```

## その他のコマンド

- `omc init --status` — シェル連携を確認します。追加は `omc init`、解除は `omc init --remove` です。
- `omc switch --list`, `omc switch glm` — 一覧を確認してプロバイダーを切り替えます。Codex の認証情報の同期には `--sync-codex-auth` の明示が必要です。
- `omc provider list`, `show`, `add`, `remove` — カスタムプロバイダーを管理します。
- `omc export config.tar.gz`, `omc import config.tar.gz` — Claude 設定を書き出すか、読み込みます。アーカイブは非公開で保管してください。
- `omc update` — 更新の有無を確認します。

## 開発と参考資料

[プリセット](templates/presets/) · [MCP 一覧](templates/mcp/mcp_packages.yaml) · [テンプレート](src/ohmyclaude/templates/)

[貢献とテスト](CONTRIBUTING.md) · [変更履歴](CHANGELOG.md) · [セキュリティ](SECURITY.md) · [リリース手順](RELEASE_GUIDE.md)

## 謝辞

- [obra/superpowers](https://github.com/obra/superpowers) — ワークフロー規律、設計先行、skill 駆動
- [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) — layered rules / skills / hooks / troubleshooting の構成
- [Claude Code Docs](https://code.claude.com/docs/en) — hooks、plugins、memory、subagents の最新仕様
- [OpenAI Codex Docs](https://developers.openai.com/codex/) — `AGENTS.md`、skills、subagents、config の最新仕様
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — Gemini CLI の extension、commands、skills、context モード
