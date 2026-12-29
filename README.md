# CerdasInvest

**Pahami. Analisa. Putuskan.**

CerdasInvest adalah aplikasi belajar dan analisis investasi untuk pemula Indonesia. Fokus awalnya adalah membantu pengguna memahami instrumen, istilah pasar, laporan keuangan, rasio fundamental, dan risiko sebelum mengambil keputusan.

## Jalankan secara lokal

Aplikasi saat ini berupa PWA statis tanpa proses build dan tanpa dependency npm.

~~~bash
python -m http.server 8080
~~~

Buka http://localhost:8080 di browser. Untuk menguji instalasi PWA di Android, deploy ke hosting HTTPS (misalnya GitHub Pages), buka URL-nya melalui Chrome, lalu pilih Install app / Tambahkan ke layar utama.

## Fitur Tahap 1

- Beranda dengan status data yang transparan.
- Materi belajar berjenjang dan kamus istilah.
- Pengenalan deposito, SBN, reksa dana, saham, dan emas.
- Kalkulator PER, PBV, ROE, DER, pertumbuhan pendapatan, dan arus kas operasi.
- Simulasi valuasi sederhana berbasis asumsi PER.
- Watchlist dan progres belajar lokal di browser.
- Latihan profil risiko untuk tujuan edukasi.

## Tahap 2 — fondasi integrasi data

Blueprint dan checklist provider berada di:
- Roadmap: docs/ROADMAP.md
- Data integration blueprint: docs/DATA-INTEGRATION.md
- Contoh konfigurasi sumber data: config/data-sources.example.json

Aplikasi belum mengambil harga pasar, laporan keuangan, berita, atau indikator makro secara otomatis. Backend proxy dan provider berlisensi harus dipilih lebih dahulu. API key/vendor secret tidak boleh ditanam di frontend.

## Status dan batasan

- Data harga dan feed berita live belum terhubung.
- Kalkulator memakai input pengguna; contoh latihan diberi label fiktif.
- Watchlist dan progres belajar hanya tersimpan di browser perangkat.
- Tidak ada transaksi broker atau sinyal beli/jual otomatis.
- Aplikasi ini merupakan alat edukasi dan analisis, bukan penasihat investasi personal.

## Kontribusi dan rilis

Kerjakan perubahan di branch fitur. Ajukan pull request untuk review dan pengujian; jangan merge ke main tanpa persetujuan eksplisit.