---
name: test-driven-development
description: 機能やバグ修正の実装時、実装コードを書く前に使用
---

# テスト駆動開発 (TDD)

## 概要

まずテストを書く。失敗するのを見る。パスするための最小限のコードを書く。

**基本原則:** テストの失敗を見ていなければ、正しいものをテストしているかどうかわからない。

**ルールの文言に違反することは、ルールの精神に違反することです。**

## 使用するタイミング

**常に：**
- 新機能
- バグ修正
- リファクタリング
- 振る舞いの変更

**例外（あなたのパートナーに確認）：**
- 使い捨てのプロトタイプ
- 生成されたコード
- 設定ファイル

「今回だけTDDをスキップしよう」と考えていますか？止まってください。それは合理化です。

## 絶対のルール

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

テストの前にコードを書いてしまったら？削除してください。最初からやり直してください。

**例外なし：**
- 「参考」として残さない
- テストを書きながら「適応」しない
- それを見ない
- 削除とは削除を意味する

テストから新たに実装してください。以上。

## Red-Green-Refactor

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing test", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

### RED - 失敗するテストを書く

何が起こるべきかを示す最小限のテストを一つ書きます。

<Good>
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
明確な名前、実際の振る舞いをテスト、一つのこと
</Good>

<Bad>
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
曖昧な名前、コードではなくモックをテストしている
</Bad>

**要件：**
- 一つの振る舞い
- 明確な名前
- 実際のコード（不可避でない限りモックを使わない）

### RED検証 - 失敗を見る

**必須。絶対にスキップしない。**

```bash
npm test path/to/test.test.ts
```

確認事項：
- テストが失敗する（エラーではなく）
- 失敗メッセージが期待通り
- 機能が欠けているために失敗する（タイプミスではなく）

**テストがパスする？** 既存の振る舞いをテストしています。テストを修正してください。

**テストがエラーになる？** エラーを修正し、正しく失敗するまで再実行してください。

### GREEN - 最小限のコード

テストをパスするための最もシンプルなコードを書きます。

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
パスするのに十分なだけ
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
過剰設計
</Bad>

テスト以上の機能追加、他のコードのリファクタリング、「改善」をしないでください。

### GREEN検証 - パスを見る

**必須。**

```bash
npm test path/to/test.test.ts
```

確認事項：
- テストがパスする
- 他のテストもパスし続ける
- 出力がクリーン（エラー、警告なし）

**テストが失敗する？** テストではなくコードを修正してください。

**他のテストが失敗する？** 今すぐ修正してください。

### REFACTOR - クリーンアップ

グリーンになった後にのみ：
- 重複を除去
- 名前を改善
- ヘルパーを抽出

テストをグリーンに保つ。振る舞いを追加しない。

### 繰り返し

次の機能のための次の失敗するテスト。

## 良いテスト

| 品質 | 良い | 悪い |
|---------|------|-----|
| **最小限** | 一つのこと。名前に「and」がある？分割する。 | `test('validates email and domain and whitespace')` |
| **明確** | 名前が振る舞いを説明 | `test('test1')` |
| **意図を示す** | 望ましいAPIを実演 | コードが何をすべきかを曖昧にする |

## なぜ順序が重要か

**「後でテストを書いて動作を検証する」**

コードの後に書かれたテストは即座にパスします。即座にパスしても何も証明しません：
- 間違ったものをテストしているかもしれない
- 振る舞いではなく実装をテストしているかもしれない
- 忘れたエッジケースを見逃しているかもしれない
- テストがバグをキャッチするのを見たことがない

テストファーストはテストの失敗を見ることを強制し、実際に何かをテストしていることを証明します。

**「すべてのエッジケースを手動でテスト済み」**

手動テストはアドホックです。すべてテストしたと思っていても：
- 何をテストしたかの記録がない
- コード変更時に再実行できない
- プレッシャー下でケースを忘れやすい
- 「試したら動いた」≠ 包括的

自動テストは体系的です。毎回同じように実行されます。

**「X時間の作業を削除するのは無駄」**

サンクコストの誤謬。時間はすでに過ぎています。今の選択肢は：
- 削除してTDDで書き直す（さらにX時間、高い信頼性）
- 残して後からテストを追加（30分、低い信頼性、バグの可能性大）

「無駄」とは信頼できないコードを残すことです。実際のテストなしの動作するコードは技術的負債です。

**「TDDは教条的、実用的であることはアダプトすること」**

TDDこそが実用的です：
- commitの前にバグを見つける（後でデバッグするより速い）
- リグレッションを防ぐ（テストが即座に破綻をキャッチ）
- 振る舞いをドキュメント化（テストがコードの使い方を示す）
- リファクタリングを可能にする（自由に変更、テストが破綻をキャッチ）

「実用的な」ショートカット = 本番でのデバッグ = より遅い。

**「後からのテストでも同じ目標を達成できる - 儀式ではなく精神だ」**

違います。後からのテストは「これは何をするか？」に答えます。先のテストは「これは何をすべきか？」に答えます。

後からのテストは実装に偏ります。構築したものをテストし、要求されたものをテストしません。記憶しているエッジケースを検証し、発見されたものではありません。

先のテストは実装前にエッジケースの発見を強制します。後からのテストはすべてを覚えていたかを検証します（覚えていません）。

30分の後からのテスト ≠ TDD。カバレッジは得られますが、テストが機能する証明を失います。

## よくある合理化

| 言い訳 | 現実 |
|--------|---------|
| 「テストするほどでもない」 | シンプルなコードも壊れます。テストは30秒。 |
| 「後でテストする」 | 即座にパスするテストは何も証明しない。 |
| 「後からのテストでも同じ目標を達成」 | 後からのテスト = 「これは何をするか？」先のテスト = 「これは何をすべきか？」 |
| 「手動でテスト済み」 | アドホック ≠ 体系的。記録なし、再実行不可。 |
| 「X時間の削除は無駄」 | サンクコストの誤謬。未検証コードを残すことが技術的負債。 |
| 「参考として残し、テストから始める」 | 適応してしまう。それは後からのテスト。削除は削除。 |
| 「まず探索が必要」 | 構いません。探索を捨てて、TDDから始める。 |
| 「テストが難しい = 設計が不明確」 | テストに耳を傾ける。テストしにくい = 使いにくい。 |
| 「TDDは遅くなる」 | TDDはデバッグより速い。実用的 = テストファースト。 |
| 「手動テストの方が速い」 | 手動ではエッジケースを証明できない。変更のたびに再テスト。 |
| 「既存コードにテストがない」 | 改善している。既存コードにテストを追加する。 |

## 危険信号 - 立ち止まって最初からやり直す

- テストの前にコード
- 実装後のテスト
- テストが即座にパス
- テストがなぜ失敗したか説明できない
- 「後で」追加されたテスト
- 「今回だけ」と合理化
- 「手動でテスト済み」
- 「後からのテストでも同じ目的を達成」
- 「儀式ではなく精神だ」
- 「参考として残す」または「既存コードを適応」
- 「X時間使ったのに、削除は無駄」
- 「TDDは教条的、私は実用的」
- 「これは違うから...」

**これらすべての意味：コードを削除。TDDで最初からやり直す。**

## 例：バグ修正

**バグ：** 空のメールアドレスが受け入れられる

**RED**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**RED検証**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**GREEN**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**GREEN検証**
```bash
$ npm test
PASS
```

**REFACTOR**
必要に応じて複数フィールドのバリデーションを抽出。

## 検証チェックリスト

作業完了をマークする前に：

- [ ] すべての新しい関数/メソッドにテストがある
- [ ] 実装前に各テストの失敗を見た
- [ ] 各テストが期待される理由（機能欠如、タイプミスではなく）で失敗した
- [ ] 各テストをパスするための最小限のコードを書いた
- [ ] すべてのテストがパス
- [ ] 出力がクリーン（エラー、警告なし）
- [ ] テストが実際のコードを使用（不可避でない限りモックのみ）
- [ ] エッジケースとエラーがカバーされている

すべてのボックスにチェックできない？TDDをスキップした。最初からやり直す。

## 行き詰まった時

| 問題 | 解決策 |
|---------|----------|
| テスト方法がわからない | 望ましいAPIを書く。アサーションから書く。あなたのパートナーに聞く。 |
| テストが複雑すぎる | 設計が複雑すぎる。インターフェースをシンプルにする。 |
| すべてをモックしなければならない | コードの結合度が高すぎる。依存性注入を使う。 |
| テストのセットアップが巨大 | ヘルパーを抽出。まだ複雑？設計をシンプルにする。 |

## デバッグとの統合

バグを見つけたら？それを再現する失敗するテストを書く。TDDサイクルに従う。テストが修正を証明し、リグレッションを防ぐ。

テストなしでバグを修正しない。

## テストのアンチパターン

モックやテストユーティリティを追加する際は、@testing-anti-patterns.md を読んで一般的な落とし穴を避けてください：
- 実際の振る舞いではなくモックの振る舞いをテスト
- 本番クラスにテスト専用メソッドを追加
- 依存関係を理解せずにモック化

## 最終ルール

```
Production code → test exists and failed first
Otherwise → not TDD
```

あなたのパートナーの許可なしに例外はありません。
