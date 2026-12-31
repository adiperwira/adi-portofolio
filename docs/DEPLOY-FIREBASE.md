# Deploy portfolio ke Firebase Hosting

## Project aktif

- Project ID: `gema-adi-porto-8fbde`
- Website: https://gema-adi-porto-8fbde.web.app/
- Folder ini sudah terhubung melalui `.firebaserc`.
- Untuk update: `nvm use 22`, lalu `firebase deploy --only hosting`.
- Bagian pembuatan project di bawah hanya diperlukan jika ingin memakai project lain.

Website ini menggunakan Astro statis. Konfigurasi `firebase.json` sudah menunjuk ke `dist/`, mempertahankan halaman detail sebagai halaman terpisah, dan menjalankan build sebelum deploy. Tidak perlu menjalankan ulang `firebase init`, mengaktifkan App Hosting, atau menambahkan SDK Firebase ke website.

## Persiapan

```bash
nvm use 22
npm install
npm install -g firebase-tools
firebase login
```

## Buat project baru

Buat project di https://console.firebase.google.com/ menggunakan paket Spark. Google Analytics boleh dilewati untuk portfolio ini. Catat Project ID yang diberikan Firebase.

Atau gunakan CLI setelah login. Ganti `PROJECT_ID_UNIK` dengan ID yang tersedia, bukan nama tampilan:

```bash
firebase projects:create PROJECT_ID_UNIK --display-name "Adi's Porto"
firebase use --add PROJECT_ID_UNIK
```

Pada pilihan alias, gunakan `default`. Perintah tersebut akan membuat `.firebaserc` yang menghubungkan folder ini ke project Firebase.

## Deploy

```bash
npm run check
firebase deploy --only hosting
```

Build dijalankan otomatis sebelum deploy. Alamat hosting akan ditampilkan setelah berhasil, umumnya `https://PROJECT_ID.web.app`.

Deploy ini hanya mengubah Hosting, bukan database atau layanan lain. Untuk update berikutnya, edit website lalu jalankan kembali `firebase deploy --only hosting`. Push GitHub saja belum otomatis melakukan deployment Firebase.

Referensi resmi: https://firebase.google.com/docs/hosting/quickstart
