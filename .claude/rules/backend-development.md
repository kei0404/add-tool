# バックエンド開発ルール

## API 設計

- RESTful API は HTTP メソッドを正しく使い分ける（GET=取得, POST=作成, PUT=全更新, PATCH=部分更新, DELETE=削除）
- エンドポイントはリソースを名詞の複数形で表現する（`/users`, `/orders/{id}/items`）
- レスポンスには一貫した構造を使用する

```json
// ✅ 成功レスポンス
{ "data": { ... }, "meta": { "page": 1, "total": 100 } }

// ✅ エラーレスポンス
{ "error": { "code": "VALIDATION_ERROR", "message": "...", "details": [...] } }
```

- ページネーションにはカーソルベースを推奨する（大規模データセット向け）
- API バージョニングは URL パス（`/v1/users`）またはヘッダーで管理する

## エラーハンドリング

- 例外は適切な粒度でキャッチし、握り潰さない
- ビジネスロジック用のカスタム例外クラスを定義する
- エラーレスポンスには適切な HTTP ステータスコードを返す
- 内部エラーの詳細をクライアントに露出しない（500 系はジェネリックメッセージ）
- 全てのエラーを構造化ログに記録する

```python
# ❌ BAD
try:
    result = process(data)
except Exception:
    pass

# ✅ GOOD
try:
    result = process(data)
except ValidationError as e:
    logger.warning("Validation failed", extra={"input": data, "error": str(e)})
    raise HTTPException(status_code=422, detail=str(e))
except Exception as e:
    logger.error("Unexpected error in process", exc_info=True)
    raise HTTPException(status_code=500, detail="Internal server error")
```

## 入力バリデーション

- 全ての外部入力（API パラメータ、リクエストボディ、クエリ文字列）をバリデーションする
- バリデーションはコントローラー層で行い、ビジネスロジックに不正データを渡さない
- スキーマバリデーション（Pydantic / Zod / JSON Schema）を活用する
- バリデーションエラーは具体的なフィールドとメッセージを返す

## ロギング

- 構造化ログ（JSON 形式）を使用する
- ログレベルを適切に使い分ける（DEBUG=開発用詳細, INFO=正常動作, WARNING=注意事項, ERROR=障害）
- リクエスト ID をログに含め、リクエストのトレーサビリティを確保する
- 機密情報（パスワード、トークン、個人情報）をログに出力しない
- パフォーマンスに影響するログ（ループ内ログ等）は避ける

## アーキテクチャ

- レイヤードアーキテクチャを採用する（Controller → Service → Repository）
- ビジネスロジックをフレームワーク固有のコードから分離する
- 依存性注入を活用し、テスタビリティを確保する
- 設定は環境変数で管理し、コードにハードコードしない
- 外部サービスへの依存はインターフェースで抽象化する

## 非同期処理

- 長時間実行タスクはキュー（Celery / Bull / SQS）で非同期処理する
- 冪等性を確保し、リトライ時の重複実行を防ぐ
- タイムアウトを設定し、無限待機を防止する
- 外部 API 呼び出しにはリトライとサーキットブレーカーを実装する

## テスト

- ユニットテストはビジネスロジックに集中する
- 外部依存はモック化し、テストの独立性を確保する
- 統合テストで API エンドポイントの正常系・異常系を網羅する
- テストデータは Factory パターンで生成し、テスト間の依存を排除する
