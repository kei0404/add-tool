---
name: verification-before-completion
description: 作業の完了、修正、またはパスを主張する前に使用 - commitやPR作成前に検証コマンドを実行し、出力を確認してから成功を主張する必要がある。常に主張より先にエビデンスを
---

# 完了前の検証

## 概要

検証なしで作業の完了を主張することは、効率ではなく不誠実です。

**基本原則:** 常にエビデンスが主張より先。

**このルールの文言に違反することは、このルールの精神に違反することです。**

## 絶対のルール

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

このメッセージ内で検証コマンドを実行していなければ、パスしたとは主張できません。

## ゲート関数

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

Skip any step = lying, not verifying
```

## よくある失敗

| 主張 | 必要なもの | 不十分なもの |
|-------|----------|----------------|
| テストがパス | テストコマンドの出力：失敗0件 | 以前の実行、「パスするはず」 |
| Linterがクリーン | Linterの出力：エラー0件 | 部分的なチェック、推定 |
| ビルドが成功 | ビルドコマンド：exit 0 | Linterのパス、ログが良さそう |
| バグ修正済み | 元の症状のテスト：パス | コード変更済み、修正されたと仮定 |
| リグレッションテストが動作 | Red-Greenサイクルを検証済み | テストが1回パス |
| Agentが完了 | VCS diffで変更を確認 | Agentが「成功」と報告 |
| 要件を満たす | 行ごとのチェックリスト | テストがパス |

## 危険信号 - 立ち止まれ

- 「はず」「おそらく」「のように見える」を使っている
- 検証前に満足を表現している（「素晴らしい！」「完璧！」「完了！」など）
- 検証なしでcommit/push/PRしようとしている
- agentの成功レポートを信頼している
- 部分的な検証に頼っている
- 「今回だけ」と考えている
- 疲れていて作業を終わらせたい
- **検証を実行せずに成功を暗示する表現をしている**

## 合理化の防止

| 言い訳 | 現実 |
|--------|---------|
| 「これで動くはず」 | 検証を実行せよ |
| 「自信がある」 | 自信 ≠ エビデンス |
| 「今回だけ」 | 例外なし |
| 「Linterがパスした」 | Linter ≠ コンパイラ |
| 「Agentが成功と言った」 | 独立して検証せよ |
| 「疲れている」 | 疲労 ≠ 言い訳 |
| 「部分的なチェックで十分」 | 部分的は何も証明しない |
| 「言い方が違うからルールは適用されない」 | 文言より精神 |

## 主要パターン

**テスト：**
```
✅ [Run test command] [See: 34/34 pass] "All tests pass"
❌ "Should pass now" / "Looks correct"
```

**リグレッションテスト（TDD Red-Green）：**
```
✅ Write → Run (pass) → Revert fix → Run (MUST FAIL) → Restore → Run (pass)
❌ "I've written a regression test" (without red-green verification)
```

**ビルド：**
```
✅ [Run build] [See: exit 0] "Build passes"
❌ "Linter passed" (linter doesn't check compilation)
```

**要件：**
```
✅ Re-read plan → Create checklist → Verify each → Report gaps or completion
❌ "Tests pass, phase complete"
```

**Agent委譲：**
```
✅ Agent reports success → Check VCS diff → Verify changes → Report actual state
❌ Trust agent report
```

## なぜこれが重要か

24件の失敗記録から：
- あなたのパートナーが「信じられない」と言った - 信頼の崩壊
- 未定義の関数が出荷された - クラッシュの原因
- 欠落した要件が出荷された - 不完全な機能
- 偽の完了に時間を浪費 → 方向転換 → やり直し
- 違反：「誠実さは核心的な価値観。嘘をつけば、交代させられる。」

## 適用するタイミング

**以下の前に必ず：**
- 成功/完了の主張のあらゆるバリエーション
- 満足の表現
- 作業状態についての肯定的な発言
- commit、PR作成、タスク完了
- 次のタスクへの移行
- agentへの委譲

**ルールの適用対象：**
- 正確なフレーズ
- 言い換えや同義語
- 成功の暗示
- 完了/正確性を示唆するあらゆるコミュニケーション

## 結論

**検証にショートカットはない。**

コマンドを実行する。出力を読む。それから結果を主張する。

これは交渉不可です。
