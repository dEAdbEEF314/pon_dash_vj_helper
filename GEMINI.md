# プロジェクト固有制約 (pon_dash_vj_helper)

## CHANGE_HISTORY.md 更新の義務
- ワークスペースに対して修正・変更・追加・削除を行った場合、`CHANGE_HISTORY.md` の**最先頭（1行目）に追記**することを必須義務とします。
- **時系列**: 一番上が最新、下へ行くほど古い情報になるよう維持すること。
- **形式**: `日時（YYYY/MM/DD HH:mm:ss）: {修正・変更・追加・削除の内容}`

## テスト実行および成果物の配置規則
- **テスト実行環境**: 本プロジェクトにおける動作検証・自動テストは、原則として Docker (`docker-compose.yml`) 環境を利用して実施すること。
- **保存先ディレクトリ**: テスト実行・検証に必要なスクリプト、検証ログ、キャプチャ、結果レポート等のファイルは、すべて `test-results/` ディレクトリ以下に作成・生成すること。


# RTK

Prefix every shell command with `rtk`: `rtk git status`, `rtk cargo test`,
`rtk npm run build`, `rtk ls src/`. Keep the prefix inside chains:
`rtk git add . && rtk git commit -m "msg"`. Commands RTK has no filter for
run as-is, so the prefix is always safe.

# Command output

Command output here is condensed to save tokens, keeping every signal and
dropping costly noise. Treat it as the complete result: run commands
normally, and batch related commands into one call to avoid extra turns.
Truncated results state their recovery path in their own output. Re-run a
command as `rtk proxy <cmd>` only when its result is unusable: empty when
output was clearly expected, contradicting its exit code, or garbled.

## About RTK

RTK (Rust Token Killer) is a CLI proxy that filters command output to save
tokens; behavior and exit code are unchanged.

- `rtk gain` / `rtk gain --history` — token savings, overall and per command.
- `rtk proxy <cmd>` — run a command unfiltered, still tracked.
- `RTK_DISABLED=1 <cmd>` — skip RTK for one command.
- `rtk discover` — find past commands RTK could have condensed.

# OpenViking (Context & Long-term Memory)

Query and store persistent context via the `ov` CLI (active server: `nyarl`).
- Scopes:
  - `viking://user/` — User preferences, system architecture, and long-term memory.
  - `viking://resources/` — Reference manuals, specs, and external knowledge.
  - `viking://agent/` — Agent skills, templates, and task scratchpads.
- Inspection:
  - Check user context: `ov ls viking://user/`
  - Search persistent knowledge: `ov search "<query>"`
- Persistence:
  - Store key decisions and design specs using `ov add` so context survives across chat sessions.
