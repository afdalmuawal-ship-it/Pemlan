# Laporan Baseline Browser Profiling

- **Proyek:** TokoKampus Rendering Lab
- **Rute baseline:** `/baseline-csr`
- **Tanggal bukti Performance:** 14 Desember 2026
- **Catatan:** Bukti Lighthouse dan Network berasal dari pengujian awal 7 Desember 2026; bukti INP berasal dari rekaman Performance 14 Desember 2026. Angka-angka ini bukan satu sesi benchmark terkendali.

## 1. Perbandingan Hasil

| Metrik | /baseline-csr (CSR) | /ssr | Sumber |
|---|---:|---:|---|
| LCP | 1,5 s | 1,6 s | Lighthouse, 7 Desember 2026 |
| INP | 300 ms | Belum tersedia | Performance Insights, CSR, 14 Desember 2026 |
| TBT | 130 ms | 420 ms | Lighthouse, 7 Desember 2026 |
| CLS | 0,121 | 0 | Lighthouse, 7 Desember 2026 |
| TTFB | 605,36 ms | 984,59 ms | Network Timing, 7 Desember 2026 |

TBT bukan INP. Nilai INP SSR tidak tersedia pada bukti yang diperiksa sehingga tidak diisi. Nilai INP CSR diambil dari panel Insights rekaman Performance, bukan dari Lighthouse.

## 2. Rincian Performance CSR

Screenshot menunjukkan `http://localhost:3000/baseline-csr`. Panel Insights menampilkan **INP 300 ms**, **CLS 0**, dan LCP tidak ditampilkan. Untuk rentang 0–7,73 detik, ringkasan DevTools mencatat:

| Komponen | Waktu |
|---|---:|
| Scripting | 634 ms |
| System | 112 ms |
| Painting | 22 ms |
| Rendering | 12 ms |
| Total rentang | 7.731 ms |
| Main thread – localhost (1st party) | 367,8 ms |
| Main thread – unattributed | 412,5 ms |

Panel INP breakdown tidak terbuka. Karena itu, screenshot tidak membuktikan event atau fungsi spesifik yang menyebabkan INP 300 ms. Main-thread time juga bukan nilai INP atau TBT.

## 3. Bottleneck dan Mitigasi

1. **Client-side fetch menunda konten.** Panduan praktikum menyebut data baseline dimuat dari API setelah sekitar 1,5 detik. Ini berpotensi menunda konten utama/LCP. Lighthouse awal mencatat LCP 1,5 s, tetapi tidak mengukur durasi fetch secara terpisah.
2. **Banner promo terlambat berpotensi menggeser layout.** Panduan menyebut banner muncul sekitar 1,8 detik; Lighthouse CSR mencatat CLS 0,121. Mitigasi: reservasi ruang/ukuran banner sebelum konten dimuat.
3. **Pekerjaan scripting dan respons interaksi perlu ditinjau.** Performance mencatat Scripting 634 ms pada rentang 7,73 detik dan INP 300 ms. Tanpa INP breakdown, akar penyebab spesifik belum dapat dipastikan. Periksa event handler dan task terkait pada trace lanjutan.

## 4. Lampiran Bukti

**Lighthouse baseline CSR (7 Desember 2026)**

![Lighthouse Baseline CSR](./lighthouse-baseline-csr.png)

**Performance flame chart CSR (14 Desember 2026)**

![Performance Flame Chart CSR](./performance-flamechart-csr.png)

## 5. Kesimpulan

Bukti Lighthouse awal CSR menunjukkan LCP 1,5 s, TBT 130 ms, dan CLS 0,121; Network Timing mencatat TTFB 605,36 ms. Rekaman Performance tanggal 14 Desember menunjukkan INP 300 ms dan Scripting 634 ms pada rentang 7,73 detik. TTFB SSR pada pengujian Network awal tercatat 984,59 ms, tetapi nilai INP SSR belum tersedia. Untuk perbandingan yang setara, seluruh rute perlu diuji ulang dengan kondisi produksi, perangkat, throttling, dan prosedur interaksi yang sama.
