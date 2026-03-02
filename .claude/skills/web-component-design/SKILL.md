---
name: web-component-design
description: React、Vue、Svelteのコンポーネントパターン（CSS-in-JS、コンポジション戦略、再利用可能なコンポーネントアーキテクチャを含む）をマスターします。UIコンポーネントライブラリの構築、コンポーネントAPIの設計、フロントエンドデザインシステムの実装時に使用してください。
---

# Webコンポーネントデザイン

クリーンなコンポジションパターンとスタイリングアプローチを用いた、モダンフレームワークによる再利用可能で保守しやすいUIコンポーネントを構築します。

## このスキルを使うタイミング

- 再利用可能なコンポーネントライブラリやデザインシステムの設計
- 複雑なコンポーネントコンポジションパターンの実装
- CSS-in-JSソリューションの選択と適用
- アクセシブルでレスポンシブなUIコンポーネントの構築
- コードベース全体で一貫したコンポーネントAPIの作成
- レガシーコンポーネントのモダンパターンへのリファクタリング
- Compound ComponentsやRender Propsの実装

## コアコンセプト

### 1. コンポーネントコンポジションパターン

**Compound Components**: 連携して動作する関連コンポーネント

```tsx
// Usage
<Select value={value} onChange={setValue}>
  <Select.Trigger>Choose option</Select.Trigger>
  <Select.Options>
    <Select.Option value="a">Option A</Select.Option>
    <Select.Option value="b">Option B</Select.Option>
  </Select.Options>
</Select>
```

**Render Props**: レンダリングを親に委譲

```tsx
<DataFetcher url="/api/users">
  {({ data, loading, error }) =>
    loading ? <Spinner /> : <UserList users={data} />
  }
</DataFetcher>
```

**Slots（Vue/Svelte）**: 名前付きコンテンツ挿入ポイント

```vue
<template>
  <Card>
    <template #header>Title</template>
    <template #content>Body text</template>
    <template #footer><Button>Action</Button></template>
  </Card>
</template>
```

### 2. CSS-in-JSアプローチ

| ソリューション | アプローチ | 最適な用途 |
| --------------------- | ---------------------- | --------------------------------- |
| **Tailwind CSS** | ユーティリティクラス | 高速プロトタイピング、デザインシステム |
| **CSS Modules** | スコープ付きCSSファイル | 既存CSS、段階的導入 |
| **styled-components** | テンプレートリテラル | React、動的スタイリング |
| **Emotion** | オブジェクト/テンプレートスタイル | 柔軟性、SSR対応 |
| **Vanilla Extract** | ゼロランタイム | パフォーマンス重視のアプリ |

### 3. コンポーネントAPI設計

```tsx
interface ButtonProps {
  variant?: "primary" | "secondary" | "ghost";
  size?: "sm" | "md" | "lg";
  isLoading?: boolean;
  isDisabled?: boolean;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
  children: React.ReactNode;
  onClick?: () => void;
}
```

**原則**:

- セマンティックなprop名を使用する（`loading` ではなく `isLoading`）
- 適切なデフォルト値を提供する
- `children` によるコンポジションをサポートする
- `className` や `style` によるスタイルのオーバーライドを許可する

## クイックスタート：ReactコンポーネントとTailwind

```tsx
import { forwardRef, type ComponentPropsWithoutRef } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@/lib/utils";

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        primary: "bg-blue-600 text-white hover:bg-blue-700",
        secondary: "bg-gray-100 text-gray-900 hover:bg-gray-200",
        ghost: "hover:bg-gray-100 hover:text-gray-900",
      },
      size: {
        sm: "h-8 px-3 text-sm",
        md: "h-10 px-4 text-sm",
        lg: "h-12 px-6 text-base",
      },
    },
    defaultVariants: {
      variant: "primary",
      size: "md",
    },
  },
);

interface ButtonProps
  extends
    ComponentPropsWithoutRef<"button">,
    VariantProps<typeof buttonVariants> {
  isLoading?: boolean;
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, isLoading, children, ...props }, ref) => (
    <button
      ref={ref}
      className={cn(buttonVariants({ variant, size }), className)}
      disabled={isLoading || props.disabled}
      {...props}
    >
      {isLoading && <Spinner className="mr-2 h-4 w-4" />}
      {children}
    </button>
  ),
);
Button.displayName = "Button";
```

## フレームワークパターン

### React: Compound Components

```tsx
import { createContext, useContext, useState, type ReactNode } from "react";

interface AccordionContextValue {
  openItems: Set<string>;
  toggle: (id: string) => void;
}

const AccordionContext = createContext<AccordionContextValue | null>(null);

function useAccordion() {
  const context = useContext(AccordionContext);
  if (!context) throw new Error("Must be used within Accordion");
  return context;
}

export function Accordion({ children }: { children: ReactNode }) {
  const [openItems, setOpenItems] = useState<Set<string>>(new Set());

  const toggle = (id: string) => {
    setOpenItems((prev) => {
      const next = new Set(prev);
      next.has(id) ? next.delete(id) : next.add(id);
      return next;
    });
  };

  return (
    <AccordionContext.Provider value={{ openItems, toggle }}>
      <div className="divide-y">{children}</div>
    </AccordionContext.Provider>
  );
}

Accordion.Item = function AccordionItem({
  id,
  title,
  children,
}: {
  id: string;
  title: string;
  children: ReactNode;
}) {
  const { openItems, toggle } = useAccordion();
  const isOpen = openItems.has(id);

  return (
    <div>
      <button onClick={() => toggle(id)} className="w-full text-left py-3">
        {title}
      </button>
      {isOpen && <div className="pb-3">{children}</div>}
    </div>
  );
};
```

### Vue 3: Composables

```vue
<script setup lang="ts">
import { ref, computed, provide, inject, type InjectionKey } from "vue";

interface TabsContext {
  activeTab: Ref<string>;
  setActive: (id: string) => void;
}

const TabsKey: InjectionKey<TabsContext> = Symbol("tabs");

// Parent component
const activeTab = ref("tab-1");
provide(TabsKey, {
  activeTab,
  setActive: (id: string) => {
    activeTab.value = id;
  },
});

// Child component usage
const tabs = inject(TabsKey);
const isActive = computed(() => tabs?.activeTab.value === props.id);
</script>
```

### Svelte 5: Runes

```svelte
<script lang="ts">
  interface Props {
    variant?: 'primary' | 'secondary';
    size?: 'sm' | 'md' | 'lg';
    onclick?: () => void;
    children: import('svelte').Snippet;
  }

  let { variant = 'primary', size = 'md', onclick, children }: Props = $props();

  const classes = $derived(
    `btn btn-${variant} btn-${size}`
  );
</script>

<button class={classes} {onclick}>
  {@render children()}
</button>
```

## ベストプラクティス

1. **単一責任**: 各コンポーネントは1つのことをうまく行う
2. **Propドリリングの防止**: 深くネストされたデータにはContextを使用する
3. **デフォルトでアクセシブル**: ARIA属性、キーボードサポートを含める
4. **制御/非制御**: 両方のパターンを適切にサポートする
5. **Refの転送**: 親からDOMノードへのアクセスを許可する
6. **メモ化**: コストの高いレンダリングには `React.memo`、`useMemo` を使用する
7. **Error Boundaries**: 失敗する可能性のあるコンポーネントをラップする

## よくある問題

- **Propの爆発**: propが多すぎる場合 — コンポジションを検討する
- **スタイルの競合**: スコープ付きスタイルやCSS Modulesを使用する
- **再レンダリングの連鎖**: React DevToolsでプロファイリングし、適切にメモ化する
- **アクセシビリティの欠如**: スクリーンリーダーとキーボードナビゲーションでテストする
- **バンドルサイズ**: 未使用のコンポーネントバリアントをTree-shakeする

## 参考リソース

- [Reactコンポーネントパターン](https://reactpatterns.com/)
- [Vue Composition APIガイド](https://vuejs.org/guide/reusability/composables.html)
- [Svelteコンポーネントドキュメント](https://svelte.dev/docs/svelte-components)
- [Radix UIプリミティブ](https://www.radix-ui.com/primitives)
- [shadcn/uiコンポーネント](https://ui.shadcn.com/)
