> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./product-search.md) · [🇯🇵 日本語](./product-search_ja.md)

# Tìm kiếm sản phẩm trong S-Cart

## Giới thiệu
S-Cart tìm sản phẩm qua một **chỉ mục tìm kiếm** riêng thay vì đọc lại toàn bộ mô tả sản phẩm mỗi lần khách gõ. Cửa hàng hàng chục
nghìn sản phẩm vẫn trả kết quả nhanh trên máy chủ nhỏ, khách gõ không dấu vẫn ra sản phẩm có dấu, gõ tiếng Nhật liền chữ vẫn ra, và sản
phẩm khớp tên đứng trước sản phẩm chỉ khớp mô tả. Tài liệu này dành cho chủ cửa hàng: tìm kiếm khớp thế nào, cần làm gì sau khi cập nhật,
cách dựng lại chỉ mục và khi nào nên dùng công cụ tìm kiếm bên ngoài.

## Nhìn nhanh

```mermaid
flowchart LR
    A["Khách gõ từ khoá"] --> B["Chỉ mục tìm kiếm<br/>(hoặc công cụ bên ngoài)"]
    B --> C["S-Cart kiểm tra lại<br/>cửa hàng, trạng thái, tồn kho"]
    C --> D["Kết quả:<br/>khớp tên đứng trước"]
```

- **Nhanh trên cửa hàng lớn** — chỉ mục được dựng sẵn, mỗi lượt tìm không phải đọc lại mọi mô tả.
- **Gõ thế nào cũng ra** — không dấu, không phân biệt hoa thường, tiếng Nhật / Trung / Hàn không cần dấu cách, katakana nửa độ rộng hay hiragana đều ra.
- **Khớp phần đầu của từ** — gõ `kett` ra "kettle", nhưng một đoạn nằm giữa từ thì không.
- **Tự cập nhật, không cần cron** — lưu hay xoá sản phẩm là chỉ mục của sản phẩm đó đổi theo.
- **Site cập nhật từ bản cũ dựng chỉ mục một lần** — ở **Cấu hình → Tìm kiếm**; trong lúc chờ, tìm kiếm vẫn chạy theo cách cũ.

> ℹ️ **Có từ:** gp247/shop 3.17.0

## Trong trang này
- [1. Ở đâu dùng chỉ mục](#1-ở-đâu-dùng-chỉ-mục)
- [2. Tìm kiếm khớp thế nào](#2-tìm-kiếm-khớp-thế-nào) — cách khớp từ, thứ tự kết quả
- [3. Sau khi cập nhật từ bản cũ: dựng chỉ mục một lần](#3-sau-khi-cập-nhật-từ-bản-cũ-dựng-chỉ-mục-một-lần)
- [4. Chỉ mục tự cập nhật](#4-chỉ-mục-tự-cập-nhật)
- [5. Dùng công cụ tìm kiếm bên ngoài](#5-dùng-công-cụ-tìm-kiếm-bên-ngoài) — plugin Meilisearch
- [6. Cho lập trình viên](#6-cho-lập-trình-viên)
- [Điều kiện & ràng buộc](#điều-kiện--ràng-buộc-hiểu-trước-khi-thao-tác)

---

## 1. Ở đâu dùng chỉ mục

Cùng một chỉ mục phục vụ mọi nơi tìm sản phẩm:

| Nơi tìm | Ngôn ngữ được tìm |
|---|---|
| Ô tìm của cửa hàng (trang tìm kiếm, lưới sản phẩm) | ngôn ngữ khách đang xem |
| Danh sách sản phẩm trong trang quản trị | ngôn ngữ của trang quản trị |
| REST API (danh sách sản phẩm) | ngôn ngữ được yêu cầu, không chỉ định thì mọi ngôn ngữ |
| Trợ lý AI kết nối qua MCP | mọi ngôn ngữ |

## 2. Tìm kiếm khớp thế nào

- **Mỗi từ bạn gõ khớp phần đầu của một từ** trong: tên, mã SKU, đường dẫn, từ khoá, tên thương hiệu, tên danh mục và khoảng 64 từ
  đầu của mô tả ngắn. Gõ `kett` ra "Electric kettle".
- **Gõ nhiều từ ⇒ sản phẩm phải khớp đủ mọi từ.** `ấm inox` chỉ ra sản phẩm có cả "ấm" lẫn "inox".
- **Không phân biệt hoa thường, không cần dấu**: `am dun nuoc` ra "Ấm đun nước"; `đ` gõ thành `d` cũng được.
- **Tiếng Nhật, Trung, Hàn không cần dấu cách**: `電気ケトル` ra "ステンレス電気ケトル"; gõ **một chữ** (`茶`) ra mọi sản phẩm chứa chữ đó (`緑茶`, `紅茶`).
- **Katakana nửa độ rộng và hiragana**: `ｹﾄﾙ` (hay gặp khi nhập dữ liệu từ máy bán hàng, bảng tính cũ) và `けとる` đều ra "ケトル", và ngược lại.
  Tìm theo cách đọc của chữ Hán thì không: `でんき` không ra "電気".
- **Mã SKU** khớp từ đầu mã: `ZZ-KET` hoặc `zzket` đều ra `ZZ-KET-001`. Mã có đoạn một ký tự như `ZZ-2-1` ra đúng mã đó *(từ gp247/shop 3.19)*.
- **Thứ tự**: khi khách chưa chọn cách sắp xếp, sản phẩm khớp ở tên đứng trước, rồi SKU, từ khoá, thương hiệu, danh mục, mô tả. Các sản
  phẩm khớp ngang nhau theo **thứ tự sắp xếp bạn đặt** trong trang quản trị, rồi sản phẩm mới hơn trước. Khách chọn sắp xếp (giá, mới
  nhất…) thì theo lựa chọn đó.
- **Từ khoá rất phổ biến**: khi khách chưa chọn sắp xếp và chưa lọc gì, cửa hàng một store chỉ liệt kê **1 000 sản phẩm liên quan nhất**
  — đủ cho việc tìm của khách và giữ trang tìm kiếm nhanh. Thêm bộ lọc (danh mục, thương hiệu, giá…) hoặc chọn cách sắp xếp thì xem được
  đủ mọi sản phẩm khớp.
- **Tìm trong danh sách sản phẩm của trang quản trị, trên cửa hàng rất lớn**: khi mọi từ bạn gõ đều có ở hàng chục nghìn sản phẩm, danh
  sách hiện ngay, còn tổng số kết quả và số trang cuối hiện sau vài giây (thanh phân trang ghi "đang đếm…"; nút trang trước / sau vẫn bấm
  được). Gõ thêm từ hoặc chọn danh mục thì tổng hiện ngay như thường.

![Trang tìm kiếm: gõ không dấu "khong day" ra ba sản phẩm có chữ "không dây" trong tên](./images/product-search-storefront_vi.png)

> ⚠️ **Khác với trước đây:** S-Cart không còn khớp một đoạn nằm **giữa** từ. Gõ `ettle` không ra "kettle" nữa. Nội dung dài của
> sản phẩm (phần soạn bằng trình soạn thảo) cũng không được tìm — hãy đưa những từ khách hay gõ vào **tên** hoặc **từ khoá** của sản phẩm.

## 3. Sau khi cập nhật từ bản cũ: dựng chỉ mục một lần

Site cài mới có chỉ mục sẵn sàng ngay. Site **cập nhật** từ bản cũ hơn cần dựng chỉ mục **một lần**:

1. Chạy cập nhật như thường lệ (`composer update` rồi `php artisan gp247:update`).
2. Vào **Cấu hình → tab Tìm kiếm**, bấm **Dựng lại chỉ mục**.
3. Để trang mở cho tới khi trạng thái chuyển sang **Sẵn sàng**. Đóng trang giữa chừng cũng không sao: mở lại và bấm tiếp, việc dựng chạy
   tiếp từ chỗ dừng.

![Cấu hình → tab Tìm kiếm: trạng thái Sẵn sàng, đã lập 42 / 42 sản phẩm, nút Dựng lại chỉ mục](./images/product-search-settings_vi.png)

Trong lúc chỉ mục chưa sẵn sàng, tìm kiếm **vẫn chạy theo cách cũ** (chậm hơn trên cửa hàng lớn) — cửa hàng không bị gián đoạn. Về sau,
bấm **Dựng lại chỉ mục** khi chỉ mục đã sẵn sàng thì tìm kiếm vẫn nhanh suốt thời gian dựng lại. Khối **Cảnh báo hệ thống** ở trang chủ
quản trị nhắc bạn cho tới khi chỉ mục sẵn sàng.

```mermaid
flowchart LR
    A["Cập nhật S-Cart"] --> B["Chỉ mục: Chưa dựng<br/>(tìm theo cách cũ)"]
    B -->|"Cấu hình → Tìm kiếm<br/>Dựng lại chỉ mục"| C["Đang dựng x%"]
    C -->|"đóng trang, mở lại"| C
    C --> D["Sẵn sàng<br/>(tìm kiếm nhanh)"]
```

### Cửa hàng rất lớn
Trình duyệt dựng từng phần nhỏ (500 sản phẩm mỗi lần). Nếu bạn có quyền chạy lệnh trên máy chủ, cửa hàng hàng trăm nghìn sản phẩm nên
dựng bằng lệnh:

```bash
php artisan gp247:shop-search-index
```

Xem trạng thái mà không dựng: `php artisan gp247:shop-search-index --status`. Lệnh chạy lại nhiều lần vẫn cho cùng kết quả, và tiếp tục
được nếu bị ngắt.

## 4. Chỉ mục tự cập nhật

Bạn **không cần cron hay queue**: lưu, nhân bản hoặc xoá sản phẩm thì chỉ mục của sản phẩm đó được cập nhật ngay sau khi trang lưu xong.
Đổi tên thương hiệu hoặc danh mục thì các sản phẩm liên quan được cập nhật dần ở những lượt tìm kiếm sau. Tab **Tìm kiếm** cho biết số
sản phẩm đã lập, số đang chờ lập lại và lần dựng gần nhất.

> Plugin hoặc công cụ nhập dữ liệu **ghi thẳng vào cơ sở dữ liệu** (không qua trang quản trị) có thể làm chỉ mục cũ đi. Khi kết quả tìm
> kiếm không khớp dữ liệu, bấm **Dựng lại chỉ mục**.

## 5. Dùng công cụ tìm kiếm bên ngoài

Chỉ mục của S-Cart đủ cho phần lớn cửa hàng. Cửa hàng rất lớn, hoặc cần tìm được cả khi khách gõ sai chính tả, có thể dùng
**Meilisearch** — một công cụ tìm kiếm chuyên dụng — qua plugin miễn phí [Meilisearch](https://github.com/gp247-official/Meilisearch)
(cần một máy chủ Meilisearch; README của plugin hướng dẫn cài).

1. Cài và bật plugin, nhập địa chỉ và khoá của máy chủ Meilisearch.
2. Vào **Cấu hình → Tìm kiếm**, chọn **Meilisearch** ở ô **Công cụ tìm kiếm**.
3. Bấm **Dựng lại chỉ mục** để gửi toàn bộ sản phẩm sang. Chỉ khi lần dựng lại này xong, cửa hàng mới bắt đầu tìm qua Meilisearch.

S-Cart vẫn tự kiểm tra từng kết quả (cửa hàng, trạng thái, tồn kho) trước khi hiển thị. Nếu Meilisearch lỗi hoặc trả lời chậm, cửa hàng
tự quay về chỉ mục của S-Cart — khách vẫn tìm được sản phẩm.

## 6. Cho lập trình viên

Muốn nối một công cụ tìm kiếm khác (Typesense, OpenSearch, Algolia…), hãy viết một plugin driver theo
[Viết driver tìm kiếm sản phẩm](../../extension/create-search-driver_vi.md).

> 💡 **Làm cùng AI agent?** Dùng skill **`gp247-plugin-create`** trong repo
> [gp247-skills](https://github.com/gp247-official/gp247-skills) để dựng khung plugin, rồi làm phần driver theo trang trên.

---

## Điều kiện & ràng buộc (hiểu trước khi thao tác)

**Ai làm được gì**
- **Thấy tab Tìm kiếm**: người có quyền cấu hình cửa hàng.
- **Dựng lại chỉ mục và chọn công cụ tìm kiếm**: chỉ quản trị viên của cửa hàng gốc — chỉ mục dùng chung cho cả site, một cửa hàng con
  không nên làm cả site phải dựng lại.

**Khi tìm**
- **Chỉ khớp phần đầu của từ** — đó là cách chỉ mục được nhanh; muốn khách tìm bằng tên khác, thêm tên đó vào **từ khoá** của sản phẩm.
- **Nội dung dài (phần soạn bằng trình soạn thảo) không được tìm**, mô tả ngắn chỉ khoảng 64 từ đầu — để chỉ mục gọn và kết quả sát.
- **Tối đa 1 000 kết quả liên quan nhất** khi chưa lọc và chưa chọn sắp xếp, trên cửa hàng một store — để trang tìm kiếm nhanh với từ
  khoá phổ biến.

**Khi dựng lại và khi đổi công cụ**
- **Không đổi được công cụ tìm kiếm khi đang dựng lại** — tránh gửi một nửa sản phẩm sang công cụ cũ, một nửa sang công cụ mới.
- **Công cụ bên ngoài vừa chọn chưa trả lời tìm kiếm cho tới khi dựng lại xong một lần** — lúc đầu nó chưa có sản phẩm nào; trả lời sớm
  thì mọi lượt tìm sẽ ra trống.

## Hỏi & Đáp (Q&A)
**Câu 1: Khách gõ một đoạn giữa tên sản phẩm thì sao?**

→ Không ra. Hãy thêm vào **từ khoá** của sản phẩm những cách gọi khách hay dùng (tên viết tắt, tên khác).

**Câu 2: Chỉ mục chiếm bao nhiêu chỗ trong cơ sở dữ liệu?**

→ Tab **Tìm kiếm** hiện dung lượng ước tính. Thường cùng cỡ với bảng mô tả sản phẩm (đo thử 50.000 sản phẩm, ba ngôn ngữ: khoảng
1,5 lần); mô tả ngắn càng dài thì chỉ mục càng lớn.

**Câu 3: Shared hosting không có cron có dùng được không?**

→ Có. Mọi việc chạy ngay trong trang (lưu sản phẩm, nút dựng lại), không cần cron, queue hay lệnh trên máy chủ. Riêng Meilisearch cần
một máy chủ chạy được dịch vụ đó (VPS hoặc dịch vụ Meilisearch Cloud).

**Câu 4: Ai thấy tab Tìm kiếm?**

→ Người có quyền cấu hình cửa hàng. Chỉ quản trị viên của cửa hàng gốc dựng lại được chỉ mục và chọn công cụ tìm kiếm.

**Câu 5: Hai sản phẩm khớp như nhau thì cái nào đứng trước?**

→ Sản phẩm có **thứ tự sắp xếp** nhỏ hơn (đặt trong trang quản trị) đứng trước; cùng thứ tự thì sản phẩm mới hơn đứng trước.

**Câu 6: Máy chủ Meilisearch tắt thì cửa hàng có mất tìm kiếm không?**

→ Không. S-Cart tự dùng lại chỉ mục của mình; tab **Tìm kiếm** báo bạn dựng lại khi Meilisearch chạy trở lại để nó nhận đủ thay đổi.

---

<sub>📅 **Cập nhật lần cuối:** 2026-12-28 · ✍️ **Tác giả (Author):** GP247</sub>
