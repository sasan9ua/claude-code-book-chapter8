# リポジトリ構造定義書 (Repository Structure Document)

## プロジェクト構造

```
task-cli/
├── src/                        # ソースコード
│   ├── cli/                    # CLIレイヤー（コマンド定義・表示整形）
│   │   ├── commands/           # サブコマンド実装
│   │   │   ├── add.ts
│   │   │   ├── list.ts
│   │   │   ├── show.ts
│   │   │   ├── start.ts
│   │   │   ├── done.ts
│   │   │   ├── delete.ts
│   │   │   ├── archive.ts
│   │   │   ├── search.ts
│   │   │   ├── sync.ts
│   │   │   └── config.ts
│   │   ├── Formatter.ts        # テーブル表示・カラー出力
│   │   └── index.ts            # Commander.jsエントリーポイント
│   ├── services/               # サービスレイヤー（ビジネスロジック）
│   │   ├── TaskManager.ts      # タスクCRUD・ステータス管理
│   │   ├── GitService.ts       # Gitブランチ操作
│   │   └── GitHubService.ts    # GitHub Issues・PR連携
│   ├── storage/                # データレイヤー（永続化）
│   │   └── FileStorage.ts      # アトミック書き込み・バックアップ
│   ├── types/                  # 共通型定義
│   │   └── index.ts            # Task, Config, TaskStore 等の型
│   ├── errors/                 # カスタムエラークラス
│   │   └── index.ts            # TaskNotFoundError 等
│   └── index.ts                # CLIエントリーポイント（bin）
├── tests/                      # テストコード
│   ├── unit/                   # ユニットテスト
│   │   ├── services/
│   │   │   ├── TaskManager.test.ts
│   │   │   └── GitService.test.ts
│   │   ├── storage/
│   │   │   └── FileStorage.test.ts
│   │   └── cli/
│   │       └── Formatter.test.ts
│   ├── integration/            # 統合テスト
│   │   ├── task-crud.test.ts
│   │   └── task-git-flow.test.ts
│   └── e2e/                    # E2Eテスト
│       └── user-workflow.test.ts
├── docs/                       # プロジェクトドキュメント
│   ├── ideas/                  # アイデア・壁打ちメモ
│   ├── product-requirements.md
│   ├── functional-design.md
│   ├── architecture.md
│   ├── repository-structure.md
│   ├── development-guidelines.md
│   └── glossary.md
├── .steering/                  # 作業単位のドキュメント（スペック駆動開発）
├── .claude/                    # Claude Code設定
├── .task/                      # タスクデータ（実行時に自動生成）
│   └── tasks.json
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── .gitignore
└── README.md
```

---

## ディレクトリ詳細

### src/cli/ （CLIレイヤー）

**役割**: ユーザー入力の受付・バリデーション、サービス呼び出し結果の表示整形

**配置ファイル**:
- `commands/*.ts`: 各サブコマンドの実装（`program.command()` の登録と引数ハンドラ）
- `Formatter.ts`: テーブル表示・カラーコーディング・期限強調表示
- `index.ts`: Commander.jsプログラム定義・全コマンドの登録・起動

**命名規則**:
- コマンドファイル: CLIコマンド名と一致させる（`add.ts`, `list.ts`）
- クラスファイル: PascalCase（`Formatter.ts`）

**依存関係**:
- 依存可能: `src/services/`, `src/types/`, `src/errors/`
- 依存禁止: `src/storage/`（データレイヤーへの直接アクセス禁止）

---

### src/services/ （サービスレイヤー）

**役割**: タスク管理・Git操作・GitHub API連携のビジネスロジック

**配置ファイル**:
- `TaskManager.ts`: タスクCRUD、ステータス遷移バリデーション、絞り込み・検索
- `GitService.ts`: Gitリポジトリ確認、ブランチ名生成・作成・切り替え
- `GitHubService.ts`: Issues取得・作成・同期、PR作成

**命名規則**:
- PascalCase + `Service` / `Manager` サフィックス

**依存関係**:
- 依存可能: `src/storage/`, `src/types/`, `src/errors/`
- 依存禁止: `src/cli/`（上位レイヤーへの依存禁止）

---

### src/storage/ （データレイヤー）

**役割**: JSONファイルへのアトミックな読み書き、バックアップ管理、設定ファイル管理

**配置ファイル**:
- `FileStorage.ts`: `tasks.json` の読み書き（一時ファイル→rename）、`~/.task/config.json` の読み書き

**命名規則**:
- PascalCase + `Storage` サフィックス

**依存関係**:
- 依存可能: `src/types/`, `src/errors/`
- 依存禁止: `src/cli/`, `src/services/`

---

### src/types/ （共通型定義）

**役割**: 全レイヤーで共有するTypeScript型・インターフェース定義

**配置ファイル**:
- `index.ts`: `Task`, `TaskStatus`, `TaskPriority`, `TaskStore`, `Config`, `CreateTaskInput`, `TaskFilter` 等

**命名規則**:
- 型名: PascalCase（`Task`, `TaskStatus`）
- 型エイリアス: PascalCase（`TaskPriority = 'high' | 'medium' | 'low'`）

**依存関係**:
- 依存可能: なし（他のレイヤーから依存される側）
- 依存禁止: `src/cli/`, `src/services/`, `src/storage/`

---

### src/errors/ （カスタムエラークラス）

**役割**: アプリケーション固有のエラークラスを集約

**配置ファイル**:
- `index.ts`: `TaskNotFoundError`, `ValidationError`, `InvalidStatusTransitionError`, `NotGitRepositoryError`, `StorageReadError`, `StorageWriteError`, `GitHubAuthError`, `GitHubAPIError`

**命名規則**:
- PascalCase + `Error` サフィックス

**依存関係**:
- 依存可能: なし
- 依存禁止: 全ての他モジュール

---

### tests/ （テストコード）

#### tests/unit/

**役割**: 単一クラス・関数のユニットテスト。外部依存（ファイルシステム・Git・GitHub API）はモック化

**構造**: `src/` と同じディレクトリ階層でミラーリング

**命名規則**: `[テスト対象ファイル名].test.ts`（例: `TaskManager.test.ts`）

#### tests/integration/

**役割**: 複数コンポーネントを組み合わせた統合テスト。ファイルシステムへの実際の読み書きを含む

**命名規則**: `[機能フロー名].test.ts`（例: `task-crud.test.ts`, `task-git-flow.test.ts`）

#### tests/e2e/

**役割**: CLIコマンドを `child_process` で実際に実行し、標準出力とデータファイルを検証

**命名規則**: `[ユーザーシナリオ名].test.ts`（例: `user-workflow.test.ts`）

---

## ファイル配置規則

### ソースファイル

| ファイル種別 | 配置先 | 命名規則 | 例 |
|------------|--------|---------|-----|
| CLIコマンド | `src/cli/commands/` | コマンド名.ts（kebab-case） | `add.ts`, `list.ts` |
| 表示整形クラス | `src/cli/` | PascalCase.ts | `Formatter.ts` |
| サービスクラス | `src/services/` | PascalCase + Manager/Service.ts | `TaskManager.ts` |
| ストレージクラス | `src/storage/` | PascalCase + Storage.ts | `FileStorage.ts` |
| 型定義 | `src/types/` | index.ts に集約 | `src/types/index.ts` |
| エラークラス | `src/errors/` | index.ts に集約 | `src/errors/index.ts` |

### テストファイル

| テスト種別 | 配置先 | 命名規則 | 例 |
|-----------|--------|---------|-----|
| ユニットテスト | `tests/unit/<src対応パス>/` | [対象].test.ts | `TaskManager.test.ts` |
| 統合テスト | `tests/integration/` | [フロー].test.ts | `task-crud.test.ts` |
| E2Eテスト | `tests/e2e/` | [シナリオ].test.ts | `user-workflow.test.ts` |

### 設定ファイル

| ファイル種別 | 配置先 | 命名規則 |
|------------|--------|---------|
| TypeScript設定 | プロジェクトルート | `tsconfig.json` |
| Vitest設定 | プロジェクトルート | `vitest.config.ts` |
| npmパッケージ | プロジェクトルート | `package.json` |

---

## 命名規則

### ディレクトリ名
- レイヤーディレクトリ: 複数形・kebab-case（`services/`, `commands/`, `storage/`）
- 機能ディレクトリ（将来的にサブ分割する場合）: 単数形・kebab-case（`task-management/`）

### ファイル名
- クラスファイル: PascalCase（`TaskManager.ts`, `FileStorage.ts`）
- コマンドファイル: CLIのサブコマンド名に合わせてkebab-case（`add.ts`, `list.ts`）
- 設定ファイル: ツールの慣例に従う（`tsconfig.json`, `vitest.config.ts`）

### テストファイル名
- パターン: `[テスト対象].test.ts`
- Vitestのデフォルト設定（`**/*.test.ts`）と一致させる

---

## 依存関係のルール

### レイヤー間の依存

```
src/cli/ （CLIレイヤー）
    ↓ OK
src/services/ （サービスレイヤー）
    ↓ OK
src/storage/ （データレイヤー）

共有モジュール（全レイヤーから参照可）:
src/types/    ← 全レイヤーが参照可
src/errors/   ← 全レイヤーが参照可
```

**禁止される依存**:
- `src/storage/` → `src/services/` または `src/cli/` （❌）
- `src/services/` → `src/cli/` （❌）
- レイヤーをまたぐ循環依存（❌）

---

## スケーリング戦略

### 機能追加時の配置方針

| 規模 | 方針 | 例 |
|------|------|-----|
| 小規模（新コマンド） | 既存ディレクトリに追加 | `src/cli/commands/reopen.ts` |
| 中規模（新サービス） | `src/services/` に新ファイル追加 | `src/services/ArchiveService.ts` |
| 大規模（チーム機能等） | `src/services/` 内にサブディレクトリ | `src/services/team/TeamService.ts` |

### ファイルサイズの目安

- 1ファイル300行以下を推奨
- 300〜500行: リファクタリングを検討
- 500行以上: 責務ごとに分割（例: `TaskManager.ts` → `TaskManager.ts` + `TaskValidator.ts`）

---

## 特殊ディレクトリ

### .task/ （タスクデータ / 実行時自動生成）

```
.task/
├── tasks.json       # タスクデータ（Gitで管理・共有可能）
├── tasks.json.bak   # 自動バックアップ（.gitignoreに追加推奨）
└── tasks.json.tmp   # アトミック書き込み用一時ファイル（常時削除）
```

### .steering/ （スペック駆動開発の作業ドキュメント）

```
.steering/
└── YYYYMMDD-task-name/
    ├── requirements.md
    ├── design.md
    └── tasklist.md
```

### .claude/ （Claude Code設定）

```
.claude/
├── commands/    # スラッシュコマンド定義
└── skills/      # タスクモード別スキル定義
```

---

## 除外設定

### .gitignore

```
node_modules/
dist/
.task/tasks.json.bak
.task/tasks.json.tmp
coverage/
*.log
.DS_Store
```

> `tasks.json` 本体はチーム共有のためGitに含める（除外しない）

### .npmignore（パッケージ公開時）

```
tests/
docs/
.steering/
.claude/
coverage/
*.log
```
