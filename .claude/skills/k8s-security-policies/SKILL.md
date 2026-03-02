---
name: k8s-security-policies
description: NetworkPolicy、PodSecurityPolicy、RBACを含むKubernetesセキュリティポリシーを実装し、本番グレードのセキュリティを実現します。Kubernetesクラスターの保護、ネットワーク分離の実装、Podセキュリティ標準の適用に使用します。
---

# Kubernetesセキュリティポリシー

KubernetesにおけるNetworkPolicy、PodSecurityPolicy、RBAC、およびPod Security Standardsの実装に関する包括的なガイドです。

## 目的

NetworkPolicy、Pod Security Standards、RBACを使用して、Kubernetesクラスターの多層防御セキュリティを実装します。

## このスキルを使用するタイミング

- ネットワークセグメンテーションの実装
- Pod Security Standardsの設定
- 最小権限アクセスのためのRBACの設定
- コンプライアンスのためのセキュリティポリシーの作成
- アドミッションコントロールの実装
- マルチテナントクラスターの保護

## Pod Security Standards

### 1. Privileged（無制限）

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: privileged-ns
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/audit: privileged
    pod-security.kubernetes.io/warn: privileged
```

### 2. Baseline（最小限の制限）

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: baseline-ns
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/audit: baseline
    pod-security.kubernetes.io/warn: baseline
```

### 3. Restricted（最も厳格）

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: restricted-ns
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

## NetworkPolicy

### デフォルトですべて拒否

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### フロントエンドからバックエンドへの許可

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

### DNSの許可

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              name: kube-system
      ports:
        - protocol: UDP
          port: 53
```

**参照:** `assets/network-policy-template.yaml` を参照

## RBAC設定

### Role（Namespace スコープ）

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
```

### ClusterRole（クラスター全体）

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "watch", "list"]
```

### RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: production
subjects:
  - kind: User
    name: jane
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: default
    namespace: production
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**参照:** `references/rbac-patterns.md` を参照

## Pod Security Context

### 制限付きPod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: myapp:1.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

## OPA Gatekeeperによるポリシー適用

### ConstraintTemplate

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels
        violation[{"msg": msg, "details": {"missing_labels": missing}}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided
          count(missing) > 0
          msg := sprintf("missing required labels: %v", [missing])
        }
```

### Constraint

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: require-app-label
spec:
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
  parameters:
    labels: ["app", "environment"]
```

## Service Meshセキュリティ（Istio）

### PeerAuthentication（mTLS）

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

### AuthorizationPolicy

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend
  namespace: production
spec:
  selector:
    matchLabels:
      app: backend
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/production/sa/frontend"]
```

## ベストプラクティス

1. **Pod Security Standards**をNamespaceレベルで実装する
2. ネットワークセグメンテーションに**NetworkPolicy**を使用する
3. すべてのサービスアカウントに**最小権限のRBAC**を適用する
4. **アドミッションコントロール**（OPA Gatekeeper/Kyverno）を有効にする
5. **コンテナをnon-rootで実行**する
6. **読み取り専用ルートファイルシステム**を使用する
7. 必要でない限り**すべてのcapabilityを削除**する
8. **リソースクォータ**とリミットレンジを実装する
9. セキュリティイベントの**監査ログ**を有効にする
10. イメージの**定期的なセキュリティスキャン**を実施する

## コンプライアンスフレームワーク

### CIS Kubernetes Benchmark

- RBAC認可を使用する
- 監査ログを有効にする
- Pod Security Standardsを使用する
- NetworkPolicyを設定する
- 保存時のSecret暗号化を実装する
- ノード認証を有効にする

### NISTサイバーセキュリティフレームワーク

- 多層防御を実装する
- ネットワークセグメンテーションを使用する
- セキュリティ監視を設定する
- アクセス制御を実装する
- ログと監視を有効にする

## トラブルシューティング

**NetworkPolicyが動作しない場合:**

```bash
# Check if CNI supports NetworkPolicy
kubectl get nodes -o wide
kubectl describe networkpolicy <name>
```

**RBAC権限拒否の場合:**

```bash
# Check effective permissions
kubectl auth can-i list pods --as system:serviceaccount:default:my-sa
kubectl auth can-i '*' '*' --as system:serviceaccount:default:my-sa
```

## 参照ファイル

- `assets/network-policy-template.yaml` - NetworkPolicyの例
- `assets/pod-security-template.yaml` - Podセキュリティポリシー
- `references/rbac-patterns.md` - RBAC設定パターン

## 関連スキル

- `k8s-manifest-generator` - セキュアなマニフェストの作成
- `gitops-workflow` - ポリシーの自動デプロイ
