# Tahap 2 — Data Integration Blueprint

## Sasaran MVP
Mulai dari data end-of-day (EOD) Indonesia. Data intraday/real-time dapat ditambahkan setelah kebutuhan, biaya, dan lisensinya jelas. UI tidak boleh menganggap data delayed atau EOD sebagai harga real-time.

## Sumber yang perlu dievaluasi
1. Bursa Efek Indonesia (BEI) dan redistributor yang tercantum resmi.
2. Keterbukaan informasi dan laporan emiten dari sumber resmi BEI/emiten.
3. Bank Indonesia untuk suku bunga, nilai tukar, dan indikator moneter.
4. OJK dan Kementerian Keuangan untuk regulasi, produk, dan informasi SBN.
5. Penyedia berita dengan izin penggunaan/redistribusi yang sesuai.

BEI menyebut ketersediaan data real-time, delayed, end-of-day, dan historis melalui produk berlisensi. Halaman BEI mengumumkan penyesuaian katalog, biaya, dan ketentuan yang berlaku efektif 1 Januari 2027. Evaluasi kontrak harus menggunakan ketentuan yang berlaku pada tanggal integrasi, bukan asumsi dari katalog lama.

## Arsitektur yang disarankan
- Frontend PWA hanya mengakses backend CerdasInvest.
- Backend memiliki adapter per provider (market, fundamentals, macro, news).
- Setiap adapter mengubah payload vendor ke model internal yang konsisten.
- Credential, secret, dan token vendor hanya disimpan di backend.
- Data yang ditampilkan selalu membawa source, as_of, fetched_at, currency/unit, dan freshness.
- Kegagalan sumber harus tampil sebagai "data tidak tersedia"; jangan fallback ke angka rekaan.

## Kontrak data minimum
Market quote:
- symbol
- exchange
- last_price
- currency
- change_value / change_percent
- market_status
- data_mode: realtime | delayed | end_of_day | historical
- as_of
- fetched_at
- source
- license_reference

Financial statement:
- issuer_id / symbol
- period_start / period_end
- report_type: income_statement | balance_sheet | cash_flow
- currency
- unit
- line_items
- published_at
- fetched_at
- source_document_url

News item:
- title
- summary
- publisher
- article_url
- published_at
- event_at (nullable)
- fetched_at
- related_symbols / topics
- usage_rights_reference

Macro observation:
- indicator
- value
- unit
- period
- published_at
- fetched_at
- source

## Gate sebelum provider dipilih
- [ ] Cakupan IDX dan instrumen yang diperlukan.
- [ ] EOD/delayed/real-time dan jam pembaruan.
- [ ] Hak display dan redistribusi untuk aplikasi publik.
- [ ] Biaya, batas request, histori, SLA, dan dukungan.
- [ ] Kebijakan atribusi, retensi, dan penggunaan turunan data.
- [ ] Dokumentasi API, sandbox, serta prosedur penanganan koreksi data.

## Belum diaktifkan
Tidak ada live market feed, automatic news feed, ataupun daily buy/sell signal pada branch ini. Integrasi baru dibuat setelah provider dan hak penggunaan diverifikasi.
