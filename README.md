# Dasbor Intelijen Pasar UMKM

**Intelijen Pasar Berbasis Fusi Analitik Media Sosial dan Data Penjualan Agregat *Point of Sales* UMKM untuk Strategi Pemasaran Pemilik Merek**

*Proof of concept* (POC) berupa dasbor web yang menyandingkan percakapan media publik dengan penjualan kasir warung dan toko UMKM, agar pemilik merek bisa menyiapkan stok sebelum permintaan naik dan memilih wilayah yang paling layak untuk perluasan distribusi.

---

## Daftar Isi

- [Gambaran Umum](#gambaran-umum)
- [Fitur Dasbor](#fitur-dasbor)
- [Status Implementasi](#status-implementasi)
- [Memulai](#memulai)
- [Struktur Proyek](#struktur-proyek)
- [Privasi Data](#privasi-data)
- [Dokumentasi Lanjutan](#dokumentasi-lanjutan)

---

## Gambaran Umum

Sistem menggabungkan dua jenis sinyal:

1. **Sinyal media publik**: berita daring (RSS), YouTube, Google Trends, dan ekspor media sosial (CSV).
2. **Sinyal penjualan**: data transaksi agregat dari kasir (*Point of Sales*) outlet UMKM.

Keduanya disatukan pada unit analisis **minggu × kabupaten/kota × merek**. Dari unit itu sistem menjawab empat pertanyaan:

| Pertanyaan | Cara menjawab |
| :--- | :--- |
| Berapa minggu *buzz* media mendahului penjualan? | Analisis *lead–lag* (*cross-correlation* dan uji Granger) |
| Apakah sinyal media membuat prakiraan penjualan lebih akurat? | Perbandingan model *baseline* vs. model fusi (WAPE, sMAPE, MASE) |
| Wilayah mana yang minatnya tinggi tetapi penjualannya rendah? | Kuadran kesenjangan minat–penjualan per wilayah |
| Aspek produk apa yang dikeluhkan atau dipuji? | Sentimen per aspek: harga, rasa, ketersediaan, promo, kemasan |

Hasil *lead–lag* adalah **asosiasi prediktif, bukan klaim sebab-akibat**.

Skenario demo memuat 5 merek fiktif (`Merek A`–`Merek E`, kategori minuman kemasan dan kopi sachet), 8 wilayah di DIY, Jawa Tengah, dan Jawa Timur, 186 outlet, serta periode 12 minggu.

## Fitur Dasbor

Dasbor punya dua persona yang bisa dipilih dari bilah navigasi atas, plus filter provinsi.

### Persona Brand / Trade Manager

- **Ringkasan merek**: volume *buzz*, *share of voice*, *net sentiment*, penjualan agregat POS, dan jeda optimal.
- **Tren mingguan**: grafik indeks *buzz* media vs. indeks penjualan POS.
- **Lead–Lag Explorer**: korelasi silang per jeda minggu beserta *p-value* uji Granger.
- **Prakiraan penjualan**: aktual vs. *baseline* vs. model fusi, dengan metrik *backtest* WAPE, sMAPE, dan MASE.
- **Peringatan sinyal dini**: lonjakan berbasis *z-score*.
- **Kesenjangan minat–penjualan per wilayah**: wilayah dengan outlet di bawah ambang privasi otomatis digabung.
- **Topik dan sentimen per aspek produk.**
- **Ekspor laporan insight** dalam format Markdown (`.md`), bisa disalin atau diunduh.

### Persona Analis Internal (Data & Privasi)

- **Metrik validasi POC**, termasuk tingkat pemulihan jeda pada generator data sintetis.
- **Antrean normalisasi produk POS**: memetakan `nama_produk_raw` dari kasir ke master katalog. Persetujuan manual hanya disimpan di *state* peramban dan hilang saat halaman dimuat ulang.
- **Audit privasi**: daftar wilayah yang disupresi karena jumlah outletnya di bawah `k_min_outlet = 5`.

## Status Implementasi

| Komponen | Status |
| :--- | :--- |
| Dasbor web dua persona, filter provinsi, ekspor laporan `.md` | ✅ Berjalan |
| Model data bertipe TypeScript | ✅ Berjalan |
| Supresi wilayah `k_min_outlet` di antarmuka | ✅ Berjalan |
| Endpoint kesehatan `GET /api/health` | ✅ Berjalan |
| Data demo (5 merek, 8 wilayah, sampel normalisasi) | ✅ Statis / sintetis |
| *Ingest* media (RSS, YouTube Data v3, Google Trends, CSV) | 🟡 Rancangan |
| Adapter POS dan agregasi outlet | 🟡 Rancangan |
| Sentimen IndoBERT dan ekstraksi aspek | 🟡 Rancangan |
| Normalisasi produk (kamus → rapidfuzz → LLM) | 🟡 Rancangan |
| *Cross-correlation*, uji Granger, LightGBM, STL / *z-score* | 🟡 Rancangan |
| Generator data sintetis dengan *ground-truth* jeda | 🟡 Rancangan |

✅ = sudah ada di kode. 🟡 = metodologi sudah dirancang dan hasilnya ditampilkan di dasbor, tetapi angkanya masih statis, belum dihitung oleh kode.

## Memulai

### Prasyarat

- Node.js 18.18 atau lebih baru (disarankan versi LTS terbaru)
- npm

### Menjalankan secara lokal

```bash
npm install
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000). Untuk memastikan server hidup, buka [http://localhost:3000/api/health](http://localhost:3000/api/health), yang akan mengembalikan `{"status":"ok", ...}`.

### Skrip npm

| Perintah | Fungsi |
| :--- | :--- |
| `npm run dev` | Server pengembangan dengan Turbopack |
| `npm run lint` | Pemeriksaan kode dengan ESLint |
| `npm run build` | *Build* produksi |
| `npm run start` | Menjalankan hasil *build* produksi |

### Teknologi

Next.js 15 (App Router) · React 19 · TypeScript 5 (mode `strict`) · Tailwind CSS 4 · Chart.js 4 + `react-chartjs-2` · `lucide-react`

## Struktur Proyek

```
├── docs/                        # dokumentasi dan bahan rujukan
└── src/
    ├── app/
    │   ├── layout.tsx           # layout utama, font, metadata
    │   ├── page.tsx             # halaman tunggal, pemegang state global
    │   ├── globals.css
    │   └── api/health/route.ts  # GET /api/health
    ├── components/
    │   ├── TopNav.tsx           # header, pengalih persona, filter provinsi
    │   ├── DataCoverageBar.tsx  # cakupan data dan status privasi
    │   ├── QuickGuideBanner.tsx # panel "Lingkup POC"
    │   ├── ManagerView.tsx      # tampilan Brand / Trade Manager
    │   ├── AnalystView.tsx      # tampilan Analis Internal
    │   ├── CorrelationChart.tsx # grafik buzz vs. POS
    │   ├── LeadLagChart.tsx     # grafik korelasi silang
    │   ├── ForecastChart.tsx    # grafik aktual vs. baseline vs. fusi
    │   ├── InsightReportModal.tsx # pratinjau dan ekspor laporan .md
    │   └── ToastContainer.tsx   # notifikasi singkat
    └── data/
        └── aksaraPulseData.ts   # tipe, konstanta, dan seluruh data demo
```

Semua data demo ada di `src/data/aksaraPulseData.ts`. Untuk mengubah skenario (merek, wilayah, angka), cukup sunting berkas ini.

## Privasi Data

- Data penjualan hanya ditampilkan **secara agregat**, tidak pernah per outlet.
- Wilayah dengan **kurang dari 5 outlet** (`K_MIN_OUTLET`) tidak ditampilkan sendiri, melainkan digabung dengan wilayah lain.
- Sistem tidak memuat profil pelanggan individu maupun nama akun media sosial.

## Dokumentasi Lanjutan

| Dokumen | Isi |
| :--- | :--- |
| [`dokumentasi_sistem_intelijen_pasar.md`](docs/dokumentasi_sistem_intelijen_pasar.md) ([PDF](docs/dokumentasi_sistem_intelijen_pasar.pdf)) | Dokumentasi sistem lengkap: arsitektur, model data, metodologi analitik, privasi, skenario demo |
| [`spesifikasi_teknis_rencana_pengembangan_aksara_pulse.md`](docs/spesifikasi_teknis_rencana_pengembangan_aksara_pulse.md) | Rencana pengembangan: *pipeline* Elasticsearch dan POS, penyaringan komersial, strategi pemasaran, *roadmap* 12 minggu |
| [`aksara_pulse_retail_media_trend_intelligence_dashboard.html`](docs/aksara_pulse_retail_media_trend_intelligence_dashboard.html) | Purwarupa dasbor dalam satu berkas HTML |
| `docs/Berita Indonesia-*.json` | Ekspor dasbor Grafana untuk analitik berita daring |
