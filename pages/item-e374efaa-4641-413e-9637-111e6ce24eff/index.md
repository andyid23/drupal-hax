Ringkasan
---------

Investigasi skill PRAW ([haxtheweb/praw](https://github.com/haxtheweb/praw)) menghasilkan dua output: 14 skill PRAW terinstall di profil Hermes, dan repo tugas siswa baru [andyid23/hax-growth-student-dashboard](https://github.com/andyid23/hax-growth-student-dashboard) (commit awal `9f86ff3`, GitHub Pages aktif HTTP 201).

### Skill PRAW yang terinstall

Sebelumnya tidak ada skill praw di 75 skill lokal. Dari repo praw (55+ skill workflow, format SKILL.md standar agent) dipilih dan disalin ke `/opt/data/skills/web/`:

*   Dasar HAX: `hax-mental-model`, `hax-site-structure`, `hax-content-authoring`, `hax-design-system`, `hax-theme-builder`
*   Audit: `hax-a11y-audit`, `hax-udl-audit`, `hax-multimedia-principles-audit`, `hax-content-chunking-audit`, `hax-instructional-events-audit`
*   Pedagogi: `grad-blooms`, `hax-feedback-design`, `hax-ubd-grasps`, `hax-ubd-stage2`

Instal penuh tersedia via `npx skills add haxtheweb/praw --all`; interface skills CLI (`hax-site-building` dkk.) adalah milik repo `create`, bukan praw.

### Temuan riset

*   **hax.cloud adalah situs HAXcms penuh** — halamannya memuat `haxcms-site-builder`, `HAXCMSLitElementTheme`, wc-autoload. Visual yang ditiru siswa adalah _theme_ HAXcms, bukan kode chart terpisah.
*   Tidak ada implementasi chart di repo praw — `ecosystem/web/` hanya berisi data JSON/MMD (anatomies). Jadi "meniru visual" berarti meniru kesetiaan tampilan (token DDD, tipografi, dark mode), bukan menyalin rendering.
*   Data `ecosystem/build/data/growth/` berisi 6 JSON statis (272 KB) hasil generator `build_growth.py`: series (komit/kontributor per bulan), payload, elements, themes, repos, contributors. Snapshot dipakai: `meta.generated` 2026-11-30, commit sumber `da2f21ea`.
*   Paket `@haxtheweb/ddd` tidak tersedia di npm/CDN (404) — starter memakai subset token manual, dan ekstraksi token asli dari DevTools hax.cloud dijadikan bagian tugas siswa.

### Struktur repo tugas siswa

Starter **tanpa build-step** (vanilla custom element, data statis) agar tugas stabil saat penilaian:

*   `data/` — 6 JSON growth + README asal-usul snapshot
*   `src/components/` — `GrowthChart` (contoh jadi, SVG + tabel tersembunyi aksesibel) + 4 stub siswa: `element-explorer`, `theme-gallery`, `repo-map`, `contributor-wall`
*   `src/styles/` — `ddd-tokens.css` (subset starter + mode gelap) dan `global.css`
*   `docs/brief-tugas.md` — brief GRASPS + rubrik Bloom (Remember 5% … Create 20%), pengumpulan via fork → PR `tugas/<nama>`
*   `.github/workflows/pages.yml` — deploy statis ke GitHub Pages
*   `LICENSE` Apache-2.0 + `NOTICE` atribusi HAXTheWeb/praw

### Langkah lanjut

*   Bagikan brief ke kelas; siswa fork → PR
*   Penilaian memakai skill audit: `hax-a11y-audit`, `hax-udl-audit`, `hax-multimedia-principles-audit` + umpan balik `hax-feedback-design`
*   Galeri hasil karya siswa bisa dipublikasikan sebagai halaman baru di situs ini