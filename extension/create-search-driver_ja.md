> 🌐 **言語:** [🇻🇳 Tiếng Việt](./create-search-driver_vi.md) · [🇬🇧 English](./create-search-driver.md) · 🇯🇵 日本語（現在）

# 商品検索ドライバーを作る（外部検索エンジン）

## はじめに
**gp247/shop 3.17.0** から、商品を検索するすべての場所（ストア、管理画面の商品一覧、REST API v2 の `q`、MCP の `search_products`）は共通の
サービス `GP247\Shop\Search\ProductSearch` を通ります。標準の `database` ドライバーはデータベース内のキーワードインデックスです。プラグインは
ドライバーを登録するだけで、コアを変更せずに**外部の検索エンジン**（Meilisearch、Typesense、OpenSearch、Algolia、Google Retail など）を接続できます。

コアは次の 3 つを保証するので、プラグイン側で実装する必要はありません。
- **データベースで再フィルタ**：ドライバーは ID を提案するだけです。表示前にコアがストア、状態、在庫切れ非表示、言語で必ず絞り込みます。
- **フォールバック**：ドライバーが例外を投げるか、`gp247-config.shop.search_driver_timeout`（標準 2 秒）より遅い場合は `database` インデックスを
  使います。エラーは `gp247_report` でドライバーごとに 10 分に 1 回まで報告されます。
- **送信するドキュメントはコアが作成**（`SearchDocument`）：公開項目のみ。原価、顧客データ、カスタム項目は含みません。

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
| `RebuildAwareSearchDriver`（任意） | 全体の再作成の開始・終了を知りたいドライバー向けの追加インターフェース：`rebuildStarted()`、`rebuildFinished()`（[§4](#4-同期) 参照） |

これらのクラスはメジャーバージョン内で互換性を保ちます。shop のその他の内部クラスは import しないでください。

## 2. ドライバーを登録する

プラグインのサービスプロバイダー（`Provider.php`）で：

```php
use GP247\Shop\Search\ProductSearchDriver;

if (interface_exists(ProductSearchDriver::class)) {
    config(['gp247-config.shop.search_drivers' => array_merge(
        (array) config('gp247-config.shop.search_drivers', []),
        [['key' => 'meili', 'label' => 'Meilisearch', 'class' => \App\GP247\Plugins\MeiliSearch\MeiliDriver::class]],
    )]);
}
```

`interface_exists` により、検索サービスのない古い shop でもプラグインが動きます。登録済みのキーと重複した登録は無視されます。ドライバーは
ルートストアの管理者が**設定 → 検索**で選びます。プラグインを無効化・削除すると、コアは自動で `database` に戻ります。

選んだばかりのドライバーは、**全体の再作成**（タブの**インデックスを再作成**ボタン、または `--store` なしの `gp247:shop-search-index`）で
すべての商品を受け取るまで**検索に応答しません**。その間は `database` インデックスが回答し、タブが再作成を促します。空のエンジンのせいで
ストアの検索結果がなくなることはありません。別のドライバーに切り替えた場合も、もう一度再作成が必要です。

## 3. ドライバーの雛形

```php
namespace App\GP247\Plugins\MeiliSearch;

use GP247\Shop\Search\ProductSearchDriver;
use GP247\Shop\Search\ProductSearchQuery;
use GP247\Shop\Search\ProductSearchResult;
use GP247\Shop\Search\SearchDocument;

class MeiliDriver implements ProductSearchDriver
{
    public function search(ProductSearchQuery $query): ProductSearchResult
    {
        $filter = $query->lang !== null ? ['lang = ' . json_encode($query->lang)] : [];
        $hits = $this->client()->index('products')->search($query->keyword, [
            'limit' => $query->limit, 'filter' => $filter, 'attributesToRetrieve' => ['id'],
        ]);

        return ProductSearchResult::ids(array_column($hits['hits'], 'id'), $hits['estimatedTotalHits'] ?? null, 'meili');
    }

    public function sync(array $documents): void
    {
        $rows = array_map(fn (SearchDocument $d) => $d->toArray(), $documents);
        $this->client()->index('products')->addDocuments($rows, 'id');
    }

    public function remove(array $productIds): void
    {
        $this->client()->index('products')->deleteDocuments($productIds);
    }

    private function client() { /* プラグイン設定から暗号化された API キーを読む */ }
}
```

- `search()` は**高速**である必要があります。制限時間を超えた回答は破棄され、`database` インデックスが回答します。HTTP タイムアウトはその制限より短くしてください。
- ストア・状態・在庫の絞り込みは不要です（コアが再フィルタします）。エンジン側で `storeId` や `sellable` で絞るのは、ページを埋めるためだけです。
- 結果は `limit`（標準 1,000 ID）で切られます。人の検索には十分ですが、データ出力には使えません。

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

## 5. プラグインの README

外部サービスに送る内容（`SearchDocument` の項目と、プラグインが独自に DB から読むもの）、サービスの所在地、プラグイン削除時にサービス側の
データを消す方法を README に明記してください。

---

## Q&A

**プラグインで `ShopProduct::buildQuery()` をオーバーライドしてもよいですか？**
おすすめしません。プラグインごとにストア・在庫・価格の絞り込みを書き直すことになり、管理画面・API・MCP はカバーされません。ドライバーを使ってください。

**プラグインが `shop_product` / `shop_product_description` に直接書き込む場合は？**
書き込み後に `\GP247\Shop\Search\ProductSearch::touch($ids)` を呼んでください（古い shop 向けに `class_exists` で囲む）。削除時は `forget($ids)` です。

**検索中も、説明テーブルの列で絞り込む `processMoreQuery()` は動きますか？**
`database` インデックスが回答し、お客様が名前順で並べていない場合、ストアは検索クエリに説明テーブルを結合しません（名前・説明はページ分割後に
読み込みます）。この場合、説明テーブルの列への条件はエラーになります。商品テーブルの列で絞り込むか、`whereExists` を使ってください。
