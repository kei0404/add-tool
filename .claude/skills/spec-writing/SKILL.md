---
name: spec-writing
description: プロジェクト仕様、デザインシステム、機能計画を作成したい場合に使用します。「create spec」「plan project」「design system」「plan feature」「write specification」で起動します。
version: 3.0.0
---

# 仕様書作成 v3.0

SPEC.mdをコアファイルとし、参照資料としてオプションの補足ファイルを含む包括的なプロジェクト仕様を生成します。

## 基本原則

**SPEC.mdは常に完全な仕様です。SPEC/ファイルはオプションの参照用補足です。**

```
SPEC.md               # Always created, always self-sufficient
CLAUDE.md             # Generated with spec references

SPEC/                 # Optional, created when user agrees
├── api-reference.md  # Lookup: endpoint schemas, request/response
├── sdk-patterns.md   # Lookup: external SDK usage patterns
└── data-models.md    # Lookup: complex entity schemas
```

主な区別：
- **SPEC.md** = 読むもの（ナラティブ、決定事項、要件）
- **SPEC/*.md** = 参照するもの（スキーマ、SDKパターン、外部APIの詳細）

## 単一の適応型フロー

1つのインタビューフローが以前のQuick/SPEC/DEEPモードを置き換えます：

```
Interview starts
    ↓
Build SPEC.md progressively
    ↓
Hit reference-heavy topic? ──→ Ask: "Create SPEC/[topic].md for lookup?"
    ↓                                    ↓
Continue interview                  User decides (yes/no)
    ↓
Generate SPEC.md + CLAUDE.md
    ↓
If user said yes → Generate SPEC/[topic].md files
```

## インタビューワークフロー

### フェーズ1：ビジョンと課題
- 課題の定義
- ターゲットユーザー
- 成功基準

### フェーズ2：要件
- MVP機能（必須）
- スコープ外（明示的に）
- ユーザーフロー

### フェーズ3：アーキテクチャ
- システムタイプの検出
- アーキテクチャパターン（トレードオフ付きで2〜3の代替案を提示）
- 推奨付きの技術スタック

### フェーズ4：技術スタックの詳細
- フロントエンド（該当する場合）
- バックエンド（該当する場合）
- データベース（該当する場合）
- 推奨付きの選択式で提示

### フェーズ5：デザインとセキュリティ
- ビジュアルデザイン（フロントエンドの場合）
- 認証アプローチ
- 制約とコンプライアンス

### 補足ファイルのプロンプト（インタビュー中）

参照が多いトピックに遭遇した場合：

> 「APIに15のエンドポイントと詳細なスキーマがあります。どうしますか：
> - A) SPEC.mdにインラインで含める（短い参照セクション）
> - B) SPEC/api-reference.mdとして別の参照ファイルを作成する」

補足ファイルを作成するのは以下の場合のみ：
- **参照資料** - 通読するものではなく、参照するもの
- **外部依存関係** - SDKドキュメント、ライブラリパターン、サードパーティAPI

## 推奨オプション付きの提案

推奨オプションを先に提示し、変更を許可：

```
Which package manager?

- A) bun (Recommended) - Fastest, built-in test runner, drop-in npm replacement
- B) pnpm - Fast, strict dependency resolution, good for monorepos
- C) npm - Universal compatibility, no setup needed
- D) yarn - If team already uses it
```

原則：
1. 推奨オプションを先に提示し、簡潔な理由を添える
2. コンテキストに応じた提案（デスクトップアプリ？Tauri vs Electronのトレードオフに言及）
3. 「場合による」ケースを認識する（チームの慣れ、既存のコードベース）
4. エコシステムの変化に追従する

## SPEC.mdの構造

```markdown
# [Project Name]

## Overview
Problem, solution, target users, success criteria.

## Product Requirements
Core features (MVP), future scope, out of scope, user flows.

## Technical Architecture
Tech stack (with rationale), system design diagram, data models, API endpoints.

## System Maps
- Architecture diagram (ASCII)
- Data model relations
- User flow diagrams
- Wireframes (key screens)

## Design System
(If frontend) Colors, typography, components, accessibility.

## File Structure
Project directory layout.

## Development Phases
Phased implementation plan with checkboxes.

## Open Questions
Decisions to make during development.

---

## References
(If supplements exist) Trigger-based links to SPEC/ files.
```

## SPEC.mdと補足ファイルの連携

補足ファイルがある場合、トリガーで参照します：

**インライン（関連セクション内）：**
```markdown
## API Design

**Endpoints overview:**
- `POST /auth/login` - User authentication
- `GET /projects` - List user projects

→ When implementing endpoints, reference `SPEC/api-reference.md` for full request/response schemas.
```

**参照セクション（末尾）：**
```markdown
---

## References

→ When implementing API endpoints: `SPEC/api-reference.md`
→ When using Anthropic SDK: `SPEC/sdk-patterns.md`
```

## CLAUDE.mdの生成

エージェント最適化されたポインターファイル：

```markdown
# [Project Name]

[One-line description]

## Spec Reference

Primary spec: `SPEC.md`

→ When implementing API endpoints: `SPEC/api-reference.md`
→ When using [SDK/Library]: `SPEC/sdk-patterns.md`

## Key Constraints

- [Critical constraint 1 - surfaced from spec]
- [Critical constraint 2]
- [Out of scope reminder]

## Commands

- `[package-manager] run dev` - Start development
- `[package-manager] run test` - Run tests
- `[package-manager] run build` - Production build

## Current Status

→ Check `SPEC.md` → Development Phases section
```

原則：
- 重要な制約を直接表示する（コンテキストの見落としを防ぐ）
- トリガーベースの補足ファイル参照
- 短く — ポインターであり、重複ではない
- ステータスはSPEC.mdを参照（単一の情報源）

## Context7との統合

技術選択の後、関連するドキュメントを取得：

```
1. resolve-library-id for each technology
2. query-docs for setup guides and patterns
3. Include insights in relevant spec files
```

## ベストプラクティス

### インタビューの進め方

- **選択式**: AskUserQuestionのオプションを使用し、自由記述テキストは避ける
- **2〜3の代替案**: 重要な決定では、トレードオフ付きのオプションを提示
- **YAGNI**: 徹底的に簡素化する — 「MVPに本当に必要ですか？」
- **補足ファイルはオンデマンド**: コンテンツが本当に参照が多い場合にのみ提案

### 出力品質

- 具体的で実行可能な内容にする
- データモデルのコード例を含める
- Context7のドキュメントを参照する
- MVPとして現実的なスコープを維持する
- システムマップを含める（アーキテクチャ、データ関係、ユーザーフロー）

## 参照ファイル

### テンプレート
- `references/output-template.md` - SPEC.mdの構造
- `templates/index.template.md`
- `templates/overview.template.md`
- `templates/architecture.template.md`
- `templates/frontend.template.md`
- `templates/backend.template.md`
- `templates/design-system.template.md`
- `templates/api-reference.template.md`
- `templates/cli-reference.template.md`
- `templates/data-models.template.md`
- `templates/security.template.md`

### リファレンス
- `references/interview-questions.md` - 推奨付き質問バンク
- `references/spec-folder-template.md` - 補足ファイル構造ガイド

### 例
- `examples/web-app-spec.md`
- `examples/cli-spec.md`
- `examples/api-spec.md`
- `examples/library-spec.md`

## 関連コマンド

- `/spec` - プロジェクト仕様を生成
- `/feature` - 機能仕様を生成
- `/design` - デザインシステム仕様を生成
- `/sync` - コードベースの変更と仕様を同期（git対応）

## 他のスキルとの統合

### feature-dev

仕様作成後、feature-devエージェントを使用：
1. `code-explorer` - 既存パターンの分析
2. `code-architect` - 実装の設計
3. `code-reviewer` - 実装のレビュー

### frontend-design

設計仕様を使用して、仕様に従ったコンポーネントを実装します。
