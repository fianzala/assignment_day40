# Laporan Web Performance - Toko Silent Majority

> Pengujian before dan after menggunakan dua deployment berbeda. Konfigurasi audit dibuat sama, dengan menggunakan tool Lighthouse di Web Browser Chrome.

## Informasi Audit

| Parameter | Keterangan |
| :--- | :--- |
| **Project** | Toko Silent Majority |
| **Repository** | [fianzala/assignment_day40](https://github.com/fianzala/assignment_day40) |
| **Route** | `/` (beranda) |
| **Deployment before** | [https://fian-dibimbing-day35.netlify.app/](https://fian-dibimbing-day35.netlify.app/) |
| **Deployment after** | [https://assignment-day40.netlify.app/](https://assignment-day40.netlify.app/) |
| **Stack lokal** | React 19, React Router 7, Vite 8, Tailwind CSS 4 |
| **Browser / Lighthouse** | Chrome 159.0.8154.59 / Lighthouse 13.9.1 |
| **Perangkat / mode** | Preset mobile dan desktop, Navigation, simulated throttling |
| **Kategori** | Performance, Accessibility, SEO |
| **Sesi/data** | Pengunjung publik tanpa login; beranda menampilkan produk dari Fake Store API. |

Audit dijalankan tiga kali per preset pada masing-masing deployment.

## Perbaikan yang Diterapkan

- **Menambahkan meta description** di [`index.html`](./index.html) agar hasil pencarian mendapat deskripsi yang relevan:

  ```html
  <meta
    name="description"
    content="Jelajahi berbagai pilihan produk di Toko Silent Majority, lihat detail dan harga, lalu temukan produk favoritmu."
  />
  ```

  Lighthouse after meluluskan pemeriksaan meta description; skor SEO median meningkat dari 83 menjadi 100.

- **Membuat [`public/robots.txt`](./public/robots.txt)** dengan aturan `User-agent: *` dan `Allow: /`. Setelah deploy, `/robots.txt` mengembalikan status HTTP 200 dengan content type `text/plain`, dan pemeriksaan robots.txt Lighthouse lulus.

- **Menstabilkan tinggi area produk favorit** di [`Home.jsx`](./src/pages/Home.jsx). Blok kondisional loading/error/empty/product menampilkan skeleton kartu saat data dimuat, dengan wrapper `min-h-114` untuk mempertahankan ruang sebelum dan sesudah data API tersedia. CLS mobile turun dari 0.051 menjadi 0, sedangkan median CLS desktop turun dari 0.168 menjadi 0.000894.

## Hasil Mobile

### Skor kategori

| Run | Performance | Accessibility | SEO |
| :--- | :---: | :---: | :---: |
| [before-1 JPG](./audit/evidence/mobile-before-1.jpg) | 97 | 100 | 83 |
| [before-2 JPG](./audit/evidence/mobile-before-2.jpg) | 100 | 100 | 83 |
| [before-3 JPG](./audit/evidence/mobile-before-3.jpg) | 97 | 100 | 83 |
| **Median before** | **97** | **100** | **83** |
| [after-1 JPG](./audit/evidence/mobile-after-1.jpg) | 96 | 100 | 100 |
| [after-2 JPG](./audit/evidence/mobile-after-2.jpg) | 100 | 100 | 100 |
| [after-3 JPG](./audit/evidence/mobile-after-3.jpg) | 100 | 100 | 100 |
| **Median after** | **100** | **100** | **100** |
| **Δ median** | **+3** | **0** | **+17** |

### Web Vitals

LCP dalam detik, CLS tanpa satuan, TBT dalam milidetik. Klik nilai untuk membuka bukti JPG run terkait.

| Metrik | before-1 | before-2 | before-3 | **Median before** | after-1 | after-2 | after-3 | **Median after** | **Δ median** |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **LCP (s)** | [1.145](./audit/evidence/mobile-before-1.jpg) | [1.018](./audit/evidence/mobile-before-2.jpg) | [1.127](./audit/evidence/mobile-before-3.jpg) | **1.127** | [1.146](./audit/evidence/mobile-after-1.jpg) | [1.147](./audit/evidence/mobile-after-2.jpg) | [1.142](./audit/evidence/mobile-after-3.jpg) | **1.146** | **+0.019** |
| **CLS** | [0.051](./audit/evidence/mobile-before-1.jpg) | [0.000](./audit/evidence/mobile-before-2.jpg) | [0.051](./audit/evidence/mobile-before-3.jpg) | **0.051** | [0.000](./audit/evidence/mobile-after-1.jpg) | [0.000](./audit/evidence/mobile-after-2.jpg) | [0.000](./audit/evidence/mobile-after-3.jpg) | **0.000** | **-0.051** |
| **TBT (ms)** | [0](./audit/evidence/mobile-before-1.jpg) | [2](./audit/evidence/mobile-before-2.jpg) | [0](./audit/evidence/mobile-before-3.jpg) | **0** | [0](./audit/evidence/mobile-after-1.jpg) | [0](./audit/evidence/mobile-after-2.jpg) | [0](./audit/evidence/mobile-after-3.jpg) | **0** | **0** |

## Hasil Desktop

### Skor kategori

| Run | Performance | Accessibility | SEO |
| :--- | :---: | :---: | :---: |
| [before-1 JPG](./audit/evidence/desktop-before-1.jpg) | 87 | 100 | 83 |
| [before-2 JPG](./audit/evidence/desktop-before-2.jpg) | 90 | 100 | 83 |
| [before-3 JPG](./audit/evidence/desktop-before-3.jpg) | 93 | 100 | 83 |
| **Median before** | **90** | **100** | **83** |
| [after-1 JPG](./audit/evidence/desktop-after-1.jpg) | 100 | 100 | 100 |
| [after-2 JPG](./audit/evidence/desktop-after-2.jpg) | 100 | 100 | 100 |
| [after-3 JPG](./audit/evidence/desktop-after-3.jpg) | 97 | 100 | 100 |
| **Median after** | **100** | **100** | **100** |
| **Δ median** | **+10** | **0** | **+17** |

### Web Vitals

| Metrik | before-1 | before-2 | before-3 | **Median before** | after-Homefix-1 | after-Homefix-2 | after-Homefix-3 | **Median after** | **Δ median** |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **LCP (s)** | [0.578](./audit/evidence/desktop-before-1.jpg) | [0.486](./audit/evidence/desktop-before-2.jpg) | [0.255](./audit/evidence/desktop-before-3.jpg) | **0.486** | [0.470](./audit/evidence/desktop-after-1.jpg) | [0.317](./audit/evidence/desktop-after-2.jpg) | [0.300](./audit/evidence/desktop-after-3.jpg) | **0.317** | **-0.169** |
| **CLS** | [0.168](./audit/evidence/desktop-before-1.jpg) | [0.168](./audit/evidence/desktop-before-2.jpg) | [0.169](./audit/evidence/desktop-before-3.jpg) | **0.168** | [0.000](./audit/evidence/desktop-after-1.jpg) | [0.000897](./audit/evidence/desktop-after-2.jpg) | [0.000894](./audit/evidence/desktop-after-3.jpg) | **0.000894** | **-0.167233** |
| **TBT (ms)** | [26](./audit/evidence/desktop-before-1.jpg) | [0](./audit/evidence/desktop-before-2.jpg) | [0](./audit/evidence/desktop-before-3.jpg) | **0** | [0](./audit/evidence/desktop-after-1.jpg) | [0](./audit/evidence/desktop-after-2.jpg) | [0](./audit/evidence/desktop-after-3.jpg) | **0** | **0** |

## Analisis

- **SEO membaik:** median naik dari 83 ke 100 pada mobile dan desktop. Audit after meluluskan meta description dan robots.txt; endpoint robots.txt juga sudah mengembalikan teks yang valid.
- **Performance median:** mobile naik 3 poin (97 ke 100), desktop naik 10 poin (90 ke 100). Speed Index median turun dari 4.3 s ke 2.2 s pada mobile dan dari 1.7 s ke 0.8 s pada desktop.
- **LCP:** median mobile berubah dari 1.127 s ke 1.146 s (+0.019 s), sedikit lebih lambat; desktop membaik dari 0.486 s ke 0.317 s (-0.169 s). Perubahan kecil pada mobile dapat berada dalam variasi pengukuran.
- **TBT median tetap 0 ms** pada kedua preset.
- **CLS membaik tajam:** mobile turun dari 0.051 ke 0; desktop dari 0.168 ke median 0.000894, jauh di bawah ambang baik 0.1. `<main>` tidak lagi muncul sebagai elemen yang bergeser pada desktop; dua run hanya mencatat pergeseran sangat kecil sekitar 0.0009, dan satu run tidak mencatat CLS.
- Accessibility tetap 100 pada semua run; skor otomatis ini bukan pengganti pengujian keyboard/manual.
