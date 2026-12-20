# Laporan Web Performance - Before vs After

> Pengujian before dan after menggunakan dua deployment berbeda. Konfigurasi audit dibuat sama, tetapi hasil ini merupakan perbandingan observasional; perubahan skor tidak membuktikan bahwa kode saja yang menyebabkan seluruh selisih.

## Informasi Audit

| Parameter | Keterangan |
| :--- | :--- |
| **Project** | Toko Silent Majority |
| **Repository** | [fianzala/assignment_day40](https://github.com/fianzala/assignment_day40) |
| **Commit deployment** | Belum dapat diverifikasi untuk kedua deployment. |
| **Route** | `/` (beranda) |
| **Deployment before** | [https://fian-dibimbing-day35.netlify.app/](https://fian-dibimbing-day35.netlify.app/) |
| **Deployment after** | [https://assignment-day40.netlify.app/](https://assignment-day40.netlify.app/) |
| **Stack lokal** | React 19, React Router 7, Vite 8, Tailwind CSS 4 |
| **Browser / Lighthouse** | Chrome 159.0.8154.59 / Lighthouse 13.9.1 |
| **Perangkat / mode** | Preset mobile dan desktop, Navigation, simulated throttling |
| **Kategori** | Performance, Accessibility, SEO |
| **Waktu audit** | Before: 20 Desember 2026, 19:06-19:24 WIB. After: 20 Desember 2026, 20:43-20:44 WIB. |
| **Sesi/data** | Pengunjung publik tanpa login; beranda menampilkan produk dari Fake Store API. |

Audit dijalankan tiga kali per preset pada masing-masing deployment. Pada deployment after, `/robots.txt` mengembalikan status 200 dan `text/plain`; Lighthouse juga meluluskan pemeriksaan robots.txt dan meta description.

## Reproduksi Audit

Jalankan dari folder `web-performance`. URL berikut menjalankan ulang kondisi after; untuk mengulang before, ganti URL dengan deployment before di atas.

### Mobile

```powershell
npm exec --yes --package=lighthouse -- lighthouse `
  https://assignment-day40.netlify.app/ `
  --chrome-path="C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --form-factor=mobile `
  --throttling-method=simulate `
  --only-categories=performance,accessibility,seo `
  --output=html `
  --output-path=.\audit\mobile-after.html
```

### Desktop

Gunakan preset desktop agar screen emulation sesuai dengan form factor:

```powershell
npm exec --yes --package=lighthouse -- lighthouse `
  https://assignment-day40.netlify.app/ `
  --chrome-path="C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --preset=desktop `
  --throttling-method=simulate `
  --only-categories=performance,accessibility,seo `
  --output=html `
  --output-path=.\audit\desktop-after.html
```

## Hasil Mobile

### Skor kategori

| Run | Performance | Accessibility | SEO |
| :--- | :---: | :---: | :---: |
| [before-1 JPG](./audit/evidence/mobile-before-1.jpg) | 97 | 100 | 83 |
| [before-2 JPG](./audit/evidence/mobile-before-2.jpg) | 100 | 100 | 83 |
| [before-3 JPG](./audit/evidence/mobile-before-3.jpg) | 97 | 100 | 83 |
| **Median before** | **97** | **100** | **83** |
| [after-1 JPG](./audit/evidence/mobile-after-1.jpg) | 99 | 100 | 100 |
| [after-2 JPG](./audit/evidence/mobile-after-2.jpg) | 100 | 100 | 100 |
| [after-3 JPG](./audit/evidence/mobile-after-3.jpg) | 99 | 100 | 100 |
| **Median after** | **99** | **100** | **100** |
| **Δ median** | **+2** | **0** | **+17** |

### Web Vitals

LCP dalam detik, CLS tanpa satuan, TBT dalam milidetik. Klik nilai untuk membuka bukti JPG run terkait.

| Metrik | before-1 | before-2 | before-3 | **Median before** | after-1 | after-2 | after-3 | **Median after** | **Δ median** |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **LCP (s)** | [1.145](./audit/evidence/mobile-before-1.jpg) | [1.018](./audit/evidence/mobile-before-2.jpg) | [1.127](./audit/evidence/mobile-before-3.jpg) | **1.127** | [1.231](./audit/evidence/mobile-after-1.jpg) | [0.909](./audit/evidence/mobile-after-2.jpg) | [1.130](./audit/evidence/mobile-after-3.jpg) | **1.130** | **+0.003** |
| **CLS** | [0.051](./audit/evidence/mobile-before-1.jpg) | [0.000](./audit/evidence/mobile-before-2.jpg) | [0.051](./audit/evidence/mobile-before-3.jpg) | **0.051** | [0.051](./audit/evidence/mobile-after-1.jpg) | [0.054](./audit/evidence/mobile-after-2.jpg) | [0.051](./audit/evidence/mobile-after-3.jpg) | **0.051** | **0.000** |
| **TBT (ms)** | [0](./audit/evidence/mobile-before-1.jpg) | [2](./audit/evidence/mobile-before-2.jpg) | [0](./audit/evidence/mobile-before-3.jpg) | **0** | [0](./audit/evidence/mobile-after-1.jpg) | [0](./audit/evidence/mobile-after-2.jpg) | [0](./audit/evidence/mobile-after-3.jpg) | **0** | **0** |

## Hasil Desktop

### Skor kategori

| Run | Performance | Accessibility | SEO |
| :--- | :---: | :---: | :---: |
| [before-1 JPG](./audit/evidence/desktop-before-1.jpg) | 87 | 100 | 83 |
| [before-2 JPG](./audit/evidence/desktop-before-2.jpg) | 90 | 100 | 83 |
| [before-3 JPG](./audit/evidence/desktop-before-3.jpg) | 93 | 100 | 83 |
| **Median before** | **90** | **100** | **83** |
| [after-1 JPG](./audit/evidence/desktop-after-1.jpg) | 92 | 100 | 100 |
| [after-2 JPG](./audit/evidence/desktop-after-2.jpg) | 93 | 100 | 100 |
| [after-3 JPG](./audit/evidence/desktop-after-3.jpg) | 92 | 100 | 100 |
| **Median after** | **92** | **100** | **100** |
| **Δ median** | **+2** | **0** | **+17** |

### Web Vitals

| Metrik | before-1 | before-2 | before-3 | **Median before** | after-1 | after-2 | after-3 | **Median after** | **Δ median** |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **LCP (s)** | [0.578](./audit/evidence/desktop-before-1.jpg) | [0.486](./audit/evidence/desktop-before-2.jpg) | [0.255](./audit/evidence/desktop-before-3.jpg) | **0.486** | [0.503](./audit/evidence/desktop-after-1.jpg) | [0.467](./audit/evidence/desktop-after-2.jpg) | [0.497](./audit/evidence/desktop-after-3.jpg) | **0.497** | **+0.011** |
| **CLS** | [0.168](./audit/evidence/desktop-before-1.jpg) | [0.168](./audit/evidence/desktop-before-2.jpg) | [0.169](./audit/evidence/desktop-before-3.jpg) | **0.168** | [0.168](./audit/evidence/desktop-after-1.jpg) | [0.168](./audit/evidence/desktop-after-2.jpg) | [0.168](./audit/evidence/desktop-after-3.jpg) | **0.168** | **0.000** |
| **TBT (ms)** | [26](./audit/evidence/desktop-before-1.jpg) | [0](./audit/evidence/desktop-before-2.jpg) | [0](./audit/evidence/desktop-before-3.jpg) | **0** | [0](./audit/evidence/desktop-after-1.jpg) | [0](./audit/evidence/desktop-after-2.jpg) | [0](./audit/evidence/desktop-after-3.jpg) | **0** | **0** |

## Analisis

- **SEO membaik:** median naik dari 83 ke 100 pada mobile dan desktop. Audit after meluluskan meta description dan robots.txt; endpoint robots.txt juga sudah mengembalikan teks yang valid.
- **Performance meningkat 2 poin median** pada masing-masing preset. Speed Index median turun dari 4.3 s ke 2.3 s pada mobile dan dari 1.7 s ke 1.1 s pada desktop.
- **LCP tidak membaik secara berarti:** median mobile berubah dari 1.127 s ke 1.130 s (+0.003 s); desktop dari 0.486 s ke 0.497 s (+0.011 s). Selisih kecil ini dapat berada dalam variasi pengukuran.
- **TBT median tetap 0 ms** pada kedua preset.
- **CLS desktop belum membaik:** median tetap 0.168, lebih tinggi dari ambang baik 0.1. Ketiga audit after masih menandai `body > div#root > div.flex > main.mx-auto` sebagai elemen yang bergeser. Perlu investigasi lanjutan sebelum menyatakan CLS desktop baik.
- CLS mobile tetap 0.051. Nilai ini di bawah ambang baik 0.1.
- Accessibility tetap 100 pada semua run; skor otomatis ini bukan pengganti pengujian keyboard/manual.
- Karena before dan after berasal dari hostname/deployment berbeda dan commit deployment belum diverifikasi, jangan menganggap semua perbedaan sebagai dampak kode saja.

## Bukti Audit

Laporan HTML dan JSON lengkap untuk enam run after:

- Mobile: [after-1 HTML](./audit/mobile-after-1.report.html), [after-1 JSON](./audit/mobile-after-1.report.json); [after-2 HTML](./audit/mobile-after-2.report.html), [after-2 JSON](./audit/mobile-after-2.report.json); [after-3 HTML](./audit/mobile-after-3.report.html), [after-3 JSON](./audit/mobile-after-3.report.json).
- Desktop: [after-1 HTML](./audit/desktop-after-1.report.html), [after-1 JSON](./audit/desktop-after-1.report.json); [after-2 HTML](./audit/desktop-after-2.report.html), [after-2 JSON](./audit/desktop-after-2.report.json); [after-3 HTML](./audit/desktop-after-3.report.html), [after-3 JSON](./audit/desktop-after-3.report.json).

Bukti JPG before/after ditautkan langsung dari tabel metrik. File laporan HTML/JSON before tidak tersedia di folder audit saat laporan ini diperbarui; hasil baseline tetap tercatat di tabel dan bukti JPG.

## Checklist

- [x] Tiga audit before dan tiga audit after untuk mobile.
- [x] Tiga audit before dan tiga audit after untuk desktop.
- [x] Skor, metrik, median, dan delta dihitung dari hasil Lighthouse.
- [x] Enam laporan lengkap after dan enam screenshot JPG after disimpan.
- [ ] Verifikasi commit/source yang digunakan untuk deployment after.
- [ ] Uji alur pengguna, keyboard, serta crawlability secara manual.
