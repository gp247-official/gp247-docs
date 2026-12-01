> 🌐 **Language:** [🇻🇳 Tiếng Việt](./create-search-driver_vi.md) · 🇬🇧 English (current) · [🇯🇵 日本語](./create-search-driver_ja.md)

# Writing a product search driver (external search engine)

## Introduction
From **gp247/shop 3.17.0**, every place products are searched (storefront, the admin product list, REST API v2 `q`, MCP `search_products`) goes
through one service, `GP247\Shop\Search\ProductSearch`. The default `database` driver is a keyword index in the database. A plugin can plug in an
**external search engine** (Meilisearch, Typesense, OpenSearch, Algolia, Google Retail…) by registering a driver — without changing the core.

The core keeps three guarantees, so the plugin does not have to:
- **Re-filtered in the database**: a driver only proposes ids; the core always filters them again by store, status, hidden out-of-stock and
  language before anything is shown.
- **Fallback**: when a driver throws or answers slower than `gp247-config.shop.search_driver_timeout` (2 seconds by default) the core uses the
  `database` index; the failure is reported through `gp247_report` at most once per 10 minutes per driver.
- **Documents are built by the core** (`SearchDocument`): public fields only — never the cost price, customer data or custom fields.

---

## 1. Contract

```php
namespace GP247\Shop\Search;

interface ProductSearchDriver
{
    public function search(ProductSearchQuery $query): ProductSearchResult; // ids best first, at most $query->limit
    public function sync(array $documents): void;                          // SearchDocument[] — saved / edited / rebuilt
    public function remove(array $productIds): void;                       // deleted products
}
```

| Public class | Used for |
|---|---|
| `ProductSearchQuery` | `keyword` (as typed), `terms` (normalised: lower case, Latin accents removed, CJK bigrams), `lang` (null = every language), `storeId` (hint), `context` (`storefront` · `admin` · `api` · `mcp`), `limit` (1,000 by default) |
| `ProductSearchResult::ids($ids, $total, $key)` | A driver's answer: `product_id`s best first |
| `SearchDocument` | `toArray()`: `id`, `store_id`, `status`, `sku`, `alias`, `texts[lang][name, keyword, description]`, `brand`, `categories[lang][]`, `price`, `price_promotion`, `sellable` |
| `ProductSearch::touch($ids)` / `forget($ids)` | Tell the core to update the index after the plugin **writes product tables directly** (not through the model) |
| `RebuildAwareSearchDriver` (optional) | Extra interface for a driver that wants to know when a full rebuild starts and finishes: `rebuildStarted()`, `rebuildFinished()` — see [§4](#4-synchronisation) |

These classes stay compatible within a major version. Do not import other internal shop classes.

## 2. Register the driver

In the plugin's service provider (`Provider.php`):

```php
use GP247\Shop\Search\ProductSearchDriver;

if (interface_exists(ProductSearchDriver::class)) {
    config(['gp247-config.shop.search_drivers' => array_merge(
        (array) config('gp247-config.shop.search_drivers', []),
        [['key' => 'meili', 'label' => 'Meilisearch', 'class' => \App\GP247\Plugins\MeiliSearch\MeiliDriver::class]],
    )]);
}
```

`interface_exists` keeps the plugin working on an older shop (without the search service). A key already registered is ignored the second time.
The root store administrator picks the driver on **Configuration → Search**. When the plugin is disabled or removed, the core goes back to `database`.

A newly chosen driver **does not answer searches** until it has received every product through one **full rebuild** (the **Rebuild index** button
on the tab, or `gp247:shop-search-index` without `--store`). Meanwhile the `database` index answers and the tab asks the owner to rebuild — an
empty engine never leaves the store without search results. Switching to another driver needs a new rebuild.

## 3. A driver skeleton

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

    private function client() { /* read the encrypted API key from the plugin's settings */ }
}
```

- `search()` must be **fast**: an answer past the time limit is dropped and the `database` index answers. Set an HTTP timeout below that limit.
- No need to filter store / status / stock yourself — the core re-filters. Filtering in the engine (by `storeId`, `sellable`) only keeps pages full.
- Results are cut at `limit` (1,000 ids by default): enough for people searching, not for exporting data.

## 4. Synchronisation

- Saving / duplicating / deleting a product: the core calls `sync()` / `remove()` of the chosen driver **after** the `database` index is updated,
  after the page has answered. A driver failure is only reported; it never fails the save.
- Products re-indexed after a brand / category is renamed (a little after each search) are sent with `sync()` too.
- Full rebuild — the **Rebuild index** button on the tab (runs slice by slice in the browser, no CLI needed) or `php artisan gp247:shop-search-index`:
  each slice builds the `database` index, then sends the products of that slice to the chosen driver with `sync()` in batches of 200. When every
  batch went through, the driver is "synced" and starts answering searches. On failure the `database` index stays ready and the command
  exits non-zero. `--store=<id>` sends only the products of that store and leaves the sync state as it is.
- When `sync()` / `remove()` throws (service down, flaky network) the core records a **drift mark**; the **Search** tab and the system alerts
  say "out of sync since … — rebuild". Searches still go to the driver (the core re-filters); the next successful full rebuild clears the mark.
- A rebuild only **overwrites** documents: products deleted while the service was down stay in the engine. To clean them up, also implement the
  optional `RebuildAwareSearchDriver` interface — the core calls `rebuildStarted()` before the first batch and `rebuildFinished()` after the
  last one of a full rebuild (a rebuild that was interrupted and resumed does not call `rebuildStarted()` again). For example: number a generation
  in `rebuildStarted()`, stamp it on every document in `sync()`, then delete the documents of older generations in `rebuildFinished()`.
  An exception from `rebuildFinished()` counts as a failed `sync()`.
- The `database` index is **always kept**, even with an external driver chosen — it is the fallback path.

## 5. The plugin README

State in the README what is sent to the external service (the `SearchDocument` fields, and anything the plugin reads from the database itself),
where the service runs, and how to delete the data there when the plugin is removed.

---

## Q&A

**Can a plugin override `ShopProduct::buildQuery()` instead?**
Better not: each plugin would rewrite the store / stock / price filters, and the admin / API / MCP would not be covered. Use a driver.

**What if a plugin writes `shop_product` / `shop_product_description` directly?**
Call `\GP247\Shop\Search\ProductSearch::touch($ids)` after writing (wrapped in `class_exists` for older shops); on delete, `forget($ids)`.

**Does a `processMoreQuery()` filter on description columns still work while searching?**
When the `database` index answers and the shopper has not sorted by name, the storefront does not join the description table into the search query
(names and descriptions are loaded after paging) — a condition on description columns fails in that case. Filter on product table columns, or use `whereExists`.
