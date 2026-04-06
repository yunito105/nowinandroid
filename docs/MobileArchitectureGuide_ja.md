# モバイルアーキテクチャガイド

本ドキュメントでは、Google が推奨する Android アーキテクチャに基づいて、大規模モバイルアプリケーション向けのアーキテクチャ方針とディレクトリ構成について解説します。

Now in Android アプリは Google の公式リファレンス実装であり、[公式アーキテクチャガイダンス](https://developer.android.com/topic/architecture)に従っています。

---

## 目次

1. [レイヤードアーキテクチャ: 2層 vs 3層](#レイヤードアーキテクチャ-2層-vs-3層)
2. [Google推奨の3層アーキテクチャ](#google推奨の3層アーキテクチャ)
3. [推奨ディレクトリ構成（モジュール構成）](#推奨ディレクトリ構成モジュール構成)
4. [大規模小売システムへの適用例](#大規模小売システムへの適用例)
5. [バックエンド（ヘキサゴナルアーキテクチャ＋CQRS）との連携](#バックエンドヘキサゴナルアーキテクチャcqrsとの連携)
6. [参考リンク](#参考リンク)

---

## レイヤードアーキテクチャ: 2層 vs 3層

### 2層（Data + UI）は間違いではないが、不十分な場合がある

Google の公式ガイドでは、**最低限 Data 層と UI 層の2層**を推奨しています。この考え方自体は間違っていません。

ただし、以下の条件に該当する場合は **Domain 層（ユースケース層）を追加した3層構成** を強く推奨します：

| 条件 | 説明 |
|------|------|
| 複数の画面で同じビジネスロジックを再利用する | ViewModel 間でロジックが重複する |
| 複数のリポジトリからデータを結合する必要がある | 例: 在庫 + 注文 + ユーザー情報を統合表示 |
| ViewModel が肥大化している | ビジネスロジックが ViewModel に集中している |
| テスタビリティを高めたい | ユースケース単位でテストが書きやすい |
| サブドメインが複数ある | 小売業の業務領域が多岐にわたる |

### 結論

**25億円規模のシステムで複数サブドメインがある場合、Domain 層を含む3層構成を採用すべきです。**

```
UI 層（画面・ViewModel）
  ↓ イベント / ↑ 状態
Domain 層（ユースケース）← 推奨追加
  ↓ ↑
Data 層（リポジトリ・データソース）
```

---

## Google推奨の3層アーキテクチャ

Google が推奨する3層アーキテクチャは以下の通りです。Now in Android はこのアーキテクチャに忠実に従っています。

### UI 層（UI Layer）

ユーザーにデータを表示し、ユーザー操作を受け付ける層です。

- **UI 要素**: Jetpack Compose で構築（`@Composable` 関数）
- **状態ホルダー**: `ViewModel` が UI 状態を管理
- **単方向データフロー (UDF)**: データは上方に流れ、イベントは下方に流れる

```kotlin
// UI 状態の例（sealed interface で定義）
sealed interface ProductListUiState {
    data object Loading : ProductListUiState
    data class Success(val products: List<Product>) : ProductListUiState
    data class Error(val message: String) : ProductListUiState
}
```

### Domain 層（Domain Layer）

ビジネスロジックをカプセル化するオプションの層です。大規模アプリでは必須に近い存在です。

- **ユースケース**: 単一の責務を持つクラス（`operator fun invoke` パターン）
- **データの結合・変換**: 複数リポジトリのデータを結合
- **再利用**: 複数の ViewModel から利用

```kotlin
// ユースケースの例
class GetProductWithStockUseCase @Inject constructor(
    private val productRepository: ProductRepository,
    private val stockRepository: StockRepository,
) {
    operator fun invoke(productId: String): Flow<ProductWithStock> =
        combine(
            productRepository.getProduct(productId),
            stockRepository.getStock(productId),
        ) { product, stock ->
            ProductWithStock(product = product, stock = stock)
        }
}
```

### Data 層（Data Layer）

アプリのデータの取得・保存・同期を担当する層です。

- **リポジトリ**: データアクセスの抽象化（外部公開 API）
- **データソース**: ローカル（Room/DataStore）とリモート（Retrofit）
- **オフラインファースト**: ローカルストレージが Single Source of Truth

```
Data 層の内部構造:
Repository（公開API）
  ├── LocalDataSource（Room DB / DataStore）
  └── RemoteDataSource（Retrofit / API）
```

---

## 推奨ディレクトリ構成（モジュール構成）

Google は **マルチモジュール構成** を推奨しています。Now in Android で実装されている構成が推奨パターンです。

### モジュールの種類

```
プロジェクトルート/
├── app/                          # アプリケーションモジュール
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── kotlin/
│           └── com.example.app/
│               ├── MainActivity.kt
│               ├── MainActivityViewModel.kt
│               ├── navigation/   # アプリレベルのナビゲーション
│               └── ui/           # アプリレベルのUI（スキャフォールド）
│
├── feature/                      # 機能モジュール群
│   ├── feature-a/
│   │   ├── api/                  # ナビゲーションキーのみ
│   │   │   └── src/main/kotlin/
│   │   │       └── navigation/
│   │   └── impl/                 # 機能の実装
│   │       └── src/
│   │           ├── main/kotlin/
│   │           │   ├── FeatureAScreen.kt
│   │           │   ├── FeatureAViewModel.kt
│   │           │   └── navigation/
│   │           └── test/kotlin/
│   │               └── FeatureAViewModelTest.kt
│   └── feature-b/
│       ├── api/
│       └── impl/
│
├── core/                         # 共有コアモジュール群
│   ├── model/                    # データモデル（純粋 Kotlin）
│   │   └── src/main/kotlin/
│   │       └── com.example.core.model/
│   │           ├── Product.kt
│   │           ├── Order.kt
│   │           └── User.kt
│   │
│   ├── data/                     # リポジトリ層
│   │   └── src/main/kotlin/
│   │       └── com.example.core.data/
│   │           ├── repository/
│   │           │   ├── ProductRepository.kt
│   │           │   └── OfflineFirstProductRepository.kt
│   │           └── model/        # DB モデル → 公開モデルの変換
│   │
│   ├── database/                 # Room データベース
│   │   └── src/main/kotlin/
│   │       └── com.example.core.database/
│   │           ├── NiaDatabase.kt
│   │           ├── dao/
│   │           └── model/        # Entity クラス
│   │
│   ├── network/                  # ネットワーク通信
│   │   └── src/main/kotlin/
│   │       └── com.example.core.network/
│   │           ├── retrofit/
│   │           └── model/        # API レスポンスモデル
│   │
│   ├── datastore/                # DataStore（設定・プリファレンス）
│   │
│   ├── domain/                   # ユースケース
│   │   └── src/main/kotlin/
│   │       └── com.example.core.domain/
│   │           ├── GetProductWithStockUseCase.kt
│   │           └── GetUserOrdersUseCase.kt
│   │
│   ├── designsystem/             # デザインシステム（再利用可能 UI コンポーネント）
│   │   └── src/main/kotlin/
│   │       └── com.example.core.designsystem/
│   │           ├── component/    # ボタン、カード等
│   │           ├── icon/
│   │           └── theme/        # テーマ、カラー、タイポグラフィ
│   │
│   ├── ui/                       # 共有 UI コンポーネント（データ依存あり）
│   ├── common/                   # 共通ユーティリティ
│   ├── analytics/                # アナリティクス
│   ├── notifications/            # 通知
│   └── testing/                  # テストユーティリティ
│
└── sync/                         # バックグラウンド同期（WorkManager）
```

### モジュール間の依存関係ルール

```mermaid
graph TB
    subgraph app
        :app[app]
    end
    subgraph feature
        :feature-a[feature:a:impl]
        :feature-a-api[feature:a:api]
        :feature-b[feature:b:impl]
        :feature-b-api[feature:b:api]
    end
    subgraph core
        :core-ui[core:ui]
        :core-domain[core:domain]
        :core-data[core:data]
        :core-model[core:model]
        :core-database[core:database]
        :core-network[core:network]
        :core-designsystem[core:designsystem]
    end

    :app --> :feature-a
    :app --> :feature-b
    :feature-a --> :feature-b-api
    :feature-a --> :core-ui
    :feature-a --> :core-domain
    :core-domain --> :core-data
    :core-data --> :core-database
    :core-data --> :core-network
    :core-database --> :core-model
    :core-network --> :core-model
    :core-ui --> :core-model
    :core-ui --> :core-designsystem
```

**重要なルール:**
- `app` → `feature` → `core` の方向にのみ依存
- `feature` モジュールは他の `feature:impl` に直接依存しない（`feature:api` のみ参照可）
- `core` モジュールは `feature` や `app` に依存しない
- `core:model` は純粋な Kotlin モジュール（Android 依存なし）

---

## 大規模小売システムへの適用例

IKEA・ニトリ・カインズのような小売業で、複数のサブドメインを持つシステムの場合、以下のようなモジュール構成が考えられます。

### サブドメインと feature モジュールのマッピング

| サブドメイン | feature モジュール | 概要 |
|---|---|---|
| 商品管理 | `feature:product` | 商品一覧、商品詳細、商品検索 |
| 在庫管理 | `feature:inventory` | 在庫確認、入出庫管理 |
| 受発注 | `feature:order` | 注文一覧、注文詳細、発注管理 |
| 配送管理 | `feature:shipping` | 配送状況追跡、配送スケジュール |
| 店舗管理 | `feature:store` | 店舗情報、店舗在庫 |
| ユーザー管理 | `feature:user` | プロフィール、権限管理 |
| レポート | `feature:report` | 売上レポート、在庫レポート |
| 設定 | `feature:settings` | アプリ設定、通知設定 |

### feature モジュール内部の構成

各 feature モジュールは以下の構成に従います：

```
feature/product/
├── api/                              # ナビゲーション API
│   └── src/main/kotlin/
│       └── com.example.feature.product.api/
│           └── navigation/
│               └── ProductNavKey.kt  # ナビゲーションキー
│
└── impl/                             # 実装
    └── src/
        ├── main/kotlin/
        │   └── com.example.feature.product/
        │       ├── ProductListScreen.kt          # 画面（Composable）
        │       ├── ProductListViewModel.kt       # ViewModel
        │       ├── ProductDetailScreen.kt
        │       ├── ProductDetailViewModel.kt
        │       ├── component/                    # 画面固有のコンポーネント
        │       │   ├── ProductCard.kt
        │       │   └── ProductFilter.kt
        │       └── navigation/
        │           └── ProductNavigation.kt      # ナビゲーション定義
        │
        └── test/kotlin/
            └── com.example.feature.product/
                ├── ProductListViewModelTest.kt
                └── ProductDetailViewModelTest.kt
```

### core モジュールの分割指針

データ量やリポジトリ数が増えた場合、`core:data` をサブドメインごとに分割することも可能です：

```
core/
├── data/                   # 共通のリポジトリインターフェース
├── data-product/           # 商品データリポジトリ
├── data-order/             # 注文データリポジトリ
├── data-inventory/         # 在庫データリポジトリ
├── database/               # 共通データベース（単一 or 分割）
├── network/                # 共通ネットワーク通信
├── domain/                 # 共通ユースケース
├── model/                  # 共通データモデル
├── designsystem/           # デザインシステム
├── ui/                     # 共有 UI コンポーネント
└── common/                 # 共通ユーティリティ
```

---

## バックエンド（ヘキサゴナルアーキテクチャ＋CQRS）との連携

バックエンドがヘキサゴナルアーキテクチャ + 簡易 CQRS を採用する場合、モバイル側では以下の点を考慮します。

### CQRS に対応したデータソース設計

バックエンドが読み取り（Query）と書き込み（Command）を分離している場合、モバイルの `core:network` 層でそれを反映できます：

```kotlin
// Query 用 API（読み取り）
interface ProductQueryApi {
    @GET("api/products")
    suspend fun getProducts(): List<ProductResponse>

    @GET("api/products/{id}")
    suspend fun getProduct(@Path("id") id: String): ProductResponse
}

// Command 用 API（書き込み）
interface ProductCommandApi {
    @POST("api/products")
    suspend fun createProduct(@Body request: CreateProductRequest): ProductResponse

    @PUT("api/products/{id}")
    suspend fun updateProduct(
        @Path("id") id: String,
        @Body request: UpdateProductRequest,
    ): ProductResponse
}
```

### オフラインファースト戦略

Now in Android が実装しているオフラインファースト戦略は、小売業アプリに特に適しています：

1. **ローカル DB が Single Source of Truth** — ネットワーク不安定な倉庫・店舗内でも動作
2. **WorkManager による同期** — バックグラウンドで API と同期
3. **Flow による自動 UI 更新** — データ変更が即座に画面に反映

```
[モバイルアプリ]
  UI 層 ← Flow で監視 ← Repository ← Room DB (Single Source of Truth)
                                          ↕ WorkManager で同期
                                     Remote API (Query/Command)
                                          ↕
                                    [バックエンド]
                                   ヘキサゴナル + CQRS
```

---

## 参考リンク

- [Guide to app architecture（公式）](https://developer.android.com/topic/architecture)
- [UI Layer（公式）](https://developer.android.com/topic/architecture/ui-layer)
- [Domain Layer（公式）](https://developer.android.com/topic/architecture/domain-layer)
- [Data Layer（公式）](https://developer.android.com/topic/architecture/data-layer)
- [Modularization（公式）](https://developer.android.com/topic/modularization)
- [Now in Android アーキテクチャ解説](ArchitectureLearningJourney.md)
- [Now in Android モジュール化解説](ModularizationLearningJourney.md)
