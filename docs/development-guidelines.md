# 開発ガイドライン (Development Guidelines)

## コーディング規約

### 命名規則

#### 変数・関数

```typescript
// ✅ 良い例
const taskList = taskManager.list();
function generateBranchName(task: Task): string { }
const isGitRepository = await gitService.isGitRepository();

// ❌ 悪い例
const data = manager.get();
function gen(t: any): string { }
```

**原則**:
- 変数: camelCase、名詞または名詞句
- 関数: camelCase、動詞で始める（`create`, `get`, `update`, `delete`, `generate`）
- Boolean: `is`, `has`, `should`, `can` で始める
- 定数: `UPPER_SNAKE_CASE`

#### クラス・インターフェース

```typescript
// クラス: PascalCase、役割を表す名詞
class TaskManager { }
class GitService { }
class FileStorage { }

// インターフェース: PascalCase（I接頭辞なし）
interface Task { }
interface TaskFilter { }
interface CreateTaskInput { }

// 型エイリアス: PascalCase
type TaskStatus = 'open' | 'in_progress' | 'completed' | 'archived';
type TaskPriority = 'high' | 'medium' | 'low';
```

#### エラークラス

```typescript
// PascalCase + Error サフィックス
class TaskNotFoundError extends Error { }
class ValidationError extends Error { }
class InvalidStatusTransitionError extends Error { }
```

---

### コードフォーマット

- **インデント**: 2スペース
- **行の長さ**: 最大100文字
- **セミコロン**: あり
- **クォート**: シングルクォート（`'`）
- **末尾カンマ**: あり（multiline）

Prettier で自動整形します。手動での調整は不要です。

---

### 型定義の規約

```typescript
// ✅ 関数引数と戻り値に明示的な型注釈を付ける
function listTasks(filter?: TaskFilter): Task[] { }

// ✅ オプション引数はオブジェクトでまとめる
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: TaskPriority;
  dueDate?: string;
}
function createTask(input: CreateTaskInput): Task { }

// ❌ any を使わない（やむを得ない場合は unknown で受けてナローイング）
function save(data: any): void { }  // NG
function save(data: unknown): void { }  // OK
```

---

### コメント規約

コメントは「なぜそうするか」を書きます。コードを見れば分かることは書きません。

```typescript
// ✅ 良い例: 非自明な理由を説明
// GitHub APIのレート制限（5000req/h）を超えないよう、同期は手動実行のみ
async function syncIssues(): Promise<SyncResult> { }

// ✅ 複雑なロジックにだけ書く
// feature/task-<id8>-<slug> 形式。slug は英数字とハイフンのみ・50文字以内
function generateBranchName(task: Task): string { }

// ❌ 悪い例: コードの内容をそのまま書くだけ
// タスクを保存する
function saveTask(task: Task): void { }
```

公開APIには TSDoc コメントを書きます:

```typescript
/**
 * タスクを開始状態にし、Gitブランチを自動作成する
 *
 * @param id - タスクID（UUID v4またはプレフィックス8文字）
 * @returns 更新されたタスク（branchフィールドにブランチ名が設定される）
 * @throws {TaskNotFoundError} タスクが存在しない場合
 * @throws {InvalidStatusTransitionError} open 以外のタスクに実行した場合
 */
async start(id: string): Promise<Task> { }
```

---

### エラーハンドリング

**カスタムエラークラスの定義**（`src/errors/index.ts`）:

```typescript
export class TaskNotFoundError extends Error {
  constructor(public id: string) {
    super(`タスクが見つかりません (ID: ${id})`);
    this.name = 'TaskNotFoundError';
  }
}

export class ValidationError extends Error {
  constructor(
    message: string,
    public field: string,
    public value: unknown
  ) {
    super(message);
    this.name = 'ValidationError';
  }
}
```

**CLIレイヤーでの集約ハンドリング**:

```typescript
// src/cli/index.ts で一元的にキャッチ
try {
  await command.execute();
} catch (error) {
  if (error instanceof TaskNotFoundError) {
    console.error(formatter.error(error.message));
    process.exit(1);
  } else if (error instanceof ValidationError) {
    console.error(formatter.error(`${error.field}: ${error.message}`));
    process.exit(1);
  } else {
    // 予期しないエラーはスタックトレースを表示（デバッグモードのみ）
    console.error(formatter.error('予期しないエラーが発生しました'));
    if (process.env.DEBUG) console.error(error);
    process.exit(1);
  }
}
```

**原則**:
- サービスレイヤーはカスタムエラーをthrowする。`console.error` しない
- エラーを黙って無視しない（空の catch ブロック禁止）
- エラーメッセージには原因と解決策を日本語で書く

---

### 非同期処理

```typescript
// ✅ async/await を使う
async function start(id: string): Promise<Task> {
  const task = await this.storage.loadTasks();
  // ...
}

// ✅ 独立した非同期処理は並列化する
const [task, branch] = await Promise.all([
  taskManager.get(id),
  gitService.getCurrentBranch(),
]);

// ❌ 不要な直列実行をしない
const task = await taskManager.get(id);
const branch = await gitService.getCurrentBranch(); // taskと無関係なら並列化すべき
```

---

## Git運用ルール

### ブランチ戦略（Git Flow）

```
main（本番リリース済みの安定版）
└── develop（次期リリースに向けた統合）
    ├── feature/xxx（新機能開発）
    ├── fix/xxx（バグ修正）
    └── refactor/xxx（リファクタリング）
```

**運用ルール**:
- `main` へは `develop` からのマージのみ。直接コミット禁止
- `feature/*`, `fix/*` は `develop` から分岐し、PRで `develop` へマージ
- feature→develop は **squash merge**（コミット履歴をまとめる）
- develop→main は **merge commit**（マージ履歴を残す）
- ブランチ名: `feature/add-github-sync`、`fix/branch-name-encoding` のように kebab-case

**タスク関連ブランチ**（`task start` 自動作成）:
- 形式: `feature/task-<id8>-<title-slug>`
- 例: `feature/task-7a5c6ff0-user-authentication`

---

### コミットメッセージ規約（Conventional Commits）

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type**:

| type | 用途 |
|------|------|
| `feat` | 新機能 |
| `fix` | バグ修正 |
| `docs` | ドキュメントのみの変更 |
| `refactor` | 機能変更を伴わないリファクタリング |
| `test` | テストの追加・修正 |
| `chore` | ビルド設定・依存関係更新等 |
| `perf` | パフォーマンス改善 |

**良いコミットメッセージの例**:

```
feat(task): task start でGitブランチを自動作成する

task start <id> を実行すると feature/task-<id8>-<slug> 形式の
ブランチを自動作成・切り替えするようにした。

- GitService.generateBranchName() を実装
- simple-git を使ったブランチ作成・checkout を実装
- タスクの branch フィールドを自動更新

Closes #12
```

---

### プルリクエストのテンプレート

```markdown
## 変更の種類
- [ ] 新機能 (feat)
- [ ] バグ修正 (fix)
- [ ] リファクタリング (refactor)
- [ ] ドキュメント (docs)
- [ ] その他 (chore)

## 何を変更したか
[簡潔な説明]

## なぜ変更したか
[背景・理由]

## どのように変更したか
- [変更点1]
- [変更点2]

## テスト
- [ ] ユニットテスト追加・修正
- [ ] 手動動作確認済み

## 関連Issue
Closes #[番号]

## レビューしてほしいポイント
[特に確認してほしい箇所]
```

**PR作成前のセルフチェック**:
- [ ] 全テストがパス（`npm test`）
- [ ] 型チェックがパス（`npm run typecheck`）
- [ ] Lintエラーがない（`npm run lint`）
- [ ] 変更行数が300行以内（超える場合は分割を検討）

---

## テスト戦略

### テストピラミッド

```
       /\
      /E2E\        10% — CLIコマンドの実際の実行
     /------\
    / 統合   \      20% — 複数コンポーネントの連携、実ファイルシステム
   /----------\
  / ユニット   \    70% — 単一クラス・関数のロジック
 /--------------\
```

### カバレッジ目標

| 対象 | カバレッジ目標 |
|------|-------------|
| `src/services/` | 90%以上 |
| `src/storage/` | 80%以上 |
| `src/cli/` | 70%以上 |
| 全体 | 80%以上 |

### テストの書き方（Given-When-Then）

```typescript
describe('TaskManager', () => {
  describe('start', () => {
    it('openのタスクをin_progressに変更できる', () => {
      // Given: openのタスクが存在する
      const storage = createMockStorage([createTask({ status: 'open' })]);
      const manager = new TaskManager(storage);

      // When: startを実行する
      const result = manager.start('task-id');

      // Then: statusがin_progressになる
      expect(result.status).toBe('in_progress');
    });

    it('completedのタスクにstartするとInvalidStatusTransitionErrorをthrowする', () => {
      // Given: completedのタスクが存在する
      const storage = createMockStorage([createTask({ status: 'completed' })]);
      const manager = new TaskManager(storage);

      // When/Then
      expect(() => manager.start('task-id')).toThrow(InvalidStatusTransitionError);
    });
  });
});
```

### モックの方針

```typescript
// ユニットテスト: FileStorage をモック化してビジネスロジックに集中
const mockStorage = {
  loadTasks: vi.fn(() => ({ version: '1.0', tasks: [] })),
  saveTasks: vi.fn(),
};

// 統合テスト: 実際の一時ディレクトリを使ってファイルシステムをテスト
const tmpDir = await fs.mkdtemp(path.join(os.tmpdir(), 'task-test-'));
const storage = new FileStorage(tmpDir);
```

---

## コードレビュー基準

### レビューポイント

**機能性**:
- [ ] PRDの受け入れ条件を満たしているか
- [ ] エッジケース（空リスト、存在しないID、Gitなし環境）が考慮されているか
- [ ] エラーメッセージが原因と解決策を示しているか

**可読性**:
- [ ] 命名がドメイン用語（glossary.md）と一致しているか
- [ ] 複雑なロジックにコメントがあるか
- [ ] 1関数が単一の責務を持っているか

**保守性**:
- [ ] レイヤー間の依存方向が守られているか（CLI→Service→Storage）
- [ ] 重複コードがないか
- [ ] 変更の影響範囲が限定的か

**セキュリティ**:
- [ ] GitHub Token がログ・エラーメッセージに含まれていないか
- [ ] `simple-git` の引数が配列形式で渡されているか（シェルインジェクション防止）

### レビューコメントの書き方

```markdown
[必須] セキュリティ: Tokenがエラーメッセージに含まれる可能性があります。
`config.githubToken` を直接 throw しないようにしてください。

[推奨] パフォーマンス: tasks が多いと毎回全件ループします。
filter を先に適用してから処理するとよいかもしれません。

[質問] この条件分岐の意図を教えてください。
Gitリポジトリがない場合の特殊ケースですか？

✅ ナイス実装！アトミック書き込みのパターンがきれいです。
```

---

## 開発環境セットアップ

### 必要なツール

| ツール | バージョン | インストール方法 |
|--------|-----------|-----------------|
| Node.js | v24.11.0 | [nvm](https://github.com/nvm-sh/nvm) 推奨: `nvm install 24` |
| Git | 2.x以上 | OS標準またはパッケージマネージャー |

### セットアップ手順

```bash
# 1. リポジトリのクローン
git clone <URL>
cd task-cli

# 2. 依存関係のインストール
npm install

# 3. ビルド確認
npm run build

# 4. テスト実行
npm test

# 5. CLIをローカルにリンク（開発時）
npm link
task --help
```

### npm scripts

| コマンド | 内容 |
|---------|------|
| `npm run build` | TypeScriptのコンパイル（`dist/` に出力） |
| `npm test` | Vitestでテスト実行 |
| `npm run test:coverage` | カバレッジ計測付きテスト |
| `npm run lint` | ESLintでコードチェック |
| `npm run typecheck` | 型チェック（コンパイルなし） |
| `npm run format` | Prettierで自動整形 |

### CI/CD（GitHub Actions）

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test:coverage
      - run: npm run build
```

### Pre-commit フック（Husky + lint-staged）

コミット時に自動でLintと型チェックを実行します:

```bash
# .husky/pre-commit
npm run lint-staged
npm run typecheck
```

```json
// package.json
{
  "lint-staged": {
    "*.ts": ["eslint --fix", "prettier --write"]
  }
}
```

---

## 実装チェックリスト

実装完了前に確認:

### コード品質
- [ ] 命名が glossary.md のドメイン用語と一致している
- [ ] 関数が単一の責務を持っている（目安: 50行以内）
- [ ] 型注釈が適切に付いている（`any` を使っていない）
- [ ] マジックナンバーがない（定数または型で表現）

### セキュリティ
- [ ] 入力バリデーションが実装されている
- [ ] GitHub Token がログ・エラーメッセージに含まれない
- [ ] `simple-git` の引数が配列形式

### テスト
- [ ] ユニットテストが書かれている
- [ ] 正常系・異常系（エッジケース）がカバーされている
- [ ] 全テストがパスしている

### レイヤー依存
- [ ] CLIレイヤーがStorageに直接アクセスしていない
- [ ] Serviceレイヤーが `console.log` していない
- [ ] 循環依存がない
