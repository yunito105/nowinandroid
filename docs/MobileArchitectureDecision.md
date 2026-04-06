# モバイルアーキテクチャ方針書

## 概要

本ドキュメントは、25億規模の海外販売システム構築プロジェクトにおける **モバイル（Kotlin/Android）アーキテクチャの設計方針** を記述する Architecture Decision Record（ADR）です。

小売業（IKEA・ニトリ・カインズのような業態）を対象とし、社内ツールとして複数のサブドメイン・多数の画面を持つシステムのモバイル側アーキテクチャを定義します。

---

## 技術スタック

| レイヤー | 技術 |
|---|---|
| バックエンド | Java, Spring Boot |
| データベース | Oracle |
| フロントエンド | React.js, TypeScript |
| モバイル | Kotlin (Android) |
| ソフトウェアアーキテクチャ | ヘキサゴナルアーキテクチャ + 簡易CQRS（バックエンド） |
| リポジトリ戦略 | マルチレポ（フロント / モバイル / バックエンド） |

---

## 決定事項: モバイルは2層アーキテクチャ（Data層 + UI層）を採用する

### 採用するアーキテクチャ

```
┌─────────────────────────────────────────────┐
│                  UI Layer                    │
│                                             │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐ │
│  │  Screen   │  │ ViewModel │  │ UI State │ │
│  │(Compose)  │  │           │  │          │ │
│  └──────────┘  └───────────┘  └──────────┘ │
│                                             │
│  責務: 表示ルール / UI・UX / 状態管理        │
├─────────────────────────────────────────────┤
│                 Data Layer                   │
│                                             │
│  ┌────────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Repository  │  │API Client│  │  Local   │ │
│  │            │  │(Retrofit)│  │  Cache   │ │
│  └────────────┘  └──────────┘  └─────────┘ │
│                                             │
│  責務: データ取得 / キャッシュ / 同期         │
└─────────────────────────────────────────────┘
            │                 ▲
            │ Request         │ Response
            ▼                 │
┌─────────────────────────────────────────────┐
│          Backend (Spring Boot)               │
│  ヘキサゴナルアーキテクチャ + 簡易CQRS        │
│                                             │
│  責務: 業務ロジック / ドメインルール           │
│       バリデーション / データ整合性            │
└─────────────────────────────────────────────┘
```

### 不採用とするもの

- **モバイル側の Domain層 / UseCase層は設けない** （理由は「決定理由」セクションを参照）

---

## 決定理由

### 1. 責務分担の明確化

本プロジェクトでは、システム全体の責務を以下のように明確に分離します。

| 責務 | 担当 |
|---|---|
| **業務ロジック・ドメインルール** | バックエンド（Spring Boot / ヘキサゴナルアーキテクチャ） |
| **表示ルール・UI/UX・状態管理** | モバイル（Kotlin / Android） |
| **データ永続化・整合性** | バックエンド + DB（Oracle） |

バックエンドがヘキサゴナルアーキテクチャを採用し、業務ロジックを **Domain層（ポート＆アダプター）** に集約している以上、モバイル側に重複するDomain層を持つことは責務の二重管理となります。

### 2. モバイルにDomain/UseCase層を設けない理由

モバイルにDomain/UseCase層を持たせることは、以下のリスクを伴います。

#### アーキテクチャの破壊

```
【アンチパターン】業務ロジックの分散

バックエンド: 価格計算ロジック v1.2
モバイル:     価格計算ロジック v1.0  ← 同期されず乖離する
```

- バックエンドとモバイルの両方に業務ロジックが存在すると、**ロジックの不整合**が発生する
- バックエンドのドメインルール変更がモバイルに反映されない**デプロイタイミングのずれ**
- マルチレポ運用により、リポジトリ間のロジック同期が困難になる

#### 保守コストの増加

- 業務ロジック変更時に、バックエンド・モバイル・フロントエンドの3箇所を修正する必要が生じる
- 小売業は価格・在庫・プロモーションなどのルール変更が頻繁であり、ロジック分散のコストが非常に高い

#### 簡易CQRSとの整合性

- バックエンドのCQRS（Command/Query分離）パターンでは、Query側がモバイルに最適化されたレスポンスを返す
- モバイル側でロジックを組む必要がない形でAPIを設計することが前提

### 3. 2層アーキテクチャの利点

| 利点 | 説明 |
|---|---|
| **シンプルさ** | レイヤーが少ないため、新規メンバーのオンボーディングが容易 |
| **単一責任** | モバイルは「いかに美しく・使いやすく表示するか」に集中 |
| **高速開発** | 業務ロジック変更時、モバイル側の修正が最小限 |
| **テスト容易性** | UI層のテストはViewModelの状態テスト、Data層はAPIレスポンスのテストに限定 |
| **バックエンド駆動** | ビジネスルールの変更がバックエンドのみで完結する |

---

## 各層の詳細設計

### UI Layer（UI層）

UI層の責務は **表示ルール・UI/UX・状態管理** です。

#### 構成要素

| 要素 | 役割 |
|---|---|
| **Screen（Composable）** | Jetpack Composeによる画面描画 |
| **ViewModel** | UI状態の管理、ユーザーイベントの処理 |
| **UiState** | 画面状態を表すデータクラス（Sealed interface推奨） |
| **Navigation** | 画面遷移ロジック |

#### UI層で扱うもの（例）

- 画面の表示/非表示の切り替え
- ローディング・エラー・成功の状態管理
- フォームバリデーション（入力文字数、形式チェックなど **表示向けの軽量なバリデーションのみ**）
- リストのソート・フィルタリング（**表示順の変更のみ。業務的なフィルタリングはAPIパラメータとしてバックエンドに委譲**）
- 画面間のデータ受け渡し
- アニメーション・トランジション

#### UI層で扱わないもの（バックエンドの責務）

- 価格計算・割引適用
- 在庫判定・注文可否判定
- 権限チェック・ビジネスバリデーション
- データの変換・加工（業務ルールに基づくもの）

#### UiState設計パターン

```kotlin
// Sealed interfaceによる状態管理
sealed interface OrderListUiState {
    data object Loading : OrderListUiState
    data class Success(
        val orders: List<OrderUiModel>,
        val filterOptions: FilterOptions,
    ) : OrderListUiState
    data class Error(val message: String) : OrderListUiState
}

// ViewModelの例
@HiltViewModel
class OrderListViewModel @Inject constructor(
    private val orderRepository: OrderRepository,
) : ViewModel() {

    val uiState: StateFlow<OrderListUiState> =
        orderRepository.getOrders()
            .map<List<OrderUiModel>, OrderListUiState>(OrderListUiState::Success)
            .catch { emit(OrderListUiState.Error(it.message ?: "Unknown error")) }
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5_000),
                initialValue = OrderListUiState.Loading,
            )
}
```

### Data Layer（Data層）

Data層の責務は **データの取得・キャッシュ・同期** です。

#### 構成要素

| 要素 | 役割 |
|---|---|
| **Repository** | データ取得の抽象化。APIとローカルキャッシュの切り替え |
| **API Client（Retrofit）** | バックエンドAPIとの通信 |
| **Local Cache（Room / DataStore）** | オフライン対応のためのローカルキャッシュ |
| **Model** | API レスポンスモデル / UI モデル / ローカルDBモデル |
| **Sync** | WorkManagerによるバックグラウンド同期 |

#### Data層で扱うもの

- REST API呼び出し（CQRSに合わせてCommand/Queryを分離）
- オフラインキャッシュ戦略
- データ変換（APIモデル → UIモデル の **機械的な変換のみ**）
- ページネーション
- エラーハンドリング（ネットワークエラー、タイムアウト等）
- リトライ処理

#### CQRS対応のRepository設計例

```kotlin
// Query（読み取り）用のRepository
interface OrderQueryRepository {
    fun getOrders(): Flow<List<OrderUiModel>>
    fun getOrderDetail(orderId: String): Flow<OrderDetailUiModel>
    fun searchOrders(query: String): Flow<List<OrderUiModel>>
}

// Command（書き込み）用のRepository
interface OrderCommandRepository {
    suspend fun createOrder(request: CreateOrderRequest): Result<OrderId>
    suspend fun updateOrderStatus(orderId: String, status: String): Result<Unit>
    suspend fun cancelOrder(orderId: String): Result<Unit>
}
```

---

## モジュール構成

マルチモジュール構成により、ビルド時間の短縮とチーム間の独立した開発を実現します。

```
mobile-repo/
├── app/                          # アプリケーションエントリポイント
├── feature/                      # 機能モジュール（サブドメイン単位）
│   ├── order/                    # 受注管理
│   │   ├── api/                  # 公開インターフェース
│   │   └── impl/                 # 実装
│   ├── inventory/                # 在庫管理
│   │   ├── api/
│   │   └── impl/
│   ├── shipping/                 # 出荷管理
│   │   ├── api/
│   │   └── impl/
│   ├── product/                  # 商品管理
│   │   ├── api/
│   │   └── impl/
│   └── settings/                 # 設定
│       ├── api/
│       └── impl/
├── core/
│   ├── data/                     # Repository実装
│   ├── network/                  # Retrofit API定義
│   ├── database/                 # Roomデータベース
│   ├── datastore/                # DataStore（設定値等）
│   ├── model/                    # 共有モデル
│   ├── ui/                       # 共有UIコンポーネント
│   ├── designsystem/             # デザインシステム（Material 3）
│   ├── common/                   # 共通ユーティリティ
│   └── navigation/               # ナビゲーション
└── sync/                         # バックグラウンド同期（WorkManager）
```

### サブドメインとfeatureモジュールの対応

小売業海外販売システムでは、以下のようなサブドメインがfeatureモジュールに対応します。

| サブドメイン | feature モジュール | 主な画面 |
|---|---|---|
各featureモジュールは `api/`（公開インターフェース・Navigation定義）と `impl/`（実装）に分割します。これにより、feature間の依存はapiモジュール経由に制限され、実装の詳細が隠蔽されます。ビルド時間の短縮と、チーム間の独立した開発が可能になります。

| 受注管理 | `feature/order` | 受注一覧、受注詳細、受注登録 |
| 在庫管理 | `feature/inventory` | 在庫照会、棚卸、入出庫 |
| 出荷管理 | `feature/shipping` | 出荷指示、配送追跡、ピッキング |
| 商品管理 | `feature/product` | 商品一覧、商品詳細、バーコードスキャン |
| 顧客管理 | `feature/customer` | 顧客情報、購入履歴 |
| レポート | `feature/report` | ダッシュボード、売上分析 |
| 設定 | `feature/settings` | アプリ設定、ユーザー設定 |

---

## バックエンドとの連携方針

### ヘキサゴナルアーキテクチャとの関係

```
┌──────────────────────────────────────────────────┐
│               Mobile (Kotlin)                     │
│           2層: Data Layer + UI Layer              │
│                                                   │
│  「表示に特化したクライアント」として振る舞う        │
└─────────────────┬──────────────────────────────────┘
                  │ REST API (JSON)
                  ▼
┌──────────────────────────────────────────────────┐
│          Backend (Spring Boot)                    │
│      ヘキサゴナルアーキテクチャ + 簡易CQRS         │
│                                                   │
│  ┌─────────────────────────────────────────┐     │
│  │          Adapter（アダプター層）          │     │
│  │  ┌───────────┐  ┌──────────────────┐   │     │
│  │  │ REST API  │  │  Message Queue   │   │     │
│  │  │Controller │  │   Consumer       │   │     │
│  │  └─────┬─────┘  └────────┬─────────┘   │     │
│  └────────┼─────────────────┼──────────────┘     │
│           ▼                 ▼                     │
│  ┌─────────────────────────────────────────┐     │
│  │          Port（ポート層）                │     │
│  │  ┌────────────────┐ ┌───────────────┐  │     │
│  │  │ Query Port     │ │ Command Port  │  │     │
│  │  │(読み取り専用)   │ │(書き込み)     │  │     │
│  │  └───────┬────────┘ └──────┬────────┘  │     │
│  └──────────┼─────────────────┼────────────┘     │
│             ▼                 ▼                   │
│  ┌─────────────────────────────────────────┐     │
│  │          Domain（ドメイン層）             │     │
│  │                                         │     │
│  │  業務ロジック / ドメインルール             │     │
│  │  価格計算 / 在庫管理 / 権限制御           │     │
│  └─────────────────────────────────────────┘     │
└──────────────────────────────────────────────────┘
```

### API設計の原則（バックエンドチームとの合意事項）

1. **Query APIはモバイル画面に最適化する（BFF的な思想）**
   - 1画面 = 1 API（または少数のAPI）を目指す
   - モバイル側でのデータ加工を最小限にする
   - 表示に必要なデータを事前に組み立てて返す

2. **Command APIは業務操作単位で設計する**
   - バリデーションはバックエンドで実行し、エラー詳細をレスポンスで返す
   - モバイルはエラーメッセージの表示に責任を持つ

3. **APIバージョニングを行う**
   - モバイルアプリはストア配布のため、旧バージョンとの互換性維持が必要
   - URLパスにバージョンを含める（例: `/api/v1/orders`）

---

## マルチレポ運用ルール

```
[frontend-repo]        [mobile-repo]        [backend-repo]
React.js/TypeScript    Kotlin/Android       Java/Spring Boot
        │                    │                      │
        │                    │                      │
        └────────┬───────────┘                      │
                 │                                  │
          API契約（OpenAPI/Swagger）で結合           │
                 │                                  │
                 └──────────────────────────────────┘
```

### 契約駆動開発（Contract-Driven Development）

| 項目 | 内容 |
|---|---|
| API仕様 | OpenAPI (Swagger) で定義し、バックエンドリポジトリで管理 |
| コード生成 | OpenAPI Generator を使用し、モバイル向けのAPIクライアント（Kotlin + Retrofit）を自動生成 |
| 契約テスト | バックエンドのAPI変更がモバイルに影響を与えないことを検証 |
| 変更通知 | API仕様変更時はPR経由でモバイルチームにレビュー依頼 |

---

## 判断基準: Domain/UseCase層を検討すべきケース

2層アーキテクチャを基本方針としますが、以下のケースではDomain/UseCase層の追加を **例外的に** 検討します。

| ケース | 例 | 対応 |
|---|---|---|
| オフラインファーストが必須 | 倉庫内でのネットワーク不安定な作業 | ローカルDBに業務ロジックを持たせる必要がある場合のみ、限定的にUseCaseを導入 |
| 複数Repositoryのデータ結合 | 受注データ + 在庫データを画面に合成表示 | 2つ程度のRepositoryの単純な結合はViewModelで直接行う。3つ以上のRepository結合や複雑な変換ロジックが伴う場合は専用のUseCaseを設ける |
| 複雑な表示変換ロジック | 多段階の割引表示、為替計算表示 | UI向けMapperクラスで対応し、Domain層は設けない |

> **重要**: 上記の例外を適用する場合でも、業務ロジックの本体はバックエンドに残し、モバイル側は表示目的のためのロジックに限定すること。

---

## テスト戦略

### 2層アーキテクチャに適したテスト構成

| テスト種別 | 対象 | ツール |
|---|---|---|
| **ViewModel Unit Test** | UI状態の遷移、イベント処理 | JUnit, Turbine, Truth |
| **Repository Unit Test** | API呼び出し、キャッシュ戦略 | JUnit, MockWebServer |
| **UI Test** | Compose画面の表示・操作 | Compose Testing, Robolectric |
| **スクリーンショットテスト** | UI回帰テスト | Roborazzi |
| **結合テスト** | 画面 + ViewModel + Repository | Hilt Testing |

---

## Now in Android との差分

本プロジェクトのアーキテクチャは [Now in Android](https://github.com/android/nowinandroid) を参考にしつつ、以下の点で異なります。

| 項目 | Now in Android（参考） | 本プロジェクト |
|---|---|---|
| レイヤー数 | 3層（Data / Domain / UI） | 2層（Data / UI） |
| Domain層 | UseCaseを配置 | **不採用**（バックエンドに集約） |
| 業務ロジック | モバイル内で完結 | バックエンド（ヘキサゴナル）に集約 |
| データソース | ローカルDB主体 | API主体 + ローカルキャッシュ補助 |
| 対象ユースケース | ニュースアプリ（単一ドメイン） | 社内業務システム（複数サブドメイン） |

Now in Androidが3層を採用する理由は、アプリ単体で業務ロジックを完結させるスタンドアロン型アプリだからです。一方、本プロジェクトはバックエンドに業務ロジックを集約するクライアントサーバー型であり、モバイルは「表示に特化したシンクライアント」として設計します。

---

## まとめ

| 方針 | 内容 |
|---|---|
| モバイルアーキテクチャ | **2層（Data層 + UI層）** |
| 業務ロジックの所在 | **バックエンド（ヘキサゴナルアーキテクチャ）に集約** |
| モバイルの責務 | **表示ルール、UI/UX、状態管理** |
| Domain/UseCase層 | **原則不採用**（例外ケースのみ限定的に検討） |
| マルチレポ連携 | **OpenAPIによる契約駆動開発** |
| 設計思想 | **バックエンド駆動のシンクライアント** |

この方針により、業務ロジックの一元管理・高速なモバイル開発・チーム間の責務明確化を実現します。
