> 🌐 **Ngôn ngữ:** 🇻🇳 Tiếng Việt (hiện tại) · [🇬🇧 English](./in-out-return-order.md) · [🇯🇵 日本語](./in-out-return-order_ja.md)

# InOut — Phần 2: Đơn trả hàng (trả hàng cho nhà cung cấp)

## Giới thiệu
Tài liệu này hướng dẫn nghiệp vụ **trả hàng** cho nhà cung cấp trong plugin InOut: chọn đơn nhập gốc, chọn sản phẩm cần trả, xuất kho, giảm công nợ và ghi nhận tiền hoàn nếu có. Dành cho quản lý kho và kế toán. Đọc xong bạn xử lý được một đơn trả hàng trọn vẹn, và biết khi nào cần ghi hoàn tiền, khi nào không.

## Quy trình trả hàng

```mermaid
flowchart TD
    A["Chọn đơn nhập gốc,<br/>SP cần trả (Nháp)"] --> C["Xác nhận"]
    C --> D["Thực hiện trả<br/>(xuất kho)"]
    D -->|chỉ khi tiền về thật| E["Ghi hoàn tiền"]
    D -. tự động .-> F["Tồn kho giảm<br/>Công nợ NCC giảm"]
    E -. tự động .-> G["Quỹ tăng<br/>Công nợ NCC tăng lại"]
```

## Các bước thực hiện

### Bước 1 — Tạo đơn trả hàng
1. Vào menu **Đơn hàng → [IO] Đơn Trả Hàng**, nhấn **Tạo Đơn Trả Hàng**.
2. **Chọn đơn nhập hàng gốc** (đơn đã nhận hàng thực tế): gõ mã đơn hoặc tên nhà cung cấp để tìm. Hệ thống nạp danh sách sản phẩm đã nhận kèm **SL đã nhập**.
3. Nhập **SL cần trả** cho sản phẩm muốn trả (hỗ trợ số lẻ, tối đa 2 chữ số thập phân). Sản phẩm không trả thì **để 0**, dòng đó sẽ không vào đơn trả.
4. (Tùy chọn) Thêm **chi phí** phát sinh khi trả hàng (ví dụ phí vận chuyển trả), có phân loại; chi phí chấp nhận số âm.
5. Nhấn **Lưu đơn trả hàng**. Mã đơn trả tự sinh (dạng `RO-YYYYMMDD-XXXX`).

Nếu thành công, bạn thấy trang chi tiết đơn trả ở trạng thái **Nháp**, kèm **đơn nhập tham chiếu**.

> **Không trả vượt số đã nhận**: tổng số cần trả (cộng dồn qua mọi đơn trả chưa hủy của cùng sản phẩm) không được vượt số lượng đã thực nhận. Hệ thống chặn ngay khi lưu.

### Bước 2 — Xác nhận & thực hiện trả hàng
1. Bấm **Xác nhận** để chuyển từ **Nháp** sang **Đã xác nhận**.
2. Nhập **SL thực đã trả** cho từng sản phẩm rồi bấm **Lưu**. Hỗ trợ trả **nhiều đợt** — trạng thái dòng: *Chờ trả → Trả một phần → Đã trả*; đơn chuyển sang **Đã trả đủ** khi mọi dòng xong.
3. Khung **Kiểm tra trước khi lưu** cho biết tồn kho, quỹ và công nợ sẽ thay đổi thế nào. Đúng ý thì bấm **Xác nhận**.
4. Tồn kho sản phẩm **tự giảm** theo số đã trả, và **công nợ bạn nợ nhà cung cấp giảm ngay** đúng giá trị hàng đã trả, tính cả thuế. Quỹ không đổi. Sửa giảm số thực trả thì tồn kho và công nợ được **cộng lại** tương ứng.

![Khung Kiểm tra trước khi lưu khi trả hàng: tồn kho giảm, quỹ không đổi, công nợ nhà cung cấp giảm](./images/return-impact_vi.png)

> ℹ️ **Có từ:** InOut 2.4.0 — trả hàng tự giảm công nợ, và khung kiểm tra trước khi lưu. Ở các bản trước, công nợ chỉ giảm khi ghi hoàn tiền.

### Bước 3 — Ghi hoàn tiền (chỉ khi tiền về thật)
Trước khi ghi, hãy xem nhà cung cấp xử lý tiền hàng trả theo cách nào:

| Nhà cung cấp làm gì | Bạn làm gì | Quỹ | Công nợ |
|---|---|---|---|
| **Trừ vào số bạn đang nợ** | Không ghi gì thêm. Công nợ đã giảm ở Bước 2 | Không đổi | Đã giảm |
| **Trả lại tiền** (chuyển khoản, tiền mặt) | Ghi ở mục **Hoàn Tiền** | Tăng | Tăng lại đúng số đó |

Ghi hoàn tiền khi tiền chưa về sẽ tạo ra **tiền ảo trong quỹ**: sổ báo có tiền mà két không có.

Cách ghi khi tiền đã về:
1. Trong chi tiết đơn, mục **Hoàn Tiền**, nhập số tiền, ngày hoàn, phương thức rồi bấm **+ Ghi nhận**. Nếu bạn đang còn nợ nhà cung cấp, khung kiểm tra sẽ nhắc lại điều này trước khi lưu.
2. Ghi được nhiều đợt; theo dõi **Tổng tiền cần hoàn / Đã hoàn / Còn lại**. *Tổng tiền cần hoàn* = Σ(đơn giá nhập × số lượng trả, kèm thuế) + chi phí, là mức tối đa nhà cung cấp có thể hoàn. *Còn lại* lớn hơn 0 là bình thường khi tiền hàng trả được trừ vào nợ.
3. Mỗi khoản hoàn tiền **tự thành một khoản thu** trong sổ thu chi.

Ví dụ: bạn nợ 5.000.000, trả lại hàng trị giá 1.000.000 → còn nợ 4.000.000. Nhà cung cấp trừ thẳng vào nợ thì việc dừng ở đây. Nếu họ chuyển lại 1.000.000 tiền mặt, ghi khoản đó: quỹ tăng 1.000.000 và công nợ trở về 5.000.000, vì phần nợ kia bạn vẫn phải trả đủ.

> **Không hoàn vượt tổng cần hoàn**: tổng đã hoàn + khoản mới không được lớn hơn tổng tiền cần hoàn. Nhà cung cấp bù thêm ngoài giá trị hàng trả → ghi bằng **phiếu thu thủ công** riêng ở sổ thu chi, loại đối tượng **Khác** (xem [Phần 3](./in-out-cashflow-and-debt_vi.md)), không nhồi vào đơn trả.

## Trạng thái đơn trả hàng

| Trạng thái | Ý nghĩa |
|------------|---------|
| Nháp | Mới tạo, chưa xác nhận |
| Đã xác nhận | Đã duyệt, sẵn sàng thực hiện trả |
| Trả một phần | Đã trả một số sản phẩm, chưa trả hết |
| Đã trả đủ | Tất cả sản phẩm đã được trả |
| Đã hủy | Đơn trả bị hủy (chỉ hủy được khi **chưa trả** sản phẩm nào và không còn khoản hoàn tiền) |

## Tìm kiếm & lọc danh sách
Trang danh sách đơn trả lọc được theo **mã đơn trả**, **trạng thái**, **đơn nhập tham chiếu**, và **khoảng ngày tạo**.

## Điều kiện & ràng buộc (hiểu trước khi thao tác)
Mỗi ràng buộc dưới đây đều nhằm giữ tồn kho và công nợ chính xác:

**Khi tạo đơn trả:**
- **Phải chọn đơn nhập gốc** đã nhận hàng thực tế — đơn còn Nháp/đã hủy không hiện ra.
- **Ít nhất 1 sản phẩm** có số cần trả lớn hơn 0; dòng để 0 hoặc để trống được bỏ qua.
- Số cần trả không âm, tối đa 2 chữ số thập phân.
- **Số cần trả (cộng dồn mọi đơn trả chưa hủy của cùng sản phẩm) ≤ số đã thực nhận** — không trả nhiều hơn số hàng thực có.
- Chi phí có thể là số âm; giới hạn ký tự như đơn nhập (tên ≤ 255, ghi chú đơn ≤ 2000). Chi phí của đơn trả chỉ tính vào công nợ khi đơn đã có hàng được trả.

**Khi thực hiện trả:**
- Số thực trả **không vượt số cần trả** của dòng.
- **Tồn kho phải đủ** để trừ — thiếu kho (hàng đã bán mất) thì thao tác bị chặn, tránh tồn kho âm.

**Khi hoàn tiền:**
- Chỉ ghi **tiền đã thật sự về**. Hệ thống không tự biết tiền về hay chưa nên chỉ nhắc, không chặn.
- Số tiền **> 0**.
- **Tổng đã hoàn + khoản mới ≤ tổng tiền cần hoàn** — phần bù thêm ghi bằng phiếu thu thủ công.

**Xác nhận / hủy:**
- Chỉ **xác nhận** đơn đang **Nháp**.
- Chỉ **hủy** khi **chưa trả** sản phẩm nào và **không còn khoản hoàn tiền** nào. Còn tiền hoàn thì xóa các khoản đó ở mục **Hoàn Tiền** trước; thông báo nêu rõ từng khoản.
- Khi **hủy đơn nhập gốc**, các đơn trả chưa trả hàng và chưa nhận hoàn tiền được hủy theo.

**Khóa sổ:** thao tác trên đơn thuộc kỳ đã khóa (xét theo **ngày đơn**, hoặc **ngày hoàn tiền** khi ghi/xóa hoàn tiền) đều bị chặn.

## Hỏi & Đáp (Q&A)
**Câu 1: Vì sao tôi không chọn được đơn nhập để trả?**

→ Chỉ những đơn nhập **đã nhận hàng thực tế** (còn số lượng có thể trả) mới xuất hiện. Đơn còn Nháp, đã hủy, hoặc đã trả hết sẽ không được liệt kê.

**Câu 2: Hệ thống báo "vượt số đã nhận" nghĩa là gì?**

→ Số lượng bạn định trả (cộng cả các đơn trả khác đang mở của cùng sản phẩm) lớn hơn số thực nhận. Giảm số lượng trả cho đúng.

**Câu 3: Nhà cung cấp hoàn cho tôi nhiều hơn giá trị hàng trả thì ghi ở đâu?**

→ Phần dôi ra là *thu nhập khác*. Tạo một **phiếu thu thủ công** trong sổ thu chi, loại đối tượng **Khác**, ghi tên nhà cung cấp. Đừng chọn loại *Nhà cung cấp*: phiếu thu gắn với nhà cung cấp làm công nợ tăng thêm.

**Câu 4: Trả hàng có tự trừ tồn kho không?**

→ Có. Khi ghi số lượng thực đã trả, tồn kho giảm ngay. Tồn kho không đủ để trừ thì hệ thống báo lỗi.

**Câu 5: Tôi hủy đơn trả đã thực hiện được không?**

→ Đơn đã trả hàng thật thì không hủy. Nếu đơn trả **ghi nhầm**: xóa mọi khoản ở mục **Hoàn Tiền**, đưa **SL thực đã trả** của mọi dòng về 0 (tồn kho được cộng lại), rồi hủy.

**Câu 6: Trả hàng và hoàn tiền ảnh hưởng công nợ nhà cung cấp thế nào?**

→ **Trả hàng** làm công nợ giảm ngay. **Hoàn tiền** làm công nợ tăng lại đúng số đã nhận, vì nhà cung cấp đã trả bằng tiền chứ không trừ nợ. Cách tính ở [Phần 3](./in-out-cashflow-and-debt_vi.md#công-nợ-nhà-cung-cấp-bạn-nợ-nhà-cung-cấp).

**Câu 7: Nhà cung cấp hoàn tiền nhưng tôi không trả hàng thì ghi ở đâu?**

→ Ghi trên chính đơn nhập, ở mục **Nhà Cung Cấp Hoàn Tiền**. Xem [Phần 1](./in-out-purchase-order_vi.md#nhà-cung-cấp-hoàn-tiền).

**Câu 8: Trước đây tôi ghi hoàn tiền chỉ để trừ nợ, giờ phải làm gì?**

→ Mở đơn trả và xóa khoản hoàn tiền không có tiền thật, quỹ và công nợ sẽ về đúng. Sau khi cập nhật lên InOut 2.4.0, màn Công Nợ liệt kê sẵn các khoản cần rà, xem [Phần 3](./in-out-cashflow-and-debt_vi.md#rà-lại-các-khoản-hoàn-tiền-cũ).

## Lịch sử thay đổi
<!-- Chỉ ghi khi có thay đổi về logic/hành vi. Dòng mới nhất ở trên cùng. Mỗi ngày một dòng. -->

| Ngày | Phiên bản | Thay đổi |
| --- | --- | --- |
| 2026-12-23 | InOut 2.4.0 | Trả hàng làm giảm công nợ nhà cung cấp ngay, tính cả thuế; hoàn tiền chỉ dành cho tiền về thật và làm công nợ tăng lại (trước đây hoàn tiền làm giảm công nợ); có khung kiểm tra trước khi lưu |
| 2026-12-22 | InOut 2.2.3 – 2.3.0 | Không hủy được đơn trả còn khoản hoàn tiền; đơn trả trống được hủy theo đơn nhập gốc; tìm đơn nhập bằng cách gõ; dòng để 0 được bỏ qua |

---


◀ [Phần 1 — Đơn nhập hàng](./in-out-purchase-order_vi.md) · [Mục lục](./in-out_vi.md) · [Phần 3 — Thu chi, công nợ & khóa sổ](./in-out-cashflow-and-debt_vi.md) ▶

---

<sub>📅 **Cập nhật lần cuối:** 2026-12-23 · ✍️ **Tác giả (Author):** GP247</sub>
