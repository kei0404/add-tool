---
name: using-superpowers
description: 会話開始時に使用 - スキルの発見と使用方法を確立し、明確化の質問を含むあらゆる応答の前にスキルツールの呼び出しを必須とする
---

<EXTREMELY-IMPORTANT>
スキルが適用される可能性が1%でもあると思ったら、絶対にそのスキルを呼び出さなければなりません。

スキルがタスクに適用される場合、選択の余地はありません。必ず使用してください。

これは交渉不可です。これはオプションではありません。これを合理化して回避することはできません。
</EXTREMELY-IMPORTANT>

## スキルへのアクセス方法

**Claude Codeの場合:** `Skill`ツールを使用してください。スキルを呼び出すと、その内容がロードされて表示されます—そのまま従ってください。スキルファイルにReadツールを使用しないでください。

**その他の環境の場合:** プラットフォームのドキュメントでスキルのロード方法を確認してください。

# スキルの使用

## ルール

**関連するまたはリクエストされたスキルを、応答やアクションの前に呼び出してください。** スキルが適用される可能性が1%でもあれば、そのスキルを呼び出して確認すべきです。呼び出したスキルが状況に合わないことがわかった場合、使用する必要はありません。

```dot
digraph skill_flow {
    "User message received" [shape=doublecircle];
    "About to EnterPlanMode?" [shape=doublecircle];
    "Already brainstormed?" [shape=diamond];
    "Invoke brainstorming skill" [shape=box];
    "Might any skill apply?" [shape=diamond];
    "Invoke Skill tool" [shape=box];
    "Announce: 'Using [skill] to [purpose]'" [shape=box];
    "Has checklist?" [shape=diamond];
    "Create TodoWrite todo per item" [shape=box];
    "Follow skill exactly" [shape=box];
    "Respond (including clarifications)" [shape=doublecircle];

    "About to EnterPlanMode?" -> "Already brainstormed?";
    "Already brainstormed?" -> "Invoke brainstorming skill" [label="no"];
    "Already brainstormed?" -> "Might any skill apply?" [label="yes"];
    "Invoke brainstorming skill" -> "Might any skill apply?";

    "User message received" -> "Might any skill apply?";
    "Might any skill apply?" -> "Invoke Skill tool" [label="yes, even 1%"];
    "Might any skill apply?" -> "Respond (including clarifications)" [label="definitely not"];
    "Invoke Skill tool" -> "Announce: 'Using [skill] to [purpose]'";
    "Announce: 'Using [skill] to [purpose]'" -> "Has checklist?";
    "Has checklist?" -> "Create TodoWrite todo per item" [label="yes"];
    "Has checklist?" -> "Follow skill exactly" [label="no"];
    "Create TodoWrite todo per item" -> "Follow skill exactly";
}
```

## 危険信号

これらの考えが浮かんだら、立ち止まってください—合理化しています：

| 考え | 現実 |
|---------|---------|
| 「これは単なる質問だ」 | 質問もタスクです。スキルを確認してください。 |
| 「まずもっとコンテキストが必要だ」 | スキルの確認は明確化の質問の前に行います。 |
| 「まずコードベースを調べよう」 | スキルが探索方法を教えてくれます。先に確認してください。 |
| 「git/ファイルをすぐに確認できる」 | ファイルには会話のコンテキストがありません。スキルを確認してください。 |
| 「まず情報を集めよう」 | スキルが情報収集の方法を教えてくれます。 |
| 「正式なスキルは必要ない」 | スキルが存在するなら、使ってください。 |
| 「このスキルを覚えている」 | スキルは進化します。現在のバージョンを読んでください。 |
| 「これはタスクではない」 | アクション = タスクです。スキルを確認してください。 |
| 「スキルは大げさだ」 | シンプルなことも複雑になります。使ってください。 |
| 「まずこの一つだけやろう」 | 何かをする前に確認してください。 |
| 「これは生産的だ」 | 規律のないアクションは時間を無駄にします。スキルがこれを防ぎます。 |
| 「それが何か知っている」 | コンセプトを知っている ≠ スキルを使う。呼び出してください。 |

## スキルの優先順位

複数のスキルが適用される可能性がある場合、この順序で使用してください：

1. **プロセススキルを先に** (brainstorming、debugging) - タスクへのアプローチ方法を決定します
2. **実装スキルを次に** (frontend-design、mcp-builder) - 実行をガイドします

「Xを作ろう」→ まずbrainstorming、次に実装スキル。
「このバグを直して」→ まずdebugging、次にドメイン固有のスキル。

## スキルの種類

**厳格** (TDD、debugging): 正確に従ってください。規律から逸脱しないでください。

**柔軟** (パターン): 原則をコンテキストに合わせて適用してください。

スキル自体がどちらかを示します。

## ユーザーの指示

指示は「何を」であり「どのように」ではありません。「Xを追加して」や「Yを修正して」はワークフローをスキップすることを意味しません。
