> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./release.md) · [🇯🇵 日本語](./release_ja.md)

# Phát hành và bảo mật S-Cart

## Giới thiệu
Trang này dành cho **chủ site và người vận hành** S-Cart (dòng 3.x): cho biết mỗi bản phát hành có gì mới, nên dùng phiên
bản nào và cách cập nhật. Bản mới nhất: **S-Cart 3.19.0** (2026-12-29).

## Phiên bản nên dùng
Chạy `php artisan gp247:info` (hoặc `composer show "gp247/*"`) rồi so từng dòng với cột **Tối thiểu khuyến nghị**:

| Package | Tối thiểu khuyến nghị | Mới nhất |
| --- | --- | --- |
| gp247/core | **3.28.0** | 3.28.0 |
| gp247/front | **3.18.0** | 3.18.2 |
| gp247/shop | **3.21.0** | 3.21.0 |
| gp247/mcp | **2.0.1** | 2.2.0 |

- **Thấp hơn** cột "Tối thiểu khuyến nghị" → nên [cập nhật](#cập-nhật-thế-nào).
- **Đã đạt** → site đã có đủ các cải tiến quan trọng, kể cả khi bạn chưa cài lại S-Cart.
- **Thư viện bên thứ ba** → chạy thêm `composer audit` để kiểm, xem [Thư viện bên thứ ba](#thư-viện-bên-thứ-ba).

> ⚠️ **Lưu ý:** luôn cập nhật **cả bộ package cùng lúc** bằng lệnh ở [Cập nhật thế nào](#cập-nhật-thế-nào) — Composer tự chọn
> các bản khớp nhau (vd `gp247/shop` 3.21.0 cần `gp247/core` ≥ 3.27). Dòng nào còn được hỗ trợ: xem [Vòng đời hỗ trợ](#vòng-đời-hỗ-trợ).

## Vòng đời hỗ trợ
| Dòng | Nền tảng | Trạng thái | Vá bảo mật đến |
| --- | --- | --- | --- |
| **3.x** | Laravel 13 · PHP 8.3+ | ✅ Đang hỗ trợ | 3/2028 |
| 2.x trở xuống | Laravel 12–13 | ⛔ Ngừng hỗ trợ | — |

- **Tính năng mới** chỉ vào dòng mới nhất.
- **Khi có dòng mới:** dòng trước được sửa lỗi nghiêm trọng thêm 6 tháng và vá bảo mật tới thời điểm ở bảng — không quá hạn
  hỗ trợ bảo mật của bản Laravel mà dòng đó dùng.
- **Site còn chạy 2.x trở xuống:** vẫn chạy được nhưng không còn nhận bản sửa nào. Site 2.1 / 2.2 nâng lên 3.x bằng
  `composer require … -W` và `php artisan gp247:update` — xem [Nâng cấp lên dòng 3.x](../install-upgrade/upgrade_vi.md).

## Điểm mới nổi bật
- **Hỏi lại mật khẩu trước thao tác quan trọng** — máy bỏ ngỏ không đủ để tạo tài khoản quản trị mới *(S-Cart 3.19)*
- **Xem trước bản cập nhật** — biết trước việc sẽ làm và bước nào xoá dữ liệu cũ *(S-Cart 3.19)*
- **Thông báo mở đúng đơn** — mọi người có quyền xem đơn đều nhận *(S-Cart 3.18)*
- **Form khách hàng đầy đủ** — giới tính, nhóm khách, tên kana *(S-Cart 3.18)*
- **Nút "Thanh toán ngay" cho đơn chưa trả tiền** — khách trả tiếp đúng đơn, không phải đặt lại *(S-Cart 3.17)*

## Cập nhật thế nào
**Bước 1 —** Sao lưu cơ sở dữ liệu và thư mục site.

**Bước 2 —** Cập nhật code:
```bash
composer update gp247/core gp247/front gp247/shop gp247/mcp
```
Site cài trước S-Cart 3.5.0 chưa có MCP server: chạy `composer require gp247/mcp -W` một lần thay cho lệnh trên.

**Bước 3 —** Áp dụng cập nhật dữ liệu, cấu hình, cache:
```bash
php artisan gp247:update
```

**Bước 4 —** Kiểm tra lại phiên bản bằng `php artisan gp247:info`.

Mỗi bản phát hành có thể có thêm việc riêng — xem mục **📋 Cần làm khi cập nhật** của bản đó bên dưới.
Chi tiết từng bước: [Cập nhật GP247 và S-Cart](../install-upgrade/update_vi.md).

## Các bản phát hành
Mới nhất ở trên. Bản *x.**Y*** có tính năng mới; bản *x.y.**Z*** chỉ sửa lỗi.

### S-Cart 3.19.0 — 2026-12-29
**Hỏi lại mật khẩu trước khi đổi ai vào được trang quản trị; xem trước bản cập nhật.**

**✨ Mới**
- **Hỏi lại mật khẩu trước thao tác quan trọng** — khi thêm, sửa tài khoản quản trị, vai trò Administrator hay cấu hình gửi thư; xác nhận một lần dùng 5 phút
  ([tài liệu](../security/security-accounts-and-access_vi.md))
- **Xem trước bản cập nhật** — `php artisan gp247:update --check` liệt kê việc sẽ làm và bước nào xoá dữ liệu cũ, không thay đổi gì
  ([tài liệu](../cli/cli-install-update_vi.md))
- **Thông báo quản trị cũ tự dọn** — đã đọc giữ 90 ngày, chưa đọc giữ 365 ngày; đổi hoặc tắt được ở màn Hạn lưu giữ dữ liệu
- **Captcha cho form đánh giá** — bật ở cấu hình captcha, mục Đánh giá *(site dùng ProductRating)*
- **Cho lập trình viên:** plugin khai bảng có form dùng trường tuỳ chỉnh qua `gp247-config.admin.custom_field_types`

**🔧 Cải thiện:** hai người cùng sửa thông tin website không ghi đè ô của nhau; số trên biểu tượng giỏ khớp với món đang hiện; khách đăng xuất không làm quản trị viên
trên cùng trình duyệt bị đăng xuất

**📋 Cần làm khi cập nhật**
- Chạy `composer update` rồi `php artisan gp247:update`
- *(Dùng plugin, giao diện tương ứng)* cập nhật ProductRating 1.2.4, MultiVendor 1.2.3, GP247EC 1.0.13, GP247MKP 1.1.15
- *(Đã chép giao diện quản trị ra site)* chạy `php artisan gp247:update --publish=core-view` để có hộp hỏi mật khẩu; lệnh này ghi đè phần bạn đã sửa
- *(Giao diện tự viết)* link xoá món và đăng xuất kiểu cũ vẫn chạy trên chính site; nên đổi sang nút gửi form
- Khách tự đăng ký nay luôn phải nhập email; mỗi khách lưu tối đa 50 địa chỉ

<sub>Gồm core 3.28.0 · front 3.18.2 · shop 3.21.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.19.0)</sub>

### S-Cart 3.18.0 — 2026-12-28
**Thông báo đơn mới tới đúng người và mở đúng đơn; form khách hàng đầy đủ hơn.**

**✨ Mới**
- **Thông báo mở đúng đơn** — bấm vào là tới đơn hoặc yêu cầu thanh toán; mọi người có quyền xem đơn đều nhận *(site nhiều cửa hàng: chỉ người của
  cửa hàng đó và đội quản lý chung)*
- **Form khách hàng đầy đủ** — có giới tính, nhóm khách, tên kana; ô xoá trống được lưu trống, mật khẩu mới nhập hai lần để tránh gõ nhầm
- **Màn cài đặt báo lỗi ngay tại ô** — thông tin website sai hay quá dài được chỉ rõ; bật SMTP mà thiếu máy chủ thì có cảnh báo và thư vẫn gửi bằng cấu hình mặc định
- **Thêm 13 quốc gia** vào danh sách địa chỉ
- **Cho lập trình viên:** plugin khai loại thông báo riêng (người nhận, trang mở, biểu tượng) qua `gp247-config.admin.notice_types`

**🔧 Cải thiện:** trang đăng ký mở được khi bật nhóm khách hàng; giảm giá lớn hơn tiền hàng và xoá trạng thái đang có đơn dùng được từ chối kèm lý do;
license được giữ khi kho plugin không phản hồi

**📋 Cần làm khi cập nhật**
- Chạy `composer update` rồi `php artisan gp247:update`; nếu lệnh báo bảng dữ liệu đang bận, chờ ít phút rồi chạy lại
- *(Dùng plugin, giao diện tương ứng)* cập nhật GP247EC 1.0.12, GP247MKP 1.1.14, MultiStorePro 1.0.8
- *(Giao diện tự viết có trang đăng ký)* nếu bật nhóm khách hàng, đổi ô chọn nhóm thành ô nhập số từ 1 đến 10
- Trường tuỳ chỉnh nay được kiểm đúng loại (số, ngày, email…): giá trị cũ sai loại cần sửa lại khi lưu

<sub>Gồm core 3.27.0 · front 3.18.1 · shop 3.20.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.18.0)</sub>

### S-Cart 3.17.0 — 2026-12-28
**Khách trả tiếp được đơn chưa thanh toán; trình soạn thảo mới còn được vá bảo mật.** Nên cập nhật ngay.

**✨ Mới**
- **Nút "Thanh toán ngay" cho đơn chưa trả tiền** — khách rời cổng thanh toán giữa chừng vẫn trả được đúng đơn đó, không phải đặt lại
- **Trình soạn thảo mới** — thay cho bản cũ đã ngừng được vá, các nút giữ nguyên; ảnh trong bài hiện đúng cả ở email và ứng dụng
- **Khách xem đủ các khoản tiền của đơn** — tạm tính, thuế, phí giao, giảm giá, tổng theo đúng đồng tiền của đơn; danh sách đơn chia trang
- **Đặt hàng không mất phần đã nhập** — tải lại trang vẫn ở đúng bước với địa chỉ và lựa chọn
- **Giỏ hàng luôn đi theo khách** — đăng nhập bằng "ghi nhớ", đăng ký hay đặt lại mật khẩu đều giữ giỏ đã lưu
- **Cho lập trình viên:** `$orderResult`, `$order->amountLines()` cho giao diện; khoá `gp247-config.front.maintenance_open_routes` để giữ trang mở khi bảo trì

**🛡️ Thư viện bên thứ ba:** thay trình soạn thảo TinyMCE — [xem chi tiết](#thư-viện-bên-thứ-ba). **Nên cập nhật ngay.**

**🔧 Cải thiện:** vượt tồn kho được báo ngay ở giỏ; lọc giá chỉ nhập "từ" có tác dụng, tìm mã như `AB-2-1` ra đúng sản phẩm; link trả tiền vẫn mở khi bảo trì

**📋 Cần làm khi cập nhật**
- Chạy `composer update` rồi `php artisan gp247:update`
- *(Dùng plugin, giao diện tương ứng)* cập nhật GP247EC 1.0.11, GP247MKP 1.1.13, GoogleCaptcha 2.1.6, MultiVendor 1.2.1
- *(Giao diện tự viết có trang lịch sử đơn)* thêm dòng phân trang, nếu không khách chỉ thấy 20 đơn mới nhất ([tài liệu](../extension/create-template_vi.md))
- *(nginx tự cấu hình)* thêm `fastcgi_buffer_size 16k;` và `fastcgi_buffers 16 16k;` như file mẫu `docker/nginx/default.conf`
- Dán hoặc kéo ảnh vào bài viết không còn được nhận: dùng nút chèn ảnh

<sub>Gồm core 3.26.0 · front 3.18.0 · shop 3.19.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.17.0)</sub>

### S-Cart 3.16.0 — 2026-12-28
**Đổi mật khẩu là đăng xuất mọi thiết bị khác; captcha chặn đơn rác lúc đặt hàng.** Nên cập nhật ngay.

**✨ Mới**
- **Đổi mật khẩu là đăng xuất mọi thiết bị khác** — khách và quản trị viên giành lại tài khoản ngay khi nghi bị lộ; liên kết đặt lại mật khẩu cũ cũng
  hết hiệu lực ([tài liệu](../security/security-accounts-and-access_vi.md))
- **Captcha khi đặt hàng** — bật captcha cho trang thanh toán thì bot không tạo được đơn rác
- **Nội dung của nhân viên an toàn hơn** — nhân viên định dạng trang, sản phẩm, banner như cũ; mã nhúng chỉ Administrator đặt được
- **Ảnh tải lên không kèm vị trí chụp** — ảnh điện thoại được bỏ GPS và thông tin máy, giữ nguyên chất lượng
- **Trang chủ quản trị theo quyền** — nhân viên chỉ thấy đơn hàng, khách và doanh thu khi được mở màn tương ứng
- **Cho lập trình viên:** `StaffHtml`, `RichHtmlCleaner`, `ImageMetadata` và khoá `gp247-config.admin.home_block_screens` dùng được trong plugin

**🔧 Cải thiện:** các form tài khoản có giới hạn số lần gửi và không cho biết ai có tài khoản; nhật ký thao tác ghi cả công tắc lưu ngay, chỉ
Administrator xoá và xem dữ liệu đã nhập; bật xác minh email thì khách vẫn đăng xuất được và liên kết trong thư luôn chạy

**📋 Cần làm khi cập nhật**
- Chạy `composer update` rồi `php artisan gp247:update`
- *(Gửi thư bằng SMTP, bảo mật TLS)* gửi thử một thư: máy chủ thư không hỗ trợ TLS nay sẽ báo lỗi thay vì gửi không mã hoá
  ([tài liệu](../system/mail-system_vi.md))
- *(Site nhiều cửa hàng)* cửa hàng đang dùng máy chủ thư trong mạng nội bộ sẽ chuyển sang thư của site
- Khối bố cục loại HTML và mã nhúng mới (bản đồ, script) nay cần Administrator lưu
- *(Có ứng dụng riêng dùng REST API)* khách không còn tự đổi email và nhóm qua API hồ sơ
- *(Dùng plugin, giao diện tương ứng)* cập nhật ProductRating 1.2.3, GoogleCaptcha 2.1.5, GP247EC 1.0.10, GP247MKP 1.1.12
- *(Sàn nhiều người bán)* cập nhật MultiVendor 1.2.0, rồi chạy `php artisan gp247:vendor-clean-content` để xem nội dung cũ của người bán cần dọn

<sub>Gồm core 3.25.0 · front 3.17.0 · shop 3.18.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.16.0)</sub>

### S-Cart 3.15.4 — 2026-12-27
Bản sửa lỗi cho thanh toán, vận chuyển và giỏ hàng: tiền thu, phí giao và tổng trong email luôn đúng với đơn.

**🔧 Cải thiện:** link thu tiền tự đóng khi đơn đã huỷ hoặc đã trả đủ, tiền trả thừa có thông báo cho quản trị; giỏ luôn dùng phụ phí hiện tại, giỏ
chỉ có hàng tải về bỏ qua bước giao hàng, hàng bán lẻ theo cân tính cước đúng cân nặng; email đơn hàng hiện đủ thuế và phí khác

**📋 Cần làm khi cập nhật**
- Chạy `composer update` rồi `php artisan gp247:update`
- Đơn còn link thu đang mở, hoặc khách vừa chọn trả online trong 24 giờ, nay không xoá được — hãy huỷ đơn thay vì xoá
  ([tài liệu](../s-cart/order-processing/order-lifecycle_vi.md))
- Giá khuyến mãi nay phải lớn hơn 0 và nhỏ hơn giá bán; sản phẩm đang có giá không hợp lệ cần sửa lại khi lưu
- *(Có dùng Google Analytics / Tag Manager)* đơn trả qua cổng online chỉ báo doanh thu khi đã nhận đủ tiền, nên số có thể thấp hơn trước
- *(Dùng plugin Đánh giá sản phẩm hoặc giao diện GP247-EC, GP247MKP)* cập nhật ProductRating 1.2.2, GP247EC 1.0.9, GP247MKP 1.1.11

<sub>Gồm core 3.23.3 · front 3.16.2 · shop 3.17.7 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.15.4)</sub>

### Các bản cũ hơn
| Bản | Ngày | Tóm tắt |
| --- | --- | --- |
| [S-Cart 3.15.3](https://github.com/gp247-official/s-cart/releases/tag/3.15.3) | 2026-12-27 | Tiền, thuế và tồn kho trong đơn hàng chính xác hơn |
| [S-Cart 3.15.2](https://github.com/gp247-official/s-cart/releases/tag/3.15.2) | 2026-12-27 | Quyền giữa các cửa hàng chặt chẽ hơn; kiểm lại giao hàng, thanh toán lúc đặt hàng |
| [S-Cart 3.15.1](https://github.com/gp247-official/s-cart/releases/tag/3.15.1) | 2026-12-23 | robots.txt sửa trong admin có tác dụng; trang bảo trì báo đúng cho công cụ tìm kiếm |
| [S-Cart 3.15.0](https://github.com/gp247-official/s-cart/releases/tag/3.15.0) | 2026-12-22 | Đặt lại khoá sao lưu khi mất mật khẩu; phân quyền quản trị chặt hơn |
| [S-Cart 3.14.0](https://github.com/gp247-official/s-cart/releases/tag/3.14.0) | 2026-12-02 | Tìm sản phẩm qua chỉ mục; cửa hàng lớn mở trang danh sách nhanh hơn hẳn |
| [S-Cart 3.13.0](https://github.com/gp247-official/s-cart/releases/tag/3.13.0) | 2026-11-29 | Sao lưu dễ theo dõi hơn; báo lỗi của site gửi thẳng tới Slack, Google Chat |
| [S-Cart 3.12.0](https://github.com/gp247-official/s-cart/releases/tag/3.12.0) | 2026-11-26 | Khách tự tải, tự xoá dữ liệu của mình; địa chỉ chọn từ danh sách |
| [S-Cart 3.11.0](https://github.com/gp247-official/s-cart/releases/tag/3.11.0) | 2026-11-23 | Bản sao sản phẩm, trang không mang SEO của bản gốc; cài mới có tên, logo S-Cart |
| [S-Cart 3.10.0](https://github.com/gp247-official/s-cart/releases/tag/3.10.0) | 2026-11-20 | Gắn GA4, Meta Pixel chỉ bằng dán ID, có banner cookie; nhân bản sản phẩm một nút |
| [S-Cart 3.9.0](https://github.com/gp247-official/s-cart/releases/tag/3.9.0) | 2026-11-18 | SEO có sẵn: tab SEO từng nội dung, tự 301, màn Kiểm tra SEO |
| [S-Cart 3.8.0](https://github.com/gp247-official/s-cart/releases/tag/3.8.0) | 2026-11-15 | Khách sắp xếp sản phẩm theo ý mình; thư viện extension hiện đủ |
| [S-Cart 3.7.0](https://github.com/gp247-official/s-cart/releases/tag/3.7.0) | 2026-11-13 | Tên và nội dung hiển thị đúng như bạn gõ — hết `&amp;` |
| [S-Cart 3.6.1](https://github.com/gp247-official/s-cart/releases/tag/3.6.1) | 2026-11-11 | Sao lưu và phục hồi chắc hơn cho site thật và shared host |
| [S-Cart 3.6.0](https://github.com/gp247-official/s-cart/releases/tag/3.6.0) | 2026-11-09 | Sao lưu và phục hồi có sẵn trong S-Cart, chạy được cả trên shared host |
| [S-Cart 3.5.2](https://github.com/gp247-official/s-cart/releases/tag/3.5.2) | 2026-11-07 | Cải tiến cho site chạy Docker hoặc đứng sau proxy / CDN |
| [S-Cart 3.5.1](https://github.com/gp247-official/s-cart/releases/tag/3.5.1) | 2026-11-05 | Trang quản trị tự báo cấu hình chưa an toàn; cài đặt qua web gọn hơn |
| [S-Cart 3.5.0](https://github.com/gp247-official/s-cart/releases/tag/3.5.0) | 2026-11-03 | MCP server có sẵn: hỏi và quản lý cửa hàng bằng AI agent |
| [S-Cart 3.4.0](https://github.com/gp247-official/s-cart/releases/tag/3.4.0) | 2026-11-02 | Bán hàng qua ứng dụng riêng và đồng bộ ERP qua REST API |
| [S-Cart 3.3.1](https://github.com/gp247-official/s-cart/releases/tag/3.3.1) | 2026-10-29 | Form liên hệ có hộp thư; bật/tắt REST API trong trang quản trị |
| [S-Cart 3.2](https://github.com/gp247-official/s-cart/releases/tag/3.2) | 2026-10-23 | Thêm tiếng Nhật, vận chuyển chuẩn có vận đơn, giao diện tự cập nhật theo package |
| [S-Cart 3.1](https://github.com/gp247-official/s-cart/releases/tag/3.1) | 2026-10-03 | Yêu cầu thanh toán ngoài giỏ hàng; mã hoá mật khẩu, khoá thanh toán đã lưu |
| [S-Cart 3.0.1](https://github.com/gp247-official/s-cart/releases/tag/3.0.1) | 2026-09-04 | Gỡ lệnh `sc:*` cũ, dùng lệnh `gp247:*` — [danh sách lệnh](../cli/cli-introduction_vi.md) |
| [S-Cart 3.0](https://github.com/gp247-official/s-cart/releases/tag/3.0) | 2026-08-30 | Mở đầu dòng 3.x: sổ thanh toán từng đơn, giảm giá trừ trước thuế |

## Bảo mật

Giữ site an toàn không chỉ là cập nhật — cấu hình, khoá mã hoá, sao lưu, tài khoản và xử lý sự cố có ở bộ tài liệu [Bảo mật hệ thống GP247](../security/security-introduction_vi.md).

GP247 rà soát bảo mật thường xuyên, và các cải tiến được đưa vào từng bản phát hành. Cách đơn giản nhất để giữ site an
toàn là dùng ít nhất phiên bản ở bảng [Phiên bản nên dùng](#phiên-bản-nên-dùng) và cập nhật khi có bản mới.

## Phần mềm máy chủ (PHP, web server)
Lỗi của PHP và web server do chính nhà phát hành của chúng vá, không nằm trong bản phát hành GP247 — hãy cập nhật cả chúng.

| Sự cố | Mức độ | Đã vá ở PHP |
| --- | --- | --- |
| **PHP2Shell** — thực thi mã từ xa (CVE-2026-109618, CVE-2026-109619) · 2026-10-21 | Nghiêm trọng | 8.3.36 · 8.4.27 · 8.5.12 |

**Cần làm gì**
- **Xem phiên bản PHP:** `php -v`, hoặc **Admin → Thông tin server**.
- **PHP từ bản phát hành chính thức** (php.net, Docker image chính thức, đa số bảng điều khiển cho chọn phiên bản PHP): nâng
  lên bản đã vá của nhánh đang dùng, hoặc mới hơn.
- **PHP do Linux (Ubuntu, Debian, RHEL…) hoặc nhà cung cấp hosting quản lý:** các bên này thường vá trên phiên bản cũ, nên
  **chỉ nhìn số phiên bản không biết đã an toàn hay chưa** — cài bản cập nhật mới nhất của hệ điều hành, hoặc hỏi nhà cung
  cấp đã vá CVE-2026-109618 và CVE-2026-109619 chưa.
- **Chưa cập nhật được ngay:** đặt `session.upload_progress.enabled = Off` trong `php.ini` (GP247 không dùng tính năng này)
  rồi khởi động lại PHP. Cách này giảm rủi ro, không thay được việc cập nhật.
- **Chạy bằng Docker:** làm theo mục "Cập nhật bản vá bảo mật" trong
  [DOCKER_vi.md](https://github.com/gp247-official/s-cart/blob/master/DOCKER_vi.md).

## Thư viện bên thứ ba
Lỗi của thư viện mà GP247 dùng (Livewire, Symfony…) do chính nhà phát hành thư viện vá; GP247 nâng mức tối thiểu khi cần.
Với lỗi của Livewire và symfony/mime, mã của GP247 không dùng tính năng bị ảnh hưởng, nhưng plugin bên thứ ba có thể dùng — vẫn nên
cập nhật cả bộ.

| Sự cố | Mức độ | Đã vá ở |
| --- | --- | --- |
| **symfony/routing** — URL tạo ra có thể trỏ sang host khác (CVE-2026-133746, CVE-2026-133754) | Chưa công bố | symfony/routing 7.4.24 · 8.1.12 |
| **symfony/http-kernel** — URL của `asset()` có thể đi theo header chuyển tiếp không tin cậy (CVE-2026-133743) | Chưa công bố | symfony/http-kernel 7.4.24 · 8.1.12 |
| **symfony/mailer** — mail có thể gửi không mã hoá khi bị chặn giữa đường (CVE-2026-133751, CVE-2026-133755) | Chưa công bố | symfony/mailer 7.4.24 · 8.1.12 |
| **TinyMCE** (trình soạn thảo) — XSS (CVE-2026-47759, CVE-2026-47760) | Cao | core 3.26.0 (thay bằng HugeRTE 1.0.15) |
| **Livewire** — vượt kiểm tra quyền (GHSA-mhf7-xp6r-6qrc) | Trung bình | livewire/livewire 4.4.8 (core 3.10.2 yêu cầu bản này) |
| **symfony/mime** — chèn header email (CVE-2026-45070) | Trung bình | symfony/mime 7.4.22 |

**Cần làm gì**
- **Cập nhật:** `composer update`, rồi kiểm bằng `composer show livewire/livewire "symfony/*"`.
- **Kiểm mọi thư viện cùng lúc:** `composer audit` liệt kê các thư viện trong site đang có lỗi đã công bố.

## Báo lỗ hổng bảo mật
Phát hiện lỗ hổng, vui lòng gửi email tới **support@gp247.net** — **không** mở issue công khai trên GitHub để tránh lộ lỗi
trước khi có bản vá.

---

<sub>📅 **Cập nhật lần cuối:** 2026-12-29 · ✍️ **Tác giả (Author):** GP247</sub>
