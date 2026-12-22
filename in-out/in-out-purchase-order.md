> 🌐 **Language:** [🇻🇳 Tiếng Việt](./in-out-purchase-order_vi.md) · 🇬🇧 English (current) · [🇯🇵 日本語](./in-out-purchase-order_ja.md)

# InOut — Part 1: Purchase orders (receiving goods from suppliers)

## Introduction
This document walks through **purchasing** in the InOut plugin: creating an order with a supplier, confirming it, receiving the goods into stock, and paying the supplier. It is for store owners, warehouse managers and in-house accountants. After reading it you can create and process a complete purchase order, and you understand why the system blocks an action when it does.

## Purchasing workflow

```mermaid
flowchart LR
    A["Create PO<br/>(Draft)"] --> B["Confirm<br/>(Confirmed)"]
    B --> C["Receive goods<br/>(into stock)"]
    C --> D["Pay supplier<br/>(expense recorded)"]
    C -. automatic .-> E["Stock up<br/>+ cost price recalculated"]
    D -. automatic .-> F["Payment voucher<br/>in the cash book"]
```

## Steps

### Step 1 — Create the purchase order
1. Go to **Orders → [IO] Purchase Orders** and click **Create Purchase Order**.
2. **Pick the supplier** from the list (required — before adding products). No supplier yet? Create one under S-Cart's **Suppliers** first.
3. Add product lines: type a name or SKU to search, pick an existing product, then enter the **quantity** and **unit cost**. Quantities may be fractional (up to 2 decimals, e.g. `1.5`).
4. If the goods are taxed, enter a **tax rate (%)** per line — the tax amount is computed for you.
5. (Optional) Add **extra costs** (shipping, insurance, handling…) and choose a **category** for each. A cost may be **negative** to record a discount from the supplier.
6. (Optional) Fill in the **expected delivery date**, **payment due date** and a note.
7. Click **Save purchase order**. The system generates the code (`PO-YYYYMMDD-XXXX`) and computes: goods total + tax total + extra costs = **grand total**.

If it worked, you land on the order detail page in **Draft** status. Every amount here is in the store's **base currency**.

> Product lines can only be added or removed while the order is a Draft.

### Step 2 — Confirm the order
1. Open a **Draft** order and click **Confirm**.
2. The **Check before saving** box shows how much the debt to the supplier will go up. If it is right, click **Confirm**.
3. The order becomes **Confirmed**, ready to receive, and **starts to count as debt**. The product list is now locked.

![The Check before saving box when confirming a purchase order: cash does not change, the supplier debt goes up](./images/purchase-confirm_en.png)

> ℹ️ **Available since:** InOut 2.4.0 — this box appears before every action that changes stock, cash or debt, see [Know the impact before you save](./in-out.md#know-the-impact-before-you-save).

### Step 3 — Receive goods (into stock)
1. On the order detail, enter **Qty received** on each line and click **Update qty**.
2. You may receive in **several deliveries** — the line status moves *Pending → Partial → Received*. When every line is complete the order becomes **Received**.
3. As soon as you save, the **product stock goes up** by the quantity just received and the product's **average cost price** is recalculated from the unit cost.

> Entered too much and **lowered** the received quantity? The system **takes back** exactly the surplus it had added to stock.

### Step 4 — Pay the supplier
1. On the order detail, under **Payment History**, click **+ Record**: enter the **amount**, **payment date**, method and note → save.
2. Watch three figures: **Total / Paid / Remaining**. *Paid* is what you paid minus what the supplier refunded. You may record **several instalments**; a recorded payment can be deleted while its period is not closed.
3. Each payment **becomes a payment voucher** in the cash book by itself — no re-typing.

> To pay a supplier with an approval step or across several orders, use a **pay-out request** from the debt screen, see [Part 3](./in-out-cashflow-and-debt.md).

## Supplier refunds

> ℹ️ **Available since:** InOut 2.3.0

Use this when the supplier gives back money on a purchase order and **no goods are returned**: the deal is called off, or you paid too much. If goods are returned, record the refund on the [return order](./in-out-return-order.md) instead.

1. On the order detail, find **Supplier Refunds**, right below *Payment History*. It only shows while the order has money paid.
2. The amount is prefilled with everything paid; lower it if the supplier refunds only part. Pick the **refund date**, and add a method and a note if needed.
3. Click **+ Record**. Several instalments are fine.

*Paid* then goes down, *Remaining* and the debt go up by the same amount, and a **receipt voucher** appears in the cash book by itself. The original payment is kept, so you can still see both the money going out and the money coming back.

![Supplier Refunds section on the purchase order detail, with one refund recorded](./images/purchase-supplier-refund_en.png)

Entered by mistake? Click **Delete** on that line. A refund cannot be more than the amount currently shown as paid.

## Cancelling a purchase order

> ℹ️ **Available since:** InOut 2.3.0 — an order with goods already received can be cancelled too, as long as everything it did can still be undone.

Cancelling is for orders **entered by mistake or no longer going ahead**. If you are really sending goods back to the supplier, do not cancel; create a [return order](./in-out-return-order.md).

1. On the order detail, click **Cancel Order**. A box opens on the page and the system checks the order.
2. The order **can be cancelled**: the box shows which products leave the stock, how the debt changes and which empty returns are cancelled along. Enter the **reason for cancelling** (required) and click **Confirm cancellation**.
3. The order **cannot be cancelled yet**: the box lists everything to settle, with the real figures and a button straight to the right place. When done, come back to the order and click **Cancel Order** again.

![Cancellation box listing what must be settled before the purchase order can be cancelled](./images/purchase-cancel-blocked_en.png)

> **A cancelled order cannot be reopened.** The average cost is not recalculated either: after cancelling, check the cost of the products taken out of stock.

### Four conditions for cancelling

| Condition | Why |
|-----------|-----|
| Enough stock to take the received goods back out | Stock must not go negative |
| No money paid to the supplier that has not come back | No money is left hanging on a cancelled order |
| No return order that already moved goods or was refunded | Such a return needs its purchase order |
| The order's creation date is not in a closed period | Closed figures must not change |

### What to do when it cannot be cancelled yet
For each point listed, pick the row that matches your situation:

| The box says | Situation | What to do |
|--------------|-----------|------------|
| **Not enough stock to take the goods back out** | The goods were sold | The order cannot be cancelled. If some are left in stock, create a return for those; keep the purchase order |
| | The goods are there, the stock figure is wrong | Open the product, set its stock to at least the number the box asks for, save |
| **Money paid to the supplier has not come back** | The money really left | When the supplier gives it back, record it under [Supplier refunds](#supplier-refunds) |
| | Entered by mistake, no money left | Delete that payment with the button in the box |
| | The supplier keeps the deposit | Delete the payment, then in **Cash Flow** create a **Payment** of the same amount and date, party type **Other** |
| | The money goes to another purchase order | Delete the payment, then record the same amount and date on the other order |
| **A return has already moved goods or money** | The goods were really sent back | The order cannot be cancelled. If some goods are not returned yet, create a new return for the rest |
| | The return was entered by mistake | Open the return, delete everything under **Refunds**, then set **Qty Returned** to 0 on every line |
| **The order is in a closed period** | | Under **Period Closing** on the Cash Flow screen, click **Reopen** on the dates the box names. After cancelling, close those dates again |

Deleting a payment can be blocked as well: if a supplier refund is recorded, delete that refund first; if the payment date is in a closed period, reopen that period first. The box spells out each case. If you do not have access to a screen you need, the box tells you to ask an administrator.

## Purchase order statuses

| Status | Meaning |
|------------|---------|
| Draft | Just created, not confirmed (products can be added/removed) |
| Confirmed | Approved, ready to receive |
| Partially received | Some products received, not all |
| Received | Every product fully received |
| Cancelled | The order no longer counts, and received goods were taken back out of stock. It cannot be reopened ([conditions](#cancelling-a-purchase-order)) |

## Search & filters
The purchase order list filters by **code**, **supplier**, **status** and **creation date range**. An order's detail also shows **Related Return Orders** once goods from it were returned.

## Conditions & Rules (know before you act)
Each rule has a business reason:

**Creating / editing an order:**
- **Pick the supplier before adding products** — so the debt lands on the right party.
- **At least 1 product**; every line must be a **real product** in your catalogue with a **name**.
- **Ordered quantity > 0**, at most **2 decimals** (`1.25` is fine, `1.255` is rejected) — the system stores 2 decimals.
- **Unit cost ≥ 0** — a cost cannot be negative.
- **Tax rate** (if given) between **0–100%**.
- **Extra costs** may be **negative** (discounts); name ≤ 255 characters, note ≤ 500 characters.
- Order note ≤ 2000 characters.

**Receiving:**
- Qty received **cannot exceed the ordered qty** of that line.
- Qty received ≥ 0, at most 2 decimals.
- **Lowering** the received qty must not push stock below zero (goods already sold) → blocked, so stock never goes negative.

**Paying:**
- Amount **> 0**.
- **Paid so far + new amount ≤ order total** — no overpayment on an order. Money beyond the order (an advance, an old debt) goes through a **hand payment voucher** in the cash book.
- A **supplier refund** cannot exceed the amount currently shown as paid — you cannot get back more than you paid.
- Once a refund is recorded, a payment **cannot be deleted** if that would leave more refunded than paid. Delete the refund first.

**Adding/removing products, confirming, cancelling:**
- Products can be **added/removed** only in **Draft** — once confirmed/received the list is frozen to protect the figures.
- A line already received (qty received > 0) or with a related return order **cannot be deleted**.
- An order can be **cancelled** in any status once the [four conditions](#four-conditions-for-cancelling) are met; a **reason** is required, up to 500 characters, and is kept in the order's history.
- A **cancelled** order cannot be reopened, and takes no more payments, refunds or returns.
- Only a **Draft** order can be **confirmed**.

**Period closing:** every change to an order dated inside a **closed period** (by the **order date**; payments by the **payment date**, refunds by the **refund date**) is blocked. See [Part 3](./in-out-cashflow-and-debt.md).

## Q&A
**Q1: Must I "Confirm" before I can receive?**

→ No: you can receive goods on a Draft order, and the order counts as debt from then on. Still, follow Draft → Confirm → Receive to keep data clean. Product lines can only be added/removed in **Draft**, so check the list carefully before confirming.

**Q2: I entered the wrong received quantity — how do I fix it?**

→ Enter the right number and click **Update qty**. A lower number takes the surplus back out of stock; a higher one adds the difference.

**Q3: What is a negative extra cost for?**

→ To record a **discount** the supplier gives you. A cost of `-200,000` lowers the order's grand total. Do not use it to take returned goods off the debt: a return order already does that, so the debt would go down twice.

**Q4: Why can't I add a product to the order?**

→ Only **Draft** orders accept product changes. Once confirmed/received the product list is locked.

**Q5: Why was my payment refused?**

→ Because paid so far plus the new amount **exceeds the order total**, or the payment date falls in a **closed period**. Check the remaining amount and the closing dates before entering.

**Q6: How is the "average cost price" computed?**

→ Weighted average at receipt time: `(old stock × old cost + qty received × unit cost) ÷ (old stock + qty received)`. It only updates when goods are received; earlier receipts are not recomputed.

**Q7: Can I cancel an order that was already received?**

→ Yes, if there is enough stock to take the goods back out, all money paid has come back, no return has moved goods or money, and the order date is not in a closed period. Click **Cancel Order** to see what is still in the way; see [Cancelling a purchase order](#cancelling-a-purchase-order). If you are really sending goods back, use [Part 2 — Return orders](./in-out-return-order.md).

**Q8: Where do I export a purchase order to Excel/PDF?**

→ On the order detail page, click **Export Excel** or **Export PDF**. See [Part 5](./in-out-export-print.md).

**Q9: The supplier gave the money back — do I delete the payment or record a refund?**

→ If the money really left and came back, record it under **Supplier Refunds**, so the cash book shows both movements. Only delete a payment that was **entered by mistake** and never actually left.

## Change history
<!-- Only when logic/behavior changed. Newest row on top. One row per day. -->

| Date | Version | Change |
| --- | --- | --- |
| 2026-12-23 | InOut 2.4.0 | A check box shows the figures before → after saving; the order detail screen has a Confirm button and accepts negative costs |
| 2026-12-22 | InOut 2.3.0 | Orders with goods received can be cancelled when four conditions are met, with a required reason (before, only orders with nothing received); new Supplier refunds section |

---


◀ [Index](./in-out.md) · [Part 2 — Return orders](./in-out-return-order.md) ▶

---

<sub>📅 **Last updated:** 2026-12-23 · ✍️ **Author:** GP247</sub>
