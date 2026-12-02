> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./cache-system.md) · [🇯🇵 日本語](./cache-system_ja.md)

# Xử lý Cache trong GP247

## Giới thiệu
Tài liệu này giải thích **cache (bộ nhớ đệm) trong GP247 hoạt động thế nào**: màn hình "Hiệu năng & Cache" trong admin gồm những gì, GP247 **cache cái gì và KHÔNG cache cái gì**, cơ chế **xóa cache đúng cách**, và cách dùng các hàm cache cho lập trình viên. Dành cho chủ site và người phát triển. Đọc xong bạn biết bật/tắt cache an toàn, xóa cache khi dữ liệu bị "cũ", và hiểu vì sao giá/tồn kho sản phẩm **không** được cache.

## Cache là gì và GP247 dùng nó ở đâu

Cache là bản sao tạm của một kết quả tính toán/truy vấn, lưu lại để **lần sau lấy cho nhanh** thay vì hỏi lại cơ sở dữ liệu. Đổi lại, dữ liệu trong cache có thể **cũ (stale)** cho tới khi hết hạn hoặc bị xóa.

Trong GP247, cache được dùng có chọn lọc cho vài **danh sách ít thay đổi ở trang admin**:

- **Danh sách tiêu đề Danh mục** (dropdown chọn danh mục cha khi thêm/sửa danh mục).
- **Danh sách tiêu đề Trang CMS** (dropdown chọn trang).
- **Danh sách Quốc gia** (dùng ở nhiều form).

> ⚠️ **GP247 KHÔNG cache trang storefront, KHÔNG cache giá và tồn kho sản phẩm.** Những thứ đó cần realtime — xem mục "Cái gì KHÔNG nên cache".

## Cache driver — GP247 lưu cache ở đâu

GP247 dùng hệ thống cache của Laravel. Nơi lưu cache do biến `CACHE_STORE` trong file `.env` quyết định. Mặc định:

```
CACHE_STORE=database
```

Nghĩa là cache được lưu trong **bảng cơ sở dữ liệu** — chạy được ở **mọi môi trường**, kể cả shared host không có Redis/Memcached. Đây là lựa chọn an toàn nhất và là mặc định của GP247.

| Môi trường | `CACHE_STORE` gợi ý | Ghi chú |
| --- | --- | --- |
| Shared host | `database` (mặc định) | Không cần cài gì thêm |
| VPS / Docker | `database` hoặc `redis` | `redis` nhanh hơn nếu có sẵn |
| Chạy test | `array` | Cache chỉ nằm trong RAM một request |

> **Lưu ý kỹ thuật quan trọng:** driver `database` (và `file`) **không hỗ trợ xóa cache theo mẫu (wildcard) hay theo tag**. Đây là lý do GP247 dùng cơ chế "version-bump" để xóa cache — xem mục bên dưới.

## Màn hình "Hiệu năng & Cache"

> ℹ️ **Có từ:** gp247/core 3.22.0 (trước đó màn này tên là "Config Cache Manager" và chỉ có 5 trường cấu hình cache danh sách — nay không còn, xem mục "Danh sách tra cứu tự dùng cache theo driver" bên dưới).

Vào **Admin → Quản lý chung → Hiệu năng & Cache**. Màn này giúp chủ site tự xem cache có chạy đúng không và tự xoá / dựng lại cache **mà không cần quyền chạy lệnh trên máy chủ** — hữu ích nhất với shared host. Chỉ tài khoản có quyền cấu hình hệ thống mới mở được; quản trị viên của cửa hàng con không thấy màn này.

![Màn Hiệu năng & Cache: khối Trạng thái cache (bộ nhớ cache giữ được dữ liệu giữa các request, driver database, cache cấu hình và cache route đang tắt), khối Xoá và dựng lại cache với ba nút Thực hiện, khối Khi nào nên dùng Redis hoặc Memcached; menu bên trái mở nhóm Quản lý chung, mục Hiệu năng & Cache đang chọn](./images/performance-cache_vi.jpg)

Màn có 3 khối, đọc từ trên xuống:

| Khối | Cho biết / làm gì |
| --- | --- |
| **Trạng thái cache** | Driver cache đang dùng; cảnh báo đỏ nếu driver là `array` hoặc `null` (không giữ dữ liệu giữa các request); với driver `database` thì số dòng đã hết hạn đang chờ dọn. Cùng kết quả với dòng `cache_store` của `php artisan gp247:doctor`. Thêm hai dòng: cache cấu hình và cache route của Laravel đang bật hay tắt. |
| **Xoá và dựng lại cache** | Các nút thao tác (bảng dưới). Mỗi nút hỏi xác nhận trước khi chạy và được ghi vào nhật ký thao tác admin. |
| **Khi nào nên dùng Redis hoặc Memcached** | Hướng dẫn ngắn đổi `CACHE_STORE` — xem mục "Cache driver" ở trên. |

Các nút ở khối **Xoá và dựng lại cache**:

| Nút | Làm gì | Khi nào dùng |
| --- | --- | --- |
| **Xoá cache dữ liệu GP247** | Xoá cache danh sách danh mục, trang, quốc gia (giống `gp247_cache_clear('cache_all')`). **Không** xoá phiên đăng nhập, khoá chống chạy trùng hay cache khác. | Danh sách ở admin vẫn hiện dữ liệu cũ sau khi sửa. |
| **Xoá cache sitemap** | Sitemap của **mọi** cửa hàng được tạo lại ở lượt truy cập kế tiếp. Chỉ có khi site cài gp247/front. | Sitemap chưa có sản phẩm, trang hoặc bài viết mới. |
| **Dựng lại cache cấu hình, route, view** | Giống lệnh `php artisan gp247:cache-rebuild`: cache cấu hình và cache route chỉ được dựng lại **nếu site đang dùng**; view đã biên dịch luôn được xoá. Không bật cache mà site đang tắt. Việc dựng lại chạy ngay sau khi trang trả lời; tải lại trang để xem trạng thái mới, lỗi (nếu có) ghi vào nhật ký lỗi của site. | Sau khi chép file mới lên máy chủ, sửa file `.env`, hoặc đổi `CACHE_STORE`. |

> Plugin cũng có thể thêm nút của riêng mình vào khối này (lập trình viên: đăng ký vào `gp247-config.admin.cache_actions`, lớp xử lý cài giao diện `GP247\Core\Support\Cache\CacheAction`).

### Danh sách tra cứu tự dùng cache theo driver

Ba danh sách nhỏ — tên **danh mục**, tên **trang** (dùng ở các form admin) và **quốc gia** (dùng cả ở đăng ký, tài khoản, giỏ hàng, thanh toán) — tự quyết định có dùng cache hay không, **không cần cấu hình**:

| Driver cache (`CACHE_STORE`) | Ba danh sách |
| --- | --- |
| `redis`, `memcached` (và `dynamodb`) | Dùng cache, giữ **10 phút** |
| `database` (mặc định), `file`, `apc`, `octane`, `failover` và driver khác | Đọc thẳng từ CSDL — mỗi danh sách chỉ một truy vấn nhỏ, đọc cache cũng tốn ngang |

`apc` và `octane` là cache riêng của từng máy chủ (site chạy nhiều máy chủ sẽ không xoá đồng bộ), nên không được dùng cho ba danh sách này. Nếu nhiều site dùng chung một máy chủ Redis / Memcached, đặt `CACHE_PREFIX` riêng cho mỗi site trong `.env` để dữ liệu cache không lẫn nhau.

Sửa / xoá danh mục hoặc trang thì cache của danh sách đó **tự xoá** ngay (cơ chế "version-bump" bên dưới). Muốn xoá ngay mọi danh sách: bấm **Xoá cache dữ liệu GP247**.

> 📌 Trước gp247/core 3.22.0, màn này có 5 trường cấu hình: **Status**, **Cache time**, **Cache category**, **Cache page**, **Cache country**. Các trường này đã bỏ; giá trị cũ vẫn nằm trong CSDL nhưng không còn được dùng.

## Cái gì được cache, cái gì KHÔNG nên cache

Đây là phần quan trọng nhất để dùng cache **đúng chuẩn production**.

### ✅ An toàn để cache (GP247 đang cache)
Chỉ những danh sách **gần như bất biến** và **chỉ chứa tiêu đề** (id + tên):
- Tiêu đề danh mục, tiêu đề trang CMS, danh sách quốc gia.

Chúng an toàn vì: hiếm khi đổi, và **không chứa giá/tồn kho** — dù có cũ vài phút cũng không gây sai nghiệp vụ.

### ❌ KHÔNG nên cache
- **Giá và tồn kho sản phẩm.** Đây là dữ liệu **realtime**: giá đổi khi khuyến mãi, tồn kho trừ theo **từng đơn hàng**. Nếu cache, admin/khách có thể thấy giá cũ hoặc tồn sai ngay sau khi thay đổi. Rủi ro này là **tiền bạc**, không chỉ hiển thị → GP247 **không** cache sản phẩm.
- **Trang storefront, giỏ hàng, đơn hàng, tồn kho** — mọi thứ phụ thuộc thời điểm hoặc theo từng người dùng.

> Nguyên tắc rút gọn: **chỉ cache thứ ít đổi và không liên quan tiền/kho.** Khi phân vân, đừng cache — đúng đắn quan trọng hơn nhanh.

## Cơ chế xóa cache: "version-bump"

Vì driver `database` không xóa được cache theo mẫu, GP247 dùng mẹo **đánh số phiên bản (version)**:

- Mỗi nhóm cache có một "số phiên bản" lưu riêng (ví dụ nhóm `category`).
- Khóa cache **nhúng số phiên bản** vào tên: `{store}_cache_category_{ngôn-ngữ}_v{phiên-bản}`.
- **Xóa cache = tăng số phiên bản lên 1.** Ngay lập tức mọi khóa mang số cũ trở nên "không ai hỏi tới" nữa, và sẽ tự bị dọn khi hết TTL.

Ưu điểm: **một lần tăng số** là vô hiệu hóa cache cho **mọi cửa hàng × mọi ngôn ngữ** cùng lúc, không cần liệt kê từng khóa.

```mermaid
flowchart LR
    A["Sửa/xóa 1 danh mục<br/>(qua admin)"] --> B["gp247_cache_clear('cache_category')"]
    B --> C["Tăng version nhóm category<br/>v3 → v4"]
    C --> D["Khóa cũ ..._v3 bị bỏ rơi<br/>→ hết TTL tự dọn"]
    D --> E["Lần đọc sau tạo khóa ..._v4<br/>→ dữ liệu tươi"]
```

Khi nào cache **tự** được xóa:
- Sửa/xóa **Danh mục** → tăng version nhóm `category`.
- Sửa/xóa **Trang CMS** → tăng version nhóm `page`.

Còn nhóm `country` dùng khóa phẳng nên được xóa trực tiếp.

> **"Xóa tất cả" (`cache_all`) chỉ xóa các nhóm cache của GP247** (`category`, `page`, `country`). Nó **không** còn xóa sạch toàn bộ cache hệ thống như trước (tránh xóa nhầm cache SEO/sitemap, cache trình quản lý cập nhật…).

## Dành cho lập trình viên: các hàm cache

GP247 cung cấp sẵn các hàm helper (khai báo trong `vendor/gp247/core/src/Library/Helpers/cache.php`):

1. **Lưu một giá trị vào cache** (dùng TTL từ cấu hình `cache_time`, mặc định 600s):

   ```php
   gp247_cache_set('my_cache_key', $data);
   // hoặc chỉ định TTL riêng (giây):
   gp247_cache_set('my_cache_key', $data, 3600);
   ```

2. **Xóa (vô hiệu hóa) một nhóm cache:**

   ```php
   gp247_cache_clear('cache_category'); // tăng version nhóm category
   gp247_cache_clear('cache_page');     // tăng version nhóm page
   gp247_cache_clear('cache_country');  // xóa khóa country
   gp247_cache_clear('cache_all');      // xóa mọi nhóm GP247 (không flush toàn hệ thống)
   ```

3. **Tự làm cache theo version cho dữ liệu của bạn** (khi cần vô hiệu hàng loạt theo cửa hàng × ngôn ngữ):

   ```php
   // Đọc số phiên bản hiện tại của một nhóm (mặc định 1)
   $ver = gp247_cache_version('my_group');

   // Nhúng version vào khóa
   $key = 'my_group_' . $storeId . '_' . gp247_get_locale() . '_v' . $ver;

   // Khi dữ liệu thay đổi, tăng version để vô hiệu toàn bộ khóa cũ
   gp247_cache_bump('my_group');
   ```

> Muốn "khóa" một hàm helper không bị GP247 định nghĩa (để tự override), thêm tên hàm vào mảng `config('gp247_functions_except')` — mọi hàm trên đều tôn trọng cơ chế này.

## Xử lý sự cố thường gặp

- **Dữ liệu bị "cũ" sau khi sửa:** vào màn **Hiệu năng & Cache** bấm **Xoá cache dữ liệu GP247**. Tránh `php artisan cache:clear` trên site đang chạy: lệnh này xoá **toàn bộ** cache, kể cả giới hạn đăng nhập sai và khoá chống chạy trùng.

- **Muốn chắc chắn danh sách đọc dữ liệu mới nhất khi kiểm tra:** với driver `database` (mặc định) danh sách vốn đã đọc thẳng từ CSDL; với Redis / Memcached, bấm **Xoá cache dữ liệu GP247**.
- **Sau khi deploy code mới hoặc sửa `.env`:** bấm **Dựng lại cache cấu hình, route, view**, hoặc chạy:

  ```
  php artisan gp247:cache-rebuild
  ```

- **Sau khi bấm "Dựng lại cache…", tải lại trang thấy cache cấu hình / route chuyển sang "Đang tắt":** việc dựng lại không thành công, chi tiết lỗi nằm trong nhật ký lỗi của site (thường là thư mục `bootstrap/cache` không ghi được). Nếu site lỗi sau đó, xoá các file `config.php` và `routes-v*.php` trong thư mục `bootstrap/cache` (nếu có) bằng trình quản lý file của hosting — site sẽ chạy không dùng cache cấu hình / route.

## Hỏi & Đáp (Q&A)

**Câu 1: Cache có làm site nhanh hơn nhiều không?**
Với đa số site, phần GP247 cache (ba danh sách tra cứu) nhỏ nên lợi ích khiêm tốn, và chỉ có khi dùng Redis hoặc Memcached. Cache ở GP247 nhằm **giảm truy vấn lặp**, không phải để tăng tốc storefront. Storefront nhanh hay chậm phụ thuộc yếu tố khác (server, ảnh, số truy vấn).

**Câu 2: Vì sao không có tùy chọn cache sản phẩm?**
Vì sản phẩm gắn với **giá và tồn kho** cần realtime. Cache chúng dễ gây giá cũ / tồn sai sau khi thay đổi hoặc sau mỗi đơn hàng. Đây là rủi ro tiền bạc, nên GP247 cố tình không cache sản phẩm.

**Câu 3: Tôi sửa tên danh mục nhưng dropdown vẫn hiện tên cũ?**
Từ bản 2026-08-12, việc sửa/xóa danh mục **tự** xóa cache đúng cách. Nếu vẫn thấy cũ (bản cũ hơn, hoặc dữ liệu đổi ngoài admin), vào màn **Hiệu năng & Cache** bấm **Xoá cache dữ liệu GP247**.

**Câu 4: Vì sao không còn chỉnh thời gian cache hay bật / tắt từng danh sách?**
Vì đó là quyết định kỹ thuật phụ thuộc driver cache, không phải lựa chọn kinh doanh. Với driver `database` / `file`, cache ba danh sách này không làm site nhanh hơn nên GP247 đọc thẳng; với Redis / Memcached GP247 tự cache 10 phút, và danh mục / trang tự xoá cache khi sửa.

**Câu 5: Nút "Xoá cache dữ liệu GP247" có xóa nhầm dữ liệu quan trọng không?**
Không. Nút này (tức `cache_all`) chỉ xóa các nhóm cache của GP247 (`category`, `page`, `country`). Nó **không** flush toàn bộ cache hệ thống, nên không đụng tới cache SEO/sitemap hay các cache khác.

**Câu 6: Shared host của tôi không có Redis, cache vẫn chạy chứ?**
Có. Mặc định `CACHE_STORE=database` lưu cache trong bảng CSDL, chạy tốt trên mọi shared host. Không cần cài thêm gì.

**Câu 7: Tôi là lập trình viên, muốn cache dữ liệu riêng thì dùng gì?**
Dùng `gp247_cache_set()` để lưu, và nếu cần vô hiệu hàng loạt theo cửa hàng/ngôn ngữ thì áp dụng bộ đôi `gp247_cache_version()` + `gp247_cache_bump()` như ví dụ ở mục "Dành cho lập trình viên".

**Câu 8: Đổi sang Redis thì cần làm gì để ba danh sách dùng cache?**
Không cần làm gì thêm: đặt `CACHE_STORE=redis` trong `.env`, bấm **Dựng lại cache cấu hình, route, view** — GP247 tự nhận ra driver và dùng cache cho ba danh sách.

**Câu 9: Bảng `cache` trong CSDL có phình to mãi không?**
Không. Laravel chỉ xoá một dòng cache hết hạn khi có người đọc lại đúng dòng đó, nên nhiều dòng cũ nằm lại. GP247 tự dọn: mỗi giờ, sau một lượt truy cập bất kỳ, xoá tối đa 500 dòng đã hết hạn — không cần cron. Dòng `cache_store` của `php artisan gp247:doctor` cho biết còn bao nhiêu dòng chờ dọn.

**Câu 10: Có được đặt `CACHE_STORE=array` cho site thật không?**
Không. `array` chỉ giữ cache trong một request — giới hạn đăng nhập sai, khoá chống chạy trùng và mã xác nhận sẽ không còn tác dụng. Block "Cảnh báo hệ thống" trên dashboard và `gp247:doctor` sẽ báo. Chỉ dùng `array` khi chạy test.

## Lịch sử thay đổi
<!-- Chỉ ghi khi có thay đổi về logic/hành vi. Dòng mới nhất ở trên cùng. Mỗi ngày một dòng: cùng ngày thì gộp vào dòng có sẵn, không tách dòng mới. -->

| Ngày | Phiên bản GP247 | Thay đổi |
| --- | --- | --- |
| 2026-12-02 | gp247/core 3.22.0 | Màn "Config Cache Manager" thành "Hiệu năng & Cache": thêm trạng thái cache, nút xoá cache dữ liệu GP247 / xoá cache sitemap / dựng lại cache cấu hình-route-view, hướng dẫn Redis; bỏ 5 trường cấu hình cache danh sách — danh mục / trang / quốc gia tự dùng cache khi driver lưu trong bộ nhớ (Redis, Memcached) |

---

<sub>📅 **Cập nhật lần cuối:** 2026-12-02 · ✍️ **Tác giả (Author):** GP247</sub>
