# SAMURAI Monitor

Obsidianを使用したナレッジベース・モニタリングVaultプロジェクト。

## プロジェクト概要

- **プロジェクト名**: SAMURAI Monitor
- **種別**: Obsidian Vault
- **リポジトリ**: https://github.com/test-cloud-2026/sample-01.git

### インストール済みプラグイン

- **calendar** — カレンダービュー
- **obsidian-icon-folder** — フォルダ・ファイルへのアイコン付与
- **tldraw** — 図形描画ツール
- **typing-assistant** — 入力補助

## Git 運用ルール

### 基本方針

**コードやファイルを変更するたびに、必ずGitHubにプッシュすること。**

### 手順

1. 変更内容をステージング
   ```bash
   git add <変更したファイル>
   ```

2. コミット（変更内容を明確に記述）
   ```bash
   git commit -m "変更内容の説明"
   ```

3. GitHubへプッシュ（変更のたびに必ず実行）
   ```bash
   git push origin main
   ```

### コミットメッセージのルール

- 日本語または英語で記述する
- 変更内容が一目でわかる簡潔な説明にする
- 例: `ノート追加: プロジェクト管理テンプレート`, `プラグイン設定更新: calendar`

### ブランチ運用

- 基本は `main` ブランチで作業する
- 大きな変更を加える場合は `feature/<機能名>` ブランチを切る

### .gitignore

以下のファイル・フォルダはGit管理対象外とする:
- `.obsidian/workspace.json` (ユーザー固有のUI状態)
- `.obsidian/workspace-mobile.json`
- `.DS_Store`

## 注意事項

- Obsidianの設定ファイル（`.obsidian/`配下）はプラグイン設定を含むため管理対象とする
- `workspace.json` はセッションごとに変化するため除外する
