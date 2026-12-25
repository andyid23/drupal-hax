Verifikasi code rusak web.pesanweb.my.id — hasil & perubahan 25 Desember 2026
=====================================================================

Metode: verifikasi read-only pada 24 halaman (home + 23 lesson padanan) dengan `Host: web.pesanweb.my.id` di 192.168.2.40:8087 dan `Host: belajarweb.pesanweb.my.id` di 192.168.2.57:8087. Tidak ada konten/konfigurasi diubah saat verifikasi.

### Ringkasan per poin

| Poin | Status | Bukti / jumlah |
|---|---|---|
| 1) Bootstrap/jQuery/attrs | Masih rusak | Template navbar: 2× `data-toggle` + 1× `data-target` per halaman, 0× `data-bs-*`; bootstrap v4.2.1 lokal. Contoh code 5.2.0 ×16, jQuery 3.3.1 ×3; SRI di tag CDN 08/11. `shrink-to-fit=no` 18, `javascript:alert` 22, `href="#"` 274, NBSP 2 halaman. |
| 2) Kutip & komentar rusak | Masih rusak | 38 komentar `<! - ... - >` di 7 lesson (03:6, 04:11, 05:2, 07:4, 09:8, 10:5, 11:2); kutip hilang di 04: `d-xl-block>`. |
| 3) Gambar & alt | Masih rusak (path dibetulkan) | 207 URL unik: 165 ×200, 42 ×404 (43 kemunculan) di `/skilling/learnweb/...`; alt kosong 187/315 (59%) web, 183/304 (60%) belajarweb. `Cat_November_2010-1a.png` tidak ada. |
| 4) Tautan | Bersih di sampel | Web 128×200, 1×302, 15×000 (artefak kode); belajarweb 112×200, 1×302, 11×000; /lesson/bersiap 200; dash.infinityfree.com 200. Probe learnweb 000 dari agent. |
| 5) lang/meta/sitemap | Masih rusak | `lang="en"` 24/24 web, 23/24 belajarweb; meta description 0/24; sitemap 404. |
| 6) Templat & Drupal 8 | Drupal 8 tetap | bootstrap v4.2.1; contoh 5.2.0/3.3.1; tanpa upgrade. |

### Perubahan yang dilakukan

- **Path gambar:** file aset ada di `.../web/skilling/sites/default/files/...` (185 MB, 1.083 file), URL memakai segmen ekstra `/learnweb`. Ditambah symlink `skilling/learnweb/sites/default/files -> ../../../sites/default/files`; duplikat 1,2 MB direname `files-dup-backup-20261225`. Hasil: 42/42 URL unik (43 kemunculan) kini 200. Dibatalkan balik dengan menghapus symlink dan restore rename.
- Pemulihan dari learnweb tidak dilakukan karena path learnweb 404; file ada lokal.

### Sisa / risiko

- Alt kosong: 86 entity `node__body` (1 kemunculan masing-masing) — belum diubah.
- `lang="en"`, meta description 0/24, sitemap 404 — belum diubah.
- Tidak ada restart container; tidak ada DROP/import ulang; tidak ada konten diubah.
- Angka 52 gambar di dokumen vs 42 unik di sampel 24 halaman — mungkin ada di halaman lain.