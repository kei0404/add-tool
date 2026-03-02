---
name: helm-chart-scaffolding
description: Kubernetesアプリケーションのテンプレート化とパッケージングのためにHelmチャートを設計、整理、管理します。Helmチャートの作成、Kubernetesアプリケーションのパッケージング、テンプレート化されたデプロイメントの実装に使用します。
---

# Helmチャートスキャフォールディング

Kubernetesアプリケーションのパッケージングとデプロイメントのために、Helmチャートの作成、整理、管理に関する包括的なガイダンスです。

## 目的

このスキルは、チャート構造、テンプレートパターン、values管理、バリデーション戦略を含む、本番環境対応のHelmチャートを構築するためのステップバイステップの手順を提供します。

## このスキルを使用するタイミング

以下が必要な場合にこのスキルを使用します:

- ゼロからのHelmチャートの作成
- 配布用のKubernetesアプリケーションのパッケージング
- Helmによるマルチ環境デプロイメントの管理
- 再利用可能なKubernetesマニフェストのテンプレート実装
- Helmチャートリポジトリのセットアップ
- Helmのベストプラクティスと規約の遵守

## Helmの概要

**Helm**はKubernetesのパッケージマネージャーで、以下の機能を提供します:

- 再利用性のためのKubernetesマニフェストのテンプレート化
- アプリケーションのリリースとロールバックの管理
- チャート間の依存関係の処理
- デプロイメントのバージョン管理
- 環境間の設定管理の簡素化

## ステップバイステップのワークフロー

### 1. チャート構造の初期化

**新しいチャートの作成:**

```bash
helm create my-app
```

**標準的なチャート構造:**

```
my-app/
├── Chart.yaml           # Chart metadata
├── values.yaml          # Default configuration values
├── charts/              # Chart dependencies
├── templates/           # Kubernetes manifest templates
│   ├── NOTES.txt       # Post-install notes
│   ├── _helpers.tpl    # Template helpers
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── serviceaccount.yaml
│   ├── hpa.yaml
│   └── tests/
│       └── test-connection.yaml
└── .helmignore         # Files to ignore
```

### 2. Chart.yamlの設定

**チャートメタデータはパッケージを定義します:**

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for My Application
type: application
version: 1.0.0 # Chart version
appVersion: "2.1.0" # Application version

# Keywords for chart discovery
keywords:
  - web
  - api
  - backend

# Maintainer information
maintainers:
  - name: DevOps Team
    email: devops@example.com
    url: https://github.com/example/my-app

# Source code repository
sources:
  - https://github.com/example/my-app

# Homepage
home: https://example.com

# Chart icon
icon: https://example.com/icon.png

# Dependencies
dependencies:
  - name: postgresql
    version: "12.0.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
  - name: redis
    version: "17.0.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled
```

**参照:** 完全な例は `assets/Chart.yaml.template` を参照

### 3. values.yaml構造の設計

**値を階層的に整理します:**

```yaml
# Image configuration
image:
  repository: myapp
  tag: "1.0.0"
  pullPolicy: IfNotPresent

# Number of replicas
replicaCount: 3

# Service configuration
service:
  type: ClusterIP
  port: 80
  targetPort: 8080

# Ingress configuration
ingress:
  enabled: false
  className: nginx
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix

# Resources
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

# Autoscaling
autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

# Environment variables
env:
  - name: LOG_LEVEL
    value: "info"

# ConfigMap data
configMap:
  data:
    APP_MODE: production

# Dependencies
postgresql:
  enabled: true
  auth:
    database: myapp
    username: myapp

redis:
  enabled: false
```

**参照:** 完全な構造は `assets/values.yaml.template` を参照

### 4. テンプレートファイルの作成

**Helm関数を使用したGoテンプレートの使用:**

**templates/deployment.yaml:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - name: http
          containerPort: {{ .Values.service.targetPort }}
        resources:
          {{- toYaml .Values.resources | nindent 12 }}
        env:
          {{- toYaml .Values.env | nindent 12 }}
```

### 5. テンプレートヘルパーの作成

**templates/\_helpers.tpl:**

```yaml
{{/*
Expand the name of the chart.
*/}}
{{- define "my-app.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a default fully qualified app name.
*/}}
{{- define "my-app.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "my-app.labels" -}}
helm.sh/chart: {{ include "my-app.chart" . }}
{{ include "my-app.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "my-app.selectorLabels" -}}
app.kubernetes.io/name: {{ include "my-app.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

### 6. 依存関係の管理

**Chart.yamlに依存関係を追加:**

```yaml
dependencies:
  - name: postgresql
    version: "12.0.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
```

**依存関係の更新:**

```bash
helm dependency update
helm dependency build
```

**依存関係の値をオーバーライド:**

```yaml
# values.yaml
postgresql:
  enabled: true
  auth:
    database: myapp
    username: myapp
    password: changeme
  primary:
    persistence:
      enabled: true
      size: 10Gi
```

### 7. テストとバリデーション

**バリデーションコマンド:**

```bash
# Lint the chart
helm lint my-app/

# Dry-run installation
helm install my-app ./my-app --dry-run --debug

# Template rendering
helm template my-app ./my-app

# Template with values
helm template my-app ./my-app -f values-prod.yaml

# Show computed values
helm show values ./my-app
```

**バリデーションスクリプト:**

```bash
#!/bin/bash
set -e

echo "Linting chart..."
helm lint .

echo "Testing template rendering..."
helm template test-release . --dry-run

echo "Checking for required values..."
helm template test-release . --validate

echo "All validations passed!"
```

**参照:** `scripts/validate-chart.sh` を参照

### 8. パッケージングと配布

**チャートのパッケージング:**

```bash
helm package my-app/
# Creates: my-app-1.0.0.tgz
```

**チャートリポジトリの作成:**

```bash
# Create index
helm repo index .

# Upload to repository
# AWS S3 example
aws s3 sync . s3://my-helm-charts/ --exclude "*" --include "*.tgz" --include "index.yaml"
```

**チャートの使用:**

```bash
helm repo add my-repo https://charts.example.com
helm repo update
helm install my-app my-repo/my-app
```

### 9. マルチ環境設定

**環境固有のvaluesファイル:**

```
my-app/
├── values.yaml          # Defaults
├── values-dev.yaml      # Development
├── values-staging.yaml  # Staging
└── values-prod.yaml     # Production
```

**values-prod.yaml:**

```yaml
replicaCount: 5

image:
  tag: "2.1.0"

resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "1000m"

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20

ingress:
  enabled: true
  hosts:
    - host: app.example.com
      paths:
        - path: /
          pathType: Prefix

postgresql:
  enabled: true
  primary:
    persistence:
      size: 100Gi
```

**環境を指定してインストール:**

```bash
helm install my-app ./my-app -f values-prod.yaml --namespace production
```

### 10. Hookとテストの実装

**pre-install Hook:**

```yaml
# templates/pre-install-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "my-app.fullname" . }}-db-setup
  annotations:
    "helm.sh/hook": pre-install
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      containers:
      - name: db-setup
        image: postgres:15
        command: ["psql", "-c", "CREATE DATABASE myapp"]
      restartPolicy: Never
```

**接続テスト:**

```yaml
# templates/tests/test-connection.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "my-app.fullname" . }}-test-connection"
  annotations:
    "helm.sh/hook": test
spec:
  containers:
  - name: wget
    image: busybox
    command: ['wget']
    args: ['{{ include "my-app.fullname" . }}:{{ .Values.service.port }}']
  restartPolicy: Never
```

**テストの実行:**

```bash
helm test my-app
```

## 一般的なパターン

### パターン1: 条件付きリソース

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "my-app.fullname" . }}
spec:
  # ...
{{- end }}
```

### パターン2: リストの反復処理

```yaml
env:
{{- range .Values.env }}
- name: {{ .name }}
  value: {{ .value | quote }}
{{- end }}
```

### パターン3: ファイルのインクルード

```yaml
data:
  config.yaml: |
    {{- .Files.Get "config/application.yaml" | nindent 4 }}
```

### パターン4: グローバル値

```yaml
global:
  imageRegistry: docker.io
  imagePullSecrets:
    - name: regcred

# Use in templates:
image: {{ .Values.global.imageRegistry }}/{{ .Values.image.repository }}
```

## ベストプラクティス

1. チャートとアプリのバージョンに**セマンティックバージョニング**を使用する
2. values.yamlのすべての値をコメントで**ドキュメント化**する
3. 繰り返しロジックに**テンプレートヘルパー**を使用する
4. パッケージング前にチャートを**バリデーション**する
5. 依存関係のバージョンを**明示的に固定**する
6. オプションのリソースに**条件分岐**を使用する
7. **命名規則**に従う（小文字、ハイフン）
8. 使用方法を記載した**NOTES.txt**を含める
9. ヘルパーを使用して一貫した**ラベル**を付ける
10. すべての環境で**インストールをテスト**する

## トラブルシューティング

**テンプレートレンダリングエラーの場合:**

```bash
helm template my-app ./my-app --debug
```

**依存関係の問題:**

```bash
helm dependency update
helm dependency list
```

**インストール失敗の場合:**

```bash
helm install my-app ./my-app --dry-run --debug
kubectl get events --sort-by='.lastTimestamp'
```

## 参照ファイル

- `assets/Chart.yaml.template` - チャートメタデータテンプレート
- `assets/values.yaml.template` - values構造テンプレート
- `scripts/validate-chart.sh` - バリデーションスクリプト
- `references/chart-structure.md` - チャート構成の詳細

## 関連スキル

- `k8s-manifest-generator` - ベースとなるKubernetesマニフェストの作成
- `gitops-workflow` - Helmチャートの自動デプロイメント
