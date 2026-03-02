---
name: mobile-ios-design
description: iOS Human Interface GuidelinesとSwiftUIパターンをマスターし、ネイティブiOSアプリを構築します。iOSインターフェースの設計、SwiftUIビューの実装、AppleのデザインガイドラインへApp準拠時に使用してください。
---

# iOSモバイルデザイン

iOS Human Interface Guidelines（HIG）とSwiftUIパターンをマスターし、Appleプラットフォームに馴染む洗練されたネイティブiOSアプリケーションを構築します。

## このスキルを使うタイミング

- Apple HIGに従ったiOSアプリインターフェースの設計
- SwiftUIビューとレイアウトの構築
- iOSナビゲーションパターンの実装（NavigationStack、TabView、sheets）
- iPhoneとiPad向けの適応型レイアウトの作成
- SF Symbolsとシステムタイポグラフィの使用
- アクセシブルなiOSインターフェースの構築
- iOS固有のジェスチャーとインタラクションの実装
- Dynamic TypeとDark Modeへの対応

## コアコンセプト

### 1. Human Interface Guidelinesの原則

**明快さ**: コンテンツは読みやすく、アイコンは正確で、装飾は控えめ
**従順さ**: UIはコンテンツの理解を助け、それと競合しない
**深度**: 視覚的なレイヤーとモーションが階層を伝え、ナビゲーションを可能にする

**プラットフォームの考慮事項：**

- **iOS**: タッチファースト、コンパクトなディスプレイ、縦向き
- **iPadOS**: より大きなキャンバス、マルチタスキング、ポインタサポート
- **visionOS**: 空間コンピューティング、目/手の入力

### 2. SwiftUIレイアウトシステム

**スタックベースのレイアウト：**

```swift
// Vertical stack with alignment
VStack(alignment: .leading, spacing: 12) {
    Text("Title")
        .font(.headline)
    Text("Subtitle")
        .font(.subheadline)
        .foregroundStyle(.secondary)
}

// Horizontal stack with flexible spacing
HStack {
    Image(systemName: "star.fill")
    Text("Featured")
    Spacer()
    Text("View All")
        .foregroundStyle(.blue)
}
```

**グリッドレイアウト：**

```swift
// Adaptive grid that fills available width
LazyVGrid(columns: [
    GridItem(.adaptive(minimum: 150, maximum: 200))
], spacing: 16) {
    ForEach(items) { item in
        ItemCard(item: item)
    }
}

// Fixed column grid
LazyVGrid(columns: [
    GridItem(.flexible()),
    GridItem(.flexible()),
    GridItem(.flexible())
], spacing: 12) {
    ForEach(items) { item in
        ItemThumbnail(item: item)
    }
}
```

### 3. ナビゲーションパターン

**NavigationStack（iOS 16以降）：**

```swift
struct ContentView: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            List(items) { item in
                NavigationLink(value: item) {
                    ItemRow(item: item)
                }
            }
            .navigationTitle("Items")
            .navigationDestination(for: Item.self) { item in
                ItemDetailView(item: item)
            }
        }
    }
}
```

**TabView（iOS 18以降）：**

```swift
struct MainTabView: View {
    @State private var selectedTab = 0

    var body: some View {
        TabView(selection: $selectedTab) {
            Tab("Home", systemImage: "house", value: 0) {
                HomeView()
            }

            Tab("Search", systemImage: "magnifyingglass", value: 1) {
                SearchView()
            }

            Tab("Profile", systemImage: "person", value: 2) {
                ProfileView()
            }
        }
    }
}
```

### 4. システム統合

**SF Symbols：**

```swift
// Basic symbol
Image(systemName: "heart.fill")
    .foregroundStyle(.red)

// Symbol with rendering mode
Image(systemName: "cloud.sun.fill")
    .symbolRenderingMode(.multicolor)

// Variable symbol (iOS 16+)
Image(systemName: "speaker.wave.3.fill", variableValue: volume)

// Symbol effect (iOS 17+)
Image(systemName: "bell.fill")
    .symbolEffect(.bounce, value: notificationCount)
```

**Dynamic Type：**

```swift
// Use semantic fonts
Text("Headline")
    .font(.headline)

Text("Body text that scales with user preferences")
    .font(.body)

// Custom font that respects Dynamic Type
Text("Custom")
    .font(.custom("Avenir", size: 17, relativeTo: .body))
```

### 5. ビジュアルデザイン

**カラーとマテリアル：**

```swift
// Semantic colors that adapt to light/dark mode
Text("Primary")
    .foregroundStyle(.primary)
Text("Secondary")
    .foregroundStyle(.secondary)

// System materials for blur effects
Rectangle()
    .fill(.ultraThinMaterial)
    .frame(height: 100)

// Vibrant materials for overlays
Text("Overlay")
    .padding()
    .background(.regularMaterial, in: RoundedRectangle(cornerRadius: 12))
```

**シャドウと奥行き：**

```swift
// Standard card shadow
RoundedRectangle(cornerRadius: 16)
    .fill(.background)
    .shadow(color: .black.opacity(0.1), radius: 8, y: 4)

// Elevated appearance
.shadow(radius: 2, y: 1)
.shadow(radius: 8, y: 4)
```

## クイックスタートコンポーネント

```swift
import SwiftUI

struct FeatureCard: View {
    let title: String
    let description: String
    let systemImage: String

    var body: some View {
        HStack(spacing: 16) {
            Image(systemName: systemImage)
                .font(.title)
                .foregroundStyle(.blue)
                .frame(width: 44, height: 44)
                .background(.blue.opacity(0.1), in: Circle())

            VStack(alignment: .leading, spacing: 4) {
                Text(title)
                    .font(.headline)
                Text(description)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
                    .lineLimit(2)
            }

            Spacer()

            Image(systemName: "chevron.right")
                .foregroundStyle(.tertiary)
        }
        .padding()
        .background(.background, in: RoundedRectangle(cornerRadius: 12))
        .shadow(color: .black.opacity(0.05), radius: 4, y: 2)
    }
}
```

## ベストプラクティス

1. **セマンティックカラーを使用する**: ライト/ダークモード自動対応のために `.primary`、`.secondary`、`.background` を常に使用
2. **SF Symbolsを活用する**: 一貫性と自動アクセシビリティのためにシステムシンボルを使用
3. **Dynamic Typeをサポートする**: 固定サイズではなくセマンティックフォント（`.body`、`.headline`）を使用
4. **アクセシビリティを追加する**: `.accessibilityLabel()` と `.accessibilityHint()` モディファイアを含める
5. **セーフエリアを使用する**: `safeAreaInset` を尊重し、画面端にハードコードされたパディングを避ける
6. **状態の復元を実装する**: ユーザーの状態を保持するために `@SceneStorage` を使用
7. **iPadマルチタスキングをサポートする**: Split ViewとSlide Over向けに設計する
8. **実機でテストする**: シミュレータではハプティクスとパフォーマンスの完全な体験は得られない

## よくある問題

- **レイアウトの崩れ**: `.fixedSize()` は控えめに使用し、柔軟なレイアウトを優先する
- **パフォーマンスの問題**: 長いスクロールリストには `LazyVStack`/`LazyHStack` を使用する
- **ナビゲーションのバグ**: `NavigationLink` の値が `Hashable` であることを確認する
- **Dark Modeの問題**: ハードコードされたカラーを避け、セマンティックまたはアセットカタログのカラーを使用する
- **アクセシビリティの不備**: VoiceOverを有効にしてテストする
- **メモリリーク**: クロージャ内の強参照サイクルに注意する

## 参考リソース

- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [SwiftUIドキュメント](https://developer.apple.com/documentation/swiftui)
- [SF Symbolsアプリ](https://developer.apple.com/sf-symbols/)
- [WWDC SwiftUIセッション](https://developer.apple.com/videos/swiftui/)
