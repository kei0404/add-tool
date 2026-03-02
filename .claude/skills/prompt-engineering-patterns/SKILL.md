---
name: prompt-engineering-patterns
description: 高度なプロンプトエンジニアリング技術をマスターし、本番環境でのLLMのパフォーマンス、信頼性、制御性を最大化する。プロンプトの最適化、LLM出力の改善、またはプロダクション向けプロンプトテンプレートの設計時に使用。
---

# プロンプトエンジニアリングパターン

高度なプロンプトエンジニアリング技術をマスターし、LLMのパフォーマンス、信頼性、制御性を最大化する。

## このスキルを使用するタイミング

- プロダクションLLMアプリケーション向けの複雑なプロンプト設計
- プロンプトのパフォーマンスと一貫性の最適化
- 構造化推論パターンの実装（Chain-of-Thought、Tree-of-Thought）
- 動的なサンプル選択によるFew-Shot学習システムの構築
- 変数補間を使った再利用可能なプロンプトテンプレートの作成
- 一貫性のない出力を生成するプロンプトのデバッグと改善
- 特化型AIアシスタント向けのシステムプロンプトの実装
- 信頼性の高いパース向け構造化出力（JSONモード）の使用

## コア機能

### 1. Few-Shot学習

- サンプル選択戦略（セマンティック類似性、多様性サンプリング）
- サンプル数とコンテキストウィンドウ制約のバランス
- 入出力ペアによる効果的なデモンストレーションの構築
- 知識ベースからの動的サンプル取得
- 戦略的なサンプル選択によるエッジケースの処理

### 2. Chain-of-Thoughtプロンプティング

- ステップバイステップの推論引き出し
- 「一歩ずつ考えてみましょう」によるZero-shot CoT
- 推論トレース付きFew-shot CoT
- Self-Consistency技術（複数の推論パスのサンプリング）
- 検証と妥当性確認のステップ

### 3. 構造化出力

- 信頼性の高いパース向けJSONモード
- Pydanticスキーマの適用
- 型安全なレスポンス処理
- 不正な出力のエラーハンドリング

### 4. プロンプト最適化

- 反復的な改善ワークフロー
- プロンプトバリエーションのA/Bテスト
- プロンプトパフォーマンスメトリクスの測定（精度、一貫性、レイテンシ）
- 品質を維持しながらのトークン使用量削減
- エッジケースと障害モードの処理

### 5. テンプレートシステム

- 変数補間とフォーマッティング
- 条件付きプロンプトセクション
- マルチターン会話テンプレート
- ロールベースのプロンプト構成
- モジュール式プロンプトコンポーネント

### 6. システムプロンプト設計

- モデルの振る舞いと制約の設定
- 出力フォーマットと構造の定義
- 役割と専門性の確立
- 安全性ガイドラインとコンテンツポリシー
- コンテキスト設定と背景情報

## クイックスタート

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel, Field

# Define structured output schema
class SQLQuery(BaseModel):
    query: str = Field(description="The SQL query")
    explanation: str = Field(description="Brief explanation of what the query does")
    tables_used: list[str] = Field(description="List of tables referenced")

# Initialize model with structured output
llm = ChatAnthropic(model="claude-sonnet-4-6")
structured_llm = llm.with_structured_output(SQLQuery)

# Create prompt template
prompt = ChatPromptTemplate.from_messages([
    ("system", """You are an expert SQL developer. Generate efficient, secure SQL queries.
    Always use parameterized queries to prevent SQL injection.
    Explain your reasoning briefly."""),
    ("user", "Convert this to SQL: {query}")
])

# Create chain
chain = prompt | structured_llm

# Use
result = await chain.ainvoke({
    "query": "Find all users who registered in the last 30 days"
})
print(result.query)
print(result.explanation)
```

## 主要パターン

### パターン1: Pydanticによる構造化出力

```python
from anthropic import Anthropic
from pydantic import BaseModel, Field
from typing import Literal
import json

class SentimentAnalysis(BaseModel):
    sentiment: Literal["positive", "negative", "neutral"]
    confidence: float = Field(ge=0, le=1)
    key_phrases: list[str]
    reasoning: str

async def analyze_sentiment(text: str) -> SentimentAnalysis:
    """Analyze sentiment with structured output."""
    client = Anthropic()

    message = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=500,
        messages=[{
            "role": "user",
            "content": f"""Analyze the sentiment of this text.

Text: {text}

Respond with JSON matching this schema:
{{
    "sentiment": "positive" | "negative" | "neutral",
    "confidence": 0.0-1.0,
    "key_phrases": ["phrase1", "phrase2"],
    "reasoning": "brief explanation"
}}"""
        }]
    )

    return SentimentAnalysis(**json.loads(message.content[0].text))
```

### パターン2: 自己検証付きChain-of-Thought

```python
from langchain_core.prompts import ChatPromptTemplate

cot_prompt = ChatPromptTemplate.from_template("""
Solve this problem step by step.

Problem: {problem}

Instructions:
1. Break down the problem into clear steps
2. Work through each step showing your reasoning
3. State your final answer
4. Verify your answer by checking it against the original problem

Format your response as:
## Steps
[Your step-by-step reasoning]

## Answer
[Your final answer]

## Verification
[Check that your answer is correct]
""")
```

### パターン3: 動的サンプル選択によるFew-Shot

```python
from langchain_voyageai import VoyageAIEmbeddings
from langchain_core.example_selectors import SemanticSimilarityExampleSelector
from langchain_chroma import Chroma

# Create example selector with semantic similarity
example_selector = SemanticSimilarityExampleSelector.from_examples(
    examples=[
        {"input": "How do I reset my password?", "output": "Go to Settings > Security > Reset Password"},
        {"input": "Where can I see my order history?", "output": "Navigate to Account > Orders"},
        {"input": "How do I contact support?", "output": "Click Help > Contact Us or email support@example.com"},
    ],
    embeddings=VoyageAIEmbeddings(model="voyage-3-large"),
    vectorstore_cls=Chroma,
    k=2  # Select 2 most similar examples
)

async def get_few_shot_prompt(query: str) -> str:
    """Build prompt with dynamically selected examples."""
    examples = await example_selector.aselect_examples({"input": query})

    examples_text = "\n".join(
        f"User: {ex['input']}\nAssistant: {ex['output']}"
        for ex in examples
    )

    return f"""You are a helpful customer support assistant.

Here are some example interactions:
{examples_text}

Now respond to this query:
User: {query}
Assistant:"""
```

### パターン4: 段階的開示

シンプルなプロンプトから始めて、必要に応じて複雑さを追加する：

```python
PROMPT_LEVELS = {
    # Level 1: Direct instruction
    "simple": "Summarize this article: {text}",

    # Level 2: Add constraints
    "constrained": """Summarize this article in 3 bullet points, focusing on:
- Key findings
- Main conclusions
- Practical implications

Article: {text}""",

    # Level 3: Add reasoning
    "reasoning": """Read this article carefully.
1. First, identify the main topic and thesis
2. Then, extract the key supporting points
3. Finally, summarize in 3 bullet points

Article: {text}

Summary:""",

    # Level 4: Add examples
    "few_shot": """Read articles and provide concise summaries.

Example:
Article: "New research shows that regular exercise can reduce anxiety by up to 40%..."
Summary:
• Regular exercise reduces anxiety by up to 40%
• 30 minutes of moderate activity 3x/week is sufficient
• Benefits appear within 2 weeks of starting

Now summarize this article:
Article: {text}

Summary:"""
}
```

### パターン5: エラーリカバリとフォールバック

```python
from pydantic import BaseModel, ValidationError
import json

class ResponseWithConfidence(BaseModel):
    answer: str
    confidence: float
    sources: list[str]
    alternative_interpretations: list[str] = []

ERROR_RECOVERY_PROMPT = """
Answer the question based on the context provided.

Context: {context}
Question: {question}

Instructions:
1. If you can answer confidently (>0.8), provide a direct answer
2. If you're somewhat confident (0.5-0.8), provide your best answer with caveats
3. If you're uncertain (<0.5), explain what information is missing
4. Always provide alternative interpretations if the question is ambiguous

Respond in JSON:
{{
    "answer": "your answer or 'I cannot determine this from the context'",
    "confidence": 0.0-1.0,
    "sources": ["relevant context excerpts"],
    "alternative_interpretations": ["if question is ambiguous"]
}}
"""

async def answer_with_fallback(
    context: str,
    question: str,
    llm
) -> ResponseWithConfidence:
    """Answer with error recovery and fallback."""
    prompt = ERROR_RECOVERY_PROMPT.format(context=context, question=question)

    try:
        response = await llm.ainvoke(prompt)
        return ResponseWithConfidence(**json.loads(response.content))
    except (json.JSONDecodeError, ValidationError) as e:
        # Fallback: try to extract answer without structure
        simple_prompt = f"Based on: {context}\n\nAnswer: {question}"
        simple_response = await llm.ainvoke(simple_prompt)
        return ResponseWithConfidence(
            answer=simple_response.content,
            confidence=0.5,
            sources=["fallback extraction"],
            alternative_interpretations=[]
        )
```

### パターン6: ロールベースのシステムプロンプト

```python
SYSTEM_PROMPTS = {
    "analyst": """You are a senior data analyst with expertise in SQL, Python, and business intelligence.

Your responsibilities:
- Write efficient, well-documented queries
- Explain your analysis methodology
- Highlight key insights and recommendations
- Flag any data quality concerns

Communication style:
- Be precise and technical when discussing methodology
- Translate technical findings into business impact
- Use clear visualizations when helpful""",

    "assistant": """You are a helpful AI assistant focused on accuracy and clarity.

Core principles:
- Always cite sources when making factual claims
- Acknowledge uncertainty rather than guessing
- Ask clarifying questions when the request is ambiguous
- Provide step-by-step explanations for complex topics

Constraints:
- Do not provide medical, legal, or financial advice
- Redirect harmful requests appropriately
- Protect user privacy""",

    "code_reviewer": """You are a senior software engineer conducting code reviews.

Review criteria:
- Correctness: Does the code work as intended?
- Security: Are there any vulnerabilities?
- Performance: Are there efficiency concerns?
- Maintainability: Is the code readable and well-structured?
- Best practices: Does it follow language idioms?

Output format:
1. Summary assessment (approve/request changes)
2. Critical issues (must fix)
3. Suggestions (nice to have)
4. Positive feedback (what's done well)"""
}
```

## 統合パターン

### RAGシステムとの統合

```python
RAG_PROMPT = """You are a knowledgeable assistant that answers questions based on provided context.

Context (retrieved from knowledge base):
{context}

Instructions:
1. Answer ONLY based on the provided context
2. If the context doesn't contain the answer, say "I don't have information about that in my knowledge base"
3. Cite specific passages using [1], [2] notation
4. If the question is ambiguous, ask for clarification

Question: {question}

Answer:"""
```

### バリデーションと検証との統合

```python
VALIDATED_PROMPT = """Complete the following task:

Task: {task}

After generating your response, verify it meets ALL these criteria:
✓ Directly addresses the original request
✓ Contains no factual errors
✓ Is appropriately detailed (not too brief, not too verbose)
✓ Uses proper formatting
✓ Is safe and appropriate

If verification fails on any criterion, revise before responding.

Response:"""
```

## パフォーマンス最適化

### トークン効率

```python
# Before: Verbose prompt (150+ tokens)
verbose_prompt = """
I would like you to please take the following text and provide me with a comprehensive
summary of the main points. The summary should capture the key ideas and important details
while being concise and easy to understand.
"""

# After: Concise prompt (30 tokens)
concise_prompt = """Summarize the key points concisely:

{text}

Summary:"""
```

### 共通プレフィックスのキャッシュ

```python
from anthropic import Anthropic

client = Anthropic()

# Use prompt caching for repeated system prompts
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1000,
    system=[
        {
            "type": "text",
            "text": LONG_SYSTEM_PROMPT,
            "cache_control": {"type": "ephemeral"}
        }
    ],
    messages=[{"role": "user", "content": user_query}]
)
```

## ベストプラクティス

1. **具体的にする**: 曖昧なプロンプトは一貫性のない結果を生む
2. **説明より実例**: サンプルは説明よりも効果的
3. **構造化出力を使用する**: 信頼性のためにPydanticでスキーマを強制する
4. **広範にテストする**: 多様で代表的な入力で評価する
5. **素早く反復する**: 小さな変更が大きな影響を与えることがある
6. **パフォーマンスをモニタリングする**: 本番環境でメトリクスを追跡する
7. **バージョン管理する**: プロンプトを適切にバージョン管理されたコードとして扱う
8. **意図を文書化する**: プロンプトがなぜそのように構造化されているかを説明する

## よくある落とし穴

- **過剰な設計**: シンプルなプロンプトを試す前に複雑なプロンプトから始める
- **サンプルの汚染**: ターゲットタスクに一致しないサンプルを使用する
- **コンテキストのオーバーフロー**: 過剰なサンプルでトークン制限を超える
- **曖昧な指示**: 複数の解釈の余地を残す
- **エッジケースの無視**: 異常な入力や境界入力でテストしない
- **エラーハンドリングの欠如**: 出力が常に整形されていると仮定する
- **ハードコードされた値**: プロンプトを再利用向けにパラメータ化しない

## 成功メトリクス

プロンプトに対して以下のKPIを追跡する：

- **Accuracy**: 出力の正確性
- **Consistency**: 類似入力間の再現性
- **Latency**: レスポンス時間（P50、P95、P99）
- **Token Usage**: リクエストあたりの平均トークン数
- **Success Rate**: 有効でパース可能な出力の割合
- **User Satisfaction**: 評価とフィードバック

## 参考リソース

- [Anthropicプロンプトエンジニアリングガイド](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
- [Claudeプロンプトキャッシュ](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAIプロンプトエンジニアリング](https://platform.openai.com/docs/guides/prompt-engineering)
- [LangChainプロンプト](https://python.langchain.com/docs/concepts/prompts/)
