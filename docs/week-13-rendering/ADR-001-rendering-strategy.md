# ADR-001: Pemilihan Strategi Rendering Modern

- **Tanggal:** 2026-12-14
- **Penyusun:** Afdalil Muawal — NIM: 60900124082
- **Proyek / Repositori:** TokoKampus Rendering Lab — [tautan GitHub setelah publikasi]

## 1. Context (Konteks & Permasalahan)

TokoKampus adalah sample project e-commerce berbasis Next.js App Router untuk membandingkan CSR, SSR, SSG, ISR, serta SSR dengan Streaming. Halaman publik seperti beranda/katalog membutuhkan HTML yang mudah diindeks dan pemuatan awal yang baik. Sementara itu, keranjang dan dashboard (sebagai rancangan halaman aplikasi) lebih membutuhkan interaktivitas dan data personal. Data stok/harga perlu divalidasi dengan sumber data terbaru.

### Ringkasan Kebutuhan Aplikasi

- **Jenis aplikasi:** E-commerce / toko online (sample lab).
- **Kebutuhan SEO:** Tinggi untuk beranda, katalog, dan detail produk publik; rendah untuk keranjang, checkout personal, dan dashboard terautentikasi.
- **Karakteristik data:** Informasi deskriptif produk relatif periodik; harga/stok dapat berubah dan perlu validasi saat transaksi; keranjang dan state pengguna bersifat dinamis.

### Temuan Baseline Profiling

Screenshot Performance CSR dari pengguna telah diperiksa, menunjukkan INP 300 ms pada panel Insights tanggal 14 Desember 2026, dan telah disimpan sebagai `./baseline-profiling/performance-flamechart-csr.png`. Screenshot Lighthouse CSR juga tersedia sebagai `./baseline-profiling/lighthouse-baseline-csr.png`. Nilai berikut berasal dari bukti Lighthouse, Network, dan Performance yang tersedia. Rute lain tidak diberi nilai INP karena bukti interaksi belum tersedia.

| Halaman / Rute | Strategi | LCP (s) | INP (ms) | CLS | Hambatan / catatan |
|---|---|---:|---:|---:|---|
| `/baseline-csr` | CSR | 1,5 | **300** | 0,121 | Panel Insights pada rekaman Performance 14 Desember 2026 menampilkan INP 300 ms; breakdown tertutup sehingga penyebab rinci belum dapat dipastikan. |
| `/ssg` | SSG | 1,6 | Belum terverifikasi | 0 | Konten statis; tidak ada angka INP yang dapat diverifikasi pada bukti rute ini. |
| `/isr` | ISR | 1,2 | Belum terverifikasi | 0 | Hasil LCP terendah di antara empat strategi utama; cache perlu dikelola agar data tidak usang. |
| `/ssr` | SSR | 1,6 | Belum terverifikasi | 0 | Network Timing menunjukkan waiting for server response 984,59 ms; Lighthouse awal mencatat TBT 420 ms. |
| `/streaming` | SSR + Streaming | 1,0 | Tidak representatif* | 0* | Lighthouse awal mencatat TBT 90 ms; Network waiting 587,76 ms dan content download sekitar 1,29 s. |

*Catatan:* LCP/CLS/TBT berasal dari Lighthouse awal 7 Desember 2026; INP CSR 300 ms berasal dari rekaman Performance 14 Desember 2026; INP rute lain belum tersedia; TTFB berasal dari Network Timing 7 Desember 2026. Angka tersebut berasal dari sesi/alat berbeda dan tidak setara sebagai satu pengukuran simultan. Screenshot trace Streaming menampilkan 3 ms pada range terpilih dan CLS 0; angka 3 ms tidak dipakai sebagai INP representatif. TBT bukan INP. Pengukuran lapangan INP dari pengguna nyata (field data) tidak tersedia.

## 2. Decision (Keputusan Arsitektur)

Dipilih pendekatan hybrid. Pemetaan di bawah merupakan rekomendasi arsitektur untuk aplikasi e-commerce; README sample project hanya membuktikan rute eksperimen, bukan bahwa seluruh rute bisnis berikut sudah diimplementasikan.

| Halaman / Rute konseptual | Strategi | Teknik pendukung |
|---|---|---|
| Beranda `/` | SSG | Static generation, CDN caching, optimasi gambar dan aset. |
| Katalog `/products` | ISR | Revalidation berkala, cache halaman/data, invalidasi saat katalog berubah. |
| Detail `/products/[id]` | ISR | Revalidation berkala atau on-demand setelah perubahan harga/deskripsi; validasi stok saat transaksi. |
| Keranjang `/cart` | CSR untuk state interaktif | Client-side state/data cache; validasi total dan stok di server. |
| Dashboard `/dashboard` | CSR untuk UI terautentikasi (atau server components untuk data sensitif) | Autentikasi/otorisasi server, code splitting, cache sesuai identitas pengguna. |
| Checkout `/checkout` | SSR untuk data transaksi + Streaming bila komponen dapat ditunda | Validasi server, streaming komponen non-kritis, jangan cache data transaksi personal secara publik. |

Eksperimen sample yang benar-benar tercantum di README: `/baseline-csr`, `/ssg`, `/isr`, `/ssr`, dan `/streaming`. Streaming diperlakukan sebagai teknik tambahan di atas SSR, bukan sebagai pengganti kategori rendering dasar.

## 3. Justification (Justifikasi Metrik & Arsitektur)

1. **Beranda menggunakan SSG.** HTML tersedia sebelum request dan dapat disajikan dari CDN. Ini sesuai untuk konten publik yang jarang berubah serta mendukung SEO. Hasil Lighthouse SSG mencatat LCP 1,6 s dan CLS 0; kebutuhan konten stabil serta SEO mendukung pemilihannya.
2. **Katalog dan detail produk menggunakan ISR.** Hasil Lighthouse ISR mencatat LCP 1,2 s dan CLS 0. Strategi ini sesuai untuk konten publik yang perlu diindeks namun berubah periodik. Harga dan stok tetap harus divalidasi ulang di server saat checkout; cache bukan sumber kebenaran transaksi.
3. **Keranjang menggunakan CSR untuk interaksi.** Keranjang sering berubah akibat klik pengguna dan tidak memerlukan SEO. Baseline CSR mencatat CLS 0,121 dan INP 300 ms pada rekaman Performance 14 Desember 2026. Karena bagian INP breakdown tertutup, penyebab rinci latensi belum diketahui. Implementasi perlu meninjau event handler dan pekerjaan main thread, mengurangi JavaScript yang tidak diperlukan, serta menyediakan ruang untuk elemen dinamis. Pengujian CSR ini adalah baseline eksperimen, bukan jaminan bahwa semua implementasi CSR akan memiliki nilai yang sama.
4. **Dashboard menggunakan UI klien dengan batas keamanan server.** Dashboard personal memerlukan interaksi dan pembaruan state. Data sensitif tetap harus diambil dan diotorisasi di server; CSR tidak boleh menjadi mekanisme keamanan.
5. **Checkout menggunakan SSR dan dapat memakai Streaming.** Checkout membutuhkan validasi data terbaru dan sesi pengguna. SSR sesuai untuk mengambil data berdasarkan request. Streaming dapat mempercepat tampilan bagian utama, tetapi validasi pembayaran/stok harus tetap diselesaikan sebelum transaksi diterima. Eksperimen Streaming mencatat LCP awal 1,0 s dan TBT 90 ms; screenshot Performance trace menunjukkan CLS 0 dan anotasi 3 ms pada range terpilih, bukan pengukuran INP representatif.

## 4. Consequences (Konsekuensi & Mitigasi)

### Dampak positif

- SSG/ISR mengurangi kebutuhan render server pada setiap request halaman publik dan mendukung SEO.
- CSR memberi fleksibilitas interaksi pada keranjang dan dashboard.
- SSR memungkinkan data dinamis diproses sesuai request pengguna.
- Streaming dapat menampilkan bagian UI lebih awal sementara komponen non-kritis diselesaikan.

### Dampak negatif (Trade-off) dan mitigasi

- **Risiko: cache ISR menyajikan informasi produk yang belum terbaru.**  
  **Mitigasi:** atur interval revalidation sesuai kebutuhan, lakukan on-demand revalidation ketika produk berubah, dan validasi harga/stok di server saat checkout.
- **Risiko: CSR menambah beban JavaScript dan pekerjaan main thread.**  
  **Mitigasi:** code splitting, lazy loading, kurangi komputasi sinkron, dan ukur interaksi dengan Performance.
- **Risiko: SSR meningkatkan TTFB dan beban server.**  
  **Mitigasi:** optimalkan query, paralelkan pengambilan data yang independen, dan cache data yang aman untuk di-cache.
- **Risiko: Streaming menambah kompleksitas loading state dan urutan konten.**  
  **Mitigasi:** gunakan Suspense secara terencana, tetapkan fallback yang stabil, dan jangan menunda konten penting.
- **Risiko: data personal/transaksi salah tersaji akibat cache bersama.**  
  **Mitigasi:** hindari public caching untuk data personal, terapkan otorisasi server, dan validasi ulang sebelum perubahan transaksi.

## 5. Referensi & Lampiran

- Matriks perbandingan: `./matriks-perbandingan.md`
- Hasil baseline profiling: `./baseline-profiling/laporan-profiling.md`
- Screenshot lampiran yang telah diverifikasi: `./baseline-profiling/lighthouse-baseline-csr.png` dan `./baseline-profiling/performance-flamechart-csr.png`; sumber aslinya berada di `../../Screenshot pengujian/`.
- Next.js Documentation: https://nextjs.org/docs
- Next.js Incremental Static Regeneration: https://nextjs.org/docs/app/guides/incremental-static-regeneration
- Next.js Loading UI and Streaming: https://nextjs.org/docs/app/building-your-application/routing/loading-ui-and-streaming
- Web Vitals: https://web.dev/articles/vitals
