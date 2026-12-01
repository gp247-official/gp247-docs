> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./create-search-driver.md) · [🇯🇵 日本語](./create-search-driver_ja.md)

# Viết driver tìm kiếm sản phẩm (search engine ngoài)

## Giới thiệu
Mọi nơi tìm sản phẩm của `gp247/shop` (storefront, danh sách sản phẩm của admin, REST API, MCP) đi qua một dịch vụ chung
`GP247\Shop\Search\ProductSearch`. Driver mặc định `database` là chỉ mục từ khoá trong cơ sở dữ liệu. Trang này dành cho lập trình viên
plugin: cách cắm một **search engine ngoài** (Meilisearch, Typesense, OpenSearch, Algolia…) bằng một driver — không sửa lõi. Đọc xong, bạn
có khung driver chạy được và biết lõi lo sẵn những gì, plugin phải tự làm những gì.

> 💡 **Làm cùng AI agent?** Dùng skill **`gp247-plugin-create`** trong repo
> [gp247-skills](https://github.com/gp247-official/gp247-skills) để dựng khung plugin (màn cấu hình, khoá API lưu mã hoá, cập nhật an toàn),
> rồi thêm driver theo trang này.

## Nhìn nhanh

```mermaid
flowchart LR
    S["Storefront · admin<br/>REST API · MCP"] --> P["ProductSearch<br/>(lõi)"]
    P -->|"driver đã đồng bộ"| D["Driver của plugin<br/>search()"]
    P -->|"lỗi · chậm · chưa đồng bộ"| DB["Chỉ mục database"]
    D --> F["Lõi lọc lại trong DB<br/>store · trạng thái · tồn kho"]
    DB --> F
    W["Lưu / xoá sản phẩm<br/>Dựng lại chỉ mục"] -->|"sync() · remove()"| D
```

- **Driver chỉ đề xuất ID** — lõi luôn lọc lại theo store, trạng thái, ẩn hết hàng, ngôn ngữ trước khi hiển thị.
- **Lỗi hay chậm thì lõi tự dùng chỉ mục `database`** — cửa hàng không mất tìm kiếm.
- **Dữ liệu gửi đi do lõi dựng** (`SearchDocument`) — chỉ trường công khai: không giá vốn, không dữ liệu khách, không trường tuỳ chỉnh.
- **Driver mới chọn chỉ trả lời sau một lần dựng lại toàn bộ** — engine rỗng không làm cửa hàng "mất" kết quả.
- **Bản tham khảo thật**: plugin miễn phí [Meilisearch](https://github.com/gp247-official/Meilisearch) (mã nguồn công khai).

> ℹ️ **Có từ:** gp247/shop 3.17.0

## Trong trang này
- [1. Hợp đồng](#1-hợp-đồng) — interface và các lớp công khai
- [2. Đăng ký driver](#2-đăng-ký-driver)
- [3. Khung một driver](#3-khung-một-driver)
- [4. Đồng bộ](#4-đồng-bộ) — lưu, dựng lại, mốc lệch, dọn tài liệu cũ
- [5. README của plugin](#5-readme-của-plugin)
- [Điều kiện & ràng buộc](#điều-kiện--ràng-buộc-hiểu-trước-khi-thao-tác)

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
| `RebuildAwareSearchDriver` (tuỳ chọn) | Interface thêm cho driver muốn biết lúc bắt đầu / kết thúc một lần dựng lại toàn bộ: `rebuildStarted()`, `rebuildFinished()` — xem [mục 4](#4-đồng-bộ) |

Các lớp trên giữ tương thích trong cùng major. Không import lớp nội bộ khác của shop.

## 2. Đăng ký driver

Trong `Provider.php` của plugin, đăng ký khi plugin **đang bật** và shop **có dịch vụ tìm kiếm**:

```php
if (gp247_extension_check_active($config['configGroup'], $config['configKey'])
    && interface_exists(\GP247\Shop\Search\ProductSearchDriver::class)) {
    config(['gp247-config.shop.search_drivers' => array_merge(
        (array) config('gp247-config.shop.search_drivers', []),
        [['key' => 'acme', 'label' => 'Acme Search', 'class' => \App\GP247\Plugins\AcmeSearch\AcmeDriver::class]],
    )]);
}
```

- `interface_exists` giữ plugin cài được trên shop cũ (chưa có dịch vụ tìm kiếm) — khi đó plugin không đăng ký gì.
- Quản trị viên của cửa hàng gốc chọn driver ở **Cấu hình → Tìm kiếm**. Plugin bị tắt / gỡ ⇒ driver không còn trong danh sách và lõi tự
  dùng lại `database`.
- Driver vừa chọn **chưa trả lời tìm kiếm** cho tới khi nhận đủ sản phẩm qua một lần **dựng lại toàn bộ** (nút **Dựng lại chỉ mục** trên tab,
  hoặc lệnh `gp247:shop-search-index` không kèm `--store`). Trong lúc đó chỉ mục `database` trả lời và tab nhắc chủ site dựng lại. Đổi sang
  driver khác thì phải dựng lại lần nữa.

## 3. Khung một driver

Ví dụ dưới dùng một engine giả định "Acme" có API HTTP, gọi bằng client HTTP của Laravel (không cần SDK):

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
        // Ngắn hơn giới hạn của lõi (mặc định 2 giây), để lõi kịp chuyển sang chỉ mục database.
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
        // Địa chỉ và khoá API đọc từ cấu hình của plugin; khoá lưu mã hoá (ô cấu hình có cờ bảo mật).
        return Http::baseUrl($this->host())->withToken($this->apiKey())
            ->connectTimeout(1)->timeout($seconds)->acceptJson();
    }

    private function host(): string { /* … */ }

    private function apiKey(): string { /* … */ }
}
```

- `search()` phải **nhanh**: quá thời gian cho phép thì kết quả bị bỏ và lõi dùng chỉ mục `database`.
- Không cần tự lọc store / trạng thái / tồn kho — lõi lọc lại. Lọc thêm trong engine (theo `storeId`, `sellable`) chỉ để kết quả đủ trang.
- Kết quả bị cắt ở `limit` (mặc định 1 000 ID): đủ cho người tìm, không dùng để xuất dữ liệu.
- Muốn xem một driver đầy đủ (màn cấu hình, kiểm tra kết nối, mỗi sản phẩm × ngôn ngữ một tài liệu, dọn tài liệu cũ): đọc mã của plugin
  [Meilisearch](https://github.com/gp247-official/Meilisearch).

## 4. Đồng bộ

- Lưu / nhân bản / xoá sản phẩm: lõi gọi `sync()` / `remove()` của driver đang chọn **sau** khi chỉ mục `database` đã cập nhật, sau khi trang
  đã trả lời. Lỗi của driver chỉ được báo, không làm hỏng thao tác lưu.
- Sản phẩm được lập lại sau khi đổi tên thương hiệu / danh mục (lập dần sau mỗi lượt tìm) cũng được gửi `sync()`.
- Dựng lại toàn bộ — nút **Dựng lại chỉ mục** trên tab (chạy từng lát trên trình duyệt, không cần CLI) hoặc `php artisan gp247:shop-search-index`:
  mỗi lát dựng chỉ mục `database` rồi gửi các sản phẩm của lát đó cho driver đang chọn, `sync()` theo lô 200. Mọi lô gửi được ⇒ driver
  "đã đồng bộ" và bắt đầu trả lời tìm kiếm. Lỗi ⇒ chỉ mục `database` vẫn sẵn sàng, lệnh trả mã thoát khác 0. `--store=<id>` chỉ gửi sản phẩm
  của store đó và không đổi trạng thái đồng bộ.
- `sync()` / `remove()` ném lỗi (dịch vụ tắt, mạng chập chờn) ⇒ lõi ghi **mốc lệch**; tab **Tìm kiếm** và cảnh báo hệ thống báo "lệch từ … —
  dựng lại". Tìm kiếm vẫn hỏi driver (lõi lọc lại kết quả); lần dựng lại toàn bộ thành công kế tiếp xoá mốc.
- Dựng lại chỉ **ghi đè** tài liệu: sản phẩm bị xoá lúc dịch vụ ngoài tắt vẫn còn trong engine. Muốn dọn chúng, hiện thực thêm interface tuỳ
  chọn `RebuildAwareSearchDriver` — lõi gọi `rebuildStarted()` trước lô đầu và `rebuildFinished()` sau lô cuối của một lần dựng lại toàn bộ
  (dựng lại bị ngắt rồi chạy tiếp không gọi `rebuildStarted()` lần nữa). Ví dụ: đánh số thế hệ ở `rebuildStarted()`, ghi số đó vào mỗi tài liệu
  khi `sync()`, rồi ở `rebuildFinished()` xoá các tài liệu mang thế hệ cũ. `rebuildFinished()` ném lỗi thì được coi như `sync()` lỗi.
- Chỉ mục `database` **luôn được giữ** kể cả khi chọn driver ngoài — đó là đường fallback.

```mermaid
sequenceDiagram
    participant T as Tab Tìm kiếm / lệnh
    participant C as Lõi (ProductSearch)
    participant D as Driver
    T->>C: Dựng lại chỉ mục
    C->>D: rebuildStarted() (nếu có)
    loop mỗi lát sản phẩm
        C->>C: dựng chỉ mục database
        C->>D: sync(lô 200)
    end
    C->>D: rebuildFinished() (nếu có)
    C->>C: đánh dấu driver "đã đồng bộ"
```

## 5. README của plugin

Ghi rõ trong README những gì được gửi sang dịch vụ bên ngoài (các trường của `SearchDocument`, và bất cứ thứ gì plugin tự đọc thêm từ DB),
dịch vụ đặt ở đâu, và cách xoá dữ liệu ở dịch vụ khi gỡ plugin.

---

## Điều kiện & ràng buộc (hiểu trước khi thao tác)

**Khi đăng ký**
- **Chỉ đăng ký khi plugin đang bật và `ProductSearchDriver` tồn tại** — plugin tắt không được trả lời tìm kiếm, và shop cũ không có interface.
- **Key là duy nhất**: key trùng với driver đã đăng ký thì bản đăng ký sau bị bỏ qua; `database` là key của lõi — để hai plugin không giành nhau
  một lựa chọn.

**Khi trả lời tìm kiếm**
- **Phải trả `ProductSearchResult::ids()`** — kiểu kết quả khác bị coi là lỗi, vì lõi chỉ nhận ID để tự lọc lại.
- **Quá `gp247-config.shop.search_driver_timeout` (mặc định 2 giây) hoặc ném lỗi** ⇒ lượt tìm đó dùng chỉ mục `database`, driver bị **tạm ngưng
  60 giây**, lỗi được báo qua `gp247_report` tối đa một lần / 10 phút / driver — để một engine chập chờn không làm mọi lượt tìm phải chờ.
- **ID rỗng hoặc dài quá 64 ký tự bị bỏ; danh sách bị cắt ở `limit`** — để kết quả lạ không lọt vào truy vấn của lõi.

**Khi đồng bộ**
- **Driver mới chọn chỉ trả lời sau một lần dựng lại toàn bộ thành công** — engine rỗng sẽ trả "không có kết quả" mà không bị coi là lỗi.
- **Không đổi được driver khi đang dựng lại** — tránh nửa sản phẩm ở engine cũ, nửa ở engine mới.
- **Chỉ dùng các lớp công khai ở mục 1** — lớp nội bộ khác của shop có thể đổi giữa các bản minor.

## Hỏi & Đáp (Q&A)
**Câu 1: Plugin tự override `ShopProduct::buildQuery()` được không?**

→ Không nên: mỗi plugin sẽ phải tự viết lại bộ lọc store / tồn / giá, và admin / API / MCP không được phủ. Dùng driver.

**Câu 2: Plugin ghi thẳng bảng `shop_product` / `shop_product_description` thì sao?**

→ Gọi `\GP247\Shop\Search\ProductSearch::touch($ids)` sau khi ghi (bọc `class_exists` để chạy trên shop cũ); xoá thì `forget($ids)`.

**Câu 3: `processMoreQuery()` lọc theo cột của bảng mô tả có còn chạy khi tìm kiếm?**

→ Khi chỉ mục `database` trả lời và khách không sắp theo tên, storefront không join bảng mô tả vào truy vấn tìm kiếm (tên / mô tả được nạp sau
khi phân trang) — điều kiện trên cột của bảng mô tả sẽ lỗi trong trường hợp này. Lọc theo cột của bảng sản phẩm, hoặc dùng `whereExists`.

**Câu 4: Thử driver thế nào khi chưa có engine thật?**

→ Trong test tự động, giả lập API bằng `Http::fake()` rồi gọi thẳng `search()` / `sync()` của driver; thử bằng tay thì chạy engine trong Docker
trên máy dev.

**Câu 5: Có driver mẫu đầy đủ để đọc không?**

→ Có: plugin miễn phí [Meilisearch](https://github.com/gp247-official/Meilisearch) — đăng ký driver, màn cấu hình khoá, kiểm tra kết nối,
`RebuildAwareSearchDriver` để dọn tài liệu cũ.

---

<sub>📅 **Cập nhật lần cuối:** 2026-12-02 · ✍️ **Tác giả (Author):** GP247</sub>
