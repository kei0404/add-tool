---
name: gitops-workflow
description: ArgoCDとFluxを使用した自動化された宣言的なKubernetesデプロイメントと継続的な差分検出・修復のためのGitOpsワークフローを実装します。GitOpsプラクティスの導入、Kubernetesデプロイメントの自動化、宣言的インフラ管理のセットアップに使用します。
---

# GitOpsワークフロー

ArgoCDとFluxを使用した自動Kubernetesデプロイメントのための、GitOpsワークフロー実装の完全ガイドです。

## 目的

OpenGitOpsの原則に従い、ArgoCDまたはFlux CDを使用したKubernetesの宣言的なGitベースの継続的デリバリーを実装します。

## このスキルを使用するタイミング

- KubernetesクラスターへのGitOpsのセットアップ
- Gitからのアプリケーションデプロイメントの自動化
- プログレッシブデリバリー戦略の実装
- マルチクラスターデプロイメントの管理
- 自動同期ポリシーの設定
- GitOpsにおけるSecret管理のセットアップ

## OpenGitOpsの原則

1. **宣言的** - システム全体を宣言的に記述する
2. **バージョン管理と不変性** - 望ましい状態をGitに保存する
3. **自動プル** - ソフトウェアエージェントが望ましい状態をプルする
4. **継続的な差分検出・修復** - エージェントが実際の状態と望ましい状態を比較し修復する

## ArgoCDのセットアップ

### 1. インストール

```bash
# Create namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**参照:** 詳細なセットアップは `references/argocd-setup.md` を参照

### 2. リポジトリ構造

```
gitops-repo/
├── apps/
│   ├── production/
│   │   ├── app1/
│   │   │   ├── kustomization.yaml
│   │   │   └── deployment.yaml
│   │   └── app2/
│   └── staging/
├── infrastructure/
│   ├── ingress-nginx/
│   ├── cert-manager/
│   └── monitoring/
└── argocd/
    ├── applications/
    └── projects/
```

### 3. Applicationの作成

```yaml
# argocd/applications/my-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo
    targetRevision: main
    path: apps/production/my-app
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### 4. App of Appsパターン

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: applications
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo
    targetRevision: main
    path: argocd/applications
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated: {}
```

## Flux CDのセットアップ

### 1. インストール

```bash
# Install Flux CLI
curl -s https://fluxcd.io/install.sh | sudo bash

# Bootstrap Flux
flux bootstrap github \
  --owner=org \
  --repository=gitops-repo \
  --branch=main \
  --path=clusters/production \
  --personal
```

### 2. GitRepositoryの作成

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: my-app
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/org/my-app
  ref:
    branch: main
```

### 3. Kustomizationの作成

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: my-app
  namespace: flux-system
spec:
  interval: 5m
  path: ./deploy
  prune: true
  sourceRef:
    kind: GitRepository
    name: my-app
```

## 同期ポリシー

### 自動同期の設定

**ArgoCD:**

```yaml
syncPolicy:
  automated:
    prune: true # Delete resources not in Git
    selfHeal: true # Reconcile manual changes
    allowEmpty: false
  retry:
    limit: 5
    backoff:
      duration: 5s
      factor: 2
      maxDuration: 3m
```

**Flux:**

```yaml
spec:
  interval: 1m
  prune: true
  wait: true
  timeout: 5m
```

**参照:** `references/sync-policies.md` を参照

## プログレッシブデリバリー

### ArgoCD Rolloutsによるカナリアデプロイメント

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app
spec:
  replicas: 5
  strategy:
    canary:
      steps:
        - setWeight: 20
        - pause: { duration: 1m }
        - setWeight: 50
        - pause: { duration: 2m }
        - setWeight: 100
```

### ブルーグリーンデプロイメント

```yaml
strategy:
  blueGreen:
    activeService: my-app
    previewService: my-app-preview
    autoPromotionEnabled: false
```

## Secret管理

### External Secrets Operator

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: prod/db/password
```

### Sealed Secrets

```bash
# Encrypt secret
kubeseal --format yaml < secret.yaml > sealed-secret.yaml

# Commit sealed-secret.yaml to Git
```

## ベストプラクティス

1. 環境ごとに**別のリポジトリまたはブランチ**を使用する
2. Gitリポジトリに**RBAC**を実装する
3. 同期失敗の**通知**を有効にする
4. カスタムリソースに**ヘルスチェック**を使用する
5. 本番環境への**承認ゲート**を実装する
6. **SecretをGitに入れない**（External Secretsを使用）
7. 整理のために**App of Appsパターン**を使用する
8. 簡単なロールバックのために**リリースにタグ**を付ける
9. アラート付きで**同期ステータスを監視**する
10. まずステージングで**変更をテスト**する

## トラブルシューティング

**同期失敗の場合:**

```bash
argocd app get my-app
argocd app sync my-app --prune
```

**Out of Syncステータスの場合:**

```bash
argocd app diff my-app
argocd app sync my-app --force
```

## 関連スキル

- `k8s-manifest-generator` - マニフェストの作成
- `helm-chart-scaffolding` - アプリケーションのパッケージング
