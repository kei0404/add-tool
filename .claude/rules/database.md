# データベース開発ルール

## スキーマ設計

- テーブル名は複数形の snake_case を使用する（`users`, `order_items`）
- 全テーブルに主キー（`id`）を設定する（UUID または連番）
- `created_at`, `updated_at` カラムを標準で含める
- 論理削除が必要な場合は `deleted_at` カラムを使用する（`is_deleted` フラグより推奨）
- カラム名は snake_case で、意味が明確な名前を付ける

```sql
-- ✅ GOOD
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    total_amount DECIMAL(12,2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ❌ BAD: 曖昧な名前、型が不適切
CREATE TABLE tbl_ord (
    oid INT,
    uid INT,
    stat INT,
    amt FLOAT,
    dt DATETIME
);
```

## インデックス

- 外部キーには必ずインデックスを作成する
- WHERE 句、JOIN 条件、ORDER BY で頻繁に使用されるカラムにインデックスを張る
- 複合インデックスのカラム順は選択性の高い順にする
- 不要なインデックスは削除する（書き込みパフォーマンスに影響）
- `EXPLAIN ANALYZE` で実行計画を確認し、インデックスの効果を検証する

## クエリ

- N+1 問題を回避する（JOIN または一括取得を使用）
- `SELECT *` を避け、必要なカラムのみ取得する
- 大量データの取得にはページネーションを必ず実装する
- 集計クエリには適切なインデックスまたはマテリアライズドビューを検討する
- 生 SQL を使う場合はパラメータバインドを必ず使用する（SQL インジェクション対策）

```python
# ❌ BAD: SQL インジェクションの危険
cursor.execute(f"SELECT * FROM users WHERE name = '{name}'")

# ✅ GOOD: パラメータバインド
cursor.execute("SELECT * FROM users WHERE name = %s", (name,))
```

## マイグレーション

- スキーマ変更は必ずマイグレーションファイルで管理する
- マイグレーションは前方互換性を保つ（ロールバック可能にする）
- 大規模テーブルのカラム追加はデフォルト値を設定し、NOT NULL 制約は段階的に追加する
- データマイグレーションとスキーママイグレーションを分離する
- 本番環境適用前にステージング環境で検証する

## トランザクション

- データの一貫性が必要な操作はトランザクションで囲む
- トランザクションは可能な限り短く保つ（長時間ロックを避ける）
- デッドロックを意識し、テーブルのアクセス順序を統一する
- 適切な分離レベルを選択する（デフォルトの READ COMMITTED で大半は十分）

## ORM の使用

- ORM を使用する場合でも、生成される SQL を理解する
- 複雑なクエリは ORM に無理に押し込まず、生 SQL を使う判断力を持つ
- Eager Loading と Lazy Loading を意識的に使い分ける
- バルク操作（一括挿入・更新）を活用し、ループ内の個別クエリを避ける

## バックアップと運用

- 自動バックアップを設定し、復元手順をテストする
- 接続プーリングを適切に設定する（アプリケーションの同時接続数を考慮）
- スロークエリログを有効化し、定期的にレビューする
- データベースのメトリクス（接続数、クエリ時間、ロック待ち）を監視する
