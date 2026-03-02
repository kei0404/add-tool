---
name: subagent-driven-development
description: 現在のセッションで独立したタスクを含む実装計画を実行する場合に使用
---

# Subagent駆動開発

タスクごとに新しいsubagentをディスパッチして計画を実行し、各タスクの後に2段階のレビューを行います：まず仕様準拠レビュー、次にコード品質レビュー。

**基本原則:** タスクごとに新しいsubagent + 2段階レビュー（仕様→品質）= 高品質、高速イテレーション

## 使用するタイミング

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**Executing Plans（並列セッション）との違い：**
- 同じセッション（コンテキストスイッチなし）
- タスクごとに新しいsubagent（コンテキスト汚染なし）
- 各タスク後に2段階レビュー：まず仕様準拠、次にコード品質
- より高速なイテレーション（タスク間のhuman-in-loopなし）

## プロセス

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer subagent asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer subagent implements, tests, commits, self-reviews" [shape=box];
        "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [shape=box];
        "Spec reviewer subagent confirms code matches spec?" [shape=diamond];
        "Implementer subagent fixes spec gaps" [shape=box];
        "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [shape=box];
        "Code quality reviewer subagent approves?" [shape=diamond];
        "Implementer subagent fixes quality issues" [shape=box];
        "Mark task complete in TodoWrite" [shape=box];
    }

    "Read plan, extract all tasks with full text, note context, create TodoWrite" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Dispatch final code reviewer subagent for entire implementation" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Read plan, extract all tasks with full text, note context, create TodoWrite" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer subagent asks questions?";
    "Implementer subagent asks questions?" -> "Answer questions, provide context" [label="yes"];
    "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Implementer subagent asks questions?" -> "Implementer subagent implements, tests, commits, self-reviews" [label="no"];
    "Implementer subagent implements, tests, commits, self-reviews" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)";
    "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" -> "Spec reviewer subagent confirms code matches spec?";
    "Spec reviewer subagent confirms code matches spec?" -> "Implementer subagent fixes spec gaps" [label="no"];
    "Implementer subagent fixes spec gaps" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [label="re-review"];
    "Spec reviewer subagent confirms code matches spec?" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="yes"];
    "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" -> "Code quality reviewer subagent approves?";
    "Code quality reviewer subagent approves?" -> "Implementer subagent fixes quality issues" [label="no"];
    "Implementer subagent fixes quality issues" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="re-review"];
    "Code quality reviewer subagent approves?" -> "Mark task complete in TodoWrite" [label="yes"];
    "Mark task complete in TodoWrite" -> "More tasks remain?";
    "More tasks remain?" -> "Dispatch implementer subagent (./implementer-prompt.md)" [label="yes"];
    "More tasks remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];
    "Dispatch final code reviewer subagent for entire implementation" -> "Use superpowers:finishing-a-development-branch";
}
```

## プロンプトテンプレート

- `./implementer-prompt.md` - 実装者subagentのディスパッチ
- `./spec-reviewer-prompt.md` - 仕様準拠レビュアーsubagentのディスパッチ
- `./code-quality-reviewer-prompt.md` - コード品質レビュアーsubagentのディスパッチ

## ワークフロー例

```
You: I'm using Subagent-Driven Development to execute this plan.

[Read plan file once: docs/plans/feature-plan.md]
[Extract all 5 tasks with full text and context]
[Create TodoWrite with all tasks]

Task 1: Hook installation script

[Get Task 1 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: "Before I begin - should the hook be installed at user or system level?"

You: "User level (~/.config/superpowers/hooks/)"

Implementer: "Got it. Implementing now..."
[Later] Implementer:
  - Implemented install-hook command
  - Added tests, 5/5 passing
  - Self-review: Found I missed --force flag, added it
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ✅ Spec compliant - all requirements met, nothing extra

[Get git SHAs, dispatch code quality reviewer]
Code reviewer: Strengths: Good test coverage, clean. Issues: None. Approved.

[Mark Task 1 complete]

Task 2: Recovery modes

[Get Task 2 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: [No questions, proceeds]
Implementer:
  - Added verify/repair modes
  - 8/8 tests passing
  - Self-review: All good
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ❌ Issues:
  - Missing: Progress reporting (spec says "report every 100 items")
  - Extra: Added --json flag (not requested)

[Implementer fixes issues]
Implementer: Removed --json flag, added progress reporting

[Spec reviewer reviews again]
Spec reviewer: ✅ Spec compliant now

[Dispatch code quality reviewer]
Code reviewer: Strengths: Solid. Issues (Important): Magic number (100)

[Implementer fixes]
Implementer: Extracted PROGRESS_INTERVAL constant

[Code reviewer reviews again]
Code reviewer: ✅ Approved

[Mark Task 2 complete]

...

[After all tasks]
[Dispatch final code-reviewer]
Final reviewer: All requirements met, ready to merge

Done!
```

## メリット

**手動実行との比較：**
- subagentは自然にTDDに従う
- タスクごとに新しいコンテキスト（混乱なし）
- 並列安全（subagent同士が干渉しない）
- subagentが質問できる（作業前と作業中の両方）

**Executing Plansとの比較：**
- 同じセッション（引き継ぎなし）
- 継続的な進捗（待機なし）
- レビューチェックポイントが自動

**効率性の向上：**
- ファイル読み取りオーバーヘッドなし（コントローラーが全テキストを提供）
- コントローラーが必要なコンテキストを正確にキュレーション
- subagentが事前に完全な情報を取得
- 質問が作業前に（作業後ではなく）浮上

**品質ゲート：**
- セルフレビューが引き渡し前に問題をキャッチ
- 2段階レビュー：仕様準拠、次にコード品質
- レビューループが修正の実効性を保証
- 仕様準拠が過剰/過少な実装を防止
- コード品質が実装の品質を保証

**コスト：**
- subagent呼び出しが増加（タスクごとに実装者 + レビュアー2名）
- コントローラーの準備作業が増加（全タスクの事前抽出）
- レビューループがイテレーションを追加
- ただし問題を早期にキャッチ（後でデバッグするより安価）

## 危険信号

**絶対にしてはいけないこと：**
- ユーザーの明示的な同意なしにmain/masterブランチで実装を開始する
- レビュー（仕様準拠またはコード品質）をスキップする
- 未修正の問題のまま進める
- 複数の実装subagentを並列でディスパッチする（競合の原因）
- subagentにplanファイルを読ませる（代わりに全テキストを提供する）
- シーンセッティングのコンテキストをスキップする（subagentにはタスクの位置づけの理解が必要）
- subagentの質問を無視する（進行させる前に回答する）
- 仕様準拠で「まあまあ」を受け入れる（仕様レビュアーが問題を発見 = 完了ではない）
- レビューループをスキップする（レビュアーが問題発見 = 実装者が修正 = 再レビュー）
- 実装者のセルフレビューを実際のレビューの代替にする（両方必要）
- **仕様準拠が✅になる前にコード品質レビューを開始する**（順序が逆）
- いずれかのレビューに未解決の問題がある状態で次のタスクに進む

**subagentが質問した場合：**
- 明確かつ完全に回答する
- 必要に応じて追加のコンテキストを提供する
- 実装を急がせない

**レビュアーが問題を発見した場合：**
- 実装者（同じsubagent）が修正する
- レビュアーが再度レビューする
- 承認されるまで繰り返す
- 再レビューをスキップしない

**subagentがタスクに失敗した場合：**
- 具体的な指示を含む修正subagentをディスパッチする
- 手動で修正しようとしない（コンテキスト汚染）

## 統合

**必要なワークフロースキル：**
- **superpowers:using-git-worktrees** - 必須：開始前に隔離されたワークスペースをセットアップ
- **superpowers:writing-plans** - このスキルが実行する計画を作成
- **superpowers:requesting-code-review** - レビュアーsubagent用のコードレビューテンプレート
- **superpowers:finishing-a-development-branch** - 全タスク完了後の開発完了

**subagentが使用すべきスキル：**
- **superpowers:test-driven-development** - subagentが各タスクでTDDに従う

**代替ワークフロー：**
- **superpowers:executing-plans** - 同一セッション実行ではなく並列セッションの場合に使用
