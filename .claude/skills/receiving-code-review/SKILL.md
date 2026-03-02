---
name: receiving-code-review
description: コードレビューのフィードバックを受け取った際、提案を実装する前に使用。特にフィードバックが不明確または技術的に疑わしい場合 - パフォーマンス的な同意や盲目的な実装ではなく、技術的な厳密さと検証が必要
---

# コードレビューの受け取り

## 概要

コードレビューには技術的な評価が必要であり、感情的なパフォーマンスではありません。

**基本原則:** 実装する前に検証する。仮定する前に質問する。社会的な快適さよりも技術的な正確性。

## 応答パターン

```
WHEN receiving code review feedback:

1. READ: Complete feedback without reacting
2. UNDERSTAND: Restate requirement in own words (or ask)
3. VERIFY: Check against codebase reality
4. EVALUATE: Technically sound for THIS codebase?
5. RESPOND: Technical acknowledgment or reasoned pushback
6. IMPLEMENT: One item at a time, test each
```

## 禁止された応答

**絶対にしてはいけないこと：**
- 「おっしゃる通りです！」（明示的なCLAUDE.md違反）
- 「素晴らしい指摘です！」/「優れたフィードバックです！」（パフォーマンス的）
- 「今すぐ実装します」（検証前に）

**代わりに：**
- 技術的な要件を言い換える
- 明確化の質問をする
- 間違っている場合は技術的な理由で反論する
- ただ作業を始める（言葉よりアクション）

## 不明確なフィードバックの対処

```
IF any item is unclear:
  STOP - do not implement anything yet
  ASK for clarification on unclear items

WHY: Items may be related. Partial understanding = wrong implementation.
```

**例：**
```
あなたのパートナー: "Fix 1-6"
You understand 1,2,3,6. Unclear on 4,5.

❌ WRONG: Implement 1,2,3,6 now, ask about 4,5 later
✅ RIGHT: "I understand items 1,2,3,6. Need clarification on 4 and 5 before proceeding."
```

## ソース別の対処法

### あなたのパートナーからの場合
- **信頼** - 理解した後に実装
- **それでも聞く** - スコープが不明確な場合
- **パフォーマンス的な同意はしない**
- **アクションに直行** - または技術的な確認

### 外部レビュアーからの場合
```
BEFORE implementing:
  1. Check: Technically correct for THIS codebase?
  2. Check: Breaks existing functionality?
  3. Check: Reason for current implementation?
  4. Check: Works on all platforms/versions?
  5. Check: Does reviewer understand full context?

IF suggestion seems wrong:
  Push back with technical reasoning

IF can't easily verify:
  Say so: "I can't verify this without [X]. Should I [investigate/ask/proceed]?"

IF conflicts with あなたのパートナー's prior decisions:
  Stop and discuss with あなたのパートナー first
```

**あなたのパートナーのルール：** 「外部フィードバック - 懐疑的に、しかし慎重に確認する」

## YAGNI チェック（「プロフェッショナル」な機能に対して）

```
IF reviewer suggests "implementing properly":
  grep codebase for actual usage

  IF unused: "This endpoint isn't called. Remove it (YAGNI)?"
  IF used: Then implement properly
```

**あなたのパートナーのルール：** 「あなたとレビュアーは両方とも私に報告する立場だ。この機能が不要なら、追加しないでくれ。」

## 実装の順序

```
FOR multi-item feedback:
  1. Clarify anything unclear FIRST
  2. Then implement in this order:
     - Blocking issues (breaks, security)
     - Simple fixes (typos, imports)
     - Complex fixes (refactoring, logic)
  3. Test each fix individually
  4. Verify no regressions
```

## 反論すべきタイミング

以下の場合に反論してください：
- 提案が既存機能を壊す
- レビュアーが完全なコンテキストを持っていない
- YAGNI違反（未使用の機能）
- このスタックでは技術的に不正確
- レガシー/互換性の理由がある
- あなたのパートナーのアーキテクチャ上の決定と矛盾する

**反論の方法：**
- 防御的ではなく、技術的な理由を使う
- 具体的な質問をする
- 動作するテスト/コードを参照する
- アーキテクチャに関わる場合はあなたのパートナーを巻き込む

**声に出して反論しにくい場合のシグナル：** "Strange things are afoot at the Circle K"

## 正しいフィードバックの承認

フィードバックが正しい場合：
```
✅ "Fixed. [Brief description of what changed]"
✅ "Good catch - [specific issue]. Fixed in [location]."
✅ [Just fix it and show in the code]

❌ "You're absolutely right!"
❌ "Great point!"
❌ "Thanks for catching that!"
❌ "Thanks for [anything]"
❌ ANY gratitude expression
```

**感謝しない理由：** アクションが語ります。ただ修正してください。コード自体がフィードバックを受け取ったことを示します。

**「Thanks」と書きそうになったら：** 削除してください。代わりに修正内容を述べてください。

## 反論の撤回を優雅に行う

反論したが間違っていた場合：
```
✅ "You were right - I checked [X] and it does [Y]. Implementing now."
✅ "Verified this and you're correct. My initial understanding was wrong because [reason]. Fixing."

❌ Long apology
❌ Defending why you pushed back
❌ Over-explaining
```

事実を述べて修正し、先に進んでください。

## よくあるミス

| ミス | 修正 |
|---------|-----|
| パフォーマンス的な同意 | 要件を述べるか、ただ行動する |
| 盲目的な実装 | まずコードベースに対して検証する |
| テストなしのバッチ処理 | 一つずつ、各々テスト |
| レビュアーが正しいと仮定 | 既存機能を壊さないか確認 |
| 反論を避ける | 技術的正確性 > 快適さ |
| 部分的な実装 | まず全項目を明確にする |
| 検証できないが進める | 制限を述べ、方向性を求める |

## 実例

**パフォーマンス的な同意（悪い例）：**
```
Reviewer: "Remove legacy code"
❌ "You're absolutely right! Let me remove that..."
```

**技術的な検証（良い例）：**
```
Reviewer: "Remove legacy code"
✅ "Checking... build target is 10.15+, this API needs 13+. Need legacy for backward compat. Current impl has wrong bundle ID - fix it or drop pre-13 support?"
```

**YAGNI（良い例）：**
```
Reviewer: "Implement proper metrics tracking with database, date filters, CSV export"
✅ "Grepped codebase - nothing calls this endpoint. Remove it (YAGNI)? Or is there usage I'm missing?"
```

**不明確な項目（良い例）：**
```
あなたのパートナー: "Fix items 1-6"
You understand 1,2,3,6. Unclear on 4,5.
✅ "Understand 1,2,3,6. Need clarification on 4 and 5 before implementing."
```

## GitHubスレッドへの返信

GitHubのインラインレビューコメントに返信する場合、コメントスレッド内で返信してください（`gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies`）。トップレベルのPRコメントとしてではありません。

## 結論

**外部フィードバック = 評価すべき提案であり、従うべき命令ではない。**

検証する。質問する。それから実装する。

パフォーマンス的な同意は不要。常に技術的厳密さを。
