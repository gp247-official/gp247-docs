> 🌐 **言語:** [🇻🇳 Tiếng Việt](./release_vi.md) · [🇬🇧 English](./release.md) · 🇯🇵 日本語（現在）

# S-Cart のリリースとセキュリティ

## はじめに
このページは S-Cart（3.x 系）の**サイト運営者・管理者**向けです。各リリースの新機能、推奨バージョン、更新方法がわかります。
最新リリース: **S-Cart 3.19.3**（2027-01-01）。

## 推奨バージョン
`php artisan gp247:info`（または `composer show "gp247/*"`）を実行し、各行を **推奨最低バージョン** の列と比べます。

| パッケージ | 推奨最低バージョン | 最新 |
| --- | --- | --- |
| gp247/core | **3.28.3** | 3.28.3 |
| gp247/front | **3.18.3** | 3.18.3 |
| gp247/shop | **3.21.1** | 3.21.1 |
| gp247/mcp | **2.2.1** | 2.2.1 |

- 「推奨最低バージョン」**より低い** → [更新](#更新方法)をおすすめします。
- **達している** → S-Cart を再インストールしていなくても、重要な改善はすべて適用済みです。
- **サードパーティライブラリ** → あわせて `composer audit` を実行してください。[サードパーティライブラリ](#サードパーティライブラリ)を参照。

> ⚠️ **注意:** [更新方法](#更新方法)のコマンドで、**すべてのパッケージを同時に**更新してください。Composer が互いに合う
> バージョンを選びます（例：`gp247/shop` 3.21.0 には `gp247/core` 3.27 以上が必要）。サポート中の系列は
> [サポート期間](#サポート期間)をご覧ください。

## サポート期間
| 系列 | 基盤 | 状態 | セキュリティ修正の期限 |
| --- | --- | --- | --- |
| **3.x** | Laravel 13 · PHP 8.3 以上 | ✅ サポート中 | 2028 年 3 月 |
| 2.x 以前 | Laravel 12〜13 | ⛔ サポート終了 | — |

- **新機能** は最新の系列にのみ追加されます。
- **新しい系列が出たとき:** 前の系列は重大な不具合の修正をさらに 6 か月、セキュリティ修正を表の期限まで受けられます。期限は、
  その系列が使う Laravel のセキュリティサポート期限を超えません。
- **2.x 以前で稼働中のサイト:** 動作は続きますが、修正は提供されません。2.1 / 2.2 のサイトは
  `composer require … -W` と `php artisan gp247:update` で 3.x に移行できます — [3.x 系へのアップグレード](../install-upgrade/upgrade_ja.md) をご覧ください。

## 注目の新機能
- **重要な変更の前にパスワードを再確認** — 席を離れた端末から管理者アカウントを作成されるのを防ぎます *(S-Cart 3.19)*
- **更新内容の事前確認** — 実行内容と、古いデータを削除する手順が事前にわかります *(S-Cart 3.19)*
- **お知らせから注文を直接表示** — 注文を閲覧できる全員に届きます *(S-Cart 3.18)*
- **充実した顧客フォーム** — 性別、顧客グループ、フリガナ *(S-Cart 3.18)*
- **未払いの注文に「今すぐ支払う」ボタン** — 注文し直さずに同じ注文を支払えます *(S-Cart 3.17)*

## 更新方法
**手順 1 —** データベースとサイトのフォルダーをバックアップします。

**手順 2 —** コードを更新します。
```bash
composer update gp247/core gp247/front gp247/shop gp247/mcp -W
```
S-Cart 3.5.0 より前にインストールしたサイトにはまだ MCP サーバーがありません。上のコマンドの代わりに `composer require gp247/mcp -W` を 1 回実行してください。

**手順 3 —** データ・設定・キャッシュの更新を適用します。
```bash
php artisan gp247:update
```

**手順 4 —** `php artisan gp247:info` でバージョンを再確認します。

リリースによっては追加の対応が必要です。下記の各リリースの **📋 更新時の対応** をご覧ください。
詳しい手順は [GP247 と S-Cart の更新](../install-upgrade/update_ja.md)をご覧ください。

## リリース一覧
新しい順です。*x.**Y*** リリースは新機能を含み、*x.y.**Z*** リリースは不具合の修正のみです。

### S-Cart 3.19.3 — 2027-01-01
Web フォルダーの保護を強化しました。**すべてのサイトで更新をおすすめします。**

**🔧 改善:** プラグインやテンプレートの `public/` にある PHP ファイルとサーバー設定ファイルは、Web フォルダーにコピーされなくなりました。Docker 構成の nginx は `index.php` だけを実行します。`.htaccess` は `/storage`、`/GP247`、`/vendor` での PHP の実行をブロックします

**📋 更新時の対応**
- `composer update gp247/core gp247/front gp247/shop gp247/mcp -W` の後に `php artisan gp247:update` を実行
- *（以前にインストールしたサイト）* Composer は nginx の設定と `public/.htaccess` を変更しません。[安全な本番環境の設定](../security/security-production-config_ja.md)に従って一度だけ変更してください

<sub>含まれるパッケージ: core 3.28.3 · front 3.18.3 · shop 3.21.1 · mcp 2.2.1 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.19.3)</sub>

### S-Cart 3.19.2 — 2027-01-01
ストアフロントと管理画面の両方で使われている Livewire ライブラリの修正です。**すべてのサイトで今すぐ更新してください。**

**🛡️ サードパーティライブラリ:** Livewire — [詳細](#サードパーティライブラリ)。**今すぐの更新をおすすめします。**

**📋 更新時の対応**
- `composer update gp247/core gp247/front gp247/shop gp247/mcp -W` の後に `php artisan gp247:update` を実行してください。Livewire も更新するには、**末尾の `-W` が必須です**
- `composer show livewire/livewire` で確認し、**4.4.14** 以上であることを確かめてください

<sub>含まれるパッケージ: core 3.28.2 · front 3.18.3 · shop 3.21.1 · mcp 2.2.1 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.19.2)</sub>

### S-Cart 3.19.1 — 2027-01-01
価格を非表示にしているストアと、お客様・管理者のアカウントに関する修正リリースです。**今すぐの更新をおすすめします。**

**🔧 改善:** 価格を非表示にすると、商品ページ、絞り込み、カート、API のいずれにも価格が含まれません。パスワードの変更では、常に最後に設定したパスワードが残ります。
新しいパスワードの設定が必要な管理者は、設定後に API と MCP を再び利用できます

**📋 更新時の対応**
- `composer update` の後に `php artisan gp247:update` を実行してください
- *（該当するプラグイン・テーマを利用している場合）* GP247EC 1.0.14、GP247MKP 1.1.16、MultiVendor 1.2.4、MultiVendorPro 1.0.8、ProductFlashSale 2.0.5 に更新してください
- *（価格を非表示にし、API を使うアプリがある場合）* 価格での絞り込みと並べ替えは `422` を返します。API v1 とカートの価格は `null` になります
  （[ドキュメント](../api/api-conventions_ja.md)）
- *（価格を非表示にし、自作テンプレートを使っている場合）* 価格の絞り込み欄は機能しなくなるため、非表示にしてください

<sub>含まれるパッケージ: core 3.28.1 · front 3.18.3 · shop 3.21.1 · mcp 2.2.1 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.19.1)</sub>

### S-Cart 3.19.0 — 2026-12-29
**管理画面に入れる人を変更する前にパスワードを再確認。更新内容の事前確認も可能になりました。**

**✨ 新機能**
- **重要な変更の前にパスワードを再確認** — 管理者アカウント、Administrator ロール、メール送信設定の保存時に確認します。一度の確認は 5 分間有効です
  （[ガイド](../security/security-accounts-and-access_ja.md)）
- **更新内容の事前確認** — `php artisan gp247:update --check` は、実行される内容と古いデータを削除する手順を一覧表示します。何も変更しません
  （[ガイド](../cli/cli-install-update_ja.md)）
- **古い管理画面のお知らせを自動整理** — 既読は 90 日、未読は 365 日保存。データ保存期間の画面で変更または無効にできます
- **レビューフォームに captcha** — captcha 設定で「レビュー」を選択します *（ProductRating を利用しているサイト）*
- **開発者向け：** カスタム項目を使うフォームを持つテーブルを `gp247-config.admin.custom_field_types` で宣言できます

**🔧 改善:** ウェブサイト情報を 2 人で同時に編集しても、互いの項目を上書きしません。カートアイコンの数は表示中の商品と一致します。お客様がログアウトしても、
同じブラウザーの管理者はログインしたままです

**📋 更新時の対応**
- `composer update` の後に `php artisan gp247:update` を実行してください
- *（該当するプラグイン・テーマを利用している場合）* ProductRating 1.2.4、MultiVendor 1.2.3、GP247EC 1.0.13、GP247MKP 1.1.15 に更新してください
- *（管理画面のビューをサイトにコピーしている場合）* パスワード確認を表示するには `php artisan gp247:update --publish=core-view` を実行してください。ビューへの独自の変更は上書きされます
- *（自作テンプレートの場合）* 商品の削除やログアウトの従来のリンクは、サイト内からは引き続き使えます。フォームを送信するボタンへの変更をおすすめします
- 会員登録ではメールアドレスの入力が必須になりました。お客様 1 人が保存できる住所は 50 件までです

<sub>含まれるパッケージ: core 3.28.0 · front 3.18.2 · shop 3.21.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.19.0)</sub>

### S-Cart 3.18.0 — 2026-12-28
**新規注文のお知らせが適切な担当者に届き、その注文を直接開けます。顧客フォームも充実しました。**

**✨ 新機能**
- **お知らせから注文を直接表示** — クリックすると該当の注文または支払いリクエストが開きます。注文を閲覧できる全員に届きます *（マルチストアサイト：そのストアの
  担当者とサイト全体の管理者のみ）*
- **充実した顧客フォーム** — 性別、顧客グループ、フリガナに対応。空にした項目は空のまま保存され、新しいパスワードは入力ミス防止のため 2 回入力します
- **設定画面で入力エラーを項目ごとに表示** — 誤りや長すぎるウェブサイト情報をその場でお知らせします。SMTP サーバーが未入力の場合は警告を表示し、メールは既定の設定で送信されます
- **13 か国を追加** — 住所の国リストを拡充しました
- **開発者向け：** プラグイン独自のお知らせの種類（受信者、開くページ、アイコン）を `gp247-config.admin.notice_types` で宣言できます

**🔧 改善:** 顧客グループを有効にしても会員登録ページが開きます。商品代金を超える割引や、注文で使用中のステータスの削除は理由を示してお断りします。
プラグインストアが応答しないときもライセンスは保持されます

**📋 更新時の対応**
- `composer update` の後に `php artisan gp247:update` を実行。テーブルが使用中と表示された場合は、数分待ってから再度実行してください
- *（該当するプラグイン・テーマを利用している場合）* GP247EC 1.0.12、GP247MKP 1.1.14、MultiStorePro 1.0.8 に更新してください
- *（会員登録ページを持つ自作テンプレートの場合）* 顧客グループを有効にしているときは、グループの選択欄を 1〜10 の数値入力欄に変更してください
- カスタム項目は種類（数値、日付、メールなど）に応じて確認されます。種類に合わない古い値は、保存時に修正が必要です

<sub>含まれるパッケージ: core 3.27.0 · front 3.18.1 · shop 3.20.0 · mcp 2.2.0 · [GitHub Release](https://github.com/gp247-official/s-cart/releases/tag/3.18.0)</sub>

### 以前のリリース
| リリース | 日付 | 概要 |
| --- | --- | --- |
| [S-Cart 3.17.0](https://github.com/gp247-official/s-cart/releases/tag/3.17.0) | 2026-12-28 | 未払いの注文を後から支払い可能に。セキュリティ修正が続く新しいエディター |
| [S-Cart 3.16.0](https://github.com/gp247-official/s-cart/releases/tag/3.16.0) | 2026-12-28 | パスワード変更で他のすべてのデバイスをログアウト。注文時の captcha で迷惑注文を防止 |
| [S-Cart 3.15.4](https://github.com/gp247-official/s-cart/releases/tag/3.15.4) | 2026-12-27 | 入金額・送料・カートが常に注文と一致 |
| [S-Cart 3.15.3](https://github.com/gp247-official/s-cart/releases/tag/3.15.3) | 2026-12-27 | 注文の金額・税・在庫の計算がより正確に |
| [S-Cart 3.15.2](https://github.com/gp247-official/s-cart/releases/tag/3.15.2) | 2026-12-27 | ストア間の権限を強化；注文時に配送と支払いを再確認 |
| [S-Cart 3.15.1](https://github.com/gp247-official/s-cart/releases/tag/3.15.1) | 2026-12-23 | 管理画面の robots.txt が反映；メンテナンスページを検索エンジンに正しく通知 |
| [S-Cart 3.15.0](https://github.com/gp247-official/s-cart/releases/tag/3.15.0) | 2026-12-22 | パスワードをなくしてもバックアップキーをリセット可能；管理者権限をより厳格に |
| [S-Cart 3.14.0](https://github.com/gp247-official/s-cart/releases/tag/3.14.0) | 2026-12-02 | インデックスで商品を検索。大規模ストアの商品一覧が大幅に高速化 |
| [S-Cart 3.13.0](https://github.com/gp247-official/s-cart/releases/tag/3.13.0) | 2026-11-29 | バックアップの状況が追いやすく。サイトのエラーを Slack・Google Chat に直接通知 |
| [S-Cart 3.12.0](https://github.com/gp247-official/s-cart/releases/tag/3.12.0) | 2026-11-26 | お客様が自分のデータをダウンロード・削除可能に。住所は一覧から選択 |
| [S-Cart 3.11.0](https://github.com/gp247-official/s-cart/releases/tag/3.11.0) | 2026-11-23 | 商品・ページの複製に元の SEO を引き継がない。新規インストールに S-Cart の名前とロゴ |
| [S-Cart 3.10.0](https://github.com/gp247-official/s-cart/releases/tag/3.10.0) | 2026-11-20 | GA4・Meta ピクセルは ID を貼るだけ、Cookie バナー付き。商品はボタン 1 つで複製 |
| [S-Cart 3.9.0](https://github.com/gp247-official/s-cart/releases/tag/3.9.0) | 2026-11-18 | SEO を標準装備：コンテンツごとの SEO タブ、自動 301、SEO チェック画面 |
| [S-Cart 3.8.0](https://github.com/gp247-official/s-cart/releases/tag/3.8.0) | 2026-11-15 | 顧客が商品を好きな順に並べ替え。拡張機能ライブラリをすべて表示 |
| [S-Cart 3.7.0](https://github.com/gp247-official/s-cart/releases/tag/3.7.0) | 2026-11-13 | 名前や内容が入力したとおりに表示されます。`&amp;` はもう出ません |
| [S-Cart 3.6.1](https://github.com/gp247-official/s-cart/releases/tag/3.6.1) | 2026-11-11 | 本番サイトと共有ホスティング向けにバックアップと復元を強化 |
| [S-Cart 3.6.0](https://github.com/gp247-official/s-cart/releases/tag/3.6.0) | 2026-11-09 | バックアップと復元を S-Cart に標準搭載、共有ホスティングでも動作 |
| [S-Cart 3.5.2](https://github.com/gp247-official/s-cart/releases/tag/3.5.2) | 2026-11-07 | Docker で運用するサイトや、プロキシ / CDN の背後のサイト向けの改善 |
| [S-Cart 3.5.1](https://github.com/gp247-official/s-cart/releases/tag/3.5.1) | 2026-11-05 | 安全でない設定を管理画面が通知、Web インストーラーを簡素化 |
| [S-Cart 3.5.0](https://github.com/gp247-official/s-cart/releases/tag/3.5.0) | 2026-11-03 | MCP サーバーを組み込み、AI エージェントでショップに質問・管理 |
| [S-Cart 3.4.0](https://github.com/gp247-official/s-cart/releases/tag/3.4.0) | 2026-11-02 | 独自アプリでの販売と、REST API による ERP 連携 |
| [S-Cart 3.3.1](https://github.com/gp247-official/s-cart/releases/tag/3.3.1) | 2026-10-29 | 受信箱付きのお問い合わせフォーム、管理画面からの REST API のオン／オフ |
| [S-Cart 3.2](https://github.com/gp247-official/s-cart/releases/tag/3.2) | 2026-10-23 | 日本語対応、送り状付きの標準配送、パッケージと一緒に更新されるストアフロントテーマ |
| [S-Cart 3.1](https://github.com/gp247-official/s-cart/releases/tag/3.1) | 2026-10-03 | カート外の支払い依頼、保存済みパスワード・決済キーの暗号化 |
| [S-Cart 3.0.1](https://github.com/gp247-official/s-cart/releases/tag/3.0.1) | 2026-09-04 | 旧 `sc:*` コマンドを削除、`gp247:*` コマンドを使用 — [コマンド一覧](../cli/cli-introduction_ja.md) |
| [S-Cart 3.0](https://github.com/gp247-official/s-cart/releases/tag/3.0) | 2026-08-30 | 3.x 系の最初のリリース: 注文ごとの支払台帳、割引は税の前に差し引き |

## セキュリティ

サイトを安全に保つには、更新だけでは足りません。設定、暗号化キー、バックアップ、アカウント、インシデント対応については [GP247 システムのセキュリティ](../security/security-introduction_ja.md) を参照してください。

GP247 は定期的にセキュリティを見直し、改善を各リリースに含めています。サイトを安全に保ついちばん簡単な方法は、
[推奨バージョン](#推奨バージョン)以上を使い、新しいリリースが出たら更新することです。

## サーバーソフトウェア（PHP・Web サーバー）
PHP と Web サーバーの不具合は GP247 のリリースではなく各提供元が修正します。こちらも最新の状態に保ってください。

| 問題 | 深刻度 | 修正済みの PHP |
| --- | --- | --- |
| **PHP2Shell** — リモートコード実行（CVE-2026-109618、CVE-2026-109619）· 2026-10-21 | 緊急 | 8.3.36 · 8.4.27 · 8.5.12 |

**対応方法**
- **PHP バージョンの確認:** `php -v`、または **管理画面 → サーバー情報**。
- **公式リリースの PHP**（php.net、公式 Docker イメージ、バージョンを選べる多くのコントロールパネル）: 使用中のブランチの
  修正済みバージョン以降に更新します。
- **Linux ディストリビューション（Ubuntu、Debian、RHEL など）やホスティング事業者が管理する PHP:** 古いバージョン番号のまま
  修正が適用されることが多く、**バージョン番号だけでは安全かどうか判断できません** — OS の最新アップデートを適用するか、
  CVE-2026-109618 と CVE-2026-109619 が修正済みか事業者に確認してください。
- **すぐに更新できない場合:** `php.ini` で `session.upload_progress.enabled = Off` を設定し（GP247 はこの機能を使いません）、
  PHP を再起動します。リスクは下がりますが、更新の代わりにはなりません。
- **Docker で運用している場合:** [DOCKER.md](https://github.com/gp247-official/s-cart/blob/master/DOCKER.md) の「Security updates」に
  従ってください。

## サードパーティライブラリ
GP247 が使うライブラリ（Livewire、Symfony など）の不具合は各ライブラリの提供元が修正します。必要に応じて GP247 は最低バージョンを引き上げます。
Livewire の GHSA-cj62-77f8-5j8p は S-Cart に直接影響します。ストアフロントと管理画面のどちらにも、Livewire でページ分割する一覧があります。今すぐ更新してください。
symfony/mime の件と以前の Livewire の件（GHSA-mhf7-xp6r-6qrc）で影響を受ける機能は GP247 のコードでは使っていませんが、サードパーティのプラグインが使う
場合があります。パッケージ一式の更新をおすすめします。

| 問題 | 深刻度 | 修正済みのバージョン |
| --- | --- | --- |
| **Livewire** — サーバー上でのリモートコード実行（GHSA-cj62-77f8-5j8p） | 緊急 | livewire/livewire 4.4.14（core 3.28.2 で必須） |
| **symfony/routing** — 生成した URL が別のホストを指す場合がある（CVE-2026-133746、CVE-2026-133754） | 未公表 | symfony/routing 7.4.24 · 8.1.12 |
| **symfony/http-kernel** — `asset()` の URL が信頼できない転送ヘッダーに従う場合がある（CVE-2026-133743） | 未公表 | symfony/http-kernel 7.4.24 · 8.1.12 |
| **symfony/mailer** — 中間者がいるとメールが暗号化されずに送られる場合がある（CVE-2026-133751、CVE-2026-133755） | 未公表 | symfony/mailer 7.4.24 · 8.1.12 |
| **TinyMCE**（エディター）— XSS（CVE-2026-47759、CVE-2026-47760） | 高 | core 3.26.0（HugeRTE 1.0.15 に置き換え） |
| **Livewire** — 権限チェックの回避（GHSA-mhf7-xp6r-6qrc） | 中 | livewire/livewire 4.4.8（core 3.10.2 で必須） |
| **symfony/mime** — メールヘッダーインジェクション（CVE-2026-45070） | 中 | symfony/mime 7.4.22 |

**対応方法**
- **更新:** `composer update` を実行し、`composer show livewire/livewire "symfony/*"` で確認します。
- **すべてのライブラリをまとめて確認:** `composer audit` で、公開済みの問題があるライブラリを一覧できます。
- **更新前に攻撃を受けた疑いがある場合:** 保存済みのキーとパスワード（データベース、メール、決済サービス）を変更してください。
  [更新とインシデント対応](../security/security-updates-and-incidents_ja.md)を参照。

## 脆弱性の報告
脆弱性を見つけた場合は、**support@gp247.net** へメールでお知らせください。修正版の公開前に問題が広まらないよう、GitHub の公開 Issue は
**使わないで**ください。

---

<sub>📅 **最終更新:** 2027-01-01 · ✍️ **作成者 (Author):** GP247</sub>
