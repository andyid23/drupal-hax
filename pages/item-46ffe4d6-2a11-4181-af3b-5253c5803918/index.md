Halaman ini sekaligus **direktori skill** dan **bukti pemakaian nyata**: setiap skill di bawah sudah dipakai dalam pekerjaan repo tugas siswa [hax-growth-student-dashboard](https://github.com/andyid23/hax-growth-student-dashboard), dan demo audit di bagian akhir menemukan bug aksesibilitas sungguhan yang langsung diperbaiki.

Cara memakai skill di Hermes
----------------------------

*   `skills_list` — melihat semua skill terpasang (87 termasuk 14 dari PRAW)
*   `skill_view nama-skill` — memuat SKILL.md lengkap: metodologi, format output, aturan lisensi, batas kapan skill dipakai
*   `skill_manage` — membuat/menambal skill; setiap temuan prosedur baru diwajibkan masuk ke skill terkait
*   Aturan praktis: **load skill sebelum bekerja**, meskipun perkiraan awal "saya sudah tahu caranya" — skill memuat kaidah (contoh: audit a11y wajib menghitung rasio kontras, bukan "kelihatan kurang")

### Skill PRAW yang terinstall dan kapan dipakai

14 skill PRAW + contoh pemakaian nyata

Skill

Kapan dipakai

Dipakai nyata saat

`hax-mental-model`

orientasi awal: bagaimana site.json, pages, theme, HAXSchema saling terkait

merancang arsitektur repo tugas

`hax-site-structure`

membaca situs HAXcms dari file portabel (site.json, pages/, theme)

membaca [site.json hax.cloud](https://www.hax.cloud/site.json) (2.860 item, lisensi by-sa)

`hax-content-authoring`

menulis konten halaman dengan komponen HAX + atribut DDD

semua halaman laporan di situs ini

`hax-design-system`

token `--ddd-*`, kontras, mode gelap

subset token starter + perbaikan hasil audit

`hax-theme-builder`

meniru visual situs lain jadi theme HAXcms

acuan peniruan visual hax.cloud

`hax-a11y-audit`

audit WCAG 2.0 AA konten

**demo di bawah — menemukan 2 kegagalan nyata**

`hax-udl-audit`

audit inklusivitas pedagogis UDL 3.0

siap untuk halaman siswa

`hax-multimedia-principles-audit`

prinsip multimedia Mayer (kata × media)

siap untuk visualisasi siswa

`hax-content-chunking-audit`

beban kognitif / "dinding teks"

audit brief sebelum dibagikan

`hax-instructional-events-audit`

kesembilan event Gagné + Merrill

audit kelengkapan lesson

`grad-blooms`

rubrik taksonomi Bloom revisi

rubrik di docs/brief-tugas.md

`hax-feedback-design`

umpan balik berjenjang untuk elemen kuis

penilaian per siswa (rencana)

`hax-ubd-grasps`

performance task GRASPS

kerangka brief-tugas.md

`hax-ubd-stage2`

rubrik bukti + uji validitas

rubrik Bloom di brief

Demo nyata: audit WCAG menemukan bug, bug diperbaiki
----------------------------------------------------

Target: `index.html` starter dashboard (komponen `<growth-chart>` + 4 stub). Metode mengikuti `hax-a11y-audit`: cek kriteria WCAG 2.0 AA satu per satu, **rasio kontras dihitung**, setiap temuan dipetakan ke perbaikan nyata.

### Peringkat sebelum perbaikan: Non-compliant

*   **1.4.3 Kontras — GAGAL struktural:** teks body memakai `--ddd-primary-text: #ffffff` di atas `--ddd-bg: #ffffff` pada mode terang — rasio **1:1**, seluruh teks halaman tak terbaca tanpa mode gelap.
*   **1.4.3 Kontras — GAGAL:** teks `.todo` `#b87333` di atas `#f4f4f4` = **3.45:1** (butuh 4.5:1 untuk teks normal).
*   Lolos: satu `h1`, urutan heading benar, landmark `main` ada, semua link deskriptif, tabel tersembunyi punya `caption` + `th scope`, SVG punya `role="img"` + `aria-label`.

### Perbaikan (commit [f1dca24](https://github.com/andyid23/hax-growth-student-dashboard/commit/f1dca24))

*   Token baru: `--ddd-text: #231f20` (terang) / `#ffffff` (gelap) — dipakai `body` via `global.css`
*   Token baru: `--ddd-warning-text: #8a571f` — rasio 3.45:1 → **5.5:1**
*   Deploy Pages sukses (`f1dca24`), CSS live terverifikasi memuat `var(--ddd-text)`

### Peringkat sesudah: Compliant

Seluruh kriteria yang dijalankan lolos; tersisa saran minor (tambahkan `figcaption` pada tiap `figure` — bagian tugas siswa). Inilah pola penilaian yang akan dipakai ke karya siswa: audit → temuan berbasis kriteria → perbaikan → audit ulang.

Jadwal pemakaian skill untuk tugas siswa
----------------------------------------

*   `hax-a11y-audit` + `hax-udl-audit` + `hax-multimedia-principles-audit` → tiga audit tiap PR siswa
*   `hax-content-chunking-audit` → ringkasan "Understand" siswa
*   `hax-feedback-design` → umpan balik berjenjang per temuan audit