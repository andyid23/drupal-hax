Ringkasan
---------

Dibangun **web siap remidi** untuk kelas: kuis pilihan ganda statis (HTML/CSS/JS murni, tanpa framework, tanpa build step) dengan koreksi otomatis, pembahasan, skor, rekap soal salah, mode "ulangi soal yang salah", dan riwayat hasil per siswa di `localStorage`.

*   Repo: `github.com/andyid23/web-remidi-kelas` (branch `main`, dibuat lewat GitHub API pakai PAT dari credential store — tanpa login baru)
*   Preview live: `https://andyid23.github.io/web-remidi-kelas/` (GitHub Pages diaktifkan via API sebagai preview; target produksi tetap Netlify)
*   Isi: 2 paket template — Matematika X (10 soal PG eksponen & logaritma) dan Informatika X (5 soal dasar pemrograman)

Pertanyaan model: Hermes / HuggingFace / API?
---------------------------------------------

Netlify = hosting statis + serverless function **tanpa GPU**, jadi file model berukuran GB-an tidak bisa jalan di sana. Pilihan yang sah:

*   **Fase 1 (yang jadi sekarang): tanpa AI** — koreksi tetap deterministik oleh kode, gratis, cepat.
*   **Fase 2 (opsional): tutor AI via API** — Netlify Function sebagai proxy, misal ke OpenRouter/Groq, dengan `API_KEY` disimpan di Netlify environment variables, tidak pernah dikirim ke browser siswa. Folder `netlify/functions/` sudah disiapkan.
*   **Download model dari HuggingFace** hanya relevan kalau self-host (Ollama dsb. di server sendiri) — bukan untuk web kelas di Netlify.

Struktur folder
---------------

web-remidi-kelas/
├── index.html          # landing: daftar paket soal + riwayat
├── remidi.html         # halaman kuis (?paket=<id>)
├── css/style.css
├── js/app.js           # logika kuis, koreksi, localStorage
├── data/soal.json      # BANK SOAL — guru hanya edit file ini
├── netlify/functions/  # kosong, siap fase 2 (tutor AI)
├── netlify.toml
└── README.md           # panduan guru + langkah deploy

Hasil uji nyata (browser, GitHub Pages)
---------------------------------------

*   Halaman utama: 2 paket tampil.
*   Alur kuis paket Matematika X: jawab 10 soal → hasil `4/10 (40%)` dihitung benar (klik opsi A terus, 4 soal berjawaban A).
*   Rekap soal salah: 6 butir dengan jawaban benar + pembahasan.
*   Mode "ulangi soal yang salah": masuk kembali dengan `Soal 1/6` — pemetaan indeks asli benar.
*   Riwayat `localStorage`: tercatat `{tanggal, nama, paket, skor 4/10}`.
*   Raw GitHub: kelima file utama `HTTP 200`.

Langkah sisanya (dikerjakan user)
---------------------------------

1.  Netlify → Add new site → Import an existing project → GitHub → pilih `web-remidi-kelas`.
2.  Build command dikosongkan; Publish directory `.` (root). Deploy — setiap push berikutnya auto-deploy.
3.  Bagikan link per paket ke siswa: `/remidi.html?paket=mat-x-1`.

Guru menambah soal cukup edit `data/soal.json` (paket baru otomatis muncul di landing) — format dokumentasi lengkap di README repo.