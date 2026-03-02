---
name: python-coding
description: このプロジェクトのPythonコーディング規約と環境設定ルール。プロジェクト内でPythonコード（.pyファイル）を書く、編集する、レビューする際に使用してください。仮想環境のセットアップ、PEP8準拠、命名規則、型ヒント、docstringを適用します。
---

# Pythonコーディング規約

## 環境セットアップ

- パッケージのインストールやコードの実行前に、必ずプロジェクトディレクトリ内に仮想環境を作成してください。
- プロジェクトルートで `python3 -m venv .venv` を使用。`source .venv/bin/activate` でアクティベートしてください。
- グローバルPython環境にパッケージをインストールしないでください。
- 最新の安定版Pythonを使用してください。現在のターゲットはPython 3.12.xです。
- 依存関係は `requirements.txt` または `pyproject.toml` で管理してください。バージョンは明示的にピン留めしてください。

## コードスタイル（PEP8）

- PEP8を厳密に遵守してください。4スペースインデント、1行最大79文字（コードは必要に応じて99文字、docstring/コメントは72文字）。
- トップレベルの定義の区切りには空行を使用（2行）、メソッド定義の区切りには（1行）。
- importはファイルの先頭に、グループ分けして配置：標準ライブラリ、サードパーティ、ローカル。1行に1つのimport。

## 命名規則

| 対象 | 規則 | 例 |
|---|---|---|
| 関数、メソッド、変数 | snake_case | `calculate_total`, `user_name` |
| 定数 | UPPER_SNAKE_CASE | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| クラス、例外 | PascalCase | `ImageProcessor`, `ValidationError` |
| モジュール、パッケージ | 短いsnake_case | `utils`, `data_loader` |
| プライベートメンバー | 先頭にアンダースコア | `_internal_cache` |
| "Dunder"メソッド | ダブルアンダースコア | `__init__`, `__repr__` |

その他の命名はすべてPEP8に従います。

## ハードコーディングの禁止

- リテラル値（ファイルパス、URL、認証情報、マジックナンバー）をロジックに直接埋め込まないでください。
- 代わりに定数、設定ファイル、環境変数、または関数の引数を使用してください。

```python
# Bad
timeout = 30
url = "https://api.example.com/v1"

# Good
DEFAULT_TIMEOUT: int = 30  # defined as a module-level constant
API_BASE_URL: str = os.environ.get("API_BASE_URL", "https://api.example.com/v1")
```

## 型ヒントと戻り値の型注釈

- 関数/メソッドの戻り値の型は必ず注釈してください。
- 関数パラメータには型ヒントを使用してください。

```python
def fetch_data(url: str, timeout: int = 30) -> dict[str, Any]:
    ...
```

## Docstring

- すべてのクラスと関数にdocstringを記述してください（Googleスタイル）。

```python
def process_image(path: str, resize: bool = False) -> np.ndarray:
    """Process an image file and return it as a NumPy array.

    Args:
        path: Path to the image file.
        resize: Whether to resize the image to the default dimensions.

    Returns:
        The processed image as a NumPy array.

    Raises:
        FileNotFoundError: If the image file does not exist.
    """
    ...
```

```python
class DataPipeline:
    """Pipeline for loading, transforming, and validating datasets.

    Attributes:
        source: Path to the data source.
        steps: List of transformation steps to apply.
    """

    def __init__(self, source: str, steps: list[str] | None = None) -> None:
        ...
```
