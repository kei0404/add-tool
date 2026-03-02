# セキュリティ開発ルール

## 認証 (Authentication)

- パスワードは bcrypt / Argon2 でハッシュ化して保存する（平文・MD5・SHA 系は禁止）
- JWT を使用する場合は有効期限を短く設定し（15分〜1時間）、リフレッシュトークンと併用する
- セッショントークンは十分なエントロピーを持つランダム値を使用する
- ログイン失敗回数を制限し、ブルートフォース攻撃を防止する（レートリミット）
- 多要素認証（MFA）の導入を検討する

```python
# ❌ BAD
import hashlib
password_hash = hashlib.md5(password.encode()).hexdigest()

# ✅ GOOD
import bcrypt
password_hash = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
```

## 認可 (Authorization)

- 全てのエンドポイントにアクセス制御を実装する（デフォルト拒否の原則）
- 最小権限の原則に従い、必要最小限の権限のみ付与する
- リソースへのアクセスはオブジェクトレベルで検証する（IDOR 対策）
- 管理者機能は別のルートまたはミドルウェアで保護する

```python
# ❌ BAD: ユーザーIDの検証なし
@app.get("/users/{user_id}/orders")
async def get_orders(user_id: int):
    return await Order.filter(user_id=user_id)

# ✅ GOOD: 認証ユーザーとリソースの所有者を検証
@app.get("/users/{user_id}/orders")
async def get_orders(user_id: int, current_user: User = Depends(get_current_user)):
    if current_user.id != user_id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Forbidden")
    return await Order.filter(user_id=user_id)
```

## 入力サニタイズ

- 全てのユーザー入力を信頼しない（クエリパラメータ、ヘッダー、Cookie 含む）
- SQL インジェクション対策としてパラメータバインドを必ず使用する
- XSS 対策としてHTML出力時にエスケープする（テンプレートエンジンの自動エスケープを有効化）
- ファイルアップロードはファイルタイプ・サイズを検証し、安全なディレクトリに保存する
- リダイレクト先 URL はホワイトリストで検証する（オープンリダイレクト対策）

## 機密情報の管理

- シークレット（API キー、パスワード、トークン）をソースコードにコミットしない
- 環境変数またはシークレットマネージャー（AWS Secrets Manager / HashiCorp Vault）で管理する
- `.env` ファイルは `.gitignore` に追加する
- ログにシークレットや個人情報（PII）を出力しない
- エラーメッセージに内部情報（スタックトレース、DB スキーマ）を含めない

```bash
# .gitignore に必ず含める
.env
.env.local
.env.production
*.pem
*.key
credentials.json
```

## HTTPS と通信

- 全ての通信を HTTPS で行う（HTTP は HTTPS にリダイレクト）
- HSTS ヘッダーを設定する（`Strict-Transport-Security`）
- CORS は必要最小限のオリジンのみ許可する（`*` は開発環境限定）
- Cookie には `Secure`, `HttpOnly`, `SameSite` 属性を設定する

## 依存関係

- 依存パッケージの脆弱性を定期的にスキャンする（`npm audit` / `pip-audit` / Dependabot）
- 既知の脆弱性がある依存は速やかにアップデートする
- 信頼できるソースからのパッケージのみ使用する
- ロックファイル（`package-lock.json` / `poetry.lock`）をコミットする

## API セキュリティ

- レートリミットを実装し、API の過剰使用を防止する
- リクエストサイズの上限を設定する
- CSRF トークンをフォーム送信に含める（Cookie ベースセッション使用時）
- セキュリティヘッダーを設定する

```
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## データ保護

- 個人情報は暗号化して保存する（保存時暗号化 / encryption at rest）
- 不要になったデータは確実に削除する（データ最小化の原則）
- GDPR / 個人情報保護法に準拠したデータ取り扱いフローを設計する
- 監査ログ（誰が・いつ・何を操作したか）を記録する

## インシデント対応

- セキュリティインシデントの報告・対応手順を事前に定義する
- 脆弱性が発見された場合の連絡先と修正フローを明確にする
- 定期的にペネトレーションテストを実施する
- セキュリティ関連の設定変更はコードレビュー必須とする
