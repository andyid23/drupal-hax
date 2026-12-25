Perubahan: bahasa id &amp; sitemap — 25 Desember 2026
==================================================

### Yang diubah

* Modul core `language` diaktifkan (sebelumnya Disabled); bahasa `id` (Bahasa Indonesia) ditambahkan; `default_langcode` en → id. Backup: `/tmp/system.site.bak-202612251156.yml` (container `d8_fpm`).
* `simple_sitemap` 8.x-1.9 dipasang (manual tarball di `modules/contrib/simplesitemap`; composer.json tidak diubah).
* `simplesitemap.settings`: `entity_types` = `node_type` + bundle publish (`index: true`); `core:cron` men-regenerate sitemap.
* Modul custom `sitemap_public` (`modules/custom/sitemap_public`): route `/sitemap_index.xml` (sitemapindex → `/sitemap.xml`), route `/sitemap.xml` diakses publik (`_access TRUE` + permission `TRUE` untuk role anonymous).

### Hasil

* `/` dan `/node/48`: `<html lang="id" dir="ltr">`.
* `/sitemap.xml` → 200, 145 URL (`/id`, `/id/node/30`, `/id/node/50`, …).
* `/sitemap_index.xml` → 200, index minimal ke `/sitemap.xml`.

### Sisa / risiko

* `simple_sitemap` 1.9 versi lama (2016); `/sitemap_index.xml` dibuat oleh modul lokal, bukan output modul.
* Permission `TRUE` ditambahkan ke role anonymous (bisa dibatalkan).
* Cron masih warning `.htaccess` di `files/config_.../sync` (issue terpisah).