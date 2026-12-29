> 🌐 **Language:** [🇻🇳 Tiếng Việt](./release_vi.md) · 🇬🇧 English (current) · [🇯🇵 日本語](./release_ja.md)

# S-Cart releases and security

## Introduction
This page is for S-Cart (3.x line) **site owners and operators**: it tells you what each release brings, which version to run
and how to update. Latest release: **S-Cart 3.19.0** (2026-12-29).

## Recommended versions
Run `php artisan gp247:info` (or `composer show "gp247/*"`) and compare each line with the **Recommended minimum** column:

| Package | Recommended minimum | Latest |
| --- | --- | --- |
| gp247/core | **3.28.0** | 3.28.0 |
| gp247/front | **3.18.0** | 3.18.2 |
| gp247/shop | **3.21.0** | 3.21.0 |
| gp247/mcp | **2.0.1** | 2.2.0 |

- **Below** the "Recommended minimum" column → [update](#how-to-update) when you can.
- **At or above it** → your site has all the important improvements, even if you have not reinstalled S-Cart.
- **Third-party libraries** → also run `composer audit`; see [Third-party libraries](#third-party-libraries).

> ⚠️ **Note:** always update **all the packages together** with the command in [How to update](#how-to-update) — Composer picks
> versions that fit each other (e.g. `gp247/shop` 3.21.0 needs `gp247/core` ≥ 3.27). Which lines are still supported: see
> [Support lifecycle](#support-lifecycle).

## Support lifecycle
| Line | Platform | Status | Security fixes until |
| --- | --- | --- | --- |
| **3.x** | Laravel 13 · PHP 8.3+ | ✅ Supported | March 2028 |
| 2.x and earlier | Laravel 12–13 | ⛔ No longer supported | — |

- **New features** go into the newest line only.
- **When a new line ships:** the previous line gets critical bug fixes for 6 more months and security fixes until the time in
  the table — never past the security support of the Laravel version that line runs on.
- **Sites still on 2.x or earlier:** they keep running but receive no more fixes. 2.1 / 2.2 sites move to 3.x with
  `composer require … -W` and `php artisan gp247:update` — see [Upgrading to the 3.x line](../install-upgrade/upgrade.md).

## Highlights
- **Password asked again before important changes** — an unattended computer is not enough to create an admin account *(S-Cart 3.19)*
- **Preview an update** — know what will be done and which steps remove old data *(S-Cart 3.19)*
- **A notice opens its order** — everybody allowed to see orders is told *(S-Cart 3.18)*
- **A complete customer form** — gender, customer group, kana names *(S-Cart 3.18)*
- **A "Pay now" button for unpaid orders** — shoppers pay the same order, without ordering again *(S-Cart 3.17)*

## How to update
**Step 1 —** Back up the database and the site folder.

**Step 2 —** Update the code:
```bash
composer update gp247/core gp247/front gp247/shop gp247/mcp
```
A site installed before S-Cart 3.5.0 has no MCP server yet: run `composer require gp247/mcp -W` once instead of the command above.

**Step 3 —** Apply data, configuration and cache updates:
```bash
php artisan gp247:update
```

**Step 4 —** Check the versions again with `php artisan gp247:info`.

A release may need extra steps — see its **📋 To do when updating** below.
Step-by-step details: [Updating GP247 and S-Cart](../install-upgrade/update.md).

## Releases
Newest first. An *x.**Y*** release brings new features; an *x.y.**Z*** release only fixes bugs.

### S-Cart 3.19.0 — 2026-12-29
**Your password is asked again before a change of who gets into the admin area; updates can be previewed.**

**✨ New**
- **Password asked again before important changes** — when an admin account, the Administrator role or the mail settings are saved; one confirmation lasts 5 minutes
  ([guide](../security/security-accounts-and-access.md))
- **Preview an update** — `php artisan gp247:update --check` lists what will be done and which steps remove old data, and changes nothing
  ([guide](../cli/cli-install-update.md))
- **Old admin notices are cleaned up** — read ones are kept 90 days, unread ones 365 days; change or turn it off on the Data retention screen
- **Captcha on the review form** — tick Review in the captcha settings *(sites using ProductRating)*
- **For developers:** a plugin declares the tables whose form uses custom fields through `gp247-config.admin.custom_field_types`

**🔧 Improvements:** two people editing the website information no longer overwrite each other's fields; the number on the cart icon matches the items shown; a customer signing out
no longer signs an administrator out of the same browser

**📋 To do when updating**
- Run `composer update`, then `php artisan gp247:update`
- *(If you use them)* update to ProductRating 1.2.4, MultiVendor 1.2.3, GP247EC 1.0.13, GP247MKP 1.1.15
- *(Admin views copied into the site)* run `php artisan gp247:update --publish=core-view` to get the password question; it overwrites your own changes to those views
- *(Own template)* old-style links to remove an item or sign out still work on the site itself; prefer buttons that send a form
- Customers who sign up now always enter an e-mail; a customer can keep up to 50 addresses

<sub>Includes core 3.28.0 · front 3.18.2 · shop 3.21.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.19.0)</sub>

### S-Cart 3.18.0 — 2026-12-28
**New-order notices reach the right people and open that order; a more complete customer form.**

**✨ New**
- **A notice opens its order** — one click leads to the order or the payment request; everybody allowed to see orders is told *(multi-store sites: only the
  people of that store and the site's own team)*
- **A complete customer form** — gender, customer group and kana names; a field that is emptied is saved empty, and a new password is typed twice to avoid mistakes
- **Settings report a mistake at its field** — wrong or too long website information is pointed out; SMTP without a server shows a warning while mail still goes out through the default settings
- **13 more countries** in the address list
- **For developers:** a plugin declares its own notice types (recipients, page to open, icon) through `gp247-config.admin.notice_types`

**🔧 Improvements:** the sign-up page opens when customer groups are on; a discount above the value of the goods and the removal of a status that orders still use are refused with the reason;
a license is kept when the plugin store does not answer

**📋 To do when updating**
- Run `composer update`, then `php artisan gp247:update`; if the command says a table is busy, wait a few minutes and run it again
- *(If you use them)* update to GP247EC 1.0.12, GP247MKP 1.1.14, MultiStorePro 1.0.8
- *(Own template with a sign-up page)* if customer groups are on, change the group list into a number field from 1 to 10
- Custom fields are now checked by their type (number, date, e-mail…): an old value of the wrong type has to be corrected when saving

<sub>Includes core 3.27.0 · front 3.18.1 · shop 3.20.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.18.0)</sub>

### S-Cart 3.17.0 — 2026-12-28
**Shoppers can pay an order they left unpaid; a new text editor that still receives security fixes.** Update as soon as you can.

**✨ New**
- **A "Pay now" button for unpaid orders** — a shopper who left the payment page halfway pays that very order, without ordering again
- **A new text editor** — replaces the old one, which no longer received fixes, with the same buttons; pictures also show in emails and apps
- **Customers see every amount of an order** — subtotal, tax, delivery, discount and total in the currency of the order; the order list has pages
- **Checkout keeps what was entered** — a reload stays on the same step with the address and the choices
- **The cart follows the customer** — signing in by "remember me", sign-up or a password reset keeps the saved cart
- **For developers:** `$orderResult` and `$order->amountLines()` for templates; the key `gp247-config.front.maintenance_open_routes` keeps a page open during maintenance

**🛡️ Third-party libraries:** the TinyMCE editor was replaced — [details](#third-party-libraries). **Update as soon as you can.**

**🔧 Improvements:** more than the stock is reported right in the cart; a price filter with only "from" works, and a code such as `AB-2-1` finds the right product; payment links stay open during maintenance

**📋 To do when updating**
- Run `composer update`, then `php artisan gp247:update`
- *(If you use them)* update to GP247EC 1.0.11, GP247MKP 1.1.13, GoogleCaptcha 2.1.6, MultiVendor 1.2.1
- *(Own template with an order history page)* add the pagination line, or customers only see their 20 newest orders ([docs](../extension/create-template.md))
- *(Own nginx configuration)* add `fastcgi_buffer_size 16k;` and `fastcgi_buffers 16 16k;` as in the sample file `docker/nginx/default.conf`
- Pictures can no longer be pasted or dropped into a text: use the image button

<sub>Includes core 3.26.0 · front 3.18.0 · shop 3.19.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.17.0)</sub>

### S-Cart 3.16.0 — 2026-12-28
**A changed password signs every other device out; a captcha stops junk orders at checkout.** Update as soon as you can.

**✨ New**
- **A changed password signs every other device out** — customers and administrators take their account back at once when they suspect a leak; older
  password-reset links stop working too ([docs](../security/security-accounts-and-access.md))
- **Captcha when the order is placed** — with the captcha on for the checkout, bots cannot create junk orders
- **Safer content from your staff** — staff format pages, products and banners as before; only an Administrator can add embed code
- **Uploaded photos carry no location** — GPS and device details are removed from phone photos, with no loss of quality
- **Admin home page by permission** — staff see orders, customers and revenue only when they may open the matching screen
- **For developers:** `StaffHtml`, `RichHtmlCleaner`, `ImageMetadata` and the key `gp247-config.admin.home_block_screens` are available to plugins

**🔧 Improvements:** account forms limit repeated requests and never tell who has an account; the operation log records switches saved at once, and only
Administrators delete it or see what was typed; with email verification on, customers can still sign out and the link in the mail always works

**📋 To do when updating**
- Run `composer update`, then `php artisan gp247:update`
- *(Mail by SMTP with TLS)* send a test mail: a mail server without TLS now reports an error instead of sending unencrypted
  ([docs](../system/mail-system.md))
- *(Multi-store site)* a store that uses a mail server inside the internal network switches to the site mail
- HTML layout blocks and new embed code (maps, scripts) now have to be saved by an Administrator
- *(Own app on the REST API)* customers no longer change their email or group through the profile API
- *(If you use them)* update to ProductRating 1.2.3, GoogleCaptcha 2.1.5, GP247EC 1.0.10, GP247MKP 1.1.12
- *(Marketplace)* update to MultiVendor 1.2.0, then run `php artisan gp247:vendor-clean-content` to see which older vendor content needs cleaning

<sub>Includes core 3.25.0 · front 3.17.0 · shop 3.18.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.16.0)</sub>

### S-Cart 3.15.4 — 2026-12-27
Bug fixes for payments, shipping and the cart: money collected, delivery fees and email totals always match the order.

**🔧 Improvements:** payment links close by themselves once the order is cancelled or paid in full, and administrators are told about overpayments; carts
always use today's option surcharges, a cart of downloads skips the delivery step, and goods sold by weight are quoted at their real weight; order emails
show the tax and other fees

**📋 To do when updating**
- Run `composer update`, then `php artisan gp247:update`
- An order with an open payment link, or whose customer chose to pay online within the last 24 hours, can no longer be deleted — cancel it instead
  ([docs](../s-cart/order-processing/order-lifecycle.md))
- A promotion price must now be above 0 and below the price; a product with an invalid one has to be corrected when you save it
- *(Google Analytics / Tag Manager)* an order paid through an online gateway reports revenue only once the full amount is received, so figures may be lower than before
- *(Product review plugin, or the GP247-EC or GP247MKP theme)* update to ProductRating 1.2.2, GP247EC 1.0.9, GP247MKP 1.1.11

<sub>Includes core 3.23.3 · front 3.16.2 · shop 3.17.7 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.15.4)</sub>

### Older releases
| Release | Date | Summary |
| --- | --- | --- |
| [S-Cart 3.15.3](https://github.com/gp247-official/s-cart/releases/tag/3.15.3) | 2026-12-27 | More accurate money, tax and stock in orders |
| [S-Cart 3.15.2](https://github.com/gp247-official/s-cart/releases/tag/3.15.2) | 2026-12-27 | Tighter permissions between stores; delivery and payment checked again at checkout |
| [S-Cart 3.15.1](https://github.com/gp247-official/s-cart/releases/tag/3.15.1) | 2026-12-23 | robots.txt edited in the admin takes effect; maintenance pages tell search engines correctly |
| [S-Cart 3.15.0](https://github.com/gp247-official/s-cart/releases/tag/3.15.0) | 2026-12-22 | Reset the backup keys when the password is lost; tighter admin permissions |
| [S-Cart 3.14.0](https://github.com/gp247-official/s-cart/releases/tag/3.14.0) | 2026-12-02 | Product search through an index; large stores open product lists much faster |
| [S-Cart 3.13.0](https://github.com/gp247-official/s-cart/releases/tag/3.13.0) | 2026-11-29 | Easier-to-follow backups; site error reports straight to Slack and Google Chat |
| [S-Cart 3.12.0](https://github.com/gp247-official/s-cart/releases/tag/3.12.0) | 2026-11-26 | Customers download and delete their own data; addresses picked from a list |
| [S-Cart 3.11.0](https://github.com/gp247-official/s-cart/releases/tag/3.11.0) | 2026-11-23 | Copies of products and pages do not carry the original's SEO; new installs come with the S-Cart name and logo |
| [S-Cart 3.10.0](https://github.com/gp247-official/s-cart/releases/tag/3.10.0) | 2026-11-20 | Add GA4 and Meta Pixel by pasting an ID, with a cookie banner; duplicate a product in one click |
| [S-Cart 3.9.0](https://github.com/gp247-official/s-cart/releases/tag/3.9.0) | 2026-11-18 | SEO built in: an SEO tab for each piece of content, automatic 301s, an SEO check screen |
| [S-Cart 3.8.0](https://github.com/gp247-official/s-cart/releases/tag/3.8.0) | 2026-11-15 | Customers sort products their way; the extension library shows everything |
| [S-Cart 3.7.0](https://github.com/gp247-official/s-cart/releases/tag/3.7.0) | 2026-11-13 | Names and content show exactly as you type them — no more `&amp;` |
| [S-Cart 3.6.1](https://github.com/gp247-official/s-cart/releases/tag/3.6.1) | 2026-11-11 | Sturdier backup and restore for live sites and shared hosting |
| [S-Cart 3.6.0](https://github.com/gp247-official/s-cart/releases/tag/3.6.0) | 2026-11-09 | Backup and restore built into S-Cart, ready for shared hosting |
| [S-Cart 3.5.2](https://github.com/gp247-official/s-cart/releases/tag/3.5.2) | 2026-11-07 | Improvements for sites on Docker or behind a proxy / CDN |
| [S-Cart 3.5.1](https://github.com/gp247-official/s-cart/releases/tag/3.5.1) | 2026-11-05 | The admin flags unsafe settings; a simpler web installer |
| [S-Cart 3.5.0](https://github.com/gp247-official/s-cart/releases/tag/3.5.0) | 2026-11-03 | Built-in MCP server: ask and manage your shop with an AI agent |
| [S-Cart 3.4.0](https://github.com/gp247-official/s-cart/releases/tag/3.4.0) | 2026-11-02 | Sell through your own app and sync with your ERP over the REST API |
| [S-Cart 3.3.1](https://github.com/gp247-official/s-cart/releases/tag/3.3.1) | 2026-10-29 | Contact form with an inbox; REST API switched on and off from the admin |
| [S-Cart 3.2](https://github.com/gp247-official/s-cart/releases/tag/3.2) | 2026-10-23 | Japanese, standard shipping with shipments, storefront theme that updates with the package |
| [S-Cart 3.1](https://github.com/gp247-official/s-cart/releases/tag/3.1) | 2026-10-03 | Payment requests outside the cart; stored passwords and payment keys encrypted |
| [S-Cart 3.0.1](https://github.com/gp247-official/s-cart/releases/tag/3.0.1) | 2026-09-04 | Old `sc:*` commands removed, use the `gp247:*` commands — [command list](../cli/cli-introduction.md) |
| [S-Cart 3.0](https://github.com/gp247-official/s-cart/releases/tag/3.0) | 2026-08-30 | Start of the 3.x line: a payment ledger per order, discounts taken before tax |

## Security

Keeping a site secure is more than updating — configuration, encryption keys, backups, accounts and incident response are covered in [GP247 system security](../security/security-introduction.md).

GP247 reviews security regularly, and improvements ship in every release. The simplest way to keep your site safe is to run
at least the versions in [Recommended versions](#recommended-versions) and update when a new release comes out.

## Server software (PHP, web server)
Flaws in PHP and the web server are fixed by their own vendors, not by a GP247 release — keep them up to date as well.

| Issue | Severity | Fixed in PHP |
| --- | --- | --- |
| **PHP2Shell** — remote code execution (CVE-2026-109618, CVE-2026-109619) · 2026-10-21 | Critical | 8.3.36 · 8.4.27 · 8.5.12 |

**What to do**
- **Check your PHP version:** `php -v`, or **Admin → Server info**.
- **PHP from the official releases** (php.net, the official Docker images, most control panels that let you pick a version):
  move to the fixed version of your branch, or later.
- **PHP managed by your Linux distribution (Ubuntu, Debian, RHEL…) or hosting provider:** these vendors often patch an older
  version number, so **the number alone does not tell you whether you are safe** — install the latest operating system
  updates, or ask your provider whether CVE-2026-109618 and CVE-2026-109619 are patched.
- **Cannot update yet:** set `session.upload_progress.enabled = Off` in `php.ini` (GP247 does not use this feature) and restart
  PHP. It lowers the risk; it does not replace the update.
- **Running with Docker:** follow "Security updates" in
  [DOCKER.md](https://github.com/gp247-official/s-cart/blob/master/DOCKER.md).

## Third-party libraries
Flaws in libraries GP247 uses (Livewire, Symfony…) are fixed by their own maintainers; GP247 raises its minimum when needed.
For the Livewire and symfony/mime flaws, GP247's own code does not use the affected features, but third-party plugins may — update
the whole set anyway.

| Issue | Severity | Fixed in |
| --- | --- | --- |
| **symfony/routing** — generated URLs could point to another host (CVE-2026-133746, CVE-2026-133754) | Not published | symfony/routing 7.4.24 · 8.1.12 |
| **symfony/http-kernel** — `asset()` URLs could follow untrusted forwarded headers (CVE-2026-133743) | Not published | symfony/http-kernel 7.4.24 · 8.1.12 |
| **symfony/mailer** — mail could be sent unencrypted under a man-in-the-middle (CVE-2026-133751, CVE-2026-133755) | Not published | symfony/mailer 7.4.24 · 8.1.12 |
| **TinyMCE** (text editor) — XSS (CVE-2026-47759, CVE-2026-47760) | High | core 3.26.0 (replaced by HugeRTE 1.0.15) |
| **Livewire** — authorization bypass (GHSA-mhf7-xp6r-6qrc) | Medium | livewire/livewire 4.4.8 (required by core 3.10.2) |
| **symfony/mime** — email header injection (CVE-2026-45070) | Medium | symfony/mime 7.4.22 |

**What to do**
- **Update:** `composer update`, then check with `composer show livewire/livewire "symfony/*"`.
- **Check every library at once:** `composer audit` lists the libraries on your site that have a published flaw.

## Reporting a vulnerability
If you find a vulnerability, please email **support@gp247.net** — **do not** open a public GitHub issue, so the problem is not
exposed before a fix is released.

---

<sub>📅 **Last updated:** 2026-12-29 · ✍️ **Author:** GP247</sub>
