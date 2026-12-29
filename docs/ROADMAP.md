# Roadmap CerdasInvest

## Tahap 1 — Learning & Analysis Foundation
- [x] Mobile-first PWA shell dan navigasi utama.
- [x] Materi belajar dasar dan kamus istilah.
- [x] Pengenalan instrumen dan risiko relatif.
- [x] Kalkulator PER, PBV, ROE, DER, pertumbuhan pendapatan, dan arus kas operasi.
- [x] Simulasi valuasi sederhana berbasis asumsi PER.
- [x] Watchlist lokal menggunakan browser storage.
- [ ] Review UX di beberapa ukuran layar Android.
- [ ] Unit test untuk formula rasio dan validasi input.
- [ ] Aksesibilitas keyboard, label input, dan pembacaan layar.

## Tahap 2 — Data & Market Intelligence
- [ ] Finalisasi kebutuhan data: EOD terlebih dahulu, real-time bukan prioritas MVP.
- [ ] Pilih penyedia data yang memiliki hak redistribusi/publikasi sesuai penggunaan aplikasi.
- [ ] Backend proxy untuk menyimpan kredensial; API key tidak boleh ada di browser.
- [ ] Normalisasi simbol, mata uang, unit, periode laporan, timestamp, dan corporate action.
- [ ] Simpan sumber, waktu publikasi, waktu kejadian, waktu pengambilan, dan status delayed/EOD.
- [ ] Feed laporan emiten dan indikator makro.
- [ ] Berita dengan deduplikasi, atribusi, dan klasifikasi topik.
- [ ] Monitoring freshness, missing data, rate limit, dan kegagalan provider.

## Prinsip rilis
Tahap 1–2 dikembangkan di branch fitur dan diperiksa melalui pull request. Jangan merge ke `main` sebelum pengujian dan persetujuan pemilik repository.
