# プロジェクト用語集 (Glossary)

## 概要

このドキュメントは、TaskCLI プロジェクト内で使用される用語の定義を管理します。
コード・ドキュメント・会話で用語を統一するためのリファレンスです。

**更新日**: 2026-05-15

---

## ドメイン用語

### タスク (Task)

**定義**: ユーザーが完了すべき作業の単位。CLIで管理される基本エンティティ。

**説明**: タスクはタイトル・説明・ステータス・優先度・期限・紐付きGitブランチを持つ。
UUID v4 の ID で一意に識別される。`.task/tasks.json` に永続化される。

**関連用語**: [タスクステータス](#タスクステータス)、[タスク優先度](#タスク優先度)、[ブランチ自動作成](#ブランチ自動作成)

**使用例**:
- 「タスクを追加する」: `task add "タイトル"` で新しいタスクを登録する
- 「タスクを開始する」: `task start <id>` でステータスを `in_progress` に変更し、Gitブランチを作成する
- 「タスクを完了する」: `task done <id>` でステータスを `completed` に変更する

**英語表記**: Task

**データモデル**: `src/types/index.ts`

---

### タスクステータス (Task Status)

**定義**: タスクの進行状態を示す4つの値のいずれか。

**取りうる値**:

| ステータス | 表示名 | 意味 | 遷移条件 |
|----------|-------|------|---------|
| `open` | 未着手 | 作成直後の初期状態 | タスク作成時の自動設定 |
| `in_progress` | 作業中 | 現在作業中 | `task start <id>` 実行時 |
| `completed` | 完了 | 作業が完了した | `task done <id>` 実行時 |
| `archived` | アーカイブ | 完了・削除せずに非表示にした | `task archive <id>` 実行時 |

**状態遷移図**:

```mermaid
stateDiagram-v2
    [*] --> open : task add
    open --> in_progress : task start
    in_progress --> completed : task done
    completed --> archived : task archive
    open --> archived : task archive
    archived --> open : task reopen
    open --> [*] : task delete
```

**ビジネスルール**:
- `open` → `completed` への直接遷移は禁止（必ず `in_progress` を経由する）
- `archived` → `open` への復帰は可能（`task reopen`）
- `completed` や `in_progress` のタスクを削除する場合は確認プロンプトを表示する

**英語表記**: Task Status

---

### タスク優先度 (Task Priority)

**定義**: タスクの重要度・緊急度を示す3段階の指標。

**取りうる値**:

| 優先度 | 表示名 | 意味 | CLI表示色 |
|-------|-------|------|---------|
| `high` | 高 | 緊急かつ重要。即座に対応が必要 | 赤 |
| `medium` | 中 | 重要だが緊急ではない（デフォルト） | 黄 |
| `low` | 低 | 重要度・緊急度ともに低い | 青 |

**使用例**:
```bash
task add "本番バグ修正" --priority high
task list --priority high
task list --sort priority
```

**英語表記**: Task Priority

---

### ブランチ自動作成 (Automatic Branch Creation)

**定義**: `task start` 実行時に、タスクIDとタイトルから一意のGitブランチを自動生成・切り替えする機能。

**ブランチ名の生成規則**:
- 形式: `feature/task-<id先頭8文字>-<titleのslug>`
- slug変換: 小文字化 → スペースをハイフンに → 英数字・ハイフン以外を削除 → 50文字に切り詰め
- 例: タイトル「ユーザー認証機能の実装」→ `feature/task-7a5c6ff0-user-authentication`（日本語はslugから除去）

**関連用語**: [タスクステータス](#タスクステータス)

**実装箇所**: `src/services/GitService.ts`

---

### GitHub Issues連携 (GitHub Issues Sync)

**定義**: ローカルの `.task/tasks.json` と GitHub Issues を双方向に同期する機能。

**説明**: `task sync` でローカルとリモートを同期、`task import --github` でGitHub IssuesをTaskCLIにインポートできる。
GitHub Personal Access Token で認証する。

**関連用語**: [GitHub Personal Access Token](#github-personal-access-token)

**使用例**:
```bash
task config --github-token ghp_xxxx
task sync
task import --github
```

---

### コンテキストスイッチ (Context Switch)

**定義**: 開発中にターミナルとGUIツール（ブラウザ・タスク管理アプリ等）を切り替えること。

**説明**: TaskCLIが解決する主要課題。1日に20回以上の切り替えが発生すると集中力が途切れる。
TaskCLIはすべてをターミナルで完結させることで、このコストをゼロにすることを目指す。

**英語表記**: Context Switch

---

## 技術用語

### Commander.js

**定義**: Node.js 向けの CLI フレームワーク。コマンド定義・引数パース・ヘルプ自動生成を提供する。

**本プロジェクトでの用途**: `src/cli/index.ts` でサブコマンド（`add`, `list`, `start` 等）を定義するために使用。

**バージョン**: ^12.0.0

**選定理由**: 学習コストが低く、サブコマンド対応が充実。Node.js CLIの事実上の標準ライブラリ。

**関連ドキュメント**: [architecture.md](./architecture.md)

---

### simple-git

**定義**: Node.js から Git コマンドを呼び出すためのライブラリ。

**本プロジェクトでの用途**: `src/services/GitService.ts` でブランチ作成・切り替え・現在ブランチ取得に使用。

**バージョン**: ^3.0.0

**選定理由**: 引数を配列形式で渡せるため、シェルインジェクションリスクを回避できる。

---

### @octokit/rest

**定義**: GitHub REST API v3 の公式 Node.js SDK。

**本プロジェクトでの用途**: `src/services/GitHubService.ts` で Issues の取得・作成・更新、PR の作成に使用。

**バージョン**: ^20.0.0

**選定理由**: GitHub 公式 SDK で型定義が完備。認証・レート制限処理が組み込み済み。

---

### アトミック書き込み (Atomic Write)

**定義**: ファイルの書き込みが「成功か失敗か」のいずれかになることを保証する手法。中間状態が残らない。

**本プロジェクトでの実装**:
1. 新しいデータを `.task/tasks.json.tmp` に書き込む
2. 書き込み成功後、`tasks.json.tmp` → `tasks.json` に `rename` で置換
3. 書き込み失敗時は `.tmp` ファイルを削除し、元の `tasks.json` を保持する

**採用理由**: プロセスが途中でクラッシュしても `tasks.json` が破損しない。

**実装箇所**: `src/storage/FileStorage.ts`

---

### Vitest

**定義**: Vite ベースの高速なテストフレームワーク。Jest 互換の API を持つ。

**本プロジェクトでの用途**: ユニットテスト・統合テスト・E2E テストのすべてに使用。

**バージョン**: ^1.0.0

**選定理由**: TypeScript をネイティブサポート。Jest より起動が高速。

**設定ファイル**: `vitest.config.ts`

---

## 略語・頭字語

### CLI

**正式名称**: Command Line Interface

**意味**: コマンドラインから文字入力で操作するインターフェース。

**本プロジェクトでの使用**: TaskCLI のメインインターフェース。ユーザーは `task add "タイトル"` のようなコマンドで操作する。

**実装**: `src/cli/` ディレクトリ

---

### CRUD

**正式名称**: Create, Read, Update, Delete

**意味**: データに対する基本的な4操作。

**本プロジェクトでの使用**: `TaskManager` が提供するタスクの基本操作（`create`, `get`, `update`, `delete`）を指す。

---

### PR

**正式名称**: Pull Request

**意味**: GitHub でブランチのマージを依頼する機能。変更内容のレビューを受けるために使う。

**本プロジェクトでの使用**: `task done` の自動処理オプションとして PR を自動作成できる。

---

### PAT

**正式名称**: Personal Access Token

**意味**: GitHub のユーザー認証に使うトークン。パスワードの代わりに使用する。

**本プロジェクトでの使用**: GitHub Issues 連携・PR 作成の認証に使用。`~/.task/config.json` に保存。

**関連用語**: [GitHub Personal Access Token](#github-personal-access-token)

---

### UUID

**正式名称**: Universally Unique Identifier

**意味**: ソフトウェア上でオブジェクトを一意に識別するための128ビットの識別子。

**本プロジェクトでの使用**: タスク ID に UUID v4（ランダム生成）を使用。例: `7a5c6ff0-5f55-474e-baf7-ea13624d73a4`

---

## アーキテクチャ用語

### レイヤードアーキテクチャ (Layered Architecture)

**定義**: システムを役割ごとに複数の層（レイヤー）に分割し、上位層から下位層への一方向の依存関係を持たせる設計パターン。

**本プロジェクトでの適用**:

```
CLIレイヤー (src/cli/)
    ↓ 依存OK
サービスレイヤー (src/services/)
    ↓ 依存OK
データレイヤー (src/storage/)

共有: src/types/, src/errors/ ← 全レイヤーから参照可
```

**依存ルール**:
- ✅ CLI → Service → Storage（下方向のみ）
- ❌ Storage → Service または CLI（上方向は禁止）
- ❌ Service → CLI（上方向は禁止）

**採用理由**: 責務の分離により各層を独立してテスト可能。変更の影響範囲が限定的になる。

**関連ドキュメント**: [architecture.md](./architecture.md)、[repository-structure.md](./repository-structure.md)

---

### GitHub Personal Access Token

**定義**: GitHub API にアクセスするための認証トークン。ユーザーアカウントの権限を持つ。

**本プロジェクトでの使用**: GitHub Issues・PR 連携に必要。`task config --github-token <token>` で設定。

**保存場所**: `~/.task/config.json`（ファイルパーミッション `600` で保護）

**セキュリティ注意事項**:
- ログやエラーメッセージに含めない
- `.task/tasks.json`（プロジェクトリポジトリ）には保存しない
- 必要最小限の権限（`repo` スコープのみ）で発行する

---

## データモデル用語

### TaskStore

**定義**: `.task/tasks.json` のルート構造。バージョン情報とタスク配列を持つ。

**主要フィールド**:
- `version`: スキーマバージョン（例: `"1.0"`）。将来のマイグレーションに使用
- `tasks`: `Task` オブジェクトの配列

**関連エンティティ**: [Task](#タスク-task)

---

### Config

**定義**: `~/.task/config.json` に保存されるグローバル設定。GitHub 認証情報を含む。

**主要フィールド**:
- `githubToken`: GitHub Personal Access Token
- `githubOwner`: デフォルトの GitHub オーナー名（組織名またはユーザー名）
- `githubRepo`: デフォルトのリポジトリ名

**制約**: ファイルパーミッション `600`（オーナーのみ読み書き可能）

---

## エラー・例外

### TaskNotFoundError

**クラス名**: `TaskNotFoundError`

**発生条件**: 指定した ID のタスクが `.task/tasks.json` に存在しない場合。

**エラーメッセージ**: `タスクが見つかりません (ID: <id>)`

**対処方法**:
- ユーザー: `task list` で正しい ID を確認してから再実行する
- 開発者: `TaskManager.get()` の呼び出し前に ID の存在確認が必要か検討する

**実装箇所**: `src/errors/index.ts`

---

### ValidationError

**クラス名**: `ValidationError`

**発生条件**: ユーザー入力がバリデーションルールに違反した場合（タイトルが空、期限の形式が不正など）。

**エラーメッセージ例**: `タイトルは1〜200文字で入力してください`

**対処方法**:
- ユーザー: エラーメッセージに従って入力を修正する
- 開発者: `src/cli/` のバリデーションロジックを確認する

**実装箇所**: `src/errors/index.ts`

---

### InvalidStatusTransitionError

**クラス名**: `InvalidStatusTransitionError`

**発生条件**: 許可されていないステータス遷移を試みた場合（例: `completed` のタスクに `task start` を実行）。

**エラーメッセージ例**: `完了済みのタスクは開始できません (現在のステータス: completed)`

**対処方法**:
- ユーザー: `task show <id>` で現在のステータスを確認し、適切な操作を行う
- 開発者: [タスクステータス](#タスクステータス) の遷移図を参照する

**実装箇所**: `src/errors/index.ts`

---

### StorageReadError / StorageWriteError

**クラス名**: `StorageReadError`, `StorageWriteError`

**発生条件**:
- `StorageReadError`: `tasks.json` の読み込みに失敗した場合（ファイル破損、パーミッションエラー等）
- `StorageWriteError`: `tasks.json` への書き込みに失敗した場合（ディスクフル等）

**対処方法**:
- `StorageReadError`: バックアップ（`tasks.json.bak`）からの自動復元を試みる
- `StorageWriteError`: 処理を中断し、元のデータを保持する（[アトミック書き込み](#アトミック書き込み-atomic-write)による保護）

**実装箇所**: `src/storage/FileStorage.ts`

---

## 索引

### あ行
- [アトミック書き込み](#アトミック書き込み-atomic-write) — アーキテクチャ用語

### か行
- [コンテキストスイッチ](#コンテキストスイッチ-context-switch) — ドメイン用語
- [コンフィグ](#config) — データモデル用語

### た行
- [タスク](#タスク-task) — ドメイン用語
- [タスクステータス](#タスクステータス-task-status) — ドメイン用語
- [タスク優先度](#タスク優先度-task-priority) — ドメイン用語
- [タスクストア](#taskstore) — データモデル用語

### な行
- [ブランチ自動作成](#ブランチ自動作成-automatic-branch-creation) — ドメイン用語

### は行
- [レイヤードアーキテクチャ](#レイヤードアーキテクチャ-layered-architecture) — アーキテクチャ用語

### A-Z
- [CLI](#cli) — 略語
- [CRUD](#crud) — 略語
- [GitHub Issues連携](#github-issues連携-github-issues-sync) — ドメイン用語
- [GitHub Personal Access Token](#github-personal-access-token) — アーキテクチャ用語
- [InvalidStatusTransitionError](#invalidstatustransitionerror) — エラー用語
- [PAT](#pat) — 略語
- [PR](#pr) — 略語
- [StorageReadError / StorageWriteError](#storagereaderr--storagewriteerror) — エラー用語
- [TaskNotFoundError](#tasknotfounderror) — エラー用語
- [UUID](#uuid) — 略語
- [ValidationError](#validationerror) — エラー用語
- [@octokit/rest](#octokitrest) — 技術用語
- [Commander.js](#commanderjs) — 技術用語
- [simple-git](#simple-git) — 技術用語
- [Vitest](#vitest) — 技術用語
