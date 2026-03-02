---
name: requesting-code-review
description: タスク完了時、主要機能の実装時、またはmerge前に作業が要件を満たしているか確認するために使用
---

# コードレビューのリクエスト

superpowers:code-reviewer subagentをディスパッチして、問題が連鎖する前にキャッチします。

**基本原則:** 早めにレビュー、頻繁にレビュー。

## レビューをリクエストするタイミング

**必須：**
- subagent駆動開発での各タスクの後
- 主要機能の完了後
- mainへのmerge前

**オプションだが有益：**
- 行き詰まった時（新鮮な視点）
- リファクタリング前（ベースラインチェック）
- 複雑なバグの修正後

## リクエスト方法

**1. git SHAを取得：**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

**2. code-reviewer subagentをディスパッチ：**

Taskツールでsuperpowers:code-reviewerタイプを使用し、`code-reviewer.md`のテンプレートを埋める

**プレースホルダー：**
- `{WHAT_WAS_IMPLEMENTED}` - 構築したもの
- `{PLAN_OR_REQUIREMENTS}` - 何をすべきか
- `{BASE_SHA}` - 開始commit
- `{HEAD_SHA}` - 終了commit
- `{DESCRIPTION}` - 簡潔な要約

**3. フィードバックに対応：**
- Critical（重大）な問題は即座に修正
- Important（重要）な問題は次に進む前に修正
- Minor（軽微）な問題は後で対応
- レビュアーが間違っている場合は反論（理由付き）

## 例

```
[Just completed Task 2: Add verification function]

You: Let me request code review before proceeding.

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | awk '{print $1}')
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch superpowers:code-reviewer subagent]
  WHAT_WAS_IMPLEMENTED: Verification and repair functions for conversation index
  PLAN_OR_REQUIREMENTS: Task 2 from docs/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types

[Subagent returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to proceed

You: [Fix progress indicators]
[Continue to Task 3]
```

## ワークフローとの統合

**Subagent駆動開発：**
- 各タスクの後にレビュー
- 問題が複合化する前にキャッチ
- 次のタスクに進む前に修正

**Executing Plans：**
- 各バッチ（3タスク）の後にレビュー
- フィードバックを受け取り、適用し、続行

**アドホック開発：**
- merge前にレビュー
- 行き詰まった時にレビュー

## 危険信号

**絶対にしてはいけないこと：**
- 「シンプルだから」とレビューをスキップ
- Criticalな問題を無視
- 未修正のImportantな問題のまま進む
- 妥当な技術的フィードバックに対して議論

**レビュアーが間違っている場合：**
- 技術的な理由で反論
- 動作するコード/テストを示す
- 明確化をリクエスト

テンプレートはこちら：requesting-code-review/code-reviewer.md
