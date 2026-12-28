# Dokumentasi Sistem

## Intelijen Pasar Berbasis Fusi Analitik Media Sosial dan Data Penjualan Agregat *Point of Sales* UMKM untuk Strategi Pemasaran Pemilik Merek

*Market Intelligence through Fusion of Social Media Analytics and Aggregated SME Point-of-Sales Data for Brand Marketing Strategy*

**Inventor:**

1. Guntur Dharma Putra
2. Widyawan
3. Eddy Nurmanto

**Repositori kode sumber:** <https://github.com/gtrdp/market-intelligence>

| Atribut | Keterangan |
| :--- | :--- |
| Repositori | [github.com/gtrdp/market-intelligence](https://github.com/gtrdp/market-intelligence) |
| Basis kode | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4, Chart.js 4 |
| Bahasa antarmuka | Bahasa Indonesia |

---

## Daftar Isi

1. [Ringkasan Eksekutif](#1-ringkasan-eksekutif)
2. [Latar Belakang, Pertanyaan Kunci, dan Pengguna](#2-latar-belakang-pertanyaan-kunci-dan-pengguna)
3. [Lingkup POC dan Status Implementasi](#3-lingkup-poc-dan-status-implementasi)
4. [Arsitektur Konseptual Sistem](#4-arsitektur-konseptual-sistem)
5. [Arsitektur Aplikasi (Implementasi Saat Ini)](#5-arsitektur-aplikasi-implementasi-saat-ini)
6. [Model Data](#6-model-data)
7. [Fitur Dasbor per Persona](#7-fitur-dasbor-per-persona)
8. [Metodologi Analitik](#8-metodologi-analitik)
9. [Privasi dan Tata Kelola Data](#9-privasi-dan-tata-kelola-data)
10. [Skenario Demo dan Cara Membaca Insight](#10-skenario-demo-dan-cara-membaca-insight)
11. [Laporan Insight Otomatis (.md)](#11-laporan-insight-otomatis-md)
12. [API](#12-api)
13. [Instalasi dan Menjalankan Aplikasi](#13-instalasi-dan-menjalankan-aplikasi)
14. [Panduan Pengembangan](#14-panduan-pengembangan)
15. [Keterkaitan dengan Artefak Pendahulu](#15-keterkaitan-dengan-artefak-pendahulu)
16. [Keterbatasan yang Diketahui](#16-keterbatasan-yang-diketahui)
17. [Peta Jalan Menuju Produksi](#17-peta-jalan-menuju-produksi)
18. [Glosarium](#18-glosarium)

---

## 1. Ringkasan Eksekutif

Pemilik merek (*brand owner*) barang konsumsi umumnya punya dua sumber sinyal pasar yang terpisah:

1. **Sinyal minat publik**: percakapan di media sosial, berita daring, YouTube, dan tren pencarian. Sinyal ini cepat, tetapi bising dan belum tentu berujung pada pembelian.
2. **Sinyal transaksi riil**: penjualan di kasir (*Point of Sales*, POS) warung dan toko kelontong UMKM. Sinyal ini akurat, tetapi datang terlambat dan tersebar di banyak outlet kecil.

Sistem ini **memfusikan kedua sinyal** pada unit analisis yang sama, yaitu **minggu × kabupaten/kota × merek**, untuk menjawab pertanyaan praktis pemasaran:

- Apakah lonjakan percakapan media **mendahului** kenaikan penjualan, dan berapa minggu jedanya?
- Apakah menambahkan fitur media ke model prakiraan **menurunkan error** dibanding prakiraan berbasis penjualan saja?
- **Di wilayah mana** minat tinggi tetapi penjualan rendah (peluang distribusi)?
- **Aspek apa** (harga, rasa, ketersediaan, promo, kemasan) yang mendorong atau menghambat merek?

Semua itu disajikan tanpa membuka data individu. Data POS hanya ditampilkan dalam bentuk agregat dan dilindungi ambang privasi **`k_min_outlet = 5`**.

```mermaid
flowchart LR
    subgraph S1["Sinyal Minat Publik"]
        M1[Berita Online]
        M2[YouTube]
        M3[Google Trends]
        M4[Media Sosial]
    end
    subgraph S2["Sinyal Transaksi Riil"]
        P1[POS Warung/Toko UMKM<br/>teragregasi]
    end
    S1 --> F{{"Fusi<br/>minggu × kab/kota × merek"}}
    S2 --> F
    F --> I1[Jeda Lead–Lag]
    F --> I2[Prakiraan Penjualan]
    F --> I3[Sinyal Dini Wilayah]
    F --> I4[Kesenjangan Minat–Penjualan]
    F --> I5[Sentimen per Aspek]
    I1 & I2 & I3 & I4 & I5 --> D[["Strategi Pemasaran<br/>Pemilik Merek"]]
```

---

## 2. Latar Belakang, Pertanyaan Kunci, dan Pengguna

### 2.1 Permasalahan

| Masalah | Dampak bagi Pemilik Merek |
| :--- | :--- |
| Metrik media sosial (*likes*, *mention*) tidak terhubung ke penjualan offline | Sulit membuktikan efektivitas kampanye dan menentukan anggaran |
| Data penjualan dari kanal tradisional (warung) terlambat dan terfragmentasi | Keputusan distribusi dan stok bersifat reaktif |
| Nama produk di kasir UMKM tidak baku (contoh: `kopi mrek a susu sct`) | Penjualan tidak bisa dipetakan ke merek/SKU secara otomatis |
| Data transaksi outlet kecil sensitif | Penyajian per outlet berisiko membuka identitas pedagang |

### 2.2 Pertanyaan Kunci yang Dijawab Sistem

| # | Pertanyaan | Fitur yang Menjawab |
| :--- | :--- | :--- |
| Q1 | Seberapa besar dan bagaimana sentimen percakapan tentang merek saya? | Ringkasan Merek (Buzz, *Share of Voice*, *Net Sentiment*) |
| Q2 | Apakah buzz media mendahului penjualan, dan berapa jedanya? | Tren Mingguan + *Lead–Lag Explorer* |
| Q3 | Apakah sinyal media memperbaiki akurasi prakiraan penjualan? | Prakiraan Baseline vs. Model Fusi (WAPE, sMAPE, MASE) |
| Q4 | Di mana lonjakan minat sedang terjadi sekarang? | Peringatan Sinyal Dini (z-score) |
| Q5 | Wilayah mana yang punya minat tinggi tetapi penjualan rendah? | Analisis Kesenjangan Minat–Penjualan per Wilayah |
| Q6 | Aspek produk mana yang harus diperbaiki atau ditonjolkan? | Topik & Sentimen per Aspek |
| Q7 | Apakah datanya layak dipercaya dan aman secara privasi? | Tampilan Analis Internal (normalisasi produk, audit `k_min`) |

### 2.3 Persona Pengguna

| Persona | Kebutuhan | Tampilan |
| :--- | :--- | :--- |
| **Brand / Trade Manager** (pemilik merek, tim pemasaran, tim distribusi) | Insight siap pakai dan rekomendasi strategi | `ManagerView` |
| **Analis Internal (Data & Privasi)** | Menjaga kualitas pemetaan produk POS, memastikan kepatuhan privasi, memvalidasi pipeline | `AnalystView` |

---

## 3. Lingkup POC dan Status Implementasi

### 3.1 Dalam Lingkup

- Fusi sinyal media publik (berita, YouTube, Google Trends, CSV media sosial) dengan penjualan POS UMKM pada unit **minggu × kabupaten/kota × merek**.
- Pengukuran **jeda prediktif** (asosiasi, **bukan** klaim kausal).
- Evaluasi apakah fitur media menurunkan error prakiraan (WAPE) dibanding baseline.
- Perlindungan privasi berbasis ambang jumlah outlet.

### 3.2 Di Luar Lingkup (dinyatakan eksplisit di antarmuka "Lingkup POC")

- Profil pelanggan individu.
- *Username* atau identitas akun media sosial.
- Integrasi *payment gateway* produksi.

### 3.3 Status Implementasi

Dokumentasi ini membedakan apa yang **sudah ada di repositori** dan apa yang **masih berupa rancangan metodologi** (ditampilkan sebagai label/hasil di UI, tetapi belum dihitung oleh kode).

| Komponen | Status | Keterangan |
| :--- | :---: | :--- |
| Dasbor web dua persona | ✅ Diimplementasikan | `src/app/page.tsx`, `src/components/*` |
| Model data bertipe (TypeScript) | ✅ Diimplementasikan | `src/data/aksaraPulseData.ts` |
| Data demo 5 merek, 8 wilayah, 5 sampel normalisasi | ✅ Statis/sintetis | Nilai di-*hardcode* di modul data |
| Penyaringan wilayah per provinsi + supresi `k_min` di UI | ✅ Diimplementasikan | Logika filter di `ManagerView.tsx` |
| Ekspor laporan Markdown (salin/unduh) | ✅ Diimplementasikan | `buildMarkdownReport()` di `InsightReportModal.tsx` |
| Persetujuan manual antrean normalisasi | ✅ Diimplementasikan (state lokal) | Tidak tersimpan permanen |
| Endpoint kesehatan layanan | ✅ Diimplementasikan | `GET /api/health` |
| Ingest media (RSS, YouTube Data v3, Trends, CSV) | 🟡 Rancangan | Disebut sebagai sumber pada `DATA_COVERAGE` |
| Adapter POS dan agregasi outlet | 🟡 Rancangan | Mode data: *"Synthetic Ground-Truth + Adapter Ready"* |
| Sentimen IndoBERT dan ekstraksi aspek | 🟡 Rancangan | Hasil ditampilkan, model belum ada di repo |
| Normalisasi produk (kamus → rapidfuzz → LLM) | 🟡 Rancangan | Metode tercatat per sampel |
| Cross-correlation, uji Granger, LightGBM, STL/z-score | 🟡 Rancangan | Hasil numerik statis |
| Generator data sintetis dengan *ground-truth* jeda | 🟡 Rancangan | Metrik validasi (88% pemulihan jeda) statis |

---

## 4. Arsitektur Konseptual Sistem

### 4.1 Gambaran Pipeline End-to-End

Diagram berikut menggambarkan pipeline target yang tercermin dari label, metrik, dan metodologi di dasbor. Kotak bergaris putus-putus adalah bagian yang sudah ada di repositori ini.

```mermaid
flowchart TB
    subgraph SRC["1 · Sumber Data"]
        direction LR
        A1["Berita Online (RSS)"]
        A2["YouTube Data API v3"]
        A3["Google Trends"]
        A4["Social Media CSV"]
        B1["POS UMKM<br/>(transaksi per outlet)"]
    end

    subgraph ING["2 · Ingest & Pra-proses"]
        direction LR
        C1["Pembersihan teks<br/>& deduplikasi"]
        C2["Pemetaan lokasi<br/>→ kab/kota"]
        D1["Normalisasi Produk POS<br/>Kamus → rapidfuzz → LLM"]
        D2["Antrean review manual<br/>(keyakinan rendah)"]
    end

    subgraph NLP["3 · Analitik Teks"]
        direction LR
        E1["Sentimen (IndoBERT)"]
        E2["Ekstraksi Aspek<br/>Harga/Rasa/Ketersediaan/<br/>Promo/Kemasan"]
        E3["Atribusi Merek"]
    end

    subgraph AGG["4 · Agregasi & Privasi"]
        F1["Panel mingguan<br/>minggu × kab/kota × merek"]
        F2{"outlet ≥ k_min (5)?"}
        F3["Tampilkan di level<br/>kab/kota"]
        F4["Gabung ke level provinsi /<br/>sembunyikan"]
    end

    subgraph ANA["5 · Mesin Analitik Fusi"]
        direction LR
        G1["Lead–Lag<br/>(cross-correlation + Granger)"]
        G2["Prakiraan<br/>Baseline vs Fusi (LightGBM)"]
        G3["Deteksi Lonjakan<br/>(z-score / residual STL)"]
        G4["Kuadran Minat–Penjualan"]
    end

    subgraph OUT["6 · Penyajian (repositori ini)"]
        H1["Dasbor Brand / Trade Manager"]
        H2["Dasbor Analis Internal"]
        H3["Laporan Insight (.md)"]
    end

    A1 & A2 & A3 & A4 --> C1 --> C2 --> E1 & E2 & E3
    B1 --> D1
    D1 -- "keyakinan rendah" --> D2 --> D1
    E1 & E2 & E3 --> F1
    D1 --> F1
    F1 --> F2
    F2 -- ya --> F3
    F2 -- tidak --> F4
    F3 & F4 --> G1 & G2 & G3 & G4
    G1 & G2 & G3 & G4 --> H1
    D2 --> H2
    F2 --> H2
    H1 --> H3

    style OUT stroke-dasharray: 5 5
```

### 4.2 Unit Analisis Fusi

Seluruh sinyal disejajarkan pada satu "kubus" agregat:

```
                 merek (A–E)
                    ▲
                    │
                    │      ┌──────── satu sel ────────┐
                    │      │ buzz, sentimen, aspek,   │
                    │      │ unit terjual POS,        │
                    │      │ jumlah outlet aktif      │
                    │      └──────────────────────────┘
                    └───────────────────────► minggu (M1, M2, ...)
                   ╱
                  ╱
                 ▼
     kabupaten/kota (Sleman, Yogyakarta, Surakarta, Semarang, Malang, Surabaya, ...)
```

Agregasi mingguan dipilih karena (a) cukup halus untuk menangkap jeda 1–4 minggu, (b) meredam bising harian, dan (c) memungkinkan sebagian besar sel memenuhi ambang `k_min_outlet`.

### 4.3 Sumber Data (Konfigurasi Demo)

Didefinisikan di `DATA_COVERAGE` (`src/data/aksaraPulseData.ts`):

| Properti | Nilai |
| :--- | :--- |
| `totalOutlets` | 186 outlet UMKM teragregasi |
| `suppressedCells` | 2 wilayah digabung (di bawah `k_min`) |
| `periodLabel` | Minggu 1–12 (Data Sintetis + Adapter POS) |
| `mediaSources` | Berita Online (RSS) · YouTube Data v3 · Google Trends · Social CSV |
| `mode` | *Synthetic Ground-Truth + Adapter Ready* |

---

## 5. Arsitektur Aplikasi (Implementasi Saat Ini)

### 5.1 Tumpukan Teknologi

| Lapisan | Teknologi | Peran |
| :--- | :--- | :--- |
| Framework | Next.js 15 (App Router, Turbopack saat *dev*) | Routing, SSR/CSR, API route |
| UI | React 19 + TypeScript 5 (mode `strict`) | Komponen dan *state* |
| Styling | Tailwind CSS 4 (via `@tailwindcss/postcss`) | Tema gelap, *design token* warna |
| Grafik | Chart.js 4 + `react-chartjs-2` | Grafik garis dan batang |
| Ikon | `lucide-react` | Ikon antarmuka |
| Font | Poppins (`next/font/google`) | Tipografi |
| Kualitas kode | ESLint 9 (`next/core-web-vitals`, `next/typescript`) | *Linting* |

### 5.2 Struktur Direktori

```
market-intelligence/
├── README.md
├── package.json                 # skrip dev/build/start/lint & dependensi
├── next.config.ts               # reactStrictMode: true
├── tsconfig.json                # alias "@/*" → "./src/*"
├── eslint.config.mjs
├── postcss.config.mjs
├── docs/
│   ├── dokumentasi_sistem_intelijen_pasar.md   # dokumen ini (sumber)
│   └── dokumentasi_sistem_intelijen_pasar.pdf  # dokumen ini (versi PDF)
└── src/
    ├── app/
    │   ├── layout.tsx           # root layout, font, metadata, tema gelap
    │   ├── page.tsx             # halaman tunggal, pemegang state global
    │   ├── globals.css          # Tailwind + gaya dasar
    │   └── api/health/route.ts  # GET /api/health
    ├── components/
    │   ├── TopNav.tsx           # header, pengalih persona, filter provinsi
    │   ├── DataCoverageBar.tsx  # strip cakupan data & status privasi
    │   ├── QuickGuideBanner.tsx # panel "Lingkup POC"
    │   ├── ManagerView.tsx      # tampilan Brand/Trade Manager
    │   ├── AnalystView.tsx      # tampilan Analis Internal
    │   ├── CorrelationChart.tsx # grafik garis Buzz vs POS
    │   ├── LeadLagChart.tsx     # grafik batang cross-correlation
    │   ├── ForecastChart.tsx    # grafik Aktual vs Baseline vs Fusi
    │   ├── InsightReportModal.tsx # pratinjau & ekspor laporan .md
    │   └── ToastContainer.tsx   # notifikasi singkat
    └── data/
        └── aksaraPulseData.ts   # tipe, konstanta, dan seluruh data demo
```

### 5.3 Pohon Komponen dan Aliran *State*

Aplikasi berupa *single page*. Seluruh *state* global berada di `HomePage` (`src/app/page.tsx`) dan diteruskan ke bawah melalui *props*. Tidak ada *state manager* eksternal.

```mermaid
flowchart TB
    L["RootLayout<br/>(layout.tsx)"] --> P["HomePage (page.tsx)<br/>state: persona, selectedBrand,<br/>regionFilter, showGuide,<br/>reportBrand, toasts"]
    P --> T["TopNav"]
    P --> DC["DataCoverageBar"]
    P --> QG["QuickGuideBanner<br/>(jika showGuide)"]
    P --> MV["ManagerView<br/>(persona = manager)"]
    P --> AV["AnalystView<br/>(persona = analyst)"]
    P --> RM["InsightReportModal<br/>(jika reportBrand ≠ null)"]
    P --> TC["ToastContainer"]
    MV --> CC["CorrelationChart"]
    MV --> LL["LeadLagChart"]
    MV --> FC["ForecastChart"]
    D[("aksaraPulseData.ts<br/>BRANDS_DATA · REGION_OPPORTUNITIES ·<br/>PRODUCT_NORM_SAMPLES · DATA_COVERAGE ·<br/>K_MIN_OUTLET")] -.-> DC & MV & AV & RM
```

| *State* (`page.tsx`) | Tipe | Default | Diubah oleh |
| :--- | :--- | :--- | :--- |
| `persona` | `'manager' \| 'analyst'` | `'manager'` | Tab persona di `TopNav` |
| `selectedBrand` | `BrandKey` | `'merek_a'` | Tombol merek di `ManagerView` |
| `regionFilter` | `RegionKey` | `'all'` | *Dropdown* provinsi di `TopNav` (hanya persona manager) |
| `showGuide` | `boolean` | `false` | Tombol "Lingkup POC" / tombol tutup panduan |
| `reportBrand` | `BrandMeta \| null` | `null` | Tombol "Ekspor Laporan Insight (.md)" |
| `toasts` | `ToastItem[]` | `[]` | `addToast()`: hilang otomatis setelah 3,8 detik |

### 5.4 Interaksi Utama

```mermaid
sequenceDiagram
    actor U as Pengguna
    participant T as TopNav
    participant P as HomePage (state)
    participant M as ManagerView
    participant A as AnalystView

    U->>T: Pilih persona "Analis Internal"
    T->>P: onPersonaChange('analyst')
    P->>A: render AnalystView
    U->>A: Klik "Setujui" pada item Needs Review
    A->>A: status → Verified, confidence → 0.99
    A->>P: onVerifyToast(pesan)
    P-->>U: Toast hijau (sage)

    U->>T: Pilih persona "Brand / Trade Manager"
    T->>P: onPersonaChange('manager')
    U->>T: Pilih provinsi "Jawa Tengah"
    T->>P: onRegionChange('jateng')
    P->>M: regionFilter = 'jateng'
    M->>M: filter tabel wilayah & hitung sel tersupresi
    U->>M: Klik "Merek D"
    M->>P: onSelectBrand('merek_d')
    P->>M: render ulang KPI, grafik, aspek, sinyal
```

---

## 6. Model Data

Semua tipe dan data didefinisikan di `src/data/aksaraPulseData.ts`.

### 6.1 Diagram Entitas

```mermaid
classDiagram
    direction LR
    class BrandMeta {
        +BrandKey key
        +string name
        +string category
        +string subCategory
        +Summary summary
        +WeeklySeries weeklySeries
        +LeadLagProfile leadLagProfile
        +Forecast forecast
        +Aspect[] aspects
        +EarlySignal[] earlySignals
        +string[] insightBullets
        +string[] recommendations
    }
    class Summary {
        +number weeklyBuzz
        +string buzzDelta
        +number netSentiment
        +number shareOfVoice
        +number posSalesUnits
        +string salesDelta
        +number optimalLagWeeks
        +number leadLagCorr
        +number grangerPValue
    }
    class WeeklySeries {
        +string[] weeks
        +number[] buzzIndex
        +number[] posSalesIndex
    }
    class LeadLagProfile {
        +string[] lags
        +number[] correlations
        +string bestLagLabel
    }
    class Forecast {
        +string[] weeks
        +NumberOrNull[] actual
        +number[] baseline
        +number[] fusion
        +Metrics metrics
    }
    class Aspect {
        +AspectName aspect
        +number mentions
        +number positivePct
        +number neutralPct
        +number negativePct
        +string sampleInsight
    }
    class EarlySignal {
        +string id
        +string region
        +string zScore
        +string predictedLag
        +Severity severity
        +string note
    }
    class RegionOpportunity {
        +string id
        +string city
        +RegionKey province
        +number outletCount
        +boolean isSuppressed
        +number interestIndex
        +number salesPenetration
        +Quadrant quadrant
        +string topBrand
    }
    class ProductNormSample {
        +string id
        +string rawName
        +string normalized
        +string brand
        +number confidence
        +Method method
        +NormStatus status
    }
    BrandMeta *-- Summary
    BrandMeta *-- WeeklySeries
    BrandMeta *-- LeadLagProfile
    BrandMeta *-- Forecast
    BrandMeta *-- "5" Aspect
    BrandMeta *-- "0..*" EarlySignal
```

Keterangan alias tipe pada diagram: `NumberOrNull` = `number | null` (nilai aktual minggu prakiraan bernilai `null`), `Severity` = `'high' | 'medium'`, `NormStatus` = `'Verified' | 'Needs Review'`, `AspectName`, `Quadrant`, dan `Method` mengacu pada §6.2.

### 6.2 Tipe Kunci

| Tipe | Nilai |
| :--- | :--- |
| `BrandKey` | `'merek_a' \| 'merek_b' \| 'merek_c' \| 'merek_d' \| 'merek_e'` |
| `RegionKey` | `'diy' \| 'jateng' \| 'jatim' \| 'all'` |
| `PersonaMode` | `'manager' \| 'analyst'` |
| Aspek | `'Harga' \| 'Rasa' \| 'Ketersediaan' \| 'Kemasan' \| 'Promo'` |
| Kuadran | `'Peluang Distribusi' \| 'Pasar Matang' \| 'Niche / Tumbuh' \| 'Prioritas Rendah'` |
| Metode normalisasi | `'Kamus' \| 'Fuzzy (rapidfuzz)' \| 'LLM Fallback'` |

### 6.3 Kamus Data `BrandMeta.summary`

| Field | Tipe | Satuan/Rentang | Makna |
| :--- | :--- | :--- | :--- |
| `weeklyBuzz` | number | jumlah *mention*/minggu | Volume percakapan media tentang merek |
| `buzzDelta` | string | % | Perubahan buzz dibanding periode pembanding |
| `netSentiment` | number | −100 s.d. +100 | %positif − %negatif |
| `shareOfVoice` | number | % | Porsi buzz merek terhadap total buzz kategori (total kelima merek = 100%) |
| `posSalesUnits` | number | unit | Unit terjual teragregasi seluruh outlet |
| `salesDelta` | string | % | Perubahan penjualan |
| `optimalLagWeeks` | number | minggu | Jeda dengan korelasi tertinggi |
| `leadLagCorr` | number | −1 s.d. 1 | Koefisien korelasi pada jeda optimal |
| `grangerPValue` | number | 0 s.d. 1 | *p-value* uji kausalitas Granger (asosiasi prediktif) |

### 6.4 Kamus Data `RegionOpportunity`

| Field | Makna |
| :--- | :--- |
| `outletCount` | Jumlah outlet UMKM aktif penyumbang data |
| `isSuppressed` | `true` jika `outletCount < K_MIN_OUTLET`; sel tidak boleh ditampilkan di level kab/kota |
| `interestIndex` | Indeks minat publik 0–100 (dari sinyal media) |
| `salesPenetration` | Penetrasi penjualan 0–100 (% dari sinyal POS) |
| `quadrant` | Klasifikasi peluang (lihat §8.7) |
| `topBrand` | Merek dominan di wilayah; untuk sel tersupresi berisi keterangan penggabungan |

### 6.5 Konstanta

| Konstanta | Nilai | Dipakai di |
| :--- | :--- | :--- |
| `K_MIN_OUTLET` | `5` | `DataCoverageBar`, `AnalystView`, `InsightReportModal` |
| `DATA_COVERAGE` | objek (lihat §4.3) | `DataCoverageBar`, `InsightReportModal` |

---

## 7. Fitur Dasbor per Persona

### 7.1 Tata Letak Halaman

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ [ikon] Data Analytics Dashboard  (Social Media + POS UMKM)                   │
│        Intelijen Pasar Berbasis Fusi ...        [Brand/Trade Manager|Analis] │
│                                                 [▼ Semua Wilayah] [? Lingkup]│  ← TopNav (sticky)
├──────────────────────────────────────────────────────────────────────────────┤
│ 186 Outlet UMKM · Periode M1–12 · Sumber: RSS·YouTube·Trends·CSV  🔒 k_min=5 │  ← DataCoverageBar
├──────────────────────────────────────────────────────────────────────────────┤
│ (opsional) Ringkasan Konsep & Batasan Lingkup POC  — 3 kartu                 │  ← QuickGuideBanner
├──────────────────────────────────────────────────────────────────────────────┤
│ Skenario Demo: [Merek A][Merek B][Merek C][Merek D][Merek E]   [Ekspor .md]  │
├───────────────┬───────────────┬───────────────┬──────────────────────────────┤
│ Volume Buzz   │ Net Sentiment │ Penjualan POS │ Jeda Optimal (Lead–Lag)      │  ← 4 KPI
├───────────────┴───────────────┴──────┬────────┴──────────────────────────────┤
│ Tren Mingguan: Buzz vs POS (garis)   │ Lead–Lag Explorer (batang)            │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Prakiraan: Aktual/Baseline/Fusi      │ Peringatan Sinyal Dini (kartu)        │
│ [WAPE base][WAPE fusi][sMAPE][MASE]  │                                       │
├──────────────────────────────────────┼───────────────────────────────────────┤
│ Kesenjangan Minat–Penjualan (tabel)  │ Topik & Sentimen per Aspek (bar)      │
└──────────────────────────────────────┴───────────────────────────────────────┘
```

### 7.2 Komponen Global

| Komponen | Fungsi |
| :--- | :--- |
| **TopNav** | Identitas sistem; pengalih persona (*tablist* dengan `aria-selected`); filter provinsi (hanya tampil di persona manager); tombol "Lingkup POC". |
| **DataCoverageBar** | Transparansi cakupan: jumlah outlet, periode, sumber media, dan lencana status privasi (`k_min` dan jumlah wilayah digabung). Selalu tampil di kedua persona. |
| **QuickGuideBanner** | Tiga kartu konsep: (1) Fusi Sinyal Teragregasi, (2) Lead–Lag & Prakiraan, (3) Privasi & Di Luar Lingkup. |
| **InsightReportModal** | Pratinjau laporan Markdown; tombol **Salin Markdown** dan **Unduh .md**; tutup dengan `Esc` atau klik di luar modal. |
| **ToastContainer** | Notifikasi `aria-live="polite"`; nada `slate` (info) atau `sage` (sukses). |

### 7.3 Persona Brand / Trade Manager (`ManagerView`)

#### (a) Pemilih Merek dan Ekspor Laporan
Lima tombol merek menampilkan nama dan subkategori. Tombol **Ekspor Laporan Insight (.md)** membuka modal laporan untuk merek aktif.

#### (b) Ringkasan Merek: 4 Kartu KPI

| Kartu | Nilai Utama | Keterangan Tambahan | Sumber Field |
| :--- | :--- | :--- | :--- |
| Volume Buzz Mingguan | `weeklyBuzz` (format `id-ID`) | `buzzDelta`, *Share of Voice* | `summary` |
| Net Sentiment | `+netSentiment` | Label "IndoBERT"; agregat berita, YouTube & media sosial | `summary` |
| Penjualan Agregat POS | `posSalesUnits` | `salesDelta`; unit terjual agregat outlet UMKM | `summary` |
| Jeda Optimal (Lead–Lag) | `L+{optimalLagWeeks} Minggu` | `r = leadLagCorr`, `Granger p = grangerPValue` | `summary` |

#### (c) Tren Mingguan: Indeks Buzz Media vs. Penjualan POS
Grafik garis dua seri (`CorrelationChart`) selama 12 minggu. Buzz digambar biru putus-putus, POS hijau solid, keduanya dengan isian gradien. Tooltip mode `index` menampilkan kedua nilai pada minggu yang sama.

**Cara membaca:** perhatikan apakah puncak garis biru muncul **sebelum** puncak garis hijau. Contoh pada Merek A: buzz melonjak di M5–M6, penjualan menyusul di M7.

#### (d) Lead–Lag Explorer
Grafik batang (`LeadLagChart`) koefisien korelasi pada jeda `L-2` s.d. `L+4`. Batang pada jeda optimal diberi warna hijau, batang lain biru transparan. Di bawahnya tercantum `bestLagLabel` dan catatan metodologi bahwa nilai tersebut **asosiasi prediktif, bukan kausalitas**.

```
Merek A — cross-correlation r(k)         (L+k: buzz minggu t vs penjualan minggu t+k)
 L-2  ███▋                       0.18
 L-1  █████▊                     0.29
 L0   ████████▊                  0.44
 L+1  █████████████              0.65
 L+2  ███████████████▌           0.78   ◄── jeda optimal (Granger p = 0.008)
 L+3  ███████████▊               0.59
 L+4  ██████▊                    0.34
```

#### (e) Prakiraan Penjualan: Baseline vs. Model Fusi
Grafik (`ForecastChart`) tiga seri pada M7–M14:

- **Penjualan Aktual POS** (putih): tersedia sampai M12; M13–M14 bernilai `null` karena masih periode prakiraan.
- **Baseline (Tanpa Media)** (abu-abu putus-putus).
- **Model Fusi (POS + Media)** (hijau).

Di bawah grafik ada empat sel metrik: **Baseline WAPE**, **Fusi WAPE**, **sMAPE**, **MASE**. Lencana di pojok menampilkan perbaikan WAPE relatif.

#### (f) Peringatan Sinyal Dini
Kartu per wilayah yang buzz-nya melampaui ambang z-score. Setiap kartu memuat nilai z, perkiraan waktu dampak ke penjualan, nama wilayah, dan catatan konteks. `severity = 'high'` diberi aksen amber, `'medium'` diberi aksen biru. Jika tidak ada sinyal (contoh: Merek E), muncul pesan *"Tidak ada lonjakan z-score di atas ambang batas"*.

#### (g) Analisis Kesenjangan Minat–Penjualan per Wilayah
Tabel kabupaten/kota yang memuat jumlah outlet, indeks minat, penetrasi penjualan, dan kuadran. Logika penyaringan:

```ts
const visibleRegions = REGION_OPPORTUNITIES.filter(
  (r) => !r.isSuppressed && (regionFilter === 'all' || r.province === regionFilter)
);
const suppressedCount = REGION_OPPORTUNITIES.filter(
  (r) => r.isSuppressed && (regionFilter === 'all' || r.province === regionFilter)
).length;
```

Wilayah tersupresi **tidak pernah** dirender. Yang ditampilkan hanya jumlahnya, beserta catatan bahwa wilayah tersebut digabung ke level provinsi.

#### (h) Topik & Sentimen per Aspek
Lima aspek per merek, masing-masing dengan jumlah *mention*, bar bertumpuk (positif hijau, netral abu-abu, negatif merah), dan satu kalimat insight contoh.

### 7.4 Persona Analis Internal (`AnalystView`)

#### (a) Empat Metrik Validasi POC

| Metrik | Nilai Demo | Target | Arti |
| :--- | :---: | :---: | :--- |
| Akurasi Kategori SKU | 93,4% | ≥ 90% | Ketepatan pemetaan teks kasir ke kategori produk |
| Akurasi Merek SKU | 86,2% | ≥ 80% | Ketepatan pemetaan ke merek (sampel berlabel) |
| Pemulihan Jeda Sintetis | 88,0% | ≥ 80% (±1 minggu) | Persentase kasus di mana jeda yang ditanam pada generator sintetis berhasil ditemukan kembali oleh analisis lead–lag |
| Kebocoran Privasi k_min | 0 sel | 0 | Tidak ada sel < 5 outlet yang lolos ke API maupun UI |

#### (b) Antrean Normalisasi Produk POS
Tabel `nama_produk_raw` → master katalog yang memuat teks kasir asli (font *monospace*), hasil normalisasi berformat `Kategori | Merek | Varian | Ukuran`, metode, dan tingkat keyakinan. Item berstatus *Needs Review* punya tombol **Setujui**. Saat diklik, status berubah menjadi *Verified*, keyakinan menjadi 99%, dan toast konfirmasi muncul.

| Teks Kasir Raw | Hasil Normalisasi | Metode | Keyakinan | Status |
| :--- | :--- | :--- | :---: | :--- |
| `kopi mrek a susu sct` | Kopi Sachet \| Merek A \| Kopi Susu \| 1 Sachet | Kamus | 96% | Verified |
| `MRK C TEH BTL 350` | Minuman Kemasan \| Merek C \| Teh Melati \| 350ml | Fuzzy (rapidfuzz) | 93% | Verified |
| `k0pi b htm 1rtg` | Kopi Sachet \| Merek B \| Kopi Hitam \| 1 Renteng (10) | Fuzzy (rapidfuzz) | 89% | Verified |
| `isotonik d btl kcl` | Minuman Kemasan \| Merek D \| Isotonik \| 350ml | LLM Fallback | 74% | Needs Review |
| `kpsusu e rtd dingin` | Minuman Kemasan \| Merek E \| Kopi Susu RTD \| 250ml | LLM Fallback | 71% | Needs Review |

#### (c) Audit Privasi & Ambang k_min
Daftar **semua** wilayah, termasuk yang tersupresi, lengkap dengan jumlah outlet dan statusnya (*Ditampilkan* / *Disembunyikan (<5)*). Hanya persona analis yang melihat daftar lengkap ini, untuk keperluan audit.

---

## 8. Metodologi Analitik

Bagian ini menjelaskan definisi metrik dan metode yang dirujuk oleh dasbor. Lihat §3.3 untuk status implementasi masing-masing.

### 8.1 Metrik Media

| Metrik | Definisi |
| :--- | :--- |
| **Volume Buzz** | Jumlah dokumen/unggahan/komentar yang teratribusi ke merek dalam satu minggu |
| **Indeks Buzz** | Volume buzz yang dinormalisasi ke skala 0–100 agar sebanding dengan indeks penjualan |
| ***Share of Voice*** (SoV) | $\text{SoV}_b = \dfrac{\text{Buzz}_b}{\sum_{j \in \text{kategori}} \text{Buzz}_j} \times 100\%$ |
| ***Net Sentiment*** | $\text{NS}_b = \%\text{positif}_b - \%\text{negatif}_b \in [-100, +100]$ |
| **Sentimen per Aspek** | Distribusi positif/netral/negatif untuk setiap aspek: Harga, Rasa, Ketersediaan, Promo, Kemasan |

Model sentimen yang dirujuk adalah **IndoBERT** (model bahasa Indonesia berbasis BERT). Ekstraksi aspek mengklasifikasikan kalimat ke dalam lima aspek tersebut sebelum sentimennya dihitung.

### 8.2 Normalisasi Produk POS (Kaskade Tiga Tahap)

Teks produk di kasir UMKM bersifat bebas dan penuh singkatan atau salah ketik. Normalisasi dilakukan bertingkat, dari metode termurah dan paling dapat dijelaskan ke metode paling mahal:

```mermaid
flowchart TB
    R["nama_produk_raw<br/>'k0pi b htm 1rtg'"] --> K{"1 · Kamus<br/>cocok persis/alias?"}
    K -- ya --> OK["Master Katalog<br/>Kategori | Merek | Varian | Ukuran"]
    K -- tidak --> FZ{"2 · Fuzzy<br/>(rapidfuzz)<br/>skor ≥ ambang?"}
    FZ -- ya --> OK
    FZ -- tidak --> LLM["3 · LLM Fallback"]
    LLM --> C{"keyakinan<br/>tinggi?"}
    C -- ya --> OK
    C -- tidak --> Q["Antrean Review Manual<br/>(Needs Review)"]
    Q -- "Analis menyetujui" --> DICT["Tambahkan ke Kamus"]
    DICT --> OK
    DICT -. "memperkaya tahap 1" .-> K
```

Setiap persetujuan analis **memperkaya kamus**, sehingga lama-kelamaan semakin banyak item yang lolos di tahap pertama. Ini juga yang diisyaratkan pesan toast: *"Item ditambahkan ke kamus normalisasi produk & ditandai Verified."*

```mermaid
stateDiagram-v2
    [*] --> Diproses
    Diproses --> Verified: Kamus / Fuzzy / LLM (keyakinan tinggi)
    Diproses --> NeedsReview: keyakinan rendah
    NeedsReview --> Verified: Analis klik Setujui (confidence 0.99)
    Verified --> [*]
```

### 8.3 Analisis Lead–Lag

Tujuannya menentukan berapa minggu buzz media **mendahului** penjualan.

1. **Detrend/differencing**: kedua deret didiferensiasi, misalnya $\Delta x_t = x_t - x_{t-1}$, untuk menghapus tren bersama yang dapat menghasilkan korelasi palsu.
2. **Cross-correlation** pada jeda $k$:

$$
r(k) = \operatorname{corr}\left(\Delta \text{Buzz}_{t},\ \Delta \text{POS}_{t+k}\right), \quad k \in \{-2, \dots, +4\}
$$

   - $k > 0$ (`L+k`): buzz mendahului penjualan sebanyak $k$ minggu.
   - $k < 0$ (`L-k`): penjualan mendahului buzz, misalnya buzz yang muncul sebagai reaksi terhadap pembelian.
3. **Jeda optimal**: $k^* = \arg\max_k r(k)$.
4. **Uji Granger**: menguji apakah nilai lampau buzz menambah daya prediksi terhadap penjualan di luar nilai lampau penjualan itu sendiri. *p-value* kecil (misalnya < 0,05) menandakan **asosiasi prediktif** yang signifikan.

> ⚠️ **Catatan metodologi:** kausalitas Granger ≠ kausalitas sebenarnya. Dasbor secara eksplisit menyatakan hasil ini sebagai *asosiasi prediktif*. Faktor luar seperti cuaca, gajian, dan event lokal dapat mendorong buzz dan penjualan sekaligus.

### 8.4 Prakiraan Penjualan: Baseline vs. Fusi

| Model | Masukan | Peran |
| :--- | :--- | :--- |
| **Baseline (Tanpa Media)** | Riwayat penjualan dan pola musiman | Pembanding (*benchmark*) |
| **Model Fusi (POS + Media)** | Riwayat penjualan + **fitur lag media** (buzz, sentimen, aspek pada jeda `L+1…L+k`) sebagai regresor eksogen; model yang dirujuk: **LightGBM** | Menguji nilai tambah sinyal media |

**Evaluasi *rolling-origin backtest***: model dilatih ulang pada jendela yang terus bergeser, lalu diuji pada minggu berikutnya. Cara ini mencegah kebocoran informasi dari masa depan.

```
Lipatan 1:  [■■■■■■■■■■]□                     ■ = data latih
Lipatan 2:  [■■■■■■■■■■■]□                    □ = minggu uji (prakiraan)
Lipatan 3:  [■■■■■■■■■■■■]□
   ...
Lipatan n:  [■■■■■■■■■■■■■■■■■]□
            └──────── waktu ───────►
Error akhir = agregat error seluruh □
```

### 8.5 Metrik Akurasi Prakiraan

Dengan $y_t$ = penjualan aktual, $\hat{y}_t$ = prakiraan, dan $n$ = jumlah minggu uji:

| Metrik | Rumus | Interpretasi |
| :--- | :--- | :--- |
| **WAPE** | $\dfrac{\sum_t \lvert y_t - \hat{y}_t \rvert}{\sum_t \lvert y_t \rvert}$ | Error absolut berbobot volume. Tahan terhadap minggu bervolume kecil. **Metrik utama.** |
| **sMAPE** | $\dfrac{100\%}{n}\sum_t \dfrac{2\lvert y_t - \hat{y}_t \rvert}{\lvert y_t \rvert + \lvert \hat{y}_t \rvert}$ | Error persentase simetris |
| **MASE** | $\dfrac{\frac{1}{n}\sum_t \lvert y_t - \hat{y}_t \rvert}{\frac{1}{T-1}\sum_{t=2}^{T} \lvert y_t - y_{t-1} \rvert}$ | Error relatif terhadap prakiraan naif. **< 1 berarti lebih baik dari naif.** |
| **Perbaikan WAPE relatif** | $\dfrac{\text{WAPE}_\text{fusi} - \text{WAPE}_\text{baseline}}{\text{WAPE}_\text{baseline}}$ | Negatif berarti model fusi lebih akurat |

Contoh Merek A: $(9{,}2 - 14{,}8) / 14{,}8 = -37{,}8\%$ relatif.

### 8.6 Deteksi Sinyal Dini (z-score / residual STL)

1. Deret buzz per wilayah didekomposisi dengan **STL** (*Seasonal-Trend decomposition using Loess*) menjadi tren + musiman + residual.
2. Residual distandardisasi:

$$
z_t = \frac{e_t - \mu_e}{\sigma_e}
$$

3. Jika $z_t$ melampaui ambang, sinyal dini dipicu. Pada data demo, kartu berlabel `high` memiliki $z \gtrsim 2{,}6$ dan `medium` memiliki $z \approx 1{,}9\text{–}2{,}2$. Ambang pastinya masih perlu ditetapkan saat implementasi.
4. Perkiraan waktu dampak ke penjualan diambil dari **jeda optimal** merek (§8.3), misalnya *"Potensi kenaikan dalam 2 minggu"*.

### 8.7 Kuadran Kesenjangan Minat–Penjualan

Setiap wilayah dipetakan berdasarkan **indeks minat** (sinyal media) dan **penetrasi penjualan** (sinyal POS):

```
  Minat (media) ▲
            100 │
                │   PELUANG DISTRIBUSI     │   PASAR MATANG
                │   minat tinggi,          │   minat tinggi,
                │   penjualan rendah       │   penjualan tinggi
                │   → perluas distribusi   │   → pertahankan, jaga loyalitas
                │                          │
                ├──────────────────────────┼──────────────────────────
                │   NICHE / TUMBUH         │   PRIORITAS RENDAH*
                │   minat & penjualan      │
                │   masih rendah           │
                │   → uji pasar, edukasi   │
              0 └──────────────────────────┴─────────────────────────► Penetrasi
                0                                                  100   penjualan (POS)
```

\* Label kuadran tersedia di tipe data; pemetaan ke posisi persis dan ambang batasnya belum dikodekan. Nilai kuadran saat ini ditetapkan langsung pada data demo. Pada data demo, wilayah berstatus *Pasar Matang* memiliki penetrasi ≥ 68% dan *Peluang Distribusi* memiliki minat ≥ 81% dengan penetrasi ≤ 41%.

Visualisasi wilayah yang **boleh ditampilkan** (lolos `k_min`) pada data demo:

```mermaid
quadrantChart
    title Kesenjangan Minat vs Penjualan (wilayah lolos k_min)
    x-axis Penetrasi Rendah --> Penetrasi Tinggi
    y-axis Minat Rendah --> Minat Tinggi
    quadrant-1 Pasar Matang
    quadrant-2 Peluang Distribusi
    quadrant-3 Niche atau Tumbuh
    quadrant-4 Prioritas Rendah
    Sleman: [0.76, 0.84]
    Yogyakarta: [0.41, 0.88]
    Surakarta: [0.34, 0.81]
    Semarang: [0.72, 0.79]
    Malang: [0.39, 0.86]
    Surabaya: [0.68, 0.74]
```

---

## 9. Privasi dan Tata Kelola Data

### 9.1 Prinsip

| Prinsip | Penerapan |
| :--- | :--- |
| **Agregasi** | POS hanya disajikan sebagai total per minggu × kab/kota × merek, tidak pernah per outlet atau per transaksi |
| **k-anonymity (`k_min_outlet = 5`)** | Sel dengan < 5 outlet disembunyikan atau digabung ke level provinsi |
| **Minimisasi data** | Tanpa profil pelanggan individu dan tanpa *username* media sosial |
| **Transparansi** | `DataCoverageBar` selalu menampilkan cakupan dan status privasi; laporan ekspor mencantumkan ambang privasi |
| **Keterlacakan** | Laporan insight hanya berisi angka teragregasi hasil komputasi |

### 9.2 Alur Supresi

```mermaid
flowchart LR
    A["Sel wilayah<br/>(kab/kota)"] --> B{"outletCount ≥ 5?"}
    B -- Ya --> C["Ditampilkan di tabel<br/>Brand Manager"]
    B -- Tidak --> D["isSuppressed = true"]
    D --> E["Tidak dirender di<br/>tampilan Brand Manager"]
    D --> F["Digabung ke agregat provinsi<br/>(topBrand: 'Digabung ke ...')"]
    D --> G["Tetap terlihat di<br/>Audit Privasi (Analis)"]
    E --> H["Hanya jumlah sel tersupresi<br/>yang diinformasikan"]
```

### 9.3 Status Wilayah pada Data Demo

| Wilayah | Provinsi | Outlet | Status |
| :--- | :--- | ---: | :--- |
| Kab. Sleman | DIY | 42 | ✅ Ditampilkan |
| Kota Yogyakarta | DIY | 28 | ✅ Ditampilkan |
| Kab. Kulon Progo | DIY | 3 | 🔒 Disembunyikan (< 5) |
| Kota Surakarta (Solo) | Jawa Tengah | 31 | ✅ Ditampilkan |
| Kota Semarang | Jawa Tengah | 36 | ✅ Ditampilkan |
| Kab. Klaten | Jawa Tengah | 4 | 🔒 Disembunyikan (< 5) |
| Kab. & Kota Malang | Jawa Timur | 24 | ✅ Ditampilkan |
| Kota Surabaya | Jawa Timur | 18 | ✅ Ditampilkan |
| **Total** | | **186** | 2 sel tersupresi |

Total outlet per wilayah (186) dan jumlah sel tersupresi (2) konsisten dengan `DATA_COVERAGE`.

> **Catatan untuk produksi:** supresi di repositori ini terjadi di sisi klien (data sel tersupresi tetap ada di *bundle* JavaScript). Pada sistem produksi, supresi **wajib** dilakukan di sisi server/API sebelum data dikirim ke peramban. Metrik "Lolos uji k-anonymity API & UI" mengacu pada kondisi tersebut.

---

## 10. Skenario Demo dan Cara Membaca Insight

### 10.1 Ringkasan Lima Merek

| Merek | Subkategori | Buzz/mgg | Δ Buzz | Net Sent. | SoV | Unit POS | Δ Penjualan | Jeda | r | Granger p | WAPE Baseline → Fusi |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :---: |
| **A** | Kopi Susu Sachet | 4.820 | +42,6% | +38 | 31,4% | 18.450 | +19,8% | L+2 | 0,78 | 0,008 | 14,8% → 9,2% |
| **B** | Kopi Hitam Sachet | 2.910 | +14,2% | +22 | 19,8% | 21.300 | +8,4% | L+1 | 0,61 | 0,031 | 9,4% → 7,1% |
| **C** | Teh Kemasan Siap Minum | 3.640 | +31,5% | +44 | 23,1% | 24.900 | +25,2% | L+1 | 0,82 | 0,004 | 12,6% → 7,9% |
| **D** | Minuman Isotonik | 2.480 | +55,0% | +51 | 16,5% | 11.200 | +12,1% | L+2 | 0,71 | 0,015 | 16,9% → 10,4% |
| **E** | Kopi Susu Botol RTD | 1.640 | −6,8% | +12 | 9,2% | 9.800 | −3,4% | L+2 | 0,54 | 0,048 | 8,9% → 6,4% |

### 10.2 Arketipe Merek pada Skenario Demo

```mermaid
flowchart TB
    A["<b>Merek A</b> · Kopi Susu Sachet<br/>Buzz kuat, jeda L+2<br/>Ketersediaan negatif 40%"] --> A1["Arketipe: <b>Momentum + Hambatan Stok</b><br/>→ dorong stok ke Surakarta & Malang 7–14 hari"]
    B["<b>Merek B</b> · Kopi Hitam Sachet<br/>Penjualan matang, ketersediaan positif 81%<br/>SoV digital tertinggal"] --> B1["Arketipe: <b>Pemimpin Rak, Lemah Digital</b><br/>→ promo berhadiah untuk loyalitas warung"]
    C["<b>Merek C</b> · Teh RTD<br/>Respons tercepat L+1, r = 0.82<br/>pembelian impulsif"] --> C1["Arketipe: <b>Respons Cepat</b><br/>→ amankan chiller sebelum akhir pekan"]
    D["<b>Merek D</b> · Isotonik<br/>Buzz +55%, ketersediaan negatif 45%"] --> D1["Arketipe: <b>Kesenjangan Distribusi</b><br/>→ perluas kemasan 350 ml di jalur olahraga & kampus"]
    E["<b>Merek E</b> · Kopi Susu RTD<br/>Buzz −6,8%, penjualan −3,4%<br/>harga negatif 38%"] --> E1["Arketipe: <b>Melemah</b><br/>→ evaluasi harga, kemasan ekonomis, bundling"]
```

### 10.3 Studi Kasus: Merek A

**Langkah 1, lihat tren.** Buzz melonjak dari 44 (M4) ke 78 (M6). Penjualan POS menyusul dan melonjak dari 48 (M6) ke 66 (M7).

```mermaid
xychart-beta
    title "Merek A: Indeks Buzz (atas di awal) vs Penjualan POS (menyusul)"
    x-axis [M1, M2, M3, M4, M5, M6, M7, M8, M9, M10, M11, M12]
    y-axis "Indeks (0-100)" 0 --> 100
    line [32, 35, 38, 44, 62, 78, 74, 68, 72, 85, 92, 89]
    line [28, 30, 31, 34, 39, 48, 66, 71, 65, 69, 79, 86]
```

*Garis pertama: Indeks Buzz Media. Garis kedua: Indeks Penjualan POS UMKM.*

**Langkah 2, konfirmasi jeda.** Korelasi tertinggi ada di **L+2** (r = 0,78; Granger p = 0,008). Artinya lonjakan buzz minggu ini berasosiasi dengan kenaikan penjualan sekitar dua minggu kemudian.

**Langkah 3, cek nilai tambah prakiraan.** WAPE turun dari 14,8% (baseline) menjadi 9,2% (fusi), dan MASE 0,68 (< 1, lebih baik dari prakiraan naif). Sinyal media terbukti menambah daya prediksi.

**Langkah 4, temukan lokasi.** Sinyal dini muncul di **Kota Surakarta** (z = +2,84, *high*) dan **Kab. Malang** (z = +2,15, *medium*). Keduanya berada di kuadran **Peluang Distribusi** (minat 81 dan 86; penetrasi 34% dan 39%).

**Langkah 5, diagnosis aspek.** Aspek **Ketersediaan** paling negatif (40%), dengan keluhan stok kosong di Surakarta dan Malang pinggiran.

**Langkah 6, aksi.** Alokasikan stok ke distributor Surakarta dan Kab. Malang **dalam 7–14 hari** (lebih cepat dari jeda L+2) dan gunakan paket renteng isi 10 untuk penetrasi outlet UMKM baru.

### 10.4 Matriks Sinyal → Strategi Pemasaran

| Pola Sinyal | Interpretasi | Rekomendasi Strategi |
| :--- | :--- | :--- |
| Buzz ↑, sentimen ↑, POS belum ↑, jeda signifikan | Permintaan akan datang | Pre-positioning stok di wilayah sinyal dini sebelum jendela jeda berakhir |
| Minat tinggi, penetrasi rendah | Peluang distribusi | Perluasan outlet, kemasan kecil/ekonomis, insentif warung baru |
| Minat tinggi, penetrasi tinggi | Pasar matang | Program loyalitas warung, promo berhadiah, pertahankan *share of shelf* |
| Aspek *Ketersediaan* negatif tinggi | Kebocoran permintaan (konsumen tidak menemukan produk) | Perbaikan rantai pasok/distribusi sebelum menambah belanja iklan |
| Aspek *Harga* negatif tinggi | Hambatan harga | Kemasan ekonomis, *bundling*, evaluasi harga |
| Aspek *Promo* positif tinggi | Promo efektif | Perbesar skala format promo serupa (contoh: sponsorship event lari untuk Merek D) |
| Buzz ↓ dan POS ↓ beriringan | Merek melemah | Penyegaran komunikasi, inovasi varian, evaluasi harga |
| SoV rendah tetapi POS kuat | Lemah di digital, kuat di rak | Aktivasi digital untuk menjaga relevansi di segmen muda |

---

## 11. Laporan Insight Otomatis (.md)

### 11.1 Alur Ekspor

```mermaid
sequenceDiagram
    actor U as Brand Manager
    participant M as ManagerView
    participant P as HomePage
    participant R as InsightReportModal
    participant B as Browser API

    U->>M: Klik "Ekspor Laporan Insight (.md)"
    M->>P: onOpenReport(brand)
    P->>R: reportBrand = brand
    R->>R: buildMarkdownReport(brand)
    R-->>U: Pratinjau Markdown
    alt Salin
        U->>R: Klik "Salin Markdown"
        R->>B: navigator.clipboard.writeText(md)
        R->>P: onCopySuccess()
        P-->>U: Toast "Laporan Markdown disalin ke clipboard."
    else Unduh
        U->>R: Klik "Unduh .md"
        R->>B: Blob(text/markdown) → URL.createObjectURL
        B-->>U: File laporan-insight-{brand_key}.md
    end
    U->>R: Esc / klik luar / tombol X
    R->>P: onClose() → reportBrand = null
```

### 11.2 Struktur Laporan

Fungsi `buildMarkdownReport(brand)` (diekspor dari `InsightReportModal.tsx`, sehingga dapat dipakai ulang, misalnya untuk ekspor di sisi server) menghasilkan:

```markdown
# Laporan Insight Pasar: <Merek> (<Subkategori>)

> **Cakupan Data:** <N> Outlet UMKM Teragregasi | <Periode> | Sumber Media: ... |
> Ambang Privasi: k_min_outlet = 5 (<n> wilayah < 5 outlet digabung ke level provinsi).

## 1. Ringkasan Metrik Utama
- Kategori, Volume Buzz, Net Sentiment, Share of Voice, Penjualan Agregat POS

## 2. Analisis Lead–Lag & Prakiraan (Fusi Media + POS)
- Jeda Optimal (Asosiasi Prediktif, bukan kausal)
- Baseline WAPE, Model Fusi WAPE, sMAPE, MASE

## 3. Temuan Utama
- <insightBullets>

## 4. Rekomendasi Strategi Pemasaran
- <recommendations>
```

---

## 12. API

| Metode | Path | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Pemeriksaan kesehatan layanan (untuk *load balancer* / pemantauan) |

Contoh respons:

```json
{
  "status": "ok",
  "service": "data-analytics-dashboard",
  "timestamp": "2026-12-15T08:00:00.000Z"
}
```

Seluruh data dasbor saat ini dimuat dari modul statis di sisi klien. Belum ada endpoint data.

---

## 13. Instalasi dan Menjalankan Aplikasi

### 13.1 Prasyarat
- Node.js versi yang didukung Next.js 15 (disarankan Node 20 LTS atau lebih baru)
- npm

### 13.2 Mode Pengembangan

Kode sumber tersedia di <https://github.com/gtrdp/market-intelligence>.

```bash
git clone https://github.com/gtrdp/market-intelligence.git
cd market-intelligence
npm install
npm run dev        # next dev --turbopack
```

Buka <http://localhost:3000>.

### 13.3 Build Produksi

```bash
npm run lint
npm run build
npm run start
```

| Skrip | Perintah | Keterangan |
| :--- | :--- | :--- |
| `dev` | `next dev --turbopack` | Server pengembangan dengan *hot reload* |
| `build` | `next build` | Build produksi |
| `start` | `next start` | Menjalankan hasil build |
| `lint` | `next lint` | Pemeriksaan ESLint |

---

## 14. Panduan Pengembangan

### 14.1 Menambah Merek Baru
1. Tambahkan kunci baru ke union `BrandKey` di `aksaraPulseData.ts`.
2. Tambahkan entri lengkap ke `BRANDS_DATA` yang mengikuti antarmuka `BrandMeta`. TypeScript `strict` akan menandai field yang terlewat.
3. Pastikan `shareOfVoice` seluruh merek dalam satu kategori tetap berjumlah 100%.
4. Pastikan label `leadLagProfile.lags` memakai format `L+{n}` agar batang jeda optimal tersorot (lihat §16).

### 14.2 Menambah Wilayah
1. Tambahkan entri ke `REGION_OPPORTUNITIES`. Jika provinsinya baru, tambahkan juga kunci ke `RegionKey` dan `<option>` di `TopNav.tsx`.
2. Set `isSuppressed = outletCount < K_MIN_OUTLET`.
3. Perbarui `DATA_COVERAGE.totalOutlets` dan `suppressedCells`.

### 14.3 Menghubungkan ke Data Riil (Rekomendasi Arsitektur)

```mermaid
flowchart LR
    subgraph Backend["Backend Analitik (Python)"]
        J1["Job mingguan:<br/>ingest → NLP → agregasi"]
        J2["Mesin analitik:<br/>lead-lag, forecast, z-score"]
        J3["Lapisan privasi<br/>(supresi k_min di server)"]
        DB[("Tabel agregat<br/>minggu × kab/kota × merek")]
        J1 --> DB --> J2 --> DB
        DB --> J3
    end
    subgraph Next["Aplikasi Next.js (repo ini)"]
        API["Route Handlers<br/>/api/brands/[key]<br/>/api/regions?province=<br/>/api/normalization-queue"]
        UI["Komponen yang ada<br/>(tanpa perubahan bentuk props)"]
        API --> UI
    end
    J3 --> API
```

Langkah migrasi yang disarankan:

1. Pertahankan antarmuka `BrandMeta`, `RegionOpportunity`, dan `ProductNormSample` sebagai **kontrak API**.
2. Ganti impor konstanta statis dengan pengambilan data dari *Route Handler* atau *Server Component*.
3. Pindahkan supresi `k_min` ke server sehingga sel tersupresi tidak pernah terkirim ke klien persona manager.
4. Ubah aksi **Setujui** pada antrean normalisasi menjadi `POST` yang menulis ke kamus normalisasi permanen.
5. Hitung metrik (WAPE, r, p-value, z) dari data, bukan disimpan sebagai string jadi. Simpan sebagai angka dan format di UI.

### 14.4 *Design Token* Warna

Antarmuka memakai tema gelap bernuansa tenang dengan palet berikut:

| Peran | Hex | Dipakai untuk |
| :--- | :--- | :--- |
| Latar halaman | `#0E131A` | `body`, *tooltip* grafik |
| Permukaan kartu | `#151C26` | Kartu/panel utama |
| Permukaan *inset* | `#0F151D` | Sub-kartu, sel metrik |
| Garis tepi | `#242F3F` / `#202A38` | Border kartu |
| Teks utama | `#ECEFF4` / `#D8DEE9` | Judul, angka |
| Teks sekunder | `#9AA5B4` | Keterangan |
| **Media / Buzz** | `#7AA2D4` | Seri buzz, ikon media |
| **POS / Penjualan / Positif** | `#6CA892` | Seri POS, model fusi, sentimen positif |
| **Peringatan / Peluang** | `#D8B480` / `#C99D66` | Sinyal dini *high*, kuadran Peluang Distribusi |
| **Negatif / Supresi** | `#C87A7E` / `#D89598` | Sentimen negatif, wilayah disembunyikan |
| **Jeda / Lead–Lag** | `#A293C9` | Ikon KPI jeda |
| Aksi primer | `#5E81AC` | Tombol ekspor/unduh |

Konsistensi warna semantik (biru = media, hijau = penjualan) dijaga di semua grafik agar pengguna langsung mengenali asal sinyal.

---

## 15. Keterkaitan dengan Artefak Pendahulu

Artefak berikut adalah bahan rujukan dari tahap konsep. Artefak-artefak ini tidak disertakan di repositori ini.

| Artefak | Isi | Hubungan dengan Sistem Ini |
| :--- | :--- | :--- |
| `spesifikasi_teknis_rencana_pengembangan_aksara_pulse.md` | Spesifikasi konsep "Aksara Pulse": pipeline 4 tahap (Commercial Filtering di Elasticsearch `xplore`, ekstraksi sinyal POS AINO–Aksara, *semantic matching*, klasifikasi pemicu), dasbor dua persona (B2B *brand partner* & *merchant self-serve*), strategi *go-to-market*, dan *roadmap* 12 minggu | Konsep pendahulu yang lebih luas dan berorientasi *retail media* (iklan di struk QRIS). Sistem di repo ini mempersempitnya menjadi **intelijen pasar untuk pemilik merek** dengan penekanan pada privasi dan validasi metodologi. |
| `aksara_pulse_retail_media_trend_intelligence_dashboard.html` | Prototipe HTML statis (Tailwind CDN + Chart.js) untuk konsep Aksara Pulse: KPI *Commercial Trend Velocity*, *POS Sales Lift*, *Organic Credibility*, *Closed-Loop ROAS*, *Early Demand Radar*, peluncuran kampanye, dan *widget* merchant | Prototipe visual generasi sebelumnya. Gaya visual (Poppins, tema gelap, Chart.js) dilanjutkan ke aplikasi Next.js. |
| `Berita Indonesia-*.json` (2 berkas) | Ekspor dasbor Grafana "Berita Indonesia" yang membaca indeks Elasticsearch berita & media sosial. Kedua berkas identik kecuali rentang waktu default (`now-7d` dan `now-1y`). | Menunjukkan **infrastruktur media yang sudah tersedia** dan dapat menjadi sumber sinyal media sistem ini. |

### 15.1 Field Media yang Tersedia (dari Dasbor Grafana)

Panel-panel di dasbor Grafana memperlihatkan field indeks Elasticsearch yang relevan sebagai masukan pipeline fusi:

| Field Elasticsearch | Isi | Pemanfaatan dalam Sistem Fusi |
| :--- | :--- | :--- |
| `fulltext`, `title`, `link` | Teks dan metadata dokumen | Atribusi merek, ekstraksi aspek |
| `phrases.keyword`, `keywords.keyword` | Frasa/kata kunci hasil ekstraksi | Pencocokan ke merek/kategori produk |
| `sentiment.keyword` | Label sentimen (mis. `negatif`) | *Net Sentiment*, sentimen per aspek |
| `emotion.keyword` | Label emosi | Analisis lanjutan (opsional) |
| `topic.keyword`, `desc.keyword` (SDG) | Topik dan klasifikasi SDG | Penyaringan topik non-komersial |
| `ners.location.keyword`, `geo` (geohash) | Entitas lokasi dan koordinat | Pemetaan sinyal ke kabupaten/kota |
| `ners.person.keyword`, `ners.organization.keyword` | Entitas orang/organisasi | Deteksi penyebutan merek/perusahaan |
| `site.keyword`, `jenis` (lokal/mainstream) | Sumber media | Pembobotan sumber |
| `created`, `published` | Waktu | Agregasi mingguan |
| `user.username.keyword` | Akun media sosial | **Hanya** untuk deteksi *buzzer* di hulu. **Tidak boleh** diteruskan ke dasbor (lihat §3.2). |

Pola penyaringan yang sudah dipakai di Grafana, misalnya pengecualian frasa *boilerplate* `"live streaming"`, `"portal berita"`, dan `"divisi humas polri"`, layak dipertahankan pada tahap ingest.

---

## 16. Keterbatasan yang Diketahui

| # | Keterbatasan | Lokasi | Dampak / Saran |
| :--- | :--- | :--- | :--- |
| 1 | Seluruh data bersifat statis/sintetis; tidak ada pipeline analitik di repo | `aksaraPulseData.ts` | Dasbor adalah demonstrasi konsep. Lihat §14.3 untuk migrasi. |
| 2 | Metrik prakiraan (WAPE, sMAPE, MASE) **tidak diturunkan** dari titik di grafik prakiraan. Contoh Merek A: WAPE M7–M12 yang dihitung dari seri grafik ≈ 11,5% (baseline) dan ≈ 1,6% (fusi), sedangkan yang ditampilkan 14,8% dan 9,2%. | `forecast.metrics` | Jelaskan bahwa metrik berasal dari *backtest* agregat, atau hitung ulang dari data yang sama saat data riil tersambung. |
| 3 | Filter provinsi hanya memengaruhi tabel wilayah; KPI, grafik, dan sinyal dini tetap agregat semua wilayah | `ManagerView.tsx` | Jadikan seluruh panel peka wilayah saat data per wilayah tersedia. |
| 4 | Tabel kesenjangan wilayah sama untuk semua merek (tidak spesifik merek) | `REGION_OPPORTUNITIES` | Tambahkan dimensi merek pada data wilayah. |
| 5 | Supresi `k_min` dilakukan di klien; data sel tersupresi ada di *bundle* JS | `ManagerView.tsx`, modul data | Wajib dipindah ke server pada produksi (§9.2). |
| 6 | Penanda jeda optimal di `LeadLagChart` dicocokkan dengan string `L+${n}`, sehingga jeda 0 (`L0`) atau negatif tidak akan tersorot | `LeadLagChart.tsx` | Cocokkan berdasarkan indeks argmax, bukan label. |
| 7 | Kartu *Net Sentiment* selalu menambahkan awalan `+` sehingga nilai negatif akan tampil `+-12` | `ManagerView.tsx` | Format tanda berdasarkan nilai. |
| 8 | Persetujuan normalisasi hanya tersimpan di *state* komponen; hilang saat halaman dimuat ulang atau persona berganti | `AnalystView.tsx` | Sambungkan ke endpoint penyimpanan kamus. |
| 9 | Metrik validasi analis (93,4%, 86,2%, 88,0%, 0 sel) ditulis langsung di JSX | `AnalystView.tsx` | Pindahkan ke modul data/API. |
| 10 | Beberapa nilai numerik disimpan sebagai string (`buzzDelta`, `zScore`, `metrics.*`) | Modul data | Simpan sebagai angka agar dapat dihitung dan diurutkan. |
| 11 | Kuadran wilayah ditetapkan manual tanpa ambang yang terdokumentasi | `REGION_OPPORTUNITIES` | Tetapkan ambang eksplisit (mis. median atau nilai bisnis) dan hitung otomatis. |
| 12 | Belum ada pengujian otomatis (unit/integrasi) | — | Tambahkan tes untuk `buildMarkdownReport`, logika filter/supresi, dan metrik. |

---

## 17. Peta Jalan Menuju Produksi

Disusun dari kebutuhan yang tersirat di dasbor dan *roadmap* spesifikasi Aksara Pulse, disesuaikan dengan fokus pemilik merek.

```mermaid
gantt
    title Peta Jalan Indikatif (12 Minggu)
    dateFormat  YYYY-MM-DD
    axisFormat  M%W
    section Data
    Ingest media (RSS, YouTube, Trends, ES xplore)   :a1, 2027-01-04, 21d
    Adapter POS + normalisasi produk (kaskade)       :a2, 2027-01-04, 28d
    section Analitik
    NLP sentimen & aspek (IndoBERT)                  :b1, after a1, 21d
    Panel mingguan + supresi k_min di server         :b2, after a2, 14d
    Lead-lag, Granger, forecast & backtest           :b3, after b2, 21d
    Generator sintetis & validasi pemulihan jeda     :b4, after b2, 14d
    section Aplikasi
    Route Handlers & kontrak API                     :c1, after b2, 14d
    Integrasi dasbor + persistensi review            :c2, after c1, 14d
    Uji privasi, uji akurasi, pilot pengguna         :c3, after c2, 7d
```

Tanggal pada diagram bersifat ilustratif.

**Kriteria keberhasilan POC** (mengacu pada target di tampilan analis):

- Akurasi kategori SKU ≥ 90% dan akurasi merek SKU ≥ 80%.
- Pemulihan jeda sintetis ≥ 80% (toleransi ±1 minggu).
- Model fusi menurunkan WAPE dibanding baseline secara konsisten di *rolling-origin backtest*.
- **0 sel** kebocoran privasi `k_min` di API maupun UI.

---

## 18. Glosarium

| Istilah | Penjelasan |
| :--- | :--- |
| **Buzz** | Volume percakapan/penyebutan merek di media |
| ***Share of Voice* (SoV)** | Porsi buzz suatu merek dibanding total buzz kategori |
| ***Net Sentiment*** | Selisih persentase sentimen positif dan negatif |
| **POS** (*Point of Sales*) | Sistem kasir yang mencatat transaksi penjualan |
| **UMKM** | Usaha Mikro, Kecil, dan Menengah, misalnya warung dan toko kelontong |
| **Fusi** | Penggabungan sinyal media dan POS pada unit analisis yang sama |
| **Lead–Lag** | Hubungan waktu ketika satu deret mendahului deret lain |
| **Cross-correlation** | Korelasi antara dua deret waktu pada berbagai pergeseran waktu |
| **Uji Granger** | Uji statistik apakah nilai lampau X membantu memprediksi Y |
| **Asosiasi prediktif** | Hubungan yang berguna untuk prediksi tetapi tidak membuktikan sebab-akibat |
| **Baseline** | Model prakiraan pembanding tanpa fitur media |
| **Regresor eksogen** | Variabel luar (di sini: fitur media) yang dimasukkan ke model prakiraan |
| **LightGBM** | Algoritma *gradient boosting* berbasis pohon keputusan |
| ***Rolling-origin backtest*** | Evaluasi prakiraan dengan titik awal yang terus digeser maju |
| **WAPE / sMAPE / MASE** | Metrik error prakiraan (lihat §8.5) |
| **STL** | *Seasonal-Trend decomposition using Loess* |
| **z-score** | Jarak suatu nilai dari rata-rata dalam satuan simpangan baku |
| **IndoBERT** | Model bahasa *transformer* untuk Bahasa Indonesia |
| **rapidfuzz** | Pustaka Python untuk pencocokan string *fuzzy* |
| **LLM Fallback** | Penggunaan *large language model* sebagai upaya terakhir normalisasi |
| **k-anonymity / `k_min_outlet`** | Aturan bahwa sel data hanya ditampilkan jika berisi minimal *k* outlet (di sini *k* = 5) |
| **Supresi** | Penyembunyian atau penggabungan sel data yang tidak memenuhi ambang privasi |
| **Renteng** | Kemasan sachet bersambung (umumnya isi 10) yang lazim dijual di warung |
| **RTD** (*Ready to Drink*) | Minuman siap minum dalam kemasan |
