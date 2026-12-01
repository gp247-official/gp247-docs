> 🌐 **言語:** [🇻🇳 Tiếng Việt](./create-search-driver_vi.md) · [🇬🇧 English](./create-search-driver.md) · 🇯🇵 日本語（現在）

# 商品検索ドライバーを作る（外部検索エンジン）

## はじめに
`gp247/shop` で商品を検索するすべての場所（ストア、管理画面の商品一覧、REST API、MCP）は、共通のサービス
`GP247\Shop\Search\ProductSearch` を通ります。標準の `database` ドライバーはデータベース内のキーワードインデックスです。このページは
プラグイン開発者向けに、ドライバーを使って**外部の検索エンジン**（Meilisearch、Typesense、OpenSearch、Algolia など）をコアを変更せずに
接続する方法を説明します。読み終えると、動くドライバーの雛形ができ、コアが担う部分とプラグインが自分で行う部分がわかります。

> 💡 **AI エージェントと一緒に作業しますか？** [gp247-skills](https://github.com/gp247-official/gp247-skills) リポジトリのスキル
> **`gp247-plugin-create`** でプラグインの雛形（設定画面、暗号化した API キー、アップデートに安全なインストール）を作り、
> このページに沿ってドライバーを追加してください。

## ひと目でわかる

```mermaid
flowchart LR
    S["ストア・管理画面<br/>REST API・MCP"] --> P["ProductSearch<br/>（コア）"]
    P -->|"ドライバー同期済み"| D["プラグインのドライバー<br/>search()"]
    P -->|"エラー・遅延・未同期"| DB["database インデックス"]
    D --> F["コアが DB で再フィルタ<br/>ストア・状態・在庫"]
    DB --> F
    W["商品の保存・削除<br/>インデックスの再作成"] -->|"sync()・remove()"| D
```

- **ドライバーは ID を提案するだけ** — 表示前に、コアがストア、状態、在庫切れ非表示、言語で必ず絞り込みます。
- **エラーや遅延があればコアは `database` インデックスを使う** — ストアの検索が止まることはありません。
- **送信するデータはコアが作成**（`SearchDocument`）— 公開項目のみ。原価、顧客データ、カスタム項目は含みません。
- **新しく選んだドライバーは全体の再作成を 1 回終えてから応答** — 空のエンジンのせいでストアの検索結果がなくなることはありません。
- **実際の参考例**：無料の [Meilisearch](https://github.com/gp247-official/Meilisearch) プラグイン（オープンソース）。

> ℹ️ **対応バージョン:** gp247/shop 3.17.0

## このページの内容
- [1. 契約](#1-契約) — インターフェースと公開クラス
- [2. ドライバーを登録する](#2-ドライバーを登録する)
- [3. ドライバーの雛形](#3-ドライバーの雛形)
- [4. 同期](#4-同期) — 保存、再作成、ずれの記録、古いドキュメントの片付け
- [5. プラグインの README](#5-プラグインの-readme)
- [条件と制約](#条件と制約操作の前に確認)

---

## 1. 契約

```php
namespace GP247\Shop\Search;

interface ProductSearchDriver
{
    public function search(ProductSearchQuery $query): ProductSearchResult; // 関連度順の ID、最大 $query->limit 件
    public function sync(array $documents): void;                          // SearchDocument[] — 保存・編集・再作成
    public function remove(array $productIds): void;                       // 削除された商品
}
```

| 公開クラス | 用途 |
|---|---|
| `ProductSearchQuery` | `keyword`（入力どおり）、`terms`（正規化済み：小文字、ラテン文字のアクセント除去、CJK の 2 文字分割）、`lang`（null = 全言語）、`storeId`（ヒント）、`context`（`storefront`・`admin`・`api`・`mcp`）、`limit`（標準 1,000） |
| `ProductSearchResult::ids($ids, $total, $key)` | ドライバーの回答：関連度順の `product_id` |
| `SearchDocument` | `toArray()`：`id`、`store_id`、`status`、`sku`、`alias`、`texts[lang][name, keyword, description]`、`brand`、`categories[lang][]`、`price`、`price_promotion`、`sellable` |
| `ProductSearch::touch($ids)` / `forget($ids)` | プラグインがモデルを通さず**商品テーブルに直接書き込んだ**後に、インデックス更新をコアに伝える |
| `RebuildAwareSearchDriver`（任意） | 全体の再作成の開始・終了を知りたいドライバー向けの追加インターフェース：`rebuildStarted()`、`rebuildFinished()`（[4 章](#4-同期)参照） |

これらのクラスはメジャーバージョン内で互換性を保ちます。shop のその他の内部クラスは import しないでください。

## 2. ドライバーを登録する

プラグインの `Provider.php` で、プラグインが**有効**で、shop に**検索サービスがある**ときに登録します。

```php
if (gp247_extension_check_active($config['configGroup'], $config['configKey'])
    && interface_exists(\GP247\Shop\Search\ProductSearchDriver::class)) {
    config(['gp247-config.shop.search_drivers' => array_merge(
        (array) config('gp247-config.shop.search_drivers', []),
        [['key' => 'acme', 'label' => 'Acme Search', 'class' => \App\GP247\Plugins\AcmeSearch\AcmeDriver::class]],
    )]);
}
```

- `interface_exists` により、検索サービスのない古い shop でもプラグインをインストールできます（その場合は何も登録しません）。
- ドライバーはルートストアの管理者が**設定 → 検索**で選びます。プラグインを無効化・削除するとドライバーは一覧から消え、コアは `database` に戻ります。
- 選んだばかりのドライバーは、**全体の再作成**（タブの**インデックスを再作成**ボタン、または `--store` なしの `gp247:shop-search-index`）で
  すべての商品を受け取るまで**検索に応答しません**。その間は `database` インデックスが回答し、タブが再作成を促します。別のドライバーに
  切り替えた場合も、もう一度再作成が必要です。

## 3. ドライバーの雛形

この例では、HTTP API を持つ架空のエンジン「Acme」を、Laravel の HTTP クライアントで呼び出します（SDK は不要）。

```php
namespace App\GP247\Plugins\AcmeSearch;

use GP247\Shop\Search\ProductSearchDriver;
use GP247\Shop\Search\ProductSearchQuery;
use GP247\Shop\Search\ProductSearchResult;
use GP247\Shop\Search\SearchDocument;
use Illuminate\Http\Client\PendingRequest;
use Illuminate\Support\Facades\Http;

class AcmeDriver implements ProductSearchDriver
{
    public function search(ProductSearchQuery $query): ProductSearchResult
    {
        // コアの制限（標準 2 秒）より短くし、コアが database インデックスに切り替える時間を残します。
        $answer = $this->http(1.5)->post('/search', [
            'q' => $query->keyword, 'lang' => $query->lang, 'limit' => $query->limit,
        ])->throw()->json();

        return ProductSearchResult::ids(array_column($answer['hits'] ?? [], 'id'), $answer['total'] ?? null, 'acme');
    }

    public function sync(array $documents): void
    {
        $rows = array_map(fn (SearchDocument $d) => $d->toArray(), $documents);
        $this->http(10)->put('/documents', $rows)->throw();
    }

    public function remove(array $productIds): void
    {
        $this->http(10)->post('/documents/delete', ['ids' => $productIds])->throw();
    }

    private function http(float $seconds): PendingRequest
    {
        // アドレスと API キーはプラグイン設定から読みます。キーは暗号化して保存します（セキュリティフラグ付きの設定項目）。
        return Http::baseUrl($this->host())->withToken($this->apiKey())
            ->connectTimeout(1)->timeout($seconds)->acceptJson();
    }

    private function host(): string { /* … */ }

    private function apiKey(): string { /* … */ }
}
```

- `search()` は**高速**である必要があります。制限時間を超えた回答は破棄され、`database` インデックスが回答します。
- ストア・状態・在庫の絞り込みは不要です（コアが再フィルタします）。エンジン側で `storeId` や `sellable` で絞るのは、ページを埋めるためだけです。
- 結果は `limit`（標準 1,000 ID）で切られます。人の検索には十分ですが、データ出力には使えません。
- 完全なドライバー（設定画面、接続確認、商品 × 言語ごとに 1 ドキュメント、古いドキュメントの片付け）は、
  [Meilisearch](https://github.com/gp247-official/Meilisearch) プラグインのコードを参照してください。

## 4. 同期

- 商品の保存・複製・削除：`database` インデックスの更新**後**、ページの応答後に、コアが選択中ドライバーの `sync()` / `remove()` を呼びます。
  ドライバーのエラーは報告されるだけで、保存は失敗しません。
- ブランド・カテゴリーの名前変更後に再登録された商品（検索のたびに少しずつ処理）も `sync()` で送信されます。
- 全体の再作成：タブの**インデックスを再作成**ボタン（ブラウザーで少しずつ実行、CLI 不要）または `php artisan gp247:shop-search-index`。
  各回で `database` インデックスを作成し、その回の商品を選択中ドライバーに 200 件ずつ `sync()` で送ります。すべて送信できればドライバーは
  「同期済み」となり、検索に応答し始めます。エラー時も `database` インデックスは準備完了のままで、コマンドは 0 以外で終了します。
  `--store=<id>` はそのストアの商品だけを送り、同期状態は変えません。
- `sync()` / `remove()` が例外を投げた場合（サービス停止、ネットワーク不安定）、コアは**ずれの記録**を残し、**検索**タブとシステム通知が
  「… からずれています — 再作成してください」と表示します。検索は引き続きドライバーに問い合わせ（結果はコアが再フィルタ）、次に全体の
  再作成が成功すると記録は消えます。
- 再作成はドキュメントを**上書き**するだけなので、サービス停止中に削除した商品はエンジンに残ります。片付けるには任意インターフェース
  `RebuildAwareSearchDriver` も実装してください。コアは全体の再作成の最初の送信前に `rebuildStarted()`、最後の送信後に `rebuildFinished()`
  を呼びます（中断後に再開した再作成では `rebuildStarted()` は再度呼ばれません）。例：`rebuildStarted()` で世代番号を決め、`sync()` で各
  ドキュメントに付け、`rebuildFinished()` で古い世代のドキュメントを削除します。`rebuildFinished()` の例外は `sync()` の失敗と同じ扱いです。
- 外部ドライバーを選んでいても、`database` インデックスは**常に維持**されます。これがフォールバック経路です。

```mermaid
sequenceDiagram
    participant T as 検索タブ／コマンド
    participant C as コア（ProductSearch）
    participant D as ドライバー
    T->>C: インデックスを再作成
    C->>D: rebuildStarted()（実装時）
    loop 商品の各回
        C->>C: database インデックスを作成
        C->>D: sync（200 件ずつ）
    end
    C->>D: rebuildFinished()（実装時）
    C->>C: ドライバーを「同期済み」にする
```

## 5. プラグインの README

外部サービスに送る内容（`SearchDocument` の項目と、プラグインが独自に DB から読むもの）、サービスの所在地、プラグイン削除時にサービス側の
データを消す方法を README に明記してください。

---

## 条件と制約（操作の前に確認）

**登録するとき**
- **プラグインが有効で `ProductSearchDriver` が存在するときだけ登録** — 無効なプラグインは検索に応答してはならず、古い shop にはこのインターフェースがありません。
- **キーは一意**：登録済みのキーと重複した登録は無視されます。`database` はコアのキーです — 2 つのプラグインが同じ選択肢を奪い合わないためです。

**検索に応答するとき**
- **`ProductSearchResult::ids()` を返す** — それ以外の結果はエラー扱いです。コアは ID だけを受け取って再フィルタするためです。
- **`gp247-config.shop.search_driver_timeout`（標準 2 秒）を超えるか例外が出た場合** ⇒ その検索は `database` インデックスを使い、ドライバーは
  **60 秒間停止**され、エラーは `gp247_report` でドライバーごとに 10 分に 1 回まで報告されます — 不安定なエンジンのせいで毎回の検索が待たされないためです。
- **空の ID や 64 文字を超える ID は除外、一覧は `limit` で切られます** — おかしな回答がコアのクエリに入らないためです。

**同期するとき**
- **新しく選んだドライバーは、全体の再作成が 1 回成功してから応答** — 空のエンジンは、エラー扱いにならないまま「結果なし」を返してしまうためです。
- **再作成中はドライバーを変更できません** — 商品の半分が旧エンジンに、残りが新エンジンに入るのを防ぐためです。
- **1 章の公開クラスだけを使う** — shop のその他の内部クラスはマイナーバージョン間で変わることがあります。

## よくある質問（Q&A）
**Q1: プラグインで `ShopProduct::buildQuery()` をオーバーライドしてもよいですか？**

→ おすすめしません。プラグインごとにストア・在庫・価格の絞り込みを書き直すことになり、管理画面・API・MCP はカバーされません。ドライバーを使ってください。

**Q2: プラグインが `shop_product` / `shop_product_description` に直接書き込む場合は？**

→ 書き込み後に `\GP247\Shop\Search\ProductSearch::touch($ids)` を呼んでください（古い shop 向けに `class_exists` で囲む）。削除時は `forget($ids)` です。

**Q3: 検索中も、説明テーブルの列で絞り込む `processMoreQuery()` は動きますか？**

→ `database` インデックスが回答し、お客様が名前順で並べていない場合、ストアは検索クエリに説明テーブルを結合しません（名前・説明はページ分割後に
読み込みます）。この場合、説明テーブルの列への条件はエラーになります。商品テーブルの列で絞り込むか、`whereExists` を使ってください。

**Q4: 実際のエンジンがなくてもドライバーを試せますか？**

→ 自動テストでは `Http::fake()` で API を模擬し、ドライバーの `search()` / `sync()` を直接呼びます。手動で試すなら、開発機の Docker でエンジンを動かします。

**Q5: 読めるような完全なドライバーはありますか？**

→ はい：無料の [Meilisearch](https://github.com/gp247-official/Meilisearch) プラグインです。ドライバーの登録、キーの設定画面、接続確認、
古いドキュメントを片付ける `RebuildAwareSearchDriver` を含みます。

---

<sub>📅 **最終更新:** 2026-12-02 · ✍️ **作成者 (Author):** GP247</sub>
