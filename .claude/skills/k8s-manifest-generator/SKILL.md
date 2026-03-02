---
name: k8s-manifest-generator
description: Deployment、Service、ConfigMap、Secretなど、ベストプラクティスとセキュリティ標準に準拠した本番環境対応のKubernetesマニフェストを作成します。Kubernetes YAMLマニフェストの生成、K8sリソースの作成、本番グレードのKubernetes設定の実装に使用します。
---

# Kubernetesマニフェストジェネレーター

Deployment、Service、ConfigMap、Secret、PersistentVolumeClaimを含む本番環境対応のKubernetesマニフェストを作成するためのステップバイステップガイドです。

## 目的

このスキルは、クラウドネイティブのベストプラクティスとKubernetes規約に従った、構造化された安全な本番環境対応のKubernetesマニフェストを生成するための包括的なガイダンスを提供します。

## このスキルを使用するタイミング

以下が必要な場合にこのスキルを使用します:

- 新しいKubernetes Deploymentマニフェストの作成
- ネットワーク接続のためのServiceリソースの定義
- 設定管理のためのConfigMapとSecretリソースの生成
- ステートフルワークロード用のPersistentVolumeClaimマニフェストの作成
- Kubernetesのベストプラクティスと命名規則の遵守
- リソース制限、ヘルスチェック、セキュリティコンテキストの実装
- マルチ環境デプロイメントのマニフェスト設計

## ステップバイステップのワークフロー

### 1. 要件の収集

**ワークロードを理解する:**

- アプリケーションの種類（ステートレス/ステートフル）
- コンテナイメージとバージョン
- 環境変数と設定ニーズ
- ストレージ要件
- ネットワーク公開要件（内部/外部）
- リソース要件（CPU、メモリ）
- スケーリング要件
- ヘルスチェックエンドポイント

**確認すべき事項:**

- アプリケーション名と目的は何か？
- 使用するコンテナイメージとタグは何か？
- アプリケーションに永続ストレージが必要か？
- アプリケーションが公開するポートは何か？
- 必要なSecretや設定ファイルはあるか？
- CPUとメモリの要件は何か？
- アプリケーションを外部に公開する必要があるか？

### 2. Deploymentマニフェストの作成

**以下の構造に従います:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <app-name>
  namespace: <namespace>
  labels:
    app: <app-name>
    version: <version>
spec:
  replicas: 3
  selector:
    matchLabels:
      app: <app-name>
  template:
    metadata:
      labels:
        app: <app-name>
        version: <version>
    spec:
      containers:
        - name: <container-name>
          image: <image>:<tag>
          ports:
            - containerPort: <port>
              name: http
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
          env:
            - name: ENV_VAR
              value: "value"
          envFrom:
            - configMapRef:
                name: <app-name>-config
            - secretRef:
                name: <app-name>-secret
```

**適用すべきベストプラクティス:**

- 必ずリソースのrequestsとlimitsを設定する
- livenessとreadinessの両方のprobeを実装する
- 特定のイメージタグを使用する（`:latest`は使わない）
- non-rootユーザーのセキュリティコンテキストを適用する
- 整理と選択のためにラベルを使用する
- 可用性の要件に基づいて適切なレプリカ数を設定する

**参照:** Deploymentの詳細オプションは `references/deployment-spec.md` を参照

### 3. Serviceマニフェストの作成

**適切なServiceタイプを選択します:**

**ClusterIP（内部のみ）:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <app-name>
  namespace: <namespace>
  labels:
    app: <app-name>
spec:
  type: ClusterIP
  selector:
    app: <app-name>
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

**LoadBalancer（外部アクセス）:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <app-name>
  namespace: <namespace>
  labels:
    app: <app-name>
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
spec:
  type: LoadBalancer
  selector:
    app: <app-name>
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

**参照:** Serviceタイプとネットワーキングは `references/service-spec.md` を参照

### 4. ConfigMapの作成

**アプリケーション設定用:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: <app-name>-config
  namespace: <namespace>
data:
  APP_MODE: production
  LOG_LEVEL: info
  DATABASE_HOST: db.example.com
  # For config files
  app.properties: |
    server.port=8080
    server.host=0.0.0.0
    logging.level=INFO
```

**ベストプラクティス:**

- ConfigMapは機密性のないデータにのみ使用する
- 関連する設定をまとめて整理する
- キーには意味のある名前を使用する
- コンポーネントごとに1つのConfigMapを検討する
- 変更時にConfigMapをバージョン管理する

**参照:** `assets/configmap-template.yaml` の例を参照

### 5. Secretの作成

**機密データ用:**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: <app-name>-secret
  namespace: <namespace>
type: Opaque
stringData:
  DATABASE_PASSWORD: "changeme"
  API_KEY: "secret-api-key"
  # For certificate files
  tls.crt: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
  tls.key: |
    -----BEGIN PRIVATE KEY-----
    ...
    -----END PRIVATE KEY-----
```

**セキュリティ上の考慮事項:**

- Secretをプレーンテキストでは絶対にGitにコミットしない
- Sealed Secrets、External Secrets Operator、またはVaultを使用する
- Secretを定期的にローテーションする
- RBACでSecretへのアクセスを制限する
- TLS Secretには `kubernetes.io/tls` タイプの使用を検討する

### 6. PersistentVolumeClaimの作成（必要な場合）

**ステートフルアプリケーション用:**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <app-name>-data
  namespace: <namespace>
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```

**Deploymentへのマウント:**

```yaml
spec:
  template:
    spec:
      containers:
        - name: app
          volumeMounts:
            - name: data
              mountPath: /var/lib/app
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: <app-name>-data
```

**ストレージに関する考慮事項:**

- パフォーマンス要件に応じた適切なStorageClassを選択する
- 単一Podアクセスの場合はReadWriteOnceを使用する
- 複数Pod共有ストレージの場合はReadWriteManyを使用する
- バックアップ戦略を検討する
- 適切な保持ポリシーを設定する

### 7. セキュリティのベストプラクティスを適用

**Deploymentにセキュリティコンテキストを追加:**

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
```

**セキュリティチェックリスト:**

- [ ] non-rootユーザーとして実行
- [ ] すべてのcapabilityを削除
- [ ] 読み取り専用ルートファイルシステムを使用
- [ ] 権限昇格を無効化
- [ ] seccompプロファイルを設定
- [ ] Pod Security Standardsを使用

### 8. ラベルとアノテーションの追加

**標準ラベル（推奨）:**

```yaml
metadata:
  labels:
    app.kubernetes.io/name: <app-name>
    app.kubernetes.io/instance: <instance-name>
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: <system-name>
    app.kubernetes.io/managed-by: kubectl
```

**便利なアノテーション:**

```yaml
metadata:
  annotations:
    description: "Application description"
    contact: "team@example.com"
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
    prometheus.io/path: "/metrics"
```

### 9. マルチリソースマニフェストの整理

**ファイル構成の選択肢:**

**オプション1: `---` セパレーター付き単一ファイル**

```yaml
# app-name.yaml
---
apiVersion: v1
kind: ConfigMap
...
---
apiVersion: v1
kind: Secret
...
---
apiVersion: apps/v1
kind: Deployment
...
---
apiVersion: v1
kind: Service
...
```

**オプション2: 個別ファイル**

```
manifests/
├── configmap.yaml
├── secret.yaml
├── deployment.yaml
├── service.yaml
└── pvc.yaml
```

**オプション3: Kustomize構造**

```
base/
├── kustomization.yaml
├── deployment.yaml
├── service.yaml
└── configmap.yaml
overlays/
├── dev/
│   └── kustomization.yaml
└── prod/
    └── kustomization.yaml
```

### 10. バリデーションとテスト

**バリデーション手順:**

```bash
# Dry-run validation
kubectl apply -f manifest.yaml --dry-run=client

# Server-side validation
kubectl apply -f manifest.yaml --dry-run=server

# Validate with kubeval
kubeval manifest.yaml

# Validate with kube-score
kube-score score manifest.yaml

# Check with kube-linter
kube-linter lint manifest.yaml
```

**テストチェックリスト:**

- [ ] マニフェストがdry-runバリデーションを通過する
- [ ] すべての必須フィールドが存在する
- [ ] リソース制限が妥当である
- [ ] ヘルスチェックが設定されている
- [ ] セキュリティコンテキストが設定されている
- [ ] ラベルが規約に従っている
- [ ] Namespaceが存在するか作成されている

## 一般的なパターン

### パターン1: シンプルなステートレスWebアプリケーション

**ユースケース:** 標準的なWeb APIまたはマイクロサービス

**必要なコンポーネント:**

- Deployment（HAのため3レプリカ）
- ClusterIP Service
- 設定用のConfigMap
- APIキー用のSecret
- HorizontalPodAutoscaler（オプション）

**参照:** `assets/deployment-template.yaml` を参照

### パターン2: ステートフルデータベースアプリケーション

**ユースケース:** データベースまたは永続ストレージアプリケーション

**必要なコンポーネント:**

- StatefulSet（Deploymentではなく）
- Headless Service
- PersistentVolumeClaimテンプレート
- DB設定用のConfigMap
- 認証情報用のSecret

### パターン3: バックグラウンドジョブまたはCron

**ユースケース:** スケジュールされたタスクまたはバッチ処理

**必要なコンポーネント:**

- CronJobまたはJob
- ジョブパラメータ用のConfigMap
- 認証情報用のSecret
- RBACを持つServiceAccount

### パターン4: マルチコンテナPod

**ユースケース:** サイドカーコンテナを持つアプリケーション

**必要なコンポーネント:**

- 複数コンテナのDeployment
- コンテナ間の共有ボリューム
- セットアップ用のInitコンテナ
- Service（必要な場合）

## テンプレート

以下のテンプレートが `assets/` ディレクトリで利用可能です:

- `deployment-template.yaml` - ベストプラクティスを適用した標準Deployment
- `service-template.yaml` - Service設定（ClusterIP、LoadBalancer、NodePort）
- `configmap-template.yaml` - さまざまなデータタイプのConfigMap例
- `secret-template.yaml` - Secretの例（生成するもの、コミットしない）
- `pvc-template.yaml` - PersistentVolumeClaimテンプレート

## リファレンスドキュメント

- `references/deployment-spec.md` - Deployment仕様の詳細
- `references/service-spec.md` - Serviceタイプとネットワーキングの詳細

## ベストプラクティスまとめ

1. **必ずリソースのrequestsとlimitsを設定する** - リソース枯渇を防止
2. **ヘルスチェックを実装する** - Kubernetesがアプリケーションを管理できるようにする
3. **特定のイメージタグを使用する** - 予測不能なデプロイメントを回避
4. **セキュリティコンテキストを適用する** - non-rootで実行し、capabilityを削除
5. **ConfigMapとSecretを使用する** - 設定をコードから分離
6. **すべてにラベルを付ける** - フィルタリングと整理を可能にする
7. **命名規則に従う** - 標準的なKubernetesラベルを使用
8. **適用前にバリデーションを行う** - dry-runとバリデーションツールを使用
9. **マニフェストをバージョン管理する** - バージョン管理のためGitに保存
10. **アノテーションでドキュメント化する** - 他の開発者にコンテキストを提供

## トラブルシューティング

**Podが起動しない場合:**

- イメージプルエラーを確認: `kubectl describe pod <pod-name>`
- リソースの可用性を確認: `kubectl get nodes`
- イベントを確認: `kubectl get events --sort-by='.lastTimestamp'`

**Serviceにアクセスできない場合:**

- セレクタがPodラベルと一致するか確認: `kubectl get endpoints <service-name>`
- Serviceタイプとポート設定を確認
- クラスター内からテスト: `kubectl run debug --rm -it --image=busybox -- sh`

**ConfigMap/Secretが読み込まれない場合:**

- Deployment内の名前が一致するか確認
- Namespaceを確認
- リソースが存在するか確認: `kubectl get configmap,secret`

## 次のステップ

マニフェスト作成後:

1. Gitリポジトリに保存する
2. デプロイメント用のCI/CDパイプラインを設定する
3. テンプレート化のためにHelmまたはKustomizeの使用を検討する
4. ArgoCDまたはFluxでGitOpsを実装する
5. 監視とオブザーバビリティを追加する

## 関連スキル

- `helm-chart-scaffolding` - テンプレート化とパッケージング
- `gitops-workflow` - 自動デプロイメント
- `k8s-security-policies` - 高度なセキュリティ設定
