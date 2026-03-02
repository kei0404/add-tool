---
name: accessibility-compliance
description: WCAG 2.2準拠のインターフェースをモバイルアクセシビリティ、インクルーシブデザインパターン、支援技術サポートとともに実装します。アクセシビリティ監査、ARIAパターンの実装、スクリーンリーダー対応、インクルーシブなユーザー体験の確保に使用します。
---

# アクセシビリティ準拠

アクセシビリティの実装を習得し、障害を持つユーザーを含むすべての人に対応するインクルーシブな体験を構築します。

## このスキルを使用するタイミング

- WCAG 2.2 Level AAまたはAAA準拠の実装
- スクリーンリーダー対応インターフェースの構築
- インタラクティブコンポーネントへのキーボードナビゲーションの追加
- フォーカス管理とフォーカストラップの実装
- 適切なラベリングを備えたアクセシブルなフォームの作成
- モーション軽減およびハイコントラスト設定のサポート
- モバイルアクセシビリティ機能の構築（iOS VoiceOver、Android TalkBack）
- アクセシビリティ監査の実施と違反の修正

## コア機能

### 1. WCAG 2.2 ガイドライン

- 知覚可能: コンテンツはさまざまな方法で提示できる必要がある
- 操作可能: インターフェースはキーボードおよび支援技術でナビゲート可能である必要がある
- 理解可能: コンテンツと操作が明確である必要がある
- 堅牢: コンテンツは現在および将来の支援技術で動作する必要がある

### 2. ARIAパターン

- ロール: 要素の目的を定義（button, dialog, navigation）
- ステート: 現在の状態を示す（expanded, selected, disabled）
- プロパティ: 関係性と追加情報を記述（labelledby, describedby）
- ライブリージョン: 動的なコンテンツ変更をアナウンス

### 3. キーボードナビゲーション

- フォーカス順序とタブシーケンス
- フォーカスインジケーターと可視フォーカス状態
- キーボードショートカットとホットキー
- モーダルやダイアログのフォーカストラップ

### 4. スクリーンリーダーサポート

- セマンティックHTMLの構造
- 画像の代替テキスト
- 適切な見出し階層
- スキップリンクとランドマーク

### 5. モバイルアクセシビリティ

- タッチターゲットサイズ（最小44x44dp）
- VoiceOverおよびTalkBack互換性
- ジェスチャーの代替手段
- Dynamic Typeサポート

## クイックリファレンス

### WCAG 2.2 達成基準チェックリスト

| Level | 基準    | 説明                                                  |
| ----- | ------- | ----------------------------------------------------- |
| A     | 1.1.1   | テキスト以外のコンテンツにテキスト代替がある          |
| A     | 1.3.1   | 情報と関係性がプログラムで判定可能                    |
| A     | 2.1.1   | すべての機能がキーボードでアクセス可能                |
| A     | 2.4.1   | メインコンテンツへのスキップ機構                      |
| AA    | 1.4.3   | コントラスト比 4.5:1（テキスト）、3:1（大きいテキスト）|
| AA    | 1.4.11  | テキスト以外のコントラスト 3:1                        |
| AA    | 2.4.7   | フォーカスが可視                                      |
| AA    | 2.5.8   | ターゲットサイズ最小 24x24px（2.2で新規追加）         |
| AAA   | 1.4.6   | 強化コントラスト 7:1                                  |
| AAA   | 2.5.5   | ターゲットサイズ最小 44x44px                          |

## 主要パターン

### パターン1: アクセシブルなボタン

```tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "primary" | "secondary";
  isLoading?: boolean;
}

function AccessibleButton({
  children,
  variant = "primary",
  isLoading = false,
  disabled,
  ...props
}: ButtonProps) {
  return (
    <button
      // Disable when loading
      disabled={disabled || isLoading}
      // Announce loading state to screen readers
      aria-busy={isLoading}
      // Describe the button's current state
      aria-disabled={disabled || isLoading}
      className={cn(
        // Visible focus ring
        "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2",
        // Minimum touch target size (44x44px)
        "min-h-[44px] min-w-[44px]",
        variant === "primary" && "bg-primary text-primary-foreground",
        (disabled || isLoading) && "opacity-50 cursor-not-allowed",
      )}
      {...props}
    >
      {isLoading ? (
        <>
          <span className="sr-only">Loading</span>
          <Spinner aria-hidden="true" />
        </>
      ) : (
        children
      )}
    </button>
  );
}
```

### パターン2: アクセシブルなモーダルダイアログ

```tsx
import * as React from "react";
import { FocusTrap } from "@headlessui/react";

interface DialogProps {
  isOpen: boolean;
  onClose: () => void;
  title: string;
  children: React.ReactNode;
}

function AccessibleDialog({ isOpen, onClose, title, children }: DialogProps) {
  const titleId = React.useId();
  const descriptionId = React.useId();

  // Close on Escape key
  React.useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key === "Escape" && isOpen) {
        onClose();
      }
    };
    document.addEventListener("keydown", handleKeyDown);
    return () => document.removeEventListener("keydown", handleKeyDown);
  }, [isOpen, onClose]);

  // Prevent body scroll when open
  React.useEffect(() => {
    if (isOpen) {
      document.body.style.overflow = "hidden";
    }
    return () => {
      document.body.style.overflow = "";
    };
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby={titleId}
      aria-describedby={descriptionId}
    >
      {/* Backdrop */}
      <div
        className="fixed inset-0 bg-black/50"
        aria-hidden="true"
        onClick={onClose}
      />

      {/* Focus trap container */}
      <FocusTrap>
        <div className="fixed inset-0 flex items-center justify-center p-4">
          <div className="bg-background rounded-lg shadow-lg max-w-md w-full p-6">
            <h2 id={titleId} className="text-lg font-semibold">
              {title}
            </h2>
            <div id={descriptionId}>{children}</div>
            <button
              onClick={onClose}
              className="absolute top-4 right-4"
              aria-label="Close dialog"
            >
              <X className="h-4 w-4" />
            </button>
          </div>
        </div>
      </FocusTrap>
    </div>
  );
}
```

### パターン3: アクセシブルなフォーム

```tsx
function AccessibleForm() {
  const [errors, setErrors] = React.useState<Record<string, string>>({});

  return (
    <form aria-describedby="form-errors" noValidate>
      {/* Error summary for screen readers */}
      {Object.keys(errors).length > 0 && (
        <div
          id="form-errors"
          role="alert"
          aria-live="assertive"
          className="bg-destructive/10 border border-destructive p-4 rounded-md mb-4"
        >
          <h2 className="font-semibold text-destructive">
            Please fix the following errors:
          </h2>
          <ul className="list-disc list-inside mt-2">
            {Object.entries(errors).map(([field, message]) => (
              <li key={field}>
                <a href={`#${field}`} className="underline">
                  {message}
                </a>
              </li>
            ))}
          </ul>
        </div>
      )}

      {/* Required field with error */}
      <div className="space-y-2">
        <label htmlFor="email" className="block font-medium">
          Email address
          <span aria-hidden="true" className="text-destructive ml-1">
            *
          </span>
          <span className="sr-only">(required)</span>
        </label>
        <input
          id="email"
          name="email"
          type="email"
          required
          aria-required="true"
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? "email-error" : "email-hint"}
          className={cn(
            "w-full px-3 py-2 border rounded-md",
            errors.email && "border-destructive",
          )}
        />
        {errors.email ? (
          <p id="email-error" className="text-sm text-destructive" role="alert">
            {errors.email}
          </p>
        ) : (
          <p id="email-hint" className="text-sm text-muted-foreground">
            We'll never share your email.
          </p>
        )}
      </div>

      <button type="submit" className="mt-4">
        Submit
      </button>
    </form>
  );
}
```

### パターン4: スキップナビゲーションリンク

```tsx
function SkipLink() {
  return (
    <a
      href="#main-content"
      className={cn(
        // Hidden by default, visible on focus
        "sr-only focus:not-sr-only",
        "focus:absolute focus:top-4 focus:left-4 focus:z-50",
        "focus:bg-background focus:px-4 focus:py-2 focus:rounded-md",
        "focus:ring-2 focus:ring-primary",
      )}
    >
      Skip to main content
    </a>
  );
}

// In layout
function Layout({ children }) {
  return (
    <>
      <SkipLink />
      <header>...</header>
      <nav aria-label="Main navigation">...</nav>
      <main id="main-content" tabIndex={-1}>
        {children}
      </main>
      <footer>...</footer>
    </>
  );
}
```

### パターン5: アナウンス用ライブリージョン

```tsx
function useAnnounce() {
  const [message, setMessage] = React.useState("");

  const announce = React.useCallback(
    (text: string, priority: "polite" | "assertive" = "polite") => {
      setMessage(""); // Clear first to ensure re-announcement
      setTimeout(() => setMessage(text), 100);
    },
    [],
  );

  const Announcer = () => (
    <div
      role="status"
      aria-live="polite"
      aria-atomic="true"
      className="sr-only"
    >
      {message}
    </div>
  );

  return { announce, Announcer };
}

// Usage
function SearchResults({ results, isLoading }) {
  const { announce, Announcer } = useAnnounce();

  React.useEffect(() => {
    if (!isLoading && results) {
      announce(`${results.length} results found`);
    }
  }, [results, isLoading, announce]);

  return (
    <>
      <Announcer />
      <ul>{/* results */}</ul>
    </>
  );
}
```

## カラーコントラスト要件

```typescript
// Contrast ratio utilities
function getContrastRatio(foreground: string, background: string): number {
  const fgLuminance = getLuminance(foreground);
  const bgLuminance = getLuminance(background);
  const lighter = Math.max(fgLuminance, bgLuminance);
  const darker = Math.min(fgLuminance, bgLuminance);
  return (lighter + 0.05) / (darker + 0.05);
}

// WCAG requirements
const CONTRAST_REQUIREMENTS = {
  // Normal text (<18pt or <14pt bold)
  normalText: {
    AA: 4.5,
    AAA: 7,
  },
  // Large text (>=18pt or >=14pt bold)
  largeText: {
    AA: 3,
    AAA: 4.5,
  },
  // UI components and graphics
  uiComponents: {
    AA: 3,
  },
};
```

## ベストプラクティス

1. **セマンティックHTMLを使用する**: 可能な限りARIAよりネイティブ要素を優先する
2. **実際のユーザーでテストする**: ユーザーテストに障害を持つ人を含める
3. **キーボードファースト**: マウスなしで動作するインタラクションを設計する
4. **フォーカススタイルを無効にしない**: 削除せずスタイリングする
5. **テキスト代替を提供する**: すべてのテキスト以外のコンテンツに説明が必要
6. **ズームをサポートする**: コンテンツは200%ズームで動作する必要がある
7. **変更をアナウンスする**: 動的コンテンツにはライブリージョンを使用する
8. **ユーザー設定を尊重する**: prefers-reduced-motionとprefers-contrastを尊重する

## よくある問題

- **alt属性の欠如**: 説明のない画像
- **カラーコントラスト不足**: 背景に対して読みにくいテキスト
- **キーボードトラップ**: コンポーネント内にフォーカスが閉じ込められる
- **ラベルの欠如**: 関連ラベルのないフォーム入力
- **メディアの自動再生**: ユーザーの操作なしに再生されるコンテンツ
- **アクセシブルでないカスタムコントロール**: ネイティブ機能の不十分な再実装
- **スキップリンクの欠如**: 繰り返しコンテンツを回避する手段がない
- **フォーカス順序の問題**: タブ順序が視覚的な順序と一致しない

## テストツール

- **自動化**: axe DevTools、WAVE、Lighthouse
- **手動**: VoiceOver（macOS/iOS）、NVDA/JAWS（Windows）、TalkBack（Android）
- **シミュレーター**: NoCoffee（視覚）、Silktide（各種障害）

## 参考リソース

- [WCAG 2.2 ガイドライン](https://www.w3.org/WAI/WCAG22/quickref/)
- [WAI-ARIA オーサリングプラクティス](https://www.w3.org/WAI/ARIA/apg/)
- [A11y Project チェックリスト](https://www.a11yproject.com/checklist/)
- [Inclusive Components](https://inclusive-components.design/)
- [Deque University](https://dequeuniversity.com/)
