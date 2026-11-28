# Timer CAT SKD

Lembar jawaban + timer per soal untuk buku **Kerjakan & Lulus CPNS 2026**. Soal dikerjakan di buku; jawaban diisi di aplikasi ini.

## Fitur
- **Tryout SKD 1 & 2** (110 soal, 100 menit) dan **Tryout SKB** Bioproses / Sistem Informasi (30 soal, 30 menit). Kunci dari buku sudah tertanam, jadi nilai langsung dihitung: TWK/TIU benar 5, TKP 1–5 per opsi.
- **Isu aktual 2026 (TWK):** 20 soal dari buku (per 28 Nov 2026), dinilai otomatis.
- **Latihan bebas** tanpa kunci: atur jumlah soal, waktu total, dan target per soal (ada preset TWK, TIU, TKP, bab, simulasi).
- **Timer per soal** dengan target per subtes (TWK 40 dtk, TIU 77 dtk, TKP 33 dtk) dan peringatan aturan 60 detik.
- Hitung mundur total, tempo sisa (detik per soal kosong), tandai ragu, lompat ke soal kosong, jeda.
- Lembar jawaban bernomor seperti CAT BKN.
- **Hasil:** nilai per subtes vs ambang batas (65 / 80 / 166), total vs target 430, waktu per bagian, daftar soal lama/salah/ragu beserta kunci dan trik dari buku.
- Riwayat skor dan sesi yang belum selesai tersimpan di perangkat (localStorage). Bisa dilanjutkan setelah aplikasi ditutup.
- **Bunyi + getar:** 1× lewat target soal, 2× lewat 60 detik, 2× sisa 10 & 5 menit, 3× sisa 1 menit dan waktu habis. Tombol Bunyi on/off.
- Keyboard: A–E atau 1–5 menjawab, ← → pindah soal, R ragu, Spasi jeda, M bunyi on/off.
- PWA: bisa dipasang di HP/laptop dan jalan offline. Tetap bisa dibuka biasa di browser.

## Pasang di GitHub Pages
1. Buat repositori baru, unggah semua isi folder ini (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`).
2. **Settings → Pages → Build and deployment**: Source *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Tunggu ±1 menit, buka `https://<username>.github.io/<nama-repo>/`.
4. Pasang: Chrome/Edge (Android, desktop) → menu → *Install app*. iPhone (Safari) → Bagikan → *Add to Home Screen*.

Service worker hanya aktif di HTTPS atau `localhost`. Membuka `index.html` langsung dari folder (file://) tetap berjalan, tetapi tanpa mode offline/pasang.

## Coba di komputer
```bash
python3 -m http.server 8000   # lalu buka http://localhost:8000
```

## Memperbarui
Setelah mengubah file, naikkan `VERSION` di `sw.js` (misalnya `timer-skd-v2`) supaya HP yang sudah memasang mendapat versi baru.

Kunci jawaban diambil dari toolkit buku (edisi 27 November 2026). Jika soal tryout di buku berubah, ekspor ulang kuncinya dan ganti isi `<script id="keys">` di `index.html`.
