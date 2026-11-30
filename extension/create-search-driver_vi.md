> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./create-search-driver.md) · [🇯🇵 日本語](./create-search-driver_ja.md)

# Viết driver tìm kiếm sản phẩm (search engine ngoài)

## Giới thiệu
Từ **gp247/shop 3.17.0**, mọi nơi tìm sản phẩm (storefront, danh sách sản phẩm của admin, REST API v2 `q`, MCP `search_products`) đi qua
một dịch vụ chung `GP247\Shop\Search\ProductSearch`. Driver mặc định `database` là chỉ mục từ khoá trong cơ sở dữ liệu. Plugin có thể cắm
một **search engine ngoài** (Meilisearch, Typesense, OpenSearch, Algolia, Google Retail…) bằng cách đăng ký một driver — không sửa lõi.

Lõi vẫn giữ ba bảo đảm, plugin không cần tự làm:
- **Lọc lại trong DB**: driver chỉ đề xuất ID; lõi luôn lọc lại theo store, trạng thái, ẩn hết hàng, ngôn ngữ trước khi hiển thị.
- **Fallback**: driver ném lỗi hoặc trả lời chậm hơn `gp247-config.shop.search_driver_timeout` (mặc định 2 giây) ⇒ lõi dùng chỉ mục `database`;
  lỗi được báo qua `gp247_report` tối đa một lần / 10 phút / driver.
- **Dữ liệu gửi đi do lõi dựng** (`SearchDocument`): chỉ trường công khai — không giá vốn, không dữ liệu khách, không trường tuỳ chỉnh.

---

## 1. Hợp đồng

```php
namespace GP247\Shop\Search;

interface ProductSearchDriver
{
    public function search(ProductSearchQuery $query): ProductSearchResult; // ID theo thứ tự liên quan, tối đa $query->limit
    public function sync(array $documents): void;                          // SearchDocument[] — lưu / sửa / dựng lại
    public function remove(array $productIds): void;                       // sản phẩm bị xoá
}
```

| Lớp công khai | Dùng để |
|---|---|
| `ProductSearchQuery` | `keyword` (chuỗi gốc), `terms` (đã chuẩn hoá: chữ thường, bỏ dấu Latin, bigram CJK), `lang` (null = mọi ngôn ngữ), `storeId` (gợi ý), `context` (`storefront` · `admin` · `api` · `mcp`), `limit` (mặc định 1 000) |
| `ProductSearchResult::ids($ids, $total, $key)` | Kết quả của driver: mảng `product_id` theo thứ tự liên quan |
| `SearchDocument` | `toArray()`: `id`, `store_id`, `status`, `sku`, `alias`, `texts[lang][name, keyword, description]`, `brand`, `categories[lang][]`, `price`, `price_promotion`, `sellable` |
| `ProductSearch::touch($ids)` / `forget($ids)` | Báo lõi cập nhật chỉ mục sau khi plugin **ghi thẳng** bảng sản phẩm (không qua model) |

Các lớp trên giữ tương thích trong cùng major. Không import lớp nội bộ khác của shop.

## 2. Đăng ký driver

Trong service provider (`Provider.php`) của plugin:

```php
use GP247\Shop\Search\ProductSearchDriver;

if (interface_exists(ProductSearchDriver::class)) {
    config(['gp247-config.shop.search_drivers' => array_merge(
        (array) config('gp247-config.shop.search_drivers', []),
        [['key' => 'meili', 'label' => 'Meilisearch', 'class' => \App\GP247\Plugins\MeiliSearch\MeiliDriver::class]],
    )]);
}
```

`interface_exists` giữ plugin chạy được trên shop cũ (chưa có dịch vụ tìm kiếm). Key trùng với driver đã đăng ký thì bản sau bị bỏ qua.
Quản trị viên của cửa hàng gốc chọn driver ở **Cấu hình → Tìm kiếm**. Plugin bị tắt / gỡ ⇒ lõi tự dùng lại `database`.

## 3. Khung một driver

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

    private function client() { /* đọc khoá API đã mã hoá từ cấu hình plugin */ }
}
```

- `search()` phải **nhanh**: quá thời gian cho phép thì kết quả bị bỏ và lõi dùng chỉ mục `database`. Đặt timeout HTTP ngắn hơn giới hạn đó.
- Không cần tự lọc store / trạng thái / tồn kho — lõi lọc lại. Lọc thêm trong engine (theo `storeId`, `sellable`) chỉ để kết quả đủ trang.
- Kết quả bị cắt ở `limit` (mặc định 1 000 ID): đủ cho người tìm, không dùng để xuất dữ liệu.

## 4. Đồng bộ

- Lưu / nhân bản / xoá sản phẩm: lõi gọi `sync()` / `remove()` của driver đang chọn **sau** khi chỉ mục `database` đã cập nhật, sau khi trang đã trả lời.
  Lỗi của driver chỉ được báo, không làm hỏng thao tác lưu.
- Dựng lại toàn bộ: `php artisan gp247:shop-search-index` dựng chỉ mục `database` rồi gọi `sync()` theo lô 200 cho driver đang chọn
  (lỗi ⇒ mã thoát khác 0, chỉ mục `database` vẫn sẵn sàng).
- Chỉ mục `database` **luôn được giữ** kể cả khi chọn driver ngoài — đó là đường fallback.

## 5. README của plugin

Ghi rõ trong README những gì được gửi sang dịch vụ bên ngoài (các trường của `SearchDocument`, và bất cứ thứ gì plugin tự đọc thêm từ DB),
dịch vụ đặt ở đâu, và cách xoá dữ liệu ở dịch vụ khi gỡ plugin.

---

## Hỏi đáp

**Plugin tự override `ShopProduct::buildQuery()` được không?**
Không nên: mỗi plugin sẽ phải tự viết lại bộ lọc store / tồn / giá, và admin / API / MCP không được phủ. Dùng driver.

**Plugin ghi thẳng bảng `shop_product` / `shop_product_description` thì sao?**
Gọi `\GP247\Shop\Search\ProductSearch::touch($ids)` sau khi ghi (bọc `class_exists` để chạy trên shop cũ); xoá thì `forget($ids)`.

**`processMoreQuery()` lọc theo cột của bảng mô tả có còn chạy khi tìm kiếm?**
Khi chỉ mục `database` trả lời và khách không sắp theo tên, storefront không join bảng mô tả vào truy vấn tìm kiếm (tên / mô tả được nạp sau
khi phân trang) — điều kiện trên cột của bảng mô tả sẽ lỗi trong trường hợp này. Lọc theo cột của bảng sản phẩm, hoặc dùng `whereExists`.
