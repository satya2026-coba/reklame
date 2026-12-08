# SI Reklame Klungkung
Aplikasi pendataan dan monitoring potensi Wajib Pajak (WP) Reklame. Frontend statis dapat diunggah ke GitHub Pages; database menggunakan Google Spreadsheet melalui Google Apps Script.

## Isi paket
- `index.html` — aplikasi web (dashboard, pencarian, filter kecamatan/status kunjungan, tambah/edit/hapus, ekspor CSV).
- `config.js` — satu-satunya tempat mengatur URL koneksi backend.
- `Code.gs` — API Google Apps Script untuk membaca dan mengubah Google Spreadsheet.
- `data_awal.csv` — 86 data awal hasil pengurutan berdasarkan kecamatan dan alamat.
- `data_awal.json` — data awal untuk pratinjau saat API belum dikonfigurasi.

## A. Siapkan Google Spreadsheet
1. Buat Google Spreadsheet baru, misalnya **Database Potensi WP Reklame Klungkung**.
2. Jika ingin memuat 86 data awal, pilih **File → Import → Upload**, unggah `data_awal.csv`, lalu pilih **Replace spreadsheet** atau impor ke sheet baru. Pastikan data berada pada sheet pertama.
3. Buka **Extensions → Apps Script**.
4. Hapus kode awal, lalu salin seluruh isi file `Code.gs` ke editor Apps Script.
5. Simpan project. Pilih fungsi `setupDatabase` lalu klik **Run** dan berikan izin yang diminta. Fungsi ini akan menyiapkan/mengubah header sheet menjadi format database `DataReklame`.
6. Pastikan spreadsheet memiliki tab bernama `DataReklame` dan baris pertama berisi kolom: `id, namaReklame, alamat, kecamatan, gambarUrl, namaWP, telepon, tanggalKunjungan, keterangan`.

## B. Deploy API Apps Script
1. Di Apps Script klik **Deploy → New deployment**.
2. Pilih jenis **Web app**.
3. **Execute as:** Me.
4. **Who has access:** Anyone (atau opsi akses publik yang tersedia di akun/organisasi Anda). Jika kebijakan instansi membatasi akses publik, gunakan pengaturan yang diizinkan administrator.
5. Klik **Deploy**, berikan otorisasi, lalu salin URL Web App yang berakhiran `/exec`.

## C. Setting koneksi backend satu kali
1. Setelah Apps Script berhasil di-deploy sebagai Web App, salin URL yang berakhiran `/exec`.
2. Buka file `config.js` pada folder aplikasi.
3. Ganti `TEMPEL_URL_WEB_APP_ANDA_DI_SINI` dengan URL Web App tadi, contoh:
   `API_URL: "https://script.google.com/macros/s/ID_DEPLOYMENT/exec"`
4. Simpan file `config.js`, lalu unggah file tersebut ke repository GitHub bersama `index.html`.
5. Selesai. Semua pengguna yang membuka aplikasi dari GitHub Pages otomatis memakai backend dan Spreadsheet yang sama. Tidak perlu mengatur koneksi di browser masing-masing.

**Penting:** jika kode Apps Script diubah dan dibuat deployment baru dengan URL berbeda, perbarui URL hanya pada `config.js`, kemudian unggah ulang file tersebut.

## D. Unggah ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `si-reklame-klungkung`.
2. Unggah `index.html` dan `data_awal.json` ke root repository. Unggah `data_awal.csv` juga bila ingin menyimpan file impor sebagai arsip.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu proses publikasi. Alamat aplikasi akan muncul di halaman GitHub Pages repository.

## E. Fitur aplikasi
- Dashboard jumlah seluruh potensi WP dan ringkasan per kecamatan.
- Tabel daftar reklame dengan pencarian nama reklame, alamat, WP, telepon, dan keterangan.
- Filter kecamatan serta status kunjungan.
- Form tambah dan edit data, termasuk unggah foto langsung dari perangkat ke Google Drive (maksimal 8 MB).
- Hapus data dengan konfirmasi.
- Pengurutan otomatis berdasarkan kecamatan kemudian alamat.
- Ekspor data hasil pendataan ke CSV.

## Foto reklame
Foto tertanam dari workbook sumber telah diekstrak ke folder `assets/` dan foto utama untuk tiap baris ditautkan melalui `gambarUrl` pada `data_awal.json` dan `data_awal.csv`. Karena beberapa baris memiliki lebih dari satu foto, paket juga menyertakan file foto tambahan di folder yang sama. Foto yang sudah ditautkan akan tampil pada aplikasi saat mode data awal digunakan. Saat data diimpor ke Spreadsheet, kolom URL Gambar berisi alamat relatif `assets/...`; agar foto tampil setelah GitHub Pages dipublikasikan, nilai relatif tersebut perlu tetap dipertahankan pada repositori yang sama. Untuk foto baru, masukkan URL gambar yang dapat diakses browser pada kolom **URL Foto Reklame**. Jangan menyimpan foto/data pribadi pada repositori GitHub publik jika tidak diizinkan oleh kebijakan instansi.

## Troubleshooting
- **Data tidak termuat:** pastikan URL `/exec` benar, deployment aktif, dan akses Web App sesuai kebijakan.
- **Perubahan tidak tersimpan:** pastikan `setupDatabase()` sudah dijalankan dan tab `DataReklame` tersedia.
- **Masih tampil data awal:** periksa status koneksi di bagian atas aplikasi; jika API gagal, aplikasi beralih ke data awal sebagai pratinjau.


## Unggah foto langsung
- Pada form tambah/edit, pilih file foto dari perangkat. Tidak perlu menempelkan URL gambar.
- Foto disimpan otomatis ke folder Google Drive `SI_REKLAME_KLUNGKUNG_FOTO`; tautannya dicatat pada kolom `gambarUrl` di Spreadsheet.
- Saat pertama kali menerima unggahan, Apps Script meminta izin akses Google Drive. Pastikan akun pemilik deployment memberikan izin.
- Foto diatur `Anyone with the link – Viewer` agar dapat tampil pada halaman web. Terapkan hanya jika kebijakan pengelolaan data instansi mengizinkan.
- Batas ukuran foto 8 MB per file.
- Setelah memperbarui `Code.gs`, buat deployment versi baru atau edit deployment yang sudah ada agar backend memakai kode terbaru.
