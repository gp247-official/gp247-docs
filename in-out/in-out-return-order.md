> 🌐 **Language:** [🇻🇳 Tiếng Việt](./in-out-return-order_vi.md) · 🇬🇧 English (current) · [🇯🇵 日本語](./in-out-return-order_ja.md)

# InOut — Part 2: Return orders (returning goods to suppliers)

## Introduction
This document walks through **returning goods** to a supplier in the InOut plugin: pick the original purchase order, choose the products to return, take them out of stock, lower the debt and record the refund if there is one. It is for warehouse managers and accountants. After reading it you can process a complete return order, and you know when a refund must be recorded and when it must not.

## Return workflow

```mermaid
flowchart TD
    A["Pick original PO<br/>and products (Draft)"] --> C["Confirm"]
    C --> D["Return goods<br/>(out of stock)"]
    D -->|only when money really comes| E["Record the refund"]
    D -. automatic .-> F["Stock down<br/>Supplier debt down"]
    E -. automatic .-> G["Cash book up<br/>Supplier debt up again"]
```

## Steps

### Step 1 — Create the return order
1. Go to **Orders → [IO] Return Orders** and click **Create Return Order**.
2. **Pick the original purchase order** (one with goods actually received): type its code or the supplier name to find it. The system loads the received products with their **qty received**.
3. Enter the **qty to return** for the products you send back (fractional allowed, up to 2 decimals). **Leave 0** for a product you keep; that line is not put on the return.
4. (Optional) Add **costs** incurred by the return (e.g. return shipping), with a category; costs may be negative.
5. Click **Save return order**. The code is generated (`RO-YYYYMMDD-XXXX`).

If it worked, you see the return order detail in **Draft** status with its **reference purchase order**.

> **Never more than received**: the total to return (summed over every non-cancelled return order of the same product) cannot exceed the qty actually received. The system refuses on save.

### Step 2 — Confirm & return the goods
1. Click **Confirm** to move from **Draft** to **Confirmed**.
2. Enter the **qty actually returned** per product and click **Save**. Returns may happen in **several batches** — line status: *Pending → Partial → Returned*; the order becomes **Returned** when every line is done.
3. The **Check before saving** box shows how stock, cash and debt will change. If that is what you want, click **Confirm**.
4. Product stock **goes down** by the returned quantity, and **the debt you owe the supplier goes down at once** by the value of the goods returned, tax included. The cash book does not change. Lowering the returned qty **puts back** both the stock and the debt.

![The Check before saving box when returning goods: stock goes down, cash does not change, the supplier debt goes down](./images/return-impact_en.png)

> ℹ️ **Available since:** InOut 2.4.0 — returns lower the debt by themselves, and the check box before saving. In earlier versions the debt went down only when a refund was recorded.

### Step 3 — Record a refund (only when money really comes)
Before recording anything, see how the supplier settles the returned goods:

| What the supplier does | What you do | Cash book | Debt |
|---|---|---|---|
| **Takes it off what you owe** | Nothing more to record. The debt already went down in Step 2 | Does not change | Already down |
| **Gives the money back** (transfer, cash) | Record it under **Refunds** | Up | Up again by the same amount |

Recording a refund that never arrived puts **money that does not exist in the cash book**: the book says you have it, the till does not.

When the money has arrived:
1. On the order detail, under **Refunds**, enter the amount, refund date and method, then click **+ Record**. If you still owe the supplier, the check box reminds you of the rule above before saving.
2. Several instalments are fine; watch **Refundable total / Refunded / Remaining**. The *refundable total* = Σ(unit cost × qty returned, with tax) + costs, and is the most the supplier can refund. A *Remaining* above 0 is normal when the goods were taken off the debt.
3. Each refund **becomes money in** in the cash book by itself.

Example: you owe 5,000 and return goods worth 1,000 → you owe 4,000. If the supplier takes it off the debt, you are done. If they send you 1,000 instead, record it: the cash book goes up by 1,000 and the debt goes back to 5,000, because you still have to pay for the rest in full.

> **Never above the refundable total**: refunded so far + new amount cannot exceed the refundable total. If the supplier gives you more than the goods were worth → record a separate **hand receipt** in the cash book, party type **Other** (see [Part 3](./in-out-cashflow-and-debt.md)), not on the return order.

## Return order statuses

| Status | Meaning |
|------------|---------|
| Draft | Just created, not confirmed |
| Confirmed | Approved, ready to return |
| Partially returned | Some products returned, not all |
| Returned | Every product returned |
| Cancelled | Return cancelled (only possible while **nothing** was returned and no refund is recorded) |

## Search & filters
The return order list filters by **return code**, **status**, **reference purchase order** and **creation date range**.

## Conditions & Rules (know before you act)
Every rule below keeps stock and debts accurate:

**Creating a return:**
- **Pick an original purchase order** with goods actually received — Draft/cancelled orders are not listed.
- **At least 1 product** with a qty to return above 0; lines left at 0 or empty are skipped.
- Qty to return cannot be negative, at most 2 decimals.
- **Qty to return (summed over every non-cancelled return of the same product) ≤ qty received** — you cannot return more than you physically have.
- Costs may be negative; same length limits as purchase orders (name ≤ 255, order note ≤ 2000). The costs of a return count towards the debt only once some of its goods have been returned.

**Returning goods:**
- Qty returned **cannot exceed the qty to return** of that line.
- **Stock must be sufficient** to deduct — if it is not (goods already sold) the action is blocked, so stock never goes negative.

**Refunds:**
- Record only **money that really arrived**. The system cannot tell whether it did, so it reminds you but does not block you.
- Amount **> 0**.
- **Refunded so far + new amount ≤ refundable total** — anything extra goes through a hand receipt.

**Confirm / cancel:**
- Only a **Draft** return can be **confirmed**.
- A return can be **cancelled** only while **nothing** was returned and **no refund** is recorded. If there are refunds, delete them under **Refunds** first; the message names each one.
- **Cancelling the original purchase order** also cancels its returns that have no goods sent back and no refund.

**Period closing:** actions on a return inside a closed period (by the **order date**, or the **refund date** when recording/deleting refunds) are blocked.

## Q&A
**Q1: Why can't I pick a purchase order to return from?**

→ Only purchase orders with goods **actually received** (and something left to return) are listed. Draft, cancelled or fully returned orders are not.

**Q2: What does "exceeds received quantity" mean?**

→ The quantity you want to return (plus other open returns of the same product) is more than what was received. Lower the quantity.

**Q3: The supplier refunded more than the goods were worth — where do I record that?**

→ The surplus is *other income*. Create a **hand receipt** in the cash book with party type **Other** and the supplier's name, not on the return order. Do not choose the type *Supplier*: a receipt tied to a supplier makes the debt go up.

**Q4: Does a return deduct stock automatically?**

→ Yes. When you record the qty actually returned, stock goes down immediately. If stock is insufficient the system reports an error.

**Q5: Can I cancel a return that was already carried out?**

→ Not if the goods were really sent back. If the return was **entered by mistake**: delete everything under **Refunds**, set **Qty Returned** to 0 on every line (the stock is added back), then cancel.

**Q6: How do returns and refunds affect the supplier debt?**

→ **Returning goods** lowers the debt at once. A **refund** raises it again by the amount received, because the supplier paid in money instead of taking it off the debt. The calculation is in [Part 3](./in-out-cashflow-and-debt.md#supplier-debts-you-owe-suppliers).

**Q7: The supplier refunded me but I returned no goods — where do I record that?**

→ On the purchase order itself, under **Supplier Refunds**. See [Part 1](./in-out-purchase-order.md#supplier-refunds).

**Q8: I used to record refunds just to lower the debt. What do I do now?**

→ Open the return order and delete the refunds that were not real money; the cash book and the debt become right again. After updating to InOut 2.4.0, the Debts screen lists the refunds to check, see [Part 3](./in-out-cashflow-and-debt.md#check-refunds-recorded-earlier).

## Change history
<!-- Only when logic/behavior changed. Newest row on top. One row per day. -->

| Date | Version | Change |
| --- | --- | --- |
| 2026-12-23 | InOut 2.4.0 | Returning goods lowers the supplier debt at once, tax included; refunds are only for money that really arrived and raise the debt again (before, a refund lowered the debt); a check box shows the impact before saving |
| 2026-12-22 | InOut 2.2.3 – 2.3.0 | A return with refunds recorded cannot be cancelled; empty returns are cancelled along with their purchase order; type to find the purchase order; lines left at 0 are skipped |

---


◀ [Part 1 — Purchase orders](./in-out-purchase-order.md) · [Index](./in-out.md) · [Part 3 — Cash flow, debts & period closing](./in-out-cashflow-and-debt.md) ▶

---

<sub>📅 **Last updated:** 2026-12-23 · ✍️ **Author:** GP247</sub>
