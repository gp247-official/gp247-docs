> 🌐 **Language:** [🇻🇳 Tiếng Việt](./product-search_vi.md) · 🇬🇧 English (current) · [🇯🇵 日本語](./product-search_ja.md)

# Product search in S-Cart

## Introduction
From **shop 3.17.0**, S-Cart finds products through a dedicated **search index** instead of reading every product description again each
time a shopper types. A store with tens of thousands of products still answers quickly on a small server, a keyword typed without
accents finds the accented name, Japanese typed without spaces is found, and products whose name matches come before products that only
match in their description. This page is for store owners: how matching works, what to do after updating, and how to rebuild the index.

---

## 1. Where the index is used

The same index serves every place products are searched:

| Where | Language searched |
|---|---|
| Store search box (search page, product grid) | the language the shopper is viewing |
| Product list in the admin | the admin language |
| REST API (`q` of the v2 product list) | the `lang` given, otherwise every language |
| MCP (`search_products` for AI assistants) | every language |

## 2. How matching works

- **Each word you type matches the beginning of a word** in: name, SKU, slug, keywords, brand name, category names and about the first 64
  words of the short description. Typing `kett` finds "Electric kettle".
- **Several words ⇒ the product must match every word.** `steel kettle` only finds products with both "steel" and "kettle".
- **Case and accents do not matter**: `am dun nuoc` finds "Ấm đun nước"; `đ` can be typed as `d`.
- **Japanese, Chinese and Korean need no spaces**: `電気ケトル` finds "ステンレス電気ケトル"; typing **one character** (`茶`) finds every product containing it (`緑茶`, `紅茶`).
- **SKUs** match from their start: `ZZ-KET` or `zzket` both find `ZZ-KET-001`.
- **Order**: while the shopper has not picked a sort, name matches come first, then SKU, keywords, brand, category, description. When the
  shopper picks a sort (price, newest…), that order is used.
- **Very common keywords**: while the shopper has picked no sort and no filter, a single-store shop lists the **1,000 most relevant products** — enough for shoppers and it keeps the search page fast. Adding a filter (category, brand, price…) or picking a sort lists every matching product.
- **Searching the admin product list on a very large shop**: when every word you type appears in tens of thousands of products, the list shows at once and the total and the last page number appear a few seconds later (the pagination reads "counting…"; the previous / next buttons still work). Typing another word or picking a category shows the total at once as usual.

![Search page: the keyword "wireless" lists three products with "Wireless" in their name](./images/product-search-storefront_en.png)

> ⚠️ **Different from before:** S-Cart no longer matches a piece from the **middle** of a word. Typing `ettle` no longer finds "kettle".
> The long product content (written in the editor) is not searched either — put the words shoppers type into the product **name** or **keywords**.

## 3. After updating from an older version: build the index once

A fresh install has its index ready. A site **updated** from a version before shop 3.17.0 needs to build the index **once**:

1. Update as usual (`composer update`, then `php artisan gp247:update`).
2. Open **Configuration → Search tab** and click **Rebuild index**.
3. Keep the page open until the state turns **Ready**. Closing it half-way is fine: open it again and click again, the build carries on
   from where it stopped.

![Configuration → Search tab: state Ready, 42 / 42 products indexed, Rebuild index button](./images/product-search-settings_en.png)

While the index is not ready, searches **still work the old way** (slower on a large store) — the store keeps running. Later, clicking **Rebuild index** on a ready index keeps searches fast for the whole rebuild. The **System
alerts** block on the admin home page reminds you until the index is ready.

```mermaid
flowchart LR
    A["Update S-Cart"] --> B["Index: Not built<br/>(old search)"]
    B -->|"Configuration → Search<br/>Rebuild index"| C["Building x%"]
    C -->|"close the page, open again"| C
    C --> D["Ready<br/>(fast search)"]
```

### Very large stores
The browser builds in small pieces (500 products at a time). If you can run commands on the server, a store with hundreds of thousands of
products should build with:

```bash
php artisan gp247:shop-search-index
```

Check the state without building: `php artisan gp247:shop-search-index --status`. Running it again gives the same result, and it resumes if interrupted.

## 4. The index keeps itself up to date

**No cron or queue needed**: saving, duplicating or deleting a product updates its index right after the page has saved. Renaming a brand or a
category updates the related products gradually during the next searches. The **Search** tab shows how many products are indexed, how many
are waiting to be re-indexed and when the index was last built.

> A plugin or import tool that **writes straight to the database** (not through the admin) can leave the index out of date. When search results
> do not match your data, click **Rebuild index**.

## 5. Using an external search engine

A very large store can use a dedicated search engine (Meilisearch, Typesense, OpenSearch, Algolia…) through a plugin. Once such a plugin is
installed, the **Search** tab gets a **Search engine** picker. S-Cart still checks every result (store, status, stock) before showing it, and if
the external engine fails or is slow it falls back to its own index — the store keeps running.

---

## Q&A

**A shopper types a piece from the middle of a product name?**
It is not found. Add the names shoppers use (short names, other names) to the product **keywords**.

**How much database space does the index take?**
The **Search** tab shows an estimate. It is usually about the size of the product description table (a 50,000-product test in three languages: about 1.5 times); longer short descriptions make it larger.

**Does it work on shared hosting without cron?**
Yes. Everything runs inside the page (saving a product, the rebuild button) — no cron, queue or server command needed.

**Who sees the Search tab?**
Users allowed to configure the store. Only the administrator of the root store can rebuild the index and pick the search engine.
