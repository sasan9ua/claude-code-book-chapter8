# 機能設計書 (Functional Design Document)

## システム構成図

```mermaid
graph TB
    User[ユーザー]

    subgraph CLIレイヤー
        CLI[CLI / Commander.js]
        Formatter[Formatter<br/>テーブル表示・カラー出力]
    end

    subgraph サービスレイヤー
        TaskManager[TaskManager<br/>タスクCRUD・ステータス管理]
        GitService[GitService<br/>ブランチ自動作成・切り替え]
        GitHubService[GitHubService<br/>Issues連携・PR作成]
    end

    subgraph データレイヤー
        FileStorage[FileStorage<br/>アトミック書き込み・バックアップ]
        JSON[(\.task/tasks.json)]
        Config[(~/.task/config.json)]
    end

    User --> CLI
    CLI --> Formatter
    CLI --> TaskManager
    CLI --> GitService
    CLI --> GitHubService
    TaskManager --> FileStorage
    GitService --> TaskManager
    GitHubService --> TaskManager
    FileStorage --> JSON
    FileStorage --> Config
```

---

## 技術スタック

| 分類 | 技術 | 選定理由 |
|------|------|----------|
| 言語 | TypeScript 5.x | 型安全性によるバグ防止、Node.js v18以上で動作 |
| CLIフレームワーク | Commander.js | 学習コストが低く、サブコマンド対応が充実 |
| Git連携 | simple-git | Node.jsからGit操作を安全に呼び出せる |
| GitHub API | @octokit/rest | 公式SDKで型定義が完備 |
| テーブル表示 | cli-table3 | ターミナル幅対応のテーブル描画 |
| カラー出力 | chalk | 広く使われているターミナルカラーライブラリ |
| UUID生成 | uuid | タスクIDのUUID v4生成 |
| テスト | Vitest | TypeScript対応、高速な実行 |

---

## データモデル定義

### エンティティ: Task

```typescript
interface Task {
  id: string;                    // UUID v4
  title: string;                 // 1-200文字
  description?: string;          // オプション、Markdown形式
  status: TaskStatus;            // タスクの現在のステータス
  priority: TaskPriority;        // ユーザー設定の優先度
  dueDate?: string;              // ISO 8601形式 (YYYY-MM-DD)
  branch?: string;               // 紐付くGitブランチ名
  githubIssueNumber?: number;    // GitHub Issue番号（連携時）
  createdAt: string;             // ISO 8601形式
  updatedAt: string;             // ISO 8601形式
}

type TaskStatus = 'open' | 'in_progress' | 'completed' | 'archived';
type TaskPriority = 'high' | 'medium' | 'low';
```

**制約**:
- `id`: UUID v4形式。作成後に変更不可
- `title`: 1文字以上200文字以下。空白のみ不可
- `status`: `open` → `in_progress` → `completed` → `archived` の順に遷移。`archived`からの復帰は `open` のみ
- `branch`: `task start` 実行時に自動設定。`feature/task-<id前8桁>-<titleのslug>` 形式

---

### エンティティ: TaskStore（tasks.jsonのルート構造）

```typescript
interface TaskStore {
  version: string;      // スキーマバージョン (例: "1.0")
  tasks: Task[];
}
```

---

### エンティティ: Config（~/.task/config.json）

```typescript
interface Config {
  githubToken?: string;   // GitHub Personal Access Token
  githubOwner?: string;   // デフォルトのGitHubオーナー名
  githubRepo?: string;    // デフォルトのリポジトリ名
}
```

**制約**:
- ファイルパーミッション: `600`（owner read/write のみ）
- `githubToken` はメモリ上でのみ扱い、ログや表示に含めない

---

### ER図

```mermaid
erDiagram
    TASK_STORE ||--o{ TASK : contains
    TASK {
        string id PK
        string title
        string status
        string priority
        string dueDate
        string branch
        int githubIssueNumber
        string createdAt
        string updatedAt
    }
    CONFIG {
        string githubToken
        string githubOwner
        string githubRepo
    }
```

---

## コンポーネント設計

### CLIレイヤー: CLI（src/cli/index.ts）

**責務**:
- Commander.jsを使ったコマンド定義・引数パース
- 入力バリデーション（タイトル文字数、ID形式など）
- サービスレイヤーの呼び出しと結果の画面表示への橋渡し

**インターフェース**:
```typescript
class CLI {
  register(): void;                          // 全サブコマンドを登録してプログラムを起動
  private validateTitle(title: string): void; // タイトルのバリデーション（1-200文字）
  private resolveTaskId(id: string): string; // 短縮IDからフルUUIDへの解決
}
```

---

### CLIレイヤー: Formatter（src/cli/formatter.ts）

**責務**:
- タスク一覧のテーブル表示（cli-table3使用）
- ステータス・優先度のカラーコーディング（chalk使用）
- 期限切れ・期限間近の強調表示

**インターフェース**:
```typescript
class Formatter {
  taskList(tasks: Task[]): string;     // タスク一覧をテーブル形式で返す
  taskDetail(task: Task): string;      // タスク詳細を整形して返す
  success(message: string): string;    // 成功メッセージ（緑）
  error(message: string): string;      // エラーメッセージ（赤）
  warning(message: string): string;    // 警告メッセージ（黄）
}
```

---

### サービスレイヤー: TaskManager（src/services/TaskManager.ts）

**責務**:
- タスクのCRUD操作（作成・取得・更新・削除）
- ステータス遷移のバリデーションと実行
- タスクの絞り込み・検索ロジック

**インターフェース**:
```typescript
class TaskManager {
  create(data: CreateTaskInput): Task;
  list(filter?: TaskFilter): Task[];
  get(id: string): Task;                       // 見つからない場合はTaskNotFoundErrorをthrow
  update(id: string, data: UpdateTaskInput): Task;
  delete(id: string): void;
  start(id: string): Task;                     // ステータスをin_progressに変更
  complete(id: string): Task;                  // ステータスをcompletedに変更
  archive(id: string): Task;                   // ステータスをarchivedに変更
  search(keyword: string): Task[];             // タイトル・説明文のキーワード検索
}

interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: TaskPriority;  // デフォルト: 'medium'
  dueDate?: string;
}

interface TaskFilter {
  status?: TaskStatus;
  priority?: TaskPriority;
  sortBy?: 'createdAt' | 'priority' | 'dueDate';
  sortOrder?: 'asc' | 'desc';
}
```

**依存関係**: FileStorage

---

### サービスレイヤー: GitService（src/services/GitService.ts）

**責務**:
- Gitリポジトリの存在確認
- タスクIDとタイトルからブランチ名を生成・作成・切り替え
- 現在のブランチ名取得

**インターフェース**:
```typescript
class GitService {
  isGitRepository(): Promise<boolean>;
  createAndCheckout(task: Task): Promise<string>;  // ブランチ名を返す
  getCurrentBranch(): Promise<string>;
  generateBranchName(task: Task): string;           // 'feature/task-<id8>-<slug>'
}
```

**ブランチ名生成ルール**:
- 形式: `feature/task-<idの先頭8文字>-<titleのslug>`
- slug変換: 小文字化→スペースをハイフンに→英数字・ハイフン以外を削除→50文字に切り詰め
- 例: `task start 1` → `feature/task-7a5c6ff0-user-authentication`

**依存関係**: simple-git

---

### サービスレイヤー: GitHubService（src/services/GitHubService.ts）

**責務**:
- GitHub Issues の取得・作成・ステータス更新
- Pull Request の作成
- ローカルタスクとGitHub Issuesの双方向同期

**インターフェース**:
```typescript
class GitHubService {
  syncIssues(tasks: Task[]): Promise<SyncResult>;
  importIssues(): Promise<Task[]>;
  createPullRequest(task: Task, baseBranch?: string): Promise<string>;  // PR URLを返す
  closeIssue(issueNumber: number): Promise<void>;
}

interface SyncResult {
  created: number;   // 新規作成されたタスク数
  updated: number;   // 更新されたタスク数
  skipped: number;   // スキップされたタスク数
}
```

**依存関係**: @octokit/rest, FileStorage（Config読み込み）

---

### データレイヤー: FileStorage（src/storage/FileStorage.ts）

**責務**:
- `.task/tasks.json` へのアトミックな読み書き
- `~/.task/config.json` の読み書き（パーミッション管理）
- データ破損時のバックアップからの復元

**インターフェース**:
```typescript
class FileStorage {
  loadTasks(): TaskStore;
  saveTasks(store: TaskStore): void;   // アトミック書き込み（一時ファイル経由rename）
  loadConfig(): Config;
  saveConfig(config: Config): void;    // パーミッション600で保存
  backup(): void;                      // .task/tasks.json.bak に自動バックアップ
}
```

**アトミック書き込みの実装方針**:
1. `.task/tasks.json.tmp` に新しいデータを書き込む
2. 書き込み成功後、`tasks.json.tmp` → `tasks.json` にrename
3. 書き込み失敗時は `.tmp` ファイルを削除し、元のデータを保持

---

## ユースケース図

### UC-01: タスクの追加

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant TaskManager
    participant FileStorage

    User->>CLI: task add "ユーザー認証の実装" --priority high
    CLI->>CLI: タイトルのバリデーション(1-200文字)
    CLI->>TaskManager: create({title, priority})
    TaskManager->>TaskManager: UUID v4生成、createdAt/updatedAt設定
    TaskManager->>FileStorage: saveTasks(store)
    FileStorage->>FileStorage: tasks.json.tmpに書き込み
    FileStorage->>FileStorage: rename tmp→tasks.json
    FileStorage-->>TaskManager: 成功
    TaskManager-->>CLI: 作成されたTask
    CLI-->>User: "タスクを作成しました (ID: 7a5c6ff0)"
```

---

### UC-02: タスク開始（Gitブランチ自動作成）

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant TaskManager
    participant GitService
    participant FileStorage

    User->>CLI: task start 7a5c6ff0
    CLI->>GitService: isGitRepository()
    GitService-->>CLI: true
    CLI->>TaskManager: get("7a5c6ff0")
    TaskManager-->>CLI: Task
    CLI->>GitService: generateBranchName(task)
    GitService-->>CLI: "feature/task-7a5c6ff0-user-authentication"
    CLI->>GitService: createAndCheckout(task)
    GitService-->>CLI: ブランチ名
    CLI->>TaskManager: start("7a5c6ff0")
    TaskManager->>TaskManager: status = 'in_progress', branch = ブランチ名
    TaskManager->>FileStorage: saveTasks(store)
    FileStorage-->>TaskManager: 成功
    TaskManager-->>CLI: 更新されたTask
    CLI-->>User: "ブランチを作成し、タスクを開始しました\n→ feature/task-7a5c6ff0-user-authentication"
```

---

### UC-03: タスク完了（自動処理あり）

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant TaskManager
    participant GitService
    participant GitHubService
    participant FileStorage

    User->>CLI: task done 7a5c6ff0
    CLI->>TaskManager: get("7a5c6ff0")
    TaskManager-->>CLI: Task (status: in_progress)
    CLI->>User: "PRを作成しますか？ [y/N]"
    User-->>CLI: y
    CLI->>GitHubService: createPullRequest(task)
    GitHubService-->>CLI: PR URL
    CLI->>TaskManager: complete("7a5c6ff0")
    TaskManager->>FileStorage: saveTasks(store)
    FileStorage-->>TaskManager: 成功
    TaskManager-->>CLI: 更新されたTask
    CLI-->>User: "タスクを完了しました\nPR: https://github.com/owner/repo/pull/42"
```

---

## タスクステータス遷移図

```mermaid
stateDiagram-v2
    [*] --> open : task add
    open --> in_progress : task start
    in_progress --> completed : task done
    completed --> archived : task archive
    open --> archived : task archive
    archived --> open : task reopen
    open --> [*] : task delete
    in_progress --> [*] : task delete (確認あり)
```

---

## UI設計

### タスク一覧表示（`task list`）

```
┌──────────┬──────────────────────────────┬─────────────┬────────┬────────────────┬──────────────────────────────────────┐
│ ID       │ タイトル                       │ ステータス    │ 優先度  │ 期限            │ ブランチ                                │
├──────────┼──────────────────────────────┼─────────────┼────────┼────────────────┼──────────────────────────────────────┤
│ 7a5c6ff0 │ ユーザー認証機能の実装           │ 作業中       │ 高     │ 2025-03-01     │ feature/task-7a5c6ff0-user-auth      │
│          │                              │             │        │ (あと5日)        │                                      │
├──────────┼──────────────────────────────┼─────────────┼────────┼────────────────┼──────────────────────────────────────┤
│ b3d9e12a │ データエクスポート機能            │ 未着手       │ 中     │ -              │ -                                    │
├──────────┼──────────────────────────────┼─────────────┼────────┼────────────────┼──────────────────────────────────────┤
│ f1c2a345 │ 初期セットアップ                 │ 完了         │ 低     │ -              │ feature/task-f1c2a345-initial-setup  │
└──────────┴──────────────────────────────┴─────────────┴────────┴────────────────┴──────────────────────────────────────┘
```

### カラーコーディング

**ステータスの色分け**:
- `作業中 (in_progress)`: 黄色
- `未着手 (open)`: 白（デフォルト）
- `完了 (completed)`: 緑
- `アーカイブ (archived)`: グレー

**優先度の色分け**:
- `高 (high)`: 赤
- `中 (medium)`: 黄
- `低 (low)`: 青

**期限の強調表示**:
- 期限切れ: 赤太字
- 期限1〜3日前: 黄色

---

## ファイル構造

**プロジェクトローカル（`.task/`）**:
```
.task/
├── tasks.json      # タスクデータ（プロジェクト単位、Gitで共有可能）
├── tasks.json.bak  # 自動バックアップ（前回のtasks.json）
└── tasks.json.tmp  # アトミック書き込み用一時ファイル（常時削除）
```

**ユーザーグローバル（`~/.task/`）**:
```
~/.task/
└── config.json     # 認証情報・グローバル設定（パーミッション600）
```

**tasks.json フォーマット**:
```json
{
  "version": "1.0",
  "tasks": [
    {
      "id": "7a5c6ff0-5f55-474e-baf7-ea13624d73a4",
      "title": "ユーザー認証機能の実装",
      "description": "",
      "status": "in_progress",
      "priority": "high",
      "dueDate": "2025-03-01",
      "branch": "feature/task-7a5c6ff0-user-authentication",
      "githubIssueNumber": null,
      "createdAt": "2025-01-15T10:00:00.000Z",
      "updatedAt": "2025-01-15T10:30:00.000Z"
    }
  ]
}
```

**config.json フォーマット**:
```json
{
  "githubToken": "ghp_xxxx",
  "githubOwner": "my-org",
  "githubRepo": "my-project"
}
```

---

## パフォーマンス最適化

- **遅延読み込み**: `FileStorage.loadTasks()` はコマンド実行時のみ呼び出し、起動時の不要な読み込みを避ける
- **インメモリキャッシュなし**: タスク数が最大10,000件でもJSONパースは数十ms以内のため不要
- **GitHub API呼び出しの最小化**: `task sync` 時のみAPIを呼び出し、通常のCRUD操作はローカルのみ

---

## セキュリティ考慮事項

- **コマンドインジェクション防止**: `simple-git` の引数はすべて配列形式で渡し、シェル経由での実行を避ける
- **トークン保護**: `config.json` のファイルパーミッションを `600` に設定し、ログ・エラーメッセージにトークン値を含めない
- **パス traversal防止**: タスクIDは UUID v4 形式のみ受け付け、ファイルパス操作に直接使用しない

---

## エラーハンドリング

### エラーの分類

| エラー種別 | クラス名 | 処理 | ユーザーへの表示例 |
|-----------|---------|------|-----------------|
| タスクが見つからない | `TaskNotFoundError` | 処理を中断 | `エラー: タスクが見つかりません (ID: 7a5c6ff0)` |
| 入力バリデーション失敗 | `ValidationError` | 処理を中断 | `エラー: タイトルは1〜200文字で入力してください` |
| ステータス遷移が不正 | `InvalidStatusTransitionError` | 処理を中断 | `エラー: 完了済みのタスクは開始できません` |
| Gitリポジトリが存在しない | `NotGitRepositoryError` | Git機能をスキップして継続 | `警告: Gitリポジトリが見つかりません。ブランチ操作をスキップします` |
| ファイル読み込み失敗 | `StorageReadError` | バックアップから復元を試みる | `警告: データファイルが破損しています。バックアップから復元します` |
| ファイル書き込み失敗 | `StorageWriteError` | 処理を中断、元データを保持 | `エラー: データの保存に失敗しました。変更は保存されていません` |
| GitHub API 認証エラー | `GitHubAuthError` | 処理を中断 | `エラー: GitHub認証に失敗しました。task config --github-token で設定してください` |
| GitHub API エラー | `GitHubAPIError` | 処理を中断、ローカルデータを変更しない | `エラー: GitHub APIエラー (429 Too Many Requests)。しばらくしてから再試行してください` |

---

## テスト戦略

### ユニットテスト

- `TaskManager`: 各メソッドのCRUD操作、ステータス遷移のバリデーション、絞り込み・検索ロジック
- `GitService`: ブランチ名生成ロジック（`generateBranchName`）、特殊文字・長いタイトルの処理
- `FileStorage`: アトミック書き込み、バックアップ作成、破損ファイルの復元
- `Formatter`: ステータス・優先度ごとのカラー出力、期限切れの強調表示

### 統合テスト

- `task add` → `task start` → `task done` のフルフロー（Gitなし環境）
- `task start` でのGitブランチ自動作成・切り替え（`simple-git` を使ったテスト環境）
- `task sync` でのGitHub Issues双方向同期（API モック使用）

### E2Eテスト

- 実際のCLIコマンドを実行し、標準出力と `.task/tasks.json` の内容を検証
- Gitリポジトリのない環境での動作確認（Git機能のグレースフルデグレード）
