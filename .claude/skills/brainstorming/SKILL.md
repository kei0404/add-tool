---
name: brainstorming
description: "クリエイティブな作業の前に必ず使用してください - 機能の作成、コンポーネントの構築、機能の追加、動作の変更など。実装前にユーザーの意図、要件、設計を探ります。"
---

# アイデアをデザインに変える

## 概要

自然な協力的対話を通じて、アイデアを完全な設計と仕様に仕上げる手助けをします。

まず現在のプロジェクトのコンテキストを理解し、次にアイデアを洗練するために一度に1つずつ質問します。何を構築するか理解したら、設計を提示してユーザーの承認を得ます。

<HARD-GATE>
設計を提示し、ユーザーが承認するまで、実装スキルの呼び出し、コードの記述、プロジェクトのスキャフォールディング、その他いかなる実装アクションも行ってはいけません。これは、どんなに簡単に見えるプロジェクトにもすべて適用されます。
</HARD-GATE>

## アンチパターン：「これはデザインが不要なほど簡単だ」

すべてのプロジェクトがこのプロセスを経ます。TODOリスト、単一関数のユーティリティ、設定変更 — すべてです。「簡単な」プロジェクトこそ、検証されていない仮定が最も無駄な作業を引き起こします。設計は短くても構いません（本当に簡単なプロジェクトなら数行で）が、必ず提示して承認を得てください。

## チェックリスト

以下の各項目のタスクを作成し、順番に完了する必要があります：

1. **プロジェクトのコンテキストを調査する** — ファイル、ドキュメント、最近のcommitを確認
2. **明確化の質問をする** — 一度に1つずつ、目的・制約・成功基準を理解する
3. **2〜3のアプローチを提案する** — トレードオフと推奨案を含めて
4. **設計を提示する** — 複雑さに応じたセクションで、各セクション後にユーザーの承認を得る
5. **設計ドキュメントを書く** — `docs/plans/YYYY-MM-DD-<topic>-design.md` に保存しcommitする
6. **実装に移行する** — writing-plansスキルを呼び出して実装計画を作成する

## プロセスフロー

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Explore project context" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Invoke writing-plans skill";
}
```

**終了状態はwriting-plansの呼び出しです。** frontend-design、mcp-builder、その他の実装スキルを呼び出してはいけません。brainstormingの後に呼び出す唯一のスキルはwriting-plansです。

## プロセス

**アイデアの理解：**
- まず現在のプロジェクトの状態を確認する（ファイル、ドキュメント、最近のcommit）
- 一度に1つずつ質問してアイデアを洗練する
- 可能であれば選択式の質問を優先するが、自由回答も可
- 1メッセージにつき質問は1つだけ — トピックの深掘りが必要な場合は複数の質問に分ける
- 理解に集中する：目的、制約、成功基準

**アプローチの検討：**
- トレードオフを含む2〜3の異なるアプローチを提案する
- 推奨案とその理由を会話形式で提示する
- 推奨オプションを先に示し、その理由を説明する

**設計の提示：**
- 何を構築するか理解したと確信したら、設計を提示する
- 各セクションを複雑さに応じてスケーリングする：簡単なら数行、複雑なら200〜300語程度
- 各セクションの後に、ここまで問題ないか確認する
- カバーする内容：アーキテクチャ、コンポーネント、データフロー、エラー処理、テスト
- 何かおかしい場合は遠慮なく戻って明確化する

## 設計の後

**ドキュメント化：**
- 検証済みの設計を `docs/plans/YYYY-MM-DD-<topic>-design.md` に書き出す
- 利用可能であればelements-of-style:writing-clearly-and-conciselyスキルを使用する
- 設計ドキュメントをgitにcommitする

**実装：**
- writing-plansスキルを呼び出して詳細な実装計画を作成する
- 他のスキルを呼び出してはいけません。writing-plansが次のステップです。

## 重要な原則

- **一度に1つの質問** - 複数の質問で圧倒しない
- **選択式を優先** - 可能であれば自由回答より答えやすい
- **YAGNIを徹底する** - すべての設計から不要な機能を削除する
- **代替案を検討する** - 決定する前に常に2〜3のアプローチを提案する
- **段階的な検証** - 設計を提示し、次に進む前に承認を得る
- **柔軟に対応する** - 何かおかしい場合は戻って明確化する
