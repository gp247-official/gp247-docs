> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./product-search.md) · [🇯🇵 日本語](./product-search_ja.md)

# Tìm kiếm sản phẩm trong S-Cart

## Giới thiệu
Từ **shop 3.17.0**, S-Cart tìm sản phẩm qua một **chỉ mục tìm kiếm** riêng thay vì đọc lại toàn bộ mô tả sản phẩm mỗi lần
khách gõ. Cửa hàng hàng chục nghìn sản phẩm vẫn trả kết quả nhanh trên máy chủ nhỏ, khách gõ không dấu vẫn ra sản phẩm có dấu,
gõ tiếng Nhật liền chữ vẫn ra, và sản phẩm khớp tên đứng trước sản phẩm chỉ khớp mô tả. Tài liệu này dành cho chủ cửa hàng:
tìm kiếm khớp thế nào, cần làm gì sau khi cập nhật, và cách dựng lại chỉ mục.

---

## 1. Ở đâu dùng chỉ mục

Cùng một chỉ mục phục vụ mọi nơi tìm sản phẩm:

| Nơi tìm | Ngôn ngữ được tìm |
|---|---|
| Ô tìm của cửa hàng (trang tìm kiếm, lưới sản phẩm) | ngôn ngữ khách đang xem |
| Danh sách sản phẩm trong trang quản trị | ngôn ngữ của trang quản trị |
| REST API (`q` của danh sách sản phẩm v2) | ngôn ngữ trong `lang`, không có thì mọi ngôn ngữ |
| MCP (`search_products` cho trợ lý AI) | mọi ngôn ngữ |

## 2. Tìm kiếm khớp thế nào

- **Mỗi từ bạn gõ khớp phần đầu của một từ** trong: tên, mã SKU, đường dẫn, từ khoá, tên thương hiệu, tên danh mục và khoảng 64 từ
  đầu của mô tả ngắn. Gõ `kett` ra "Electric kettle".
- **Gõ nhiều từ ⇒ sản phẩm phải khớp đủ mọi từ.** `ấm inox` chỉ ra sản phẩm có cả "ấm" lẫn "inox".
- **Không phân biệt hoa thường, không cần dấu**: `am dun nuoc` ra "Ấm đun nước"; `đ` gõ thành `d` cũng được.
- **Tiếng Nhật, Trung, Hàn không cần dấu cách**: `電気ケトル` ra "ステンレス電気ケトル"; gõ **một chữ** (`茶`) ra mọi sản phẩm chứa chữ đó (`緑茶`, `紅茶`).
- **Mã SKU** khớp từ đầu mã: `ZZ-KET` hoặc `zzket` đều ra `ZZ-KET-001`.
- **Thứ tự**: khi khách chưa chọn cách sắp xếp, sản phẩm khớp ở tên đứng trước, rồi SKU, từ khoá, thương hiệu, danh mục, mô tả.
  Khách chọn sắp xếp (giá, mới nhất…) thì theo lựa chọn đó.
- **Từ khoá rất phổ biến**: khi khách chưa chọn sắp xếp và chưa lọc gì, cửa hàng một store chỉ liệt kê **1 000 sản phẩm liên quan nhất** — đủ cho việc tìm của khách và giữ trang tìm kiếm nhanh. Thêm bộ lọc (danh mục, thương hiệu, giá…) hoặc chọn cách sắp xếp thì xem được đủ mọi sản phẩm khớp.
- **Tìm trong danh sách sản phẩm của trang quản trị, trên cửa hàng rất lớn**: khi mọi từ bạn gõ đều có ở hàng chục nghìn sản phẩm, danh sách hiện ngay, còn tổng số kết quả và số trang cuối hiện sau vài giây (thanh phân trang ghi "đang đếm…"; nút trang trước / sau vẫn bấm được). Gõ thêm từ hoặc chọn danh mục thì tổng hiện ngay như thường.

![Trang tìm kiếm: gõ không dấu "khong day" ra ba sản phẩm có chữ "không dây" trong tên](./images/product-search-storefront_vi.png)

> ⚠️ **Khác với trước đây:** S-Cart không còn khớp một đoạn nằm **giữa** từ. Gõ `ettle` không ra "kettle" nữa. Nội dung dài của
> sản phẩm (phần soạn bằng trình soạn thảo) cũng không được tìm — hãy đưa những từ khách hay gõ vào **tên** hoặc **từ khoá** của sản phẩm.

## 3. Sau khi cập nhật từ bản cũ: dựng chỉ mục một lần

Site cài mới có chỉ mục sẵn sàng ngay. Site **cập nhật** từ bản trước shop 3.17.0 cần dựng chỉ mục **một lần**:

1. Chạy cập nhật như thường lệ (`composer update` rồi `php artisan gp247:update`).
2. Vào **Cấu hình → tab Tìm kiếm**, bấm **Dựng lại chỉ mục**.
3. Để trang mở cho tới khi trạng thái chuyển sang **Sẵn sàng**. Đóng trang giữa chừng cũng không sao: mở lại và bấm tiếp, việc dựng chạy
   tiếp từ chỗ dừng.

![Cấu hình → tab Tìm kiếm: trạng thái Sẵn sàng, đã lập 42 / 42 sản phẩm, nút Dựng lại chỉ mục](./images/product-search-settings_vi.png)

Trong lúc chỉ mục chưa sẵn sàng, tìm kiếm **vẫn chạy theo cách cũ** (chậm hơn trên cửa hàng lớn) — cửa hàng không bị gián đoạn. Về sau, bấm **Dựng lại chỉ mục** khi chỉ mục đã sẵn sàng thì tìm kiếm vẫn nhanh suốt thời gian dựng lại. Khối
**Cảnh báo hệ thống** ở trang chủ quản trị nhắc bạn cho tới khi chỉ mục sẵn sàng.

```mermaid
flowchart LR
    A["Cập nhật S-Cart"] --> B["Chỉ mục: Chưa dựng<br/>(tìm theo cách cũ)"]
    B -->|"Cấu hình → Tìm kiếm<br/>Dựng lại chỉ mục"| C["Đang dựng x%"]
    C -->|"đóng trang, mở lại"| C
    C --> D["Sẵn sàng<br/>(tìm kiếm nhanh)"]
```

### Cửa hàng rất lớn
Trình duyệt dựng từng phần nhỏ (500 sản phẩm mỗi lần). Nếu bạn có quyền chạy lệnh trên máy chủ, cửa hàng hàng trăm nghìn sản phẩm nên dựng bằng lệnh:

```bash
php artisan gp247:shop-search-index
```

Xem trạng thái mà không dựng: `php artisan gp247:shop-search-index --status`. Lệnh chạy lại nhiều lần vẫn cho cùng kết quả, và tiếp tục được nếu bị ngắt.

## 4. Chỉ mục tự cập nhật

Bạn **không cần cron hay queue**: lưu, nhân bản hoặc xoá sản phẩm thì chỉ mục của sản phẩm đó được cập nhật ngay sau khi trang lưu xong.
Đổi tên thương hiệu hoặc danh mục thì các sản phẩm liên quan được cập nhật dần ở những lượt tìm kiếm sau. Tab **Tìm kiếm** cho biết số
sản phẩm đã lập, số đang chờ lập lại và lần dựng gần nhất.

> Plugin hoặc công cụ nhập dữ liệu **ghi thẳng vào cơ sở dữ liệu** (không qua trang quản trị) có thể làm chỉ mục cũ đi. Khi kết quả tìm
> kiếm không khớp dữ liệu, bấm **Dựng lại chỉ mục**.

## 5. Dùng công cụ tìm kiếm bên ngoài

Cửa hàng rất lớn có thể dùng công cụ tìm kiếm chuyên dụng (Meilisearch, Typesense, OpenSearch, Algolia…) qua một plugin. Khi đã cài plugin,
tab **Tìm kiếm** có thêm ô **Công cụ tìm kiếm** để chọn. S-Cart vẫn tự kiểm tra từng kết quả (cửa hàng, trạng thái, tồn kho) trước khi hiển thị,
và nếu công cụ bên ngoài lỗi hoặc chậm thì tự quay về chỉ mục của S-Cart — cửa hàng không bị gián đoạn.

---

## Hỏi đáp

**Khách gõ một đoạn giữa tên sản phẩm thì sao?**
Không ra. Hãy thêm vào **từ khoá** của sản phẩm những cách gọi khách hay dùng (tên viết tắt, tên khác).

**Chỉ mục chiếm bao nhiêu chỗ trong cơ sở dữ liệu?**
Tab **Tìm kiếm** hiện dung lượng ước tính. Thường cùng cỡ với bảng mô tả sản phẩm (đo thử 50.000 sản phẩm, ba ngôn ngữ: khoảng 1,5 lần); mô tả ngắn càng dài thì chỉ mục càng lớn.

**Shared hosting không có cron có dùng được không?**
Có. Mọi việc chạy ngay trong trang (lưu sản phẩm, nút dựng lại), không cần cron, queue hay lệnh trên máy chủ.

**Ai thấy tab Tìm kiếm?**
Người có quyền cấu hình cửa hàng. Chỉ quản trị viên của cửa hàng gốc dựng lại được chỉ mục và chọn công cụ tìm kiếm.
