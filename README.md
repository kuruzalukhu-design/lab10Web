\# Lab10Web – Praktikum Pemrograman Web\
\
\## 1. Deskripsi Project\
\
Lab10Web merupakan project Praktikum 10 Pemrograman Web yang dikembangkan dari aplikasi CRUD praktikum sebelumnya.\
\
Project ini menggunakan PHP dan database MySQL/MariaDB. Aplikasi memiliki fitur login, menampilkan data pengguna, menambahkan data, mengedit data, dan menghapus data.\
\
Aplikasi juga menggunakan sistem routing untuk mengatur halaman yang ditampilkan berdasarkan URL.\
\
\## 2. Tujuan Praktikum\
\
\- Memahami konsep pemrograman PHP.\
\- Memahami pengelolaan data menggunakan database.\
\- Menerapkan operasi CRUD.\
\- Memahami struktur aplikasi modular.\
\- Menerapkan routing menggunakan \`index.php\`.\
\- Menggunakan \`.htaccess\` untuk URL rewrite.\
\
\## 3. Kebutuhan Perangkat\
\
Perangkat lunak yang digunakan:\
\
\- Windows 11\
\- XAMPP\
\- PHP\
\- MySQL/MariaDB\
\- Visual Studio Code\
\- Google Chrome\
\
\## 4. Instalasi Project\
\
Langkah-langkah menjalankan project:\
\
1\. Install dan jalankan XAMPP.\
2\. Aktifkan Apache dan MySQL.\
3\. Salin folder project \`lab10_php_oop\` ke dalam folder \`htdocs\`.\
4\. Buka phpMyAdmin melalui browser.\
5\. Buat atau siapkan database dengan nama \`latihan_oop\`.\
6\. Sesuaikan konfigurasi database pada file \`config/database.php\`.\
7\. Buka project melalui browser:\
\
&#x20;  \`http\://localhost/lab10_php_oop/\`\
\
\## 5. Konfigurasi Database\
\
Database yang digunakan bernama \`latihan_oop\`.\
\
Tabel utama yang digunakan adalah \`users\`, dengan kolom:\
\
\| Nama Kolom | Keterangan |\
\|---|---|\
\| id | ID pengguna |\
\| nama | Nama pengguna |\
\| email | Email pengguna |\
\| password | Password pengguna |\
\| created_at | Tanggal pembuatan data |\
\
Konfigurasi koneksi database berada pada file \`config/database.php\`.\
\
Pengaturan database lokal yang digunakan:\
\
\- Host: localhost\
\- Username: root\
\- Password: kosong (default XAMPP)\
\- Database: latihan_oop\
\
\## 6. Struktur Folder Project\
\
\`\`\`text\
lab10_php_oop/\
│\
├── assets/\
├── class/\
├── config/\
│   └── database.php\
├── helpers/\
│   └── functions.php\
├── modules/\
│   ├── auth/\
│   │   ├── login.php\
│   │   └── logout.php\
│   └── user/\
│       ├── list.php\
│       ├── add.php\
│       ├── edit.php\
│       └── delete.php\
├── sql/\
├── views/\
│   ├── dashboard.php\
│   └── 404.php\
├── templates/\
│   ├── header.php\
│   ├── sidebar.php\
│   └── footer.php\
│\
├── .htaccess\
└── index.php\
\`\`\`\
\
\## 7. Daftar Routing\
\
Routing digunakan untuk mengakses halaman aplikasi.\
\
\| Halaman | URL |\
\|---|---|\
\| Dashboard | \`index.php?page=dashboard\` |\
\| Login | \`index.php?page=login\` |\
\| Logout | \`index.php?page=logout\` |\
\| Data Pengguna | \`index.php?page=user/list\` |\
\| Tambah Pengguna | \`index.php?page=user/add\` |\
\| Edit Pengguna | \`index.php?page=user/edit&id=1\` |\
\| Hapus Pengguna | \`index.php?page=user/delete&id=1\` |\
\| Halaman 404 | \`index.php?page=admin/rahasia\` |\
\
\## 8. Fitur Aplikasi\
\
\### A. Login\
\
Digunakan untuk masuk ke dalam aplikasi menggunakan email dan password.\
\
\### B. Dashboard\
\
Menampilkan halaman utama setelah pengguna berhasil login.\
\
\### C. Data Pengguna\
\
Menampilkan seluruh data pengguna yang tersimpan di database.\
\
\### D. Tambah Pengguna\
\
Digunakan untuk menambahkan data pengguna baru.\
\
\### E. Edit Pengguna\
\
Digunakan untuk mengubah data pengguna yang sudah tersimpan.\
\
\### F. Hapus Pengguna\
\
Digunakan untuk menghapus data pengguna dari database.\
\
\### G. Routing\
\
Mengatur perpindahan halaman melalui \`index.php\` dan menggunakan whitelist route.\
\
\## 9. Hasil Pengujian\
\
Pengujian dilakukan secara langsung melalui browser.\
\
\| Pengujian | Hasil |\
\|---|---|\
\| Login | Berhasil |\
\| Menampilkan data pengguna | Berhasil |\
\| Menambahkan pengguna | Berhasil |\
\| Mengedit pengguna | Berhasil |\
\| Menghapus pengguna | Berhasil |\
\| Routing halaman | Berhasil |\
\| Halaman tidak ditemukan (404) | Berhasil |\
\
\## 10. Kendala dan Solusi\
\
\### A. Perintah PHP tidak dikenali\
\
\*\*Kendala:\*\* Terminal tidak mengenali perintah \`php\`.\
\
\*\*Solusi:\*\* Menjalankan PHP menggunakan lokasi langsung dari folder XAMPP, yaitu \`C:\xampp\php\php.exe\`.\
\
\### B. Password login tidak sesuai\
\
\*\*Kendala:\*\* Password awal tidak dapat digunakan untuk login.\
\
\*\*Solusi:\*\* Membuat password hash menggunakan fungsi \`password_hash()\` dan memperbarui password pada database.\
\
\### C. Pengujian aplikasi\
\
\*\*Kendala:\*\* Perlu memastikan setiap fitur berjalan dengan benar.\
\
\*\*Solusi:\*\* Melakukan pengujian login, tambah, tampil, edit, hapus, dan routing secara bertahap.\
\
\## 11. Kesimpulan\
\
Melalui Praktikum 10 ini, saya dapat memahami cara membangun aplikasi web menggunakan PHP dan database. Saya juga mempelajari pengelolaan data menggunakan CRUD, pengaturan routing, serta pembagian halaman aplikasi ke dalam beberapa direktori agar lebih terstruktur.\
\
Dari hasil pengujian, fitur utama aplikasi dapat berjalan dengan baik.\

## Cara menyimpan README

1. Buka folder `lab10_php_oop` di VS Code.
2. Klik kanan pada area Explorer, pilih **New File**.
3. Beri nama `README.md`.
4. Salin seluruh isi README di atas.
5. Tekan `Ctrl + S`.

**Catatan penting:** README ini mengikuti struktur project yang sudah kita lihat. Bagian `class/` belum saya klaim berisi implementasi `Form.php` dan `Database.php`, karena kita belum memastikan isi kedua file tersebut. Sebelum dikumpulkan, kita perlu mencocokkan dokumentasi dengan isi folder sebenarnya agar tidak ada keterangan yang keliru.
