---
name: writing-plans
description: 仕様や要件がある複数ステップのタスクに対して、コードを書く前に使用してください
---

# 実装計画の作成

## 概要

コードベースについてゼロコンテキストで、センスも疑わしいエンジニアを想定して、包括的な実装計画を作成します。各タスクに必要なすべての情報を文書化してください：どのファイルを触るか、コード、テスト、確認が必要なドキュメント、テスト方法。計画全体を小さなタスクに分割して渡してください。DRY。YAGNI。TDD。頻繁なcommit。

相手はスキルのある開発者ですが、私たちのツールセットや問題領域についてほぼ何も知らないと想定してください。また、良いテスト設計についてあまり詳しくないと想定してください。

**開始時に宣言:** 「writing-plansスキルを使用して実装計画を作成します。」

**コンテキスト:** これは専用のworktree（brainstormingスキルで作成）で実行する必要があります。

**計画の保存先:** `docs/plans/YYYY-MM-DD-<feature-name>.md`

## 小さなタスクの粒度

**各ステップは1つのアクション（2〜5分）：**
- 「失敗するテストを書く」- ステップ
- 「実行して失敗することを確認する」- ステップ
- 「テストを通すための最小限のコードを実装する」- ステップ
- 「テストを実行して通ることを確認する」- ステップ
- 「commitする」- ステップ

## 計画ドキュメントのヘッダー

**すべての計画はこのヘッダーで始める必要があります：**

```markdown
# [Feature Name] Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

## タスク構造

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

**Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

**Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## 注意事項
- 常に正確なファイルパスを記載する
- 計画には完全なコードを含める（「バリデーションを追加」のような曖昧な表現はしない）
- 正確なコマンドと期待される出力を記載する
- 関連するスキルを @ 構文で参照する
- DRY、YAGNI、TDD、頻繁なcommit

## 実行への引き継ぎ

計画を保存した後、実行方法の選択肢を提示してください：

**「計画が完了し、`docs/plans/<filename>.md` に保存されました。2つの実行オプションがあります：**

**1. サブエージェント駆動（このセッション）** - タスクごとに新しいサブエージェントを起動し、タスク間でレビュー、高速なイテレーション

**2. 並列セッション（別セッション）** - 新しいセッションでexecuting-plansを使用、チェックポイント付きのバッチ実行

**どちらのアプローチにしますか？」**

**サブエージェント駆動を選択した場合：**
- **必須サブスキル:** superpowers:subagent-driven-developmentを使用
- このセッションに留まる
- タスクごとに新しいサブエージェント + コードレビュー

**並列セッションを選択した場合：**
- worktreeで新しいセッションを開くよう案内する
- **必須サブスキル:** 新しいセッションでsuperpowers:executing-plansを使用
