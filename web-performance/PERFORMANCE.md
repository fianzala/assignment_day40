# Laporan Web Performance - Audit Baseline

> Audit ini merekam kondisi deployment saat ini. Tidak ada perubahan performa atau deployment versi sesudah optimasi dalam pengujian ini, jadi angka `after` dan delta belum tersedia. Jangan menyimpulkan peningkatan before/after dari hasil baseline saja.

## Informasi Audit

| Parameter | Keterangan |
| :--- | :--- |
| **Project** | Toko Silent Majority (React storefront) |
| **Repository yang diminta** | [fianzala/assignment_day40](https://github.com/fianzala/assignment_day40) |
| **Status repository** | Kosong saat diperiksa pada 20 Desember 2026; belum ada file atau commit pada branch default yang dapat dicocokkan dengan deployment. |
| **Stack lokal** | React 19, React Router 7, Vite 8, Tailwind CSS 4 |
| **Route yang diaudit** | `/` (beranda) |
| **Deployment yang diaudit** | [https://fian-dibimbing-day35.netlify.app/](https://fian-dibimbing-day35.netlify.app/) |
| **Build** | Deployment production Netlify; hubungan deployment ini dengan repository Day 40 belum dapat diverifikasi. |
| **Browser / Lighthouse** | Chrome 159.0.8154.59 / Lighthouse 13.9.1 |
| **Perangkat / mode** | Preset mobile dan desktop Lighthouse, Navigation, simulated throttling |
| **Kategori** | Performance, Accessibility, SEO |
| **Tanggal dan waktu** | 20 Desember 2026, sekitar 19:06-19:24 WIB |
| **Sesi** | Pengunjung publik, tanpa login. Produk favorit dimuat dari Fake Store API. |

Audit dijalankan tiga kali per preset (tiga mobile dan tiga desktop) pada URL yang sama. Halaman yang diuji menampilkan hero beranda dan tiga produk favorit setelah data selesai dimuat.

## Reproduksi Audit Mobile

Jalankan dari folder `web-performance`:

```powershell
npm exec --yes --package=lighthouse -- lighthouse `
  https://fian-dibimbing-day35.netlify.app/ `
  --chrome-path="C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --form-factor=mobile `
  --throttling-method=simulate `
  --only-categories=performance,accessibility,seo `
  --output=html `
  --output-path=.\audit\mobile.html
```

## Reproduksi Audit Desktop

Gunakan preset desktop agar screen emulation sesuai dengan form factor:

```powershell
npm exec --yes --package=lighthouse -- lighthouse `
  https://fian-dibimbing-day35.netlify.app/ `
  --chrome-path="C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --preset=desktop `
  --throttling-method=simulate `
  --only-categories=performance,accessibility,seo `
  --output=html `
  --output-path=.\audit\desktop.html
```

Untuk menjalankan build lokal dari folder `web-performance`, gunakan script yang tersedia di `package.json` (tidak ada script `start`):

```bash
npm ci
npm run build
npm run preview
```

Buka URL yang dicetak Vite Preview (umumnya `http://localhost:4173/`) dan audit route `/`.

## Hasil Baseline

### Mobile: skor kategori

| Run | Performance | Accessibility | SEO |
| :--- | :---: | :---: | :---: |
| [baseline-1](./audit/before-1.html) | 97 | 100 | 83 |
| [baseline-2](./audit/before-2.report.html) | 100 | 100 | 83 |
| [baseline-3](./audit/before-3.report.html) | 97 | 100 | 83 |
| **Median** | **97** | **100** | **83** |

### Mobile: metrik Web Vitals

LCP dicatat dalam detik, CLS tanpa satuan, dan TBT dalam milidetik.

| Metrik | baseline-1 | baseline-2 | baseline-3 | **Median baseline** | after / delta |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **LCP (s)** | 1.15 | 1.02 | 1.13 | **1.13** | Belum diukur |
| **CLS** | 0.051 | 0.000 | 0.051 | **0.051** | Belum diukur |
| **TBT (ms)** | 0 | 2 | 0 | **0** | Belum diukur |

Bukti visual (skor kategori dan metrik): [mobile-before-1.jpg](./audit/evidence/mobile-before-1.jpg), [mobile-before-2.jpg](./audit/evidence/mobile-before-2.jpg), [mobile-before-3.jpg](./audit/evidence/mobile-before-3.jpg).

### Desktop: skor kategori

| Run | Performance | Accessibility | SEO |
| :--- | :---: | :---: | :---: |
| [desktop-1](./audit/desktop-1.report.html) | 87 | 100 | 83 |
| [desktop-2](./audit/desktop-2.report.html) | 90 | 100 | 83 |
| [desktop-3](./audit/desktop-3.report.html) | 93 | 100 | 83 |
| **Median** | **90** | **100** | **83** |

### Desktop: metrik Web Vitals

| Metrik | desktop-1 | desktop-2 | desktop-3 | **Median baseline** | after / delta |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **LCP (s)** | 0.58 | 0.49 | 0.26 | **0.49** | Belum diukur |
| **CLS** | 0.168 | 0.168 | 0.169 | **0.168** | Belum diukur |
| **TBT (ms)** | 26 | 0 | 0 | **0** | Belum diukur |

Bukti visual (skor kategori dan metrik): [desktop-before-1.jpg](./audit/evidence/desktop-before-1.jpg), [desktop-before-2.jpg](./audit/evidence/desktop-before-2.jpg), [desktop-before-3.jpg](./audit/evidence/desktop-before-3.jpg).

Enam laporan Lighthouse tersimpan di folder [`audit/`](./audit/). File JSON untuk inspeksi metrik terstruktur: [mobile-2](./audit/before-2.report.json), [mobile-3](./audit/before-3.report.json), [desktop-1](./audit/desktop-1.report.json), [desktop-2](./audit/desktop-2.report.json), dan [desktop-3](./audit/desktop-3.report.json). Gambar JPG tersimpan di [`audit/evidence/`](./audit/evidence/).

## Temuan dan Tindak Lanjut

### Performance

- **Mobile:** median LCP **1.13 s**, CLS **0.051**, dan TBT **0 ms**. CLS berada di bawah ambang “baik” 0.1.
- **Desktop:** median LCP **0.49 s** dan TBT **0 ms**, tetapi median CLS **0.168** melampaui ambang “baik” 0.1. Perlu investigasi layout shift di desktop sebelum menyatakan hasil CLS baik.
- Speed Index mobile berkisar **2.9-4.3 s**; desktop berkisar **0.6-2.6 s**. Angka mobile dan desktop tidak untuk dibandingkan langsung karena preset dan kondisi emulasinya berbeda.
- Penyebab CLS desktop belum dipastikan dari ringkasan audit; periksa trace Lighthouse sebelum mengaitkannya dengan elemen tertentu. Variasi antarrun juga dapat dipengaruhi pemuatan data/API dan kondisi pengukuran.
- **Perbaikan yang diterapkan:** tidak ada. Ini adalah pengukuran baseline, bukan pengukuran sesudah optimasi.

### Accessibility dan SEO

- Accessibility mendapat skor **100** pada seluruh run mobile dan desktop. Ini hasil audit otomatis dan bukan pengganti pemeriksaan keyboard/manual.
- SEO mendapat skor **83** pada seluruh run. Lighthouse melaporkan:
  1. **Meta description tidak tersedia.** Tambahkan deskripsi halaman yang relevan pada metadata HTML.
  2. **`/robots.txt` tidak valid.** Pada deployment, URL tersebut mengembalikan HTML aplikasi (SPA fallback), bukan file robots.txt; Lighthouse menemukan 14 baris yang tidak dapat dipahami. Tambahkan file robots.txt yang valid dan pastikan route itu tidak ditulis ulang menjadi `index.html`.
- Judul dokumen yang terlihat pada deployment adalah `api-store-integration`; pertimbangkan judul yang mencerminkan nama toko.

### Validasi fungsional

Beranda dan daftar produk tampil pada deployment, termasuk tiga kartu produk favorit. Alur interaksi lengkap, navigasi keyboard manual, dan SEO crawler di luar audit Lighthouse belum diuji. Catat pemeriksaan tersebut sebelum menyatakan semuanya lulus.

## Perbandingan Sesudah Optimasi

Belum ada hasil sesudah optimasi: belum ada versi optimasi yang di-deploy dan diaudit. Karena repository GitHub yang diberikan masih kosong, commit baseline/akhir dan hubungan source dengan deployment juga belum dapat diverifikasi. Setelah source diunggah dan optimasi di-deploy, jalankan tiga audit ulang untuk preset mobile dan tiga untuk desktop dengan route serta kategori yang sama; kemudian isi hasil `after` dan delta. Jangan mengganti nilai kosong dengan estimasi.

## Checklist Pengumpulan

- [ ] Isi repository dengan source dan pastikan commit yang digunakan dapat ditelusuri.
- [x] Tiga laporan Lighthouse baseline mobile dan tiga desktop disimpan di `audit/`.
- [x] Enam bukti visual metrik JPG ditautkan pada tabel baseline.
- [ ] Deploy versi sesudah optimasi dan simpan tiga laporan `after` untuk masing-masing preset.
- [ ] Pastikan route, perangkat, throttling, kategori, dan kondisi data sama pada seluruh audit.
- [ ] Isi median dan delta after berdasarkan laporan aktual.
- [ ] Lengkapi pengujian interaksi, keyboard, serta crawlability secara manual.
