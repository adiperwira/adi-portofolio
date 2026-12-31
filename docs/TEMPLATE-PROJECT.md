# Template Detail Project Portfolio

Duplikasikan file ini untuk setiap proyek, misalnya `PROJECT-NATA-ASSET.md`, lalu isi bagian bertanda `[isi]`. Boleh diisi dalam bahasa Indonesia; naskah final bisa diselaraskan dengan bahasa Inggris yang dipakai website.

Template ini adalah lembar pengumpulan konten. Mengisi Markdown ini **belum otomatis mengubah website**. Konten akhirnya dimasukkan ke `PORTFOLIO_DATA.projects` di `src/data/site.ts`.

## 1. Identitas proyek

| Informasi | Isi | Properti website |
| --- | --- | --- |
| Nama lengkap proyek | [isi] | `title` |
| Slug unik, huruf kecil dengan tanda hubung | [contoh: nata-asset] | `slug` |
| Kategori | [contoh: ASSET & WAREHOUSE MANAGEMENT] | `category` |
| Tahun atau periode | [contoh: 2025 — PRESENT] | `year` |
| Nama perusahaan/klien atau konteks proyek | [isi; tulis Concept jika proyek konsep] | `client` |
| Peran pribadi | [contoh: System Analyst] | `role` |
| Ringkasan proyek | [1–2 kalimat: sistem ini untuk siapa dan menyelesaikan apa?] | `description` |

**Di website:** judul, kategori, tahun, ringkasan, dan gambar muncul di kartu proyek. Peran dan konteks muncul di halaman detail. Slug menjadi alamat `/projects/slug-proyek/`.

## 2. Model, kontrak, dan tools

Properti: `stack` — tampil sebagai metadata **MODELS / CONTRACTS**.

Isi 3–5 hal paling relevan yang benar-benar digunakan. Untuk System Analyst, ini boleh berupa notasi, spesifikasi, atau tools; tidak harus bahasa pemrograman.

- [contoh: BPMN 2.0]
- [contoh: OpenAPI 3.1]
- [contoh: SQL / PostgreSQL]
- [isi bila diperlukan]

## 3. Kontribusi dan deliverables

Properti: `deliverables` — tampil sebagai daftar **Deliverables / analysis artifacts**.

Tuliskan hasil kerja pribadi, bukan seluruh pekerjaan tim. Rekomendasi: 4–6 item singkat. Contoh jenis hasil kerja: BRD, FSD/SRS, flow proses, ERD, API specification, wireframe, atau skenario UAT.

- [deliverable 1]
- [deliverable 2]
- [deliverable 3]
- [deliverable 4]
- [deliverable 5, bila ada]
- [deliverable 6, bila ada]

## 4. Business problem

Properti: `challenge` — satu paragraf, sekitar 50–100 kata.

Panduan: siapa penggunanya, bagaimana proses sebelumnya berjalan, apa hambatannya, dan mengapa perlu diselesaikan?

> [Tulis masalah bisnis di sini.]

## 5. Requirements & acceptance

Properti: `requirements` — daftar kebutuhan dan kriteria yang bisa diperiksa. Rekomendasi: 4–6 item.

Tulis perilaku yang dibutuhkan beserta kondisi keberhasilannya bila diketahui. Contoh: “Petugas dapat memindai tag RFID untuk melihat detail aset yang terdaftar.”

- [kebutuhan atau kriteria 1]
- [kebutuhan atau kriteria 2]
- [kebutuhan atau kriteria 3]
- [kebutuhan atau kriteria 4]

## 6. Proposed architecture & solution

Properti: `solution` — satu paragraf, sekitar 70–140 kata.

Jelaskan pendekatan solusi: modul utama, alur pengguna/data, integrasi, aturan bisnis, dan keputusan penting. Bedakan rancangan usulan dengan sistem yang sudah diimplementasikan. Jika hanya menampilkan peta kapabilitas, sebutkan itu; tidak perlu menyajikannya sebagai arsitektur backend.

> [Tulis pendekatan dan solusi di sini.]

## 7. Validation & impact

Properti: `outcome` — satu paragraf, sekitar 40–100 kata.

Jelaskan hasil yang sudah dicapai, cara validasi, status implementasi, atau pembelajaran utama. Angka tidak wajib. Jika memakai angka, tulis dasar perbandingan dan sumbernya. Bedakan hasil aktual dengan target.

> [Tulis hasil, validasi, atau status proyek di sini.]

Catatan sumber angka, bila ada (untuk penyusunan konten; tidak otomatis tampil):

- Metrik: [isi]
- Sebelum → sesudah: [isi]
- Periode pengukuran/sumber: [isi]
- Status: [aktual / target / belum diukur]

## 8. Gambar utama / mockup

| Informasi | Isi | Properti website |
| --- | --- | --- |
| File atau URL gambar utama | [contoh: /images/nata-asset-mockup.webp] | `image` |
| Deskripsi gambar untuk aksesibilitas | [jelaskan tampilan dan perangkatnya] | `alt` |

Simpan file lokal di `public/images/`, tetapi tulis path di data sebagai `/images/nama-file.webp` tanpa `public`. URL HTTPS juga bisa dipakai.

Rekomendasi: mockup landscape 16:9, lebar sekitar 1600 px, format WebP yang dikompresi. Pastikan gambar tetap cukup jelas ketika diperkecil.

Jika `image` diisi, gambar tersebut dipakai di kartu dan hero halaman detail. Jika `image: ''`, website memakai diagram dari bagian berikut sebagai penggantinya.

## 9. Diagram utama sebagai pengganti gambar

Properti: `diagram`. Tetap sertakan objek ini dalam data. Diagram utama hanya ditampilkan ketika `image` kosong.

- Label diagram (`label`): [contoh: NATA ASSET / CAPABILITY OVERVIEW]
- Keterangan bawah (`caption`): [contoh: SIMPLIFIED CAPABILITY MAP]

Komponen diagram saat ini menyediakan enam posisi node tetap: tiga di atas dan tiga di bawah. Gunakan enam nama singkat agar layout tetap rapi. Untuk diagram lebih kompleks, gunakan gambar ekspor di galeri.

| Indeks | Nama node |
| --- | --- |
| 0 | [isi] |
| 1 | [isi] |
| 2 | [isi] |
| 3 | [isi] |
| 4 | [isi] |
| 5 | [isi] |

Hubungan antar-node, memakai indeks mulai dari 0:

- [contoh: 0 → 1]
- [contoh: 1 → 2]
- [isi]

Contoh data: `edges: [[0, 1], [1, 2], [2, 3]]`. Garis pada komponen bersifat ilustratif; jelaskan arah dan makna hubungan melalui nama node/keterangan.

## 10. Galeri screenshot / mockup tambahan

Properti: `gallery` dan `galleryAlts`.

| Urutan | File atau URL gambar | Deskripsi gambar |
| --- | --- | --- |
| 1 | [isi] | [isi] |
| 2 | [isi] | [isi] |
| 3, bila perlu | [isi] | [isi] |

Jumlah dan urutan `galleryAlts` harus sama dengan `gallery`. Jika tidak ada gambar tambahan, gunakan `gallery: []` dan `galleryAlts: []`.

## 11. Galeri diagram otomatis — opsional

Properti: `artifacts`. Diagram ini tampil sebelum screenshot dalam galeri. Jika tidak digunakan, isi `artifacts: []`.

Duplikasikan format berikut untuk setiap diagram:

- Label: [contoh: BPMN / APPROVAL LIFECYCLE]
- Tipe: [pilih `flow` atau `entity`]
- Enam node: [isi berurutan dari indeks 0 hingga 5]
- Hubungan: [contoh: 0 → 1, 1 → 2, 2 → 3]

Gunakan format label `JENIS / NAMA DIAGRAM`. Bagian setelah ` / ` menjadi judul di dalam diagram. Tipe `flow` menampilkan gaya alur sederhana; tipe `entity` menampilkan gaya entitas sederhana. Keduanya bukan renderer BPMN/ERD formal. Untuk notasi lengkap, unggah gambar diagram ke galeri.

## 12. Informasi tambahan untuk penyusunan konten — opsional

Bagian ini belum memiliki field/tampilan khusus di website. Isilah sebagai konteks; jangan menambahkannya ke objek TypeScript dengan harapan langsung muncul.

- Website atau demo: [isi]
- Link repository: [isi]
- Ukuran tim dan kolaborator: [isi]
- Pembagian kontribusi pribadi dan tim: [isi]
- Detail yang perlu disamarkan sebelum dipublikasikan: [isi]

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
