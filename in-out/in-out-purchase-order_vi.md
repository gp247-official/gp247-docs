> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./in-out-purchase-order.md) · [🇯🇵 日本語](./in-out-purchase-order_ja.md)

# InOut — Phần 1: Đơn nhập hàng (nhập kho từ nhà cung cấp)

## Giới thiệu
Tài liệu này hướng dẫn nghiệp vụ **nhập hàng** trong plugin InOut: từ lúc tạo đơn đặt hàng cho nhà cung cấp, xác nhận, nhận hàng vào kho, cho tới thanh toán công nợ. Dành cho chủ cửa hàng, quản lý kho và kế toán nội bộ. Đọc xong bạn tự tạo và xử lý được một đơn nhập hàng hoàn chỉnh, và hiểu vì sao hệ thống chặn một thao tác khi nó chặn.

## Quy trình nhập hàng

```mermaid
flowchart LR
    A["Tạo đơn nhập<br/>(Nháp)"] --> B["Xác nhận<br/>(Đã xác nhận)"]
    B --> C["Nhận hàng<br/>(Nhập kho)"]
    C --> D["Thanh toán NCC<br/>(ghi nhận chi)"]
    C -. tự động .-> E["Tồn kho tăng<br/>+ tính lại giá vốn"]
    D -. tự động .-> F["Sinh phiếu chi<br/>trong sổ thu chi"]
```

## Các bước thực hiện

### Bước 1 — Tạo đơn nhập hàng
1. Vào menu **Đơn hàng → [IO] Đơn Nhập Hàng**, nhấn **Tạo Đơn Nhập Hàng**.
2. **Chọn nhà cung cấp** từ danh sách (bắt buộc — chọn trước khi thêm sản phẩm). Chưa có nhà cung cấp thì tạo ở **Nhà cung cấp** của S-Cart trước.
3. Thêm từng dòng sản phẩm: gõ tên hoặc mã SKU để tìm, chọn sản phẩm có sẵn, rồi nhập **số lượng** và **đơn giá nhập**. Số lượng hỗ trợ số lẻ (tối đa 2 chữ số thập phân, ví dụ `1.5`).
4. Nếu hàng có thuế, nhập **thuế suất (%)** cho từng dòng — hệ thống tự tính tiền thuế.
5. (Tùy chọn) Thêm **chi phí phụ** (vận chuyển, bảo hiểm, bốc xếp…), chọn **phân loại** cho mỗi chi phí. Chi phí có thể nhập **số âm** để ghi chiết khấu/giảm giá từ nhà cung cấp.
6. (Tùy chọn) Điền **ngày nhận dự kiến**, **hạn thanh toán**, ghi chú.
7. Nhấn **Lưu đơn nhập hàng**. Hệ thống tự sinh mã đơn (dạng `PO-YYYYMMDD-XXXX`) và tự tính: tổng tiền hàng + tổng thuế + chi phí phụ = **tổng cộng**.

Nếu thành công, bạn được đưa tới trang chi tiết đơn, trạng thái **Nháp**. Mọi số tiền ở đây theo **đồng tiền cơ sở** của cửa hàng.

> Chỉ khi ở trạng thái Nháp bạn mới thêm/xóa được dòng sản phẩm.

### Bước 2 — Xác nhận đơn hàng
1. Mở chi tiết đơn đang **Nháp**, nhấn **Xác nhận**.
2. Khung **Kiểm tra trước khi lưu** cho biết công nợ với nhà cung cấp sẽ tăng bao nhiêu. Đúng thì bấm **Xác nhận**.
3. Đơn chuyển sang **Đã xác nhận**, sẵn sàng để nhận hàng, và **bắt đầu tính vào công nợ**. Danh sách sản phẩm từ đây bị khóa.

![Khung Kiểm tra trước khi lưu khi xác nhận đơn nhập: quỹ không đổi, công nợ nhà cung cấp tăng](./images/purchase-confirm_vi.png)

> ℹ️ **Có từ:** InOut 2.4.0 — khung kiểm tra này hiện trước mọi thao tác làm đổi kho, quỹ hoặc công nợ, xem [Biết trước tác động của mỗi thao tác](./in-out_vi.md#biết-trước-tác-động-của-mỗi-thao-tác).

### Bước 3 — Nhận hàng (nhập kho)
1. Trong chi tiết đơn, tại mỗi dòng sản phẩm nhập **SL thực nhận** rồi bấm **Cập nhật SL**.
2. Bạn có thể nhận **nhiều đợt** — trạng thái dòng tự đổi: *Chờ nhận → Nhận một phần → Đã nhận*. Khi mọi dòng đã nhận đủ, đơn chuyển sang **Đã nhận đủ**.
3. Ngay khi ghi nhận, **tồn kho sản phẩm tăng** đúng phần vừa nhận và **giá vốn trung bình** của sản phẩm được tính lại theo đơn giá nhập.

> Lỡ nhập dư và sửa **giảm** số thực nhận: hệ thống tự **trừ lại** đúng phần tồn kho đã cộng thừa.

### Bước 4 — Thanh toán cho nhà cung cấp
1. Trong chi tiết đơn, mục **Lịch Sử Thanh Toán**, bấm **+ Ghi nhận**: nhập **số tiền**, **ngày thanh toán**, phương thức, ghi chú → lưu.
2. Theo dõi ba con số: **Tổng tiền / Đã thanh toán / Còn lại**. *Đã thanh toán* là số đã trả trừ số nhà cung cấp đã hoàn. Có thể ghi nhận **nhiều đợt**; xóa được một khoản đã ghi nếu kỳ chưa khóa sổ.
3. Mỗi khoản thanh toán **tự thành một phiếu chi** trong sổ thu chi — không phải nhập tay lại.

> Muốn trả nợ nhà cung cấp theo cách có người duyệt chi hoặc gộp nhiều đơn: dùng **yêu cầu trả nợ** từ màn công nợ, xem [Phần 3](./in-out-cashflow-and-debt_vi.md).

## Nhà cung cấp hoàn tiền

> ℹ️ **Có từ:** InOut 2.3.0

Dùng khi nhà cung cấp trả lại tiền của đơn nhập mà **không có hàng trả**: hai bên thôi không mua nữa, hoặc bạn đã trả dư. Nếu có trả hàng, hãy ghi khoản hoàn trên [đơn trả hàng](./in-out-return-order_vi.md).

1. Trong chi tiết đơn nhập, tìm mục **Nhà Cung Cấp Hoàn Tiền**, ngay dưới *Lịch Sử Thanh Toán*. Mục này chỉ hiện khi đơn đang có tiền đã trả.
2. Ô số tiền điền sẵn toàn bộ số đã trả; sửa lại nếu nhà cung cấp chỉ hoàn một phần. Chọn **ngày hoàn**, nhập phương thức và ghi chú nếu cần.
3. Bấm **+ Ghi nhận**. Có thể ghi nhiều đợt.

Sau khi ghi, *Đã thanh toán* giảm, *Còn lại* và công nợ tăng tương ứng, và một **phiếu thu** tự xuất hiện trong sổ thu chi. Khoản thanh toán cũ vẫn được giữ, nên bạn xem lại được cả lúc tiền đi lẫn lúc tiền về.

![Mục Nhà Cung Cấp Hoàn Tiền trong chi tiết đơn nhập, đã ghi nhận một khoản hoàn](./images/purchase-supplier-refund_vi.png)

Ghi nhầm thì bấm **Xóa** ở dòng đó. Số tiền hoàn không được lớn hơn số đang ghi là đã thanh toán.

## Hủy đơn nhập hàng

> ℹ️ **Có từ:** InOut 2.3.0 — hủy được cả đơn đã nhận hàng, khi mọi việc đơn đã làm còn hoàn lại được.

Hủy dành cho đơn **ghi nhầm hoặc không thực hiện nữa**. Đang trả hàng thật cho nhà cung cấp thì đừng hủy đơn, hãy tạo [đơn trả hàng](./in-out-return-order_vi.md).

1. Trong chi tiết đơn, bấm **Hủy đơn**. Hệ thống mở một khung ngay trên trang và kiểm tra đơn.
2. Đơn **đủ điều kiện**: khung cho biết những sản phẩm nào sẽ bị trừ khỏi kho, công nợ sẽ đổi thế nào và đơn trả còn trống nào được hủy theo. Nhập **lý do hủy** (bắt buộc) rồi bấm **Xác nhận hủy đơn**.
3. Đơn **chưa đủ điều kiện**: khung liệt kê từng việc còn vướng, kèm số liệu thật và nút đi tới đúng chỗ xử lý. Làm xong, quay lại đơn và bấm **Hủy đơn** lần nữa.

![Khung hủy đơn liệt kê các việc cần xử lý trước khi hủy được đơn nhập](./images/purchase-cancel-blocked_vi.png)

> **Đơn đã hủy không mở lại được.** Giá vốn cũng không tự tính lại: hủy xong, hãy kiểm tra giá vốn của các sản phẩm vừa bị trừ kho.

### Bốn điều kiện để hủy được đơn

| Điều kiện | Vì sao |
|-----------|--------|
| Kho còn đủ hàng để trừ lại số đã nhận | Tồn kho không được âm |
| Không còn tiền đã trả nhà cung cấp mà chưa thu về | Tiền không bị treo trên một đơn đã hủy |
| Không có đơn trả nào đã trả hàng hoặc đã nhận hoàn tiền | Đơn trả đã phát sinh cần đơn nhập gốc |
| Ngày tạo đơn không thuộc kỳ đã khóa sổ | Số liệu đã chốt không bị thay đổi |

### Chưa hủy được thì làm gì
Với mỗi việc còn vướng, chọn dòng đúng với tình huống của bạn:

| Khung báo | Tình huống | Cách xử lý |
|-----------|------------|------------|
| **Kho thiếu hàng để trừ lại** | Hàng đã bán | Đơn không hủy được. Còn hàng trong kho thì tạo đơn trả cho phần đó; đơn nhập giữ nguyên |
| | Hàng vẫn còn, số tồn ghi sai | Mở sản phẩm, sửa tồn kho lên ít nhất bằng số khung yêu cầu, lưu |
| **Còn tiền đã trả nhà cung cấp chưa thu về** | Tiền đã chuyển thật | Khi nhà cung cấp trả lại tiền, ghi nhận ở mục [Nhà cung cấp hoàn tiền](#nhà-cung-cấp-hoàn-tiền) |
| | Ghi nhầm, tiền chưa chuyển | Xóa khoản thanh toán ghi nhầm, bằng nút ngay trong khung |
| | Nhà cung cấp giữ luôn tiền cọc | Xóa khoản thanh toán, rồi vào **Quản Lý Thu Chi** tạo **Phiếu chi** cùng số tiền, cùng ngày, loại đối tượng **Khác** |
| | Chuyển tiền sang đơn nhập khác | Xóa khoản thanh toán, rồi ghi lại đúng số tiền, đúng ngày ở đơn kia |
| **Đơn trả đã phát sinh** | Đã trả hàng thật | Đơn không hủy được. Còn hàng chưa trả thì tạo đơn trả mới cho phần còn lại |
| | Đơn trả ghi nhầm | Mở đơn trả, xóa mọi khoản ở mục **Hoàn Tiền**, rồi đưa **SL thực đã trả** của mọi dòng về 0 |
| **Đơn thuộc kỳ đã khóa sổ** | | Ở mục **Khoá Sổ Kỳ** của màn Quản Lý Thu Chi, bấm **Mở lại** tại các ngày khung nêu. Hủy đơn xong thì khóa lại các ngày đó |

Khoản thanh toán cần xóa cũng có thể bị chặn: đơn đã ghi nhận nhà cung cấp hoàn tiền thì xóa khoản hoàn trước; ngày thanh toán thuộc kỳ đã khóa thì mở lại kỳ đó trước. Khung nêu rõ từng trường hợp. Nếu bạn không có quyền mở màn cần dùng, khung sẽ nhắc bạn nhờ quản trị viên.

## Trạng thái đơn nhập hàng

| Trạng thái | Ý nghĩa |
|------------|---------|
| Nháp | Mới tạo, chưa xác nhận (được thêm/xóa sản phẩm) |
| Đã xác nhận | Đã duyệt, sẵn sàng nhận hàng |
| Nhận một phần | Đã nhận một số sản phẩm, chưa nhận hết |
| Đã nhận đủ | Tất cả sản phẩm đã nhận đầy đủ |
| Đã hủy | Đơn không còn hiệu lực, hàng đã nhận được trừ lại khỏi kho. Không mở lại được ([điều kiện hủy](#hủy-đơn-nhập-hàng)) |

## Tìm kiếm & lọc danh sách
Trang danh sách đơn nhập lọc được theo **mã đơn**, **nhà cung cấp**, **trạng thái**, và **khoảng ngày tạo**. Trong chi tiết một đơn còn thấy mục **Đơn Trả Hàng Liên Quan** nếu đã từng trả hàng từ đơn đó.

## Điều kiện & ràng buộc (hiểu trước khi thao tác)
Mỗi ràng buộc đều có lý do nghiệp vụ:

**Khi tạo / sửa đơn:**
- **Phải chọn nhà cung cấp trước khi thêm sản phẩm** — để gắn công nợ đúng đối tượng.
- **Ít nhất 1 sản phẩm**; mỗi dòng phải chọn **sản phẩm có thật** trong kho và có **tên**.
- **Số lượng đặt > 0**, tối đa **2 chữ số thập phân** (`1.25` hợp lệ, `1.255` bị từ chối) — hệ thống chỉ lưu 2 số lẻ.
- **Đơn giá nhập ≥ 0** — giá nhập không thể âm.
- **Thuế suất** (nếu nhập) trong khoảng **0–100%**.
- **Chi phí phụ** có thể là **số âm** (ghi chiết khấu); tên ≤ 255 ký tự, ghi chú ≤ 500 ký tự.
- Ghi chú đơn ≤ 2000 ký tự.

**Khi nhận hàng:**
- Số thực nhận **không vượt số đặt** của dòng đó — không thể nhận nhiều hơn đã đặt.
- Số thực nhận ≥ 0, tối đa 2 chữ số thập phân.
- Nếu **giảm** số thực nhận khiến phải trừ kho mà **tồn kho không đủ** (hàng đã bán mất rồi) → bị chặn, để tồn kho không âm.

**Khi thanh toán:**
- Số tiền **> 0**.
- **Tổng đã trả + khoản mới ≤ tổng đơn** — không cho trả vượt giá trị đơn. Khoản trả thêm ngoài đơn (ứng trước, trả nợ cũ) ghi bằng **phiếu chi thủ công** ở sổ thu chi.
- **Nhà cung cấp hoàn tiền** không vượt số đang ghi là đã thanh toán — không thể nhận lại nhiều hơn số đã trả.
- Đơn đã ghi nhận hoàn tiền: **không xóa được khoản thanh toán** nếu việc đó làm số hoàn lớn hơn số đã trả. Xóa khoản hoàn trước.

**Thêm/xóa sản phẩm, xác nhận, hủy:**
- Chỉ **thêm/xóa sản phẩm** khi đơn còn **Nháp** — đơn đã xác nhận/đã nhận thì danh sách khóa để bảo toàn số liệu.
- **Không xóa** dòng đã nhận hàng (số thực nhận > 0) hoặc đã có đơn trả liên quan.
- **Hủy** được đơn ở mọi trạng thái khi đủ [bốn điều kiện](#bốn-điều-kiện-để-hủy-được-đơn); bắt buộc nhập **lý do**, tối đa 500 ký tự, lưu trong lịch sử đơn.
- Đơn **đã hủy** không mở lại được, và không ghi thêm thanh toán, hoàn tiền hay đơn trả.
- Chỉ **xác nhận** được đơn đang **Nháp**.

**Khóa sổ:** mọi thao tác sửa đổi trên đơn thuộc **kỳ đã khóa** (xét theo **ngày của đơn**; riêng thanh toán xét theo **ngày thanh toán**, hoàn tiền xét theo **ngày hoàn**) đều bị chặn. Xem [Phần 3](./in-out-cashflow-and-debt_vi.md).

## Hỏi & Đáp (Q&A)
**Câu 1: Tôi có bắt buộc phải "Xác nhận" rồi mới nhận hàng được không?**

→ Không bắt buộc: nhận hàng ngay trên đơn Nháp vẫn được, và đơn tính vào công nợ từ lúc đó. Nhưng nên theo trình tự Nháp → Xác nhận → Nhận hàng để dữ liệu rõ ràng. Việc thêm/xóa dòng sản phẩm chỉ làm được khi đơn còn **Nháp**, nên hãy rà kỹ danh sách trước khi xác nhận.

**Câu 2: Nhập nhầm số lượng thực nhận thì sửa thế nào?**

→ Nhập lại số đúng và bấm **Cập nhật SL**. Số mới nhỏ hơn số cũ thì tồn kho trừ lại phần dư; lớn hơn thì cộng thêm.

**Câu 3: Chi phí phụ nhập số âm để làm gì?**

→ Để ghi **chiết khấu/giảm giá** nhà cung cấp cho bạn. Ví dụ chi phí `-200.000` làm giảm tổng cộng của đơn. Đừng dùng cách này để trừ tiền hàng trả: đơn trả hàng đã tự giảm công nợ, làm thêm sẽ trừ hai lần.

**Câu 4: Tại sao tôi không thêm được sản phẩm vào đơn?**

→ Chỉ đơn **Nháp** mới thêm/xóa được sản phẩm. Đơn đã xác nhận/đã nhận thì danh sách sản phẩm bị khóa.

**Câu 5: Vì sao hệ thống chặn khoản thanh toán của tôi?**

→ Vì tổng đã trả cộng khoản mới **vượt tổng đơn hàng**, hoặc ngày thanh toán rơi vào **kỳ đã khóa sổ**. Kiểm tra số còn lại và mốc khóa sổ trước khi nhập.

**Câu 6: "Giá vốn trung bình" được tính thế nào?**

→ Bình quân gia quyền lúc nhận hàng: `(tồn cũ × giá vốn cũ + số nhận × đơn giá nhập) ÷ (tồn cũ + số nhận)`. Giá vốn chỉ cập nhật lúc nhận hàng, không tính lại cho các lần nhận trước.

**Câu 7: Tôi hủy đơn đã nhận hàng được không?**

→ Được, nếu kho còn đủ hàng để trừ lại, tiền đã trả đã thu về hết, không có đơn trả đã phát sinh và ngày đơn không thuộc kỳ đã khóa sổ. Bấm **Hủy đơn** để xem còn vướng gì, xem [Hủy đơn nhập hàng](#hủy-đơn-nhập-hàng). Đang trả hàng thật thì dùng [Phần 2 — Đơn trả hàng](./in-out-return-order_vi.md).

**Câu 8: Xuất đơn nhập ra Excel/PDF ở đâu?**

→ Trong trang chi tiết đơn, dùng nút **Export Excel** hoặc **Export PDF**. Xem [Phần 5](./in-out-export-print_vi.md).

**Câu 9: Nhà cung cấp trả lại tiền, tôi xóa khoản thanh toán hay ghi hoàn tiền?**

→ Tiền đã chuyển thật rồi về lại thì ghi ở mục **Nhà Cung Cấp Hoàn Tiền**, để sổ thu chi có đủ cả hai chiều. Chỉ xóa khoản thanh toán khi nó được **ghi nhầm** và tiền chưa hề chuyển.

## Lịch sử thay đổi
<!-- Chỉ ghi khi có thay đổi về logic/hành vi. Dòng mới nhất ở trên cùng. Mỗi ngày một dòng. -->

| Ngày | Phiên bản | Thay đổi |
| --- | --- | --- |
| 2026-12-23 | InOut 2.4.0 | Có khung kiểm tra số liệu trước → sau trước khi lưu; màn chi tiết đơn có nút Xác nhận và nhận chi phí âm |
| 2026-12-22 | InOut 2.3.0 | Hủy được cả đơn đã nhận hàng khi đủ bốn điều kiện, bắt buộc lý do (trước đây chỉ hủy được đơn chưa nhận hàng); thêm mục Nhà cung cấp hoàn tiền |

---


◀ [Mục lục](./in-out_vi.md) · [Phần 2 — Đơn trả hàng](./in-out-return-order_vi.md) ▶

---

<sub>📅 **Cập nhật lần cuối:** 2026-12-23 · ✍️ **Tác giả (Author):** GP247</sub>
