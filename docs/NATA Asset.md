# NATA Asset — Detail Proyek

## 1. Identitas proyek

| Informasi | Isi | Properti website |
| --- | --- | --- |
| Nama lengkap proyek | NATA Asset | `title` |
| Slug unik, huruf kecil dengan tanda hubung | nata-asset | `slug` |
| Kategori | ASSET & WAREHOUSE MANAGEMENT | `category` |
| Tahun atau periode | 2025 — PRESENT | `year` |
| Nama perusahaan/klien atau konteks proyek | Nusapala Group & PT BAC | `client` |
| Peran pribadi | System Analyst | `role` |
| Ringkasan proyek | Menyatukan pencatatan aset dan administrasi gudang yang sebelumnya berjalan terpisah. | `description` |

**Di website:** judul, kategori, tahun, ringkasan, dan gambar muncul di kartu proyek. Peran dan konteks muncul di halaman detail. Slug menjadi alamat `/projects/slug-proyek/`.

## 2. Model, kontrak, dan alat bantu

Properti: `stack` — tampil sebagai metadata **MODELS / CONTRACTS**.

Isi 3–5 hal paling relevan yang benar-benar digunakan. Untuk System Analyst, ini boleh berupa notasi, spesifikasi, atau tools; tidak harus bahasa pemrograman.

MODELS / CONTRACTS
- UML / PlantUML — memodelkan alur bisnis dan integrasi, termasuk alur registrasi linen ke LMS BAC. Referensi: [diagram integrasi LMS (line 1)](/Users/adi/Documents/Nusapala Berkah Autonomous /Nata AMS/ams-be/docs/usecase.wsd:1).
- REST API / Swagger 2.0 — mendokumentasikan endpoint, parameter, dan struktur respons API. Referensi: [swagger.yaml (line 10499)](/Users/adi/Documents/Nusapala Berkah Autonomous /Nata AMS/ams-be/docs/swagger.yaml:10499).
- SQL / PostgreSQL — menelusuri relasi data pengadaan, registrasi RFID, dan pengeluaran barang. Referensi: [migrasi database](/Users/adi/Documents/Nusapala Berkah Autonomous /Nata AMS/ams-be/db/migrations).
- Grafana / Loki — menelusuri log transaksi dan mendiagnosis masalah integrasi LMS. Referensi: [konfigurasi observability (line 45)](/Users/adi/Documents/Nusapala Berkah Autonomous /Nata AMS/ams-be-main/observability/README.md:45).

## 3. Kontribusi dan deliverables

Properti: `deliverables` — tampil sebagai daftar **Deliverables / analysis artifacts**.

deliverables:
  - FSD integrasi Accurate Online (OAuth), mencakup alur koneksi, kebutuhan fungsional, dan acceptance criteria.
  - FSD integrasi LMS BAC, mencakup pemetaan data RFID, aturan per perusahaan, dan penanganan kegagalan sinkronisasi.
  - Activity diagram PlantUML untuk alur integrasi LMS BAC, diagnostik log sistem, dan penyimpanan file ke cloud.
  - Dokumentasi skema dan relasi database untuk E-Katalog, pengadaan, penerimaan, dan registrasi barang.
  - FSD pembaruan log sistem dan cloud storage, dilengkapi skenario penerimaan Given–When–Then.
  - Analisis selisih pengiriman RFID ke LMS: rekonsiliasi 200 tag dan identifikasi 79 tag yang tidak masuk antrean karena referensi PO asal kosong.

## 4. Business problem

Properti: `challenge` — satu paragraf, sekitar 50–100 kata.

Di NATA Asset, pemohon barang, tim GA dan Purchasing, serta petugas gudang menangani tahap yang berbeda, mulai dari permintaan hingga pengeluaran barang. Sebagian pengajuan dan persetujuan juga berjalan di Manpro, sehingga pengguna harus mencatat ulang informasi dan tidak selalu jelas sistem mana yang menjadi acuan. Untuk linen RFID, barang yang sudah dipindai dan tercatat keluar di NATA belum tentu masuk ke LMS BAC. Proses ini perlu diperjelas agar tim bisa menelusuri asal barang, mengetahui status pengirimannya, dan menangani selisih tanpa mengirim ulang data yang sudah berhasil.

## 5. Requirements & acceptance

Properti: `requirements` — daftar kebutuhan dan kriteria yang bisa diperiksa. Rekomendasi: 4–6 item.

- Pemohon dapat mengajukan barang dari E-Katalog dan melihat status permintaannya setelah diproses.
- Purchasing dan petugas gudang dapat menelusuri hubungan Permintaan Barang, PR, PO, penerimaan, dan registrasi untuk barang yang berasal dari pengadaan.
- Petugas gudang dapat memindai Tag ID RFID saat pengeluaran. Tag yang berhasil dipindai tercatat pada detail transaksi dengan status Sudah Scan.
- Pengeluaran RFID bertipe transfer_to_warehouse membuat antrean LMS BAC hanya jika konfigurasi integrasi perusahaan aktif dan detail PO asal dapat ditelusuri.
- Tag yang tidak memiliki referensi detail PO dicatat sebagai MISSING_PO_LINEAGE dan tidak ikut dalam payload pengiriman. Petugas dapat membedakannya dari tag yang sudah dikirim tetapi ditolak LMS.

## 6. Proposed architecture & solution

Properti: `solution` — satu paragraf, sekitar 70–140 kata.

NATA Asset digunakan untuk mencatat alur operasional dari E-Katalog dan Permintaan Barang hingga pengadaan, penerimaan, registrasi, dan pengeluaran. Untuk mengurangi input ganda, pembagian tanggung jawab antara NATA dan Manpro diusulkan untuk ditetapkan per tahap, termasuk sistem yang menjadi acuan untuk pengajuan dan persetujuan. Pada backend yang sudah tersedia, pengeluaran RFID yang memenuhi syarat membuat antrean LMS BAC berdasarkan detail PO asal. Worker mengirim data dari antrean secara terpisah, sedangkan tag yang tidak memiliki referensi PO dicatat sebagai masalah integrasi. Pendekatan ini memisahkan keberhasilan pengeluaran di NATA dari keberhasilan pengiriman ke LMS. Koneksi Accurate Online melalui OAuth didokumentasikan sebagai rancangan terpisah, bukan sebagai klaim bahwa sinkronisasi akuntansi sudah berjalan di produksi.

## 7. Validation & impact

Properti: `outcome` — satu paragraf, sekitar 40–100 kata.

Saya memvalidasi alur LMS BAC dengan mencocokkan Tag ID pada ekspor detail pengeluaran, payload antrean, dan catatan masalah integrasi. Dalam satu transaksi berisi 200 tag berstatus Sudah Scan, 121 tag tercatat dalam antrean berstatus SENT, sedangkan 79 tag tidak masuk antrean karena referensi detail PO kosong. Hasil ini membedakan masalah kelengkapan data di NATA dari kegagalan pengiriman ke LMS dan menjadi dasar audit referensi PO sebelum pengeluaran berikutnya. Dampak pengurangan input ganda antara NATA dan Manpro belum diukur.

Catatan sumber angka:
- Metrik: Rekonsiliasi Tag ID untuk satu transaksi pengeluaran.
- Dasar perbandingan: 200 tag dipindai = 121 tercatat dikirim + 79 tidak masuk antrean. Ini bukan perbandingan sebelum–sesudah.
- Sumber: Ekspor item_issuance_product_detail, company_integration_outboxes, dan company_integration_issues.
- Status: Aktual berdasarkan ekspor AMS; keberadaan setiap tag di LMS belum diverifikasi.

## 8. Diagram utama / mockup

```yaml
image: ''
alt: ''

diagram:
  label: 'NATA ASSET / ALUR PENGADAAN DAN INVENTARIS'
  caption: 'ALUR RINGKAS: DARI PEMILIHAN BARANG HINGGA PENGELUARAN'
  nodes:
    - 'E-Katalog'
    - 'Permintaan Barang'
    - 'PR / PO'
    - 'Penerimaan'
    - 'Registrasi QR / RFID'
    - 'Pengeluaran'
  edges: [[0, 1], [1, 2], [2, 3], [3, 4], [4, 5]]

gallery: []
galleryAlts: []

artifacts:
  - label: 'FLOW / INTEGRASI RFID KE LMS BAC'
    type: 'flow'
    nodes:
      - 'Scan RFID'
      - 'Simpan Pengeluaran'
      - 'Cek Referensi PO'
      - 'Antrean LMS'
      - 'Kirim ke LMS'
      - 'Catat PO Hilang'
    edges: [[0, 1], [1, 2], [2, 3], [3, 4], [2, 5]]
```



## 9. Informasi tambahan untuk penyusunan konten — opsional

Bagian ini belum memiliki field/tampilan khusus di website. Isilah sebagai konteks; jangan menambahkannya ke objek TypeScript dengan harapan langsung muncul.

- Website atau demo: nata.nusapalagroup.com
- Ukuran tim dan kolaborator: 5–7 orang
- Kontribusi pribadi dan tim: Tonjolkan analisis alur bisnis, penyusunan FSD dan kriteria penerimaan, pemetaan relasi data, serta rekonsiliasi RFID. Jangan klaim implementasi backend atau frontend sebagai kontribusi pribadi jika dikerjakan oleh tim.
- Yang perlu disamarkan: Tag RFID asli, kode transaksi, identitas pengguna dan vendor, harga, URL internal, serta detail log produksi. Gunakan data sintetis untuk screenshot atau mockup publik.

## Kerangka data untuk `site.ts`

Tambahkan satu objek berikut ke array `PORTFOLIO_DATA.projects`. Ganti placeholder dengan jawaban di atas. Ini kerangka, bukan konten siap publikasi.

```ts
{
  slug: 'nama-proyek',
  title: 'Nama Proyek',
  category: 'KATEGORI PROYEK',
  year: '2025 — PRESENT',
  description: '[Ringkasan singkat proyek]',
  image: '/images/nama-proyek-mockup.webp',
  alt: '[Deskripsi gambar utama]',
  role: '[Peran pribadi]',
  stack: ['[Model / kontrak / tool 1]', '[Model / kontrak / tool 2]'],
  client: '[Perusahaan atau konteks]',
  deliverables: [
    '[Hasil kerja 1]',
    '[Hasil kerja 2]',
    '[Hasil kerja 3]',
    '[Hasil kerja 4]',
  ],
  challenge: '[Masalah bisnis]',
  requirements: [
    '[Kebutuhan 1]',
    '[Kebutuhan 2]',
    '[Kebutuhan 3]',
    '[Kebutuhan 4]',
  ],
  solution: '[Pendekatan dan solusi]',
  outcome: '[Hasil, validasi, atau status]',
  diagram: {
    label: 'NAMA PROYEK / CAPABILITY VIEW',
    caption: 'SIMPLIFIED CAPABILITY MAP',
    nodes: ['NODE 0', 'NODE 1', 'NODE 2', 'NODE 3', 'NODE 4', 'NODE 5'],
    edges: [[0, 1], [1, 2], [2, 3], [3, 4], [4, 5]],
  },
  gallery: [],
  galleryAlts: [],
  artifacts: [],
},
```

## Cara tampil di website

1. Objek pertama dalam `projects` menjadi highlight utama berukuran besar.
2. Urutan array menentukan urutan kartu dan navigasi Previous/Next.
3. Setiap proyek otomatis memiliki halaman `/projects/<slug>/` setelah build.
4. Judul, nomor urut, dan jumlah proyek mengikuti data secara otomatis.
5. Gambar dan diagram merupakan dua pilihan hero; gambar mengambil prioritas jika diisi.
6. Bagian deliverables, requirements, dan uraian case study tetap memiliki area tersendiri; isi kontennya agar halaman tidak terasa kosong.
7. Jika tidak memakai galeri atau artifacts, tetap sertakan array kosong. Untuk diagram dengan jumlah node/layout berbeda, perlu penyesuaian komponen atau unggah diagram sebagai gambar.

Setelah mengubah `site.ts`, jalankan `npm run dev` untuk melihat preview. Jalankan `npm run build` sebelum deployment.
