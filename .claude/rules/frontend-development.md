# フロントエンド開発ルール

## コンポーネント設計

- コンポーネントは単一責任の原則に従い、1つのコンポーネントは1つの役割に集中させる
- プレゼンテーション層とロジック層を分離する（Custom Hooks やコンポジション関数への抽出）
- Props は明示的に型定義し、`any` 型の使用を禁止する
- コンポーネント名は PascalCase、ファイル名はコンポーネント名と一致させる

```tsx
// ❌ BAD: ロジックとUIが混在
function UserList() {
  const [users, setUsers] = useState([]);
  useEffect(() => { fetch('/api/users').then(r => r.json()).then(setUsers) }, []);
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}

// ✅ GOOD: ロジックを分離
function useUsers() {
  const [users, setUsers] = useState<User[]>([]);
  useEffect(() => { fetchUsers().then(setUsers) }, []);
  return users;
}

function UserList() {
  const users = useUsers();
  return <ul>{users.map(u => <UserItem key={u.id} user={u} />)}</ul>;
}
```

## 状態管理

- ローカルで十分な状態をグローバルに昇格させない
- サーバー状態とクライアント状態を区別する（TanStack Query / SWR 等の活用）
- 派生状態は `useMemo` / `computed` で計算し、冗長な state を持たない
- フォーム状態は専用ライブラリ（React Hook Form 等）で管理する

## パフォーマンス

- リストレンダリングには仮想化（`react-window` / `@tanstack/virtual`）を検討する
- 画像には `loading="lazy"` と適切な `width`/`height` を設定する
- バンドルサイズを意識し、dynamic import / code splitting を活用する
- `React.memo`、`useMemo`、`useCallback` は計測に基づいて適用する（早期最適化しない）

## スタイリング

- CSS はコンポーネントにスコープする（CSS Modules / Tailwind CSS / CSS-in-JS）
- マジックナンバーを避け、デザイントークン（変数）を使用する
- レスポンシブデザインはモバイルファーストで実装する
- ダークモード対応にはセマンティックカラー変数を使用する

## アクセシビリティ

- インタラクティブ要素にはセマンティック HTML を使用する（`<button>`, `<a>`, `<input>` 等）
- 画像には必ず `alt` テキストを設定する（装飾画像は `alt=""`）
- フォーカス管理とキーボードナビゲーションをテストする
- カラーコントラスト比は WCAG AA 基準（4.5:1）以上を確保する
- タッチターゲットは最低 44x44px を確保する

## エラーハンドリング

- API エラーにはユーザーフレンドリーなメッセージを表示する
- Error Boundary を設置し、予期しないクラッシュからUIを保護する
- ローディング状態、空状態、エラー状態の3つを必ず実装する
- ネットワークエラー時のリトライ機構を提供する

## テスト

- コンポーネントテストは実装詳細ではなくユーザー行動をテストする
- `data-testid` は最終手段とし、アクセシブルなセレクター（role, label）を優先する
- E2E テストは重要なユーザーフローに絞る
- スナップショットテストは意図的に使用し、無思慮な更新を避ける
