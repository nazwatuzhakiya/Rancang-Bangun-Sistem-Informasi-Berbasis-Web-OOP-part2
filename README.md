# Sistem Informasi Penjualan Barang - CRUD OOP

Aplikasi sistem informasi penjualan barang berbasis web dengan menggunakan konsep OOP (Object-Oriented Programming) di PHP.

## Fitur Utama

- **Autentikasi User**: Login dan logout
- **CRUD Barang**: Create, Read, Update, Delete data barang
- **Pencarian Barang**: Cari berdasarkan kode barang
- **Upload Gambar**: Upload gambar produk
- **Print Laporan**: 
  - Print semua data barang
  - Print data barang satuan
- **Session Management**: Validasi user setiap kali akses

## Struktur Folder

```
crud_oop_completed/
├── index.php              # Halaman login
├── tampil.php             # Halaman utama (data barang)
├── tampil_pengguna.php    # Halaman profil pengguna
├── tambah_data.php        # Form tambah barang
├── edit_data.php          # Form edit barang
├── cetak.php              # Print semua barang
├── cetak2.php             # Print barang satuan
├── proses_barang.php      # Proses aksi (add, edit, delete, login, logout)
├── koneksi.php            # Class database dan fungsi-fungsi
├── source.php             # API / fungsi tambahan
├── style.css              # Styling CSS
├── jquery-3.2.1.min.js    # jQuery library
├── jquery.autocomplete.min.js  # jQuery autocomplete
├── belajar_oop.sql        # File database
└── gambar/                # Folder untuk menyimpan gambar barang
```

## Teknologi

- **Frontend**: HTML, CSS, JavaScript, jQuery
- **Backend**: PHP 5.6+
- **Database**: MySQL / MariaDB

## Instalasi

### 1. Setup Database

**Opsi A: Menggunakan script SQL (Direkomendasikan)**

1. Buka phpMyAdmin di `http://localhost/phpmyadmin`
2. Klik tab "SQL"
3. Buka file `setup_database.sql` dan copy semua kode
4. Paste di tab SQL phpMyAdmin
5. Klik tombol "Go" untuk jalankan
6. Database dan tabel akan dibuat otomatis

**Opsi B: Manual (Jika script tidak bekerja)**

1. Buat database baru dengan nama `belajar_oop`
2. Buat tabel `tb_user`:
```sql
CREATE TABLE tb_user (
  id_user int(11) NOT NULL AUTO_INCREMENT,
  username varchar(50) NOT NULL,
  password varchar(255) NOT NULL,
  PRIMARY KEY (id_user)
);
INSERT INTO tb_user VALUES (NULL, 'admin', 'admin');
```

3. Buat tabel `tb_barang`:
```sql
CREATE TABLE tb_barang (
  id_barang int(11) NOT NULL AUTO_INCREMENT,
  kd_barang varchar(50) NOT NULL UNIQUE,
  nama_barang varchar(100) NOT NULL,
  stok int(11) NOT NULL,
  harga_beli decimal(12,2) NOT NULL,
  harga_jual decimal(12,2) NOT NULL,
  gambar_produk varchar(255),
  PRIMARY KEY (id_barang)
);
```

### 2. Konfigurasi Koneksi

Koneksi database sudah dikonfigurasi di file `koneksi.php`. Default:
- Host: localhost
- Username: root
- Password: (kosong)
- Database: belajar_oop

Jika XAMPP Anda menggunakan password MySQL, edit di `koneksi.php`:

```php
var $password = "your_mysql_password";
```

### 3. Setup Folder Gambar

Folder `gambar/` sudah ada. Pastikan folder memiliki permission write (755).

Untuk Windows:
- Klik kanan folder `gambar` → Properties
- Lihat bahwa folder sudah ada

### 4. Akses Aplikasi

1. Pastikan XAMPP sudah running (Apache + MySQL)
2. Akses di browser: `http://localhost/crudoopkomplit/`
3. Login dengan username: `admin` password: `admin`

## Fitur Detail

### 1. Login
- User harus login terlebih dahulu
- Validasi username dan password
- Session digunakan untuk validasi akses

### 2. Tampil Data Barang
- Menampilkan semua data barang dalam tabel
- Fitur pencarian berdasarkan kode barang
- Menampilkan gambar produk
- Tombol Edit dan Hapus

### 3. Tambah Data Barang
- Form input: Kode, Nama, Stok, Harga Beli, Harga Jual, Gambar
- Validasi input di client dan server
- Validasi ekstensi file gambar (jpg, jpeg, png)
- Generate nama file unik

### 4. Edit Data Barang
- Edit data barang yang sudah ada
- Opsi untuk mengganti gambar
- Kode barang tidak bisa diubah (readonly)
- Validasi input

### 5. Hapus Data Barang
- Konfirmasi sebelum menghapus
- Soft delete atau permanent delete

### 6. Print Laporan
- **Print Semua**: Menghasilkan laporan semua barang
- **Print Satuan**: Mencari dan mencetak data barang tertentu

### 7. Logout
- Destroy session
- Redirect ke halaman login

## Perbaikan dan Penambahan

### Perbaikan yang Dilakukan:

1. **Session Management**: Menambahkan session check di setiap halaman
2. **Input Validation**: Validasi input di client dan server
3. **Security**: 
   - Escape output dengan htmlspecialchars()
   - Validasi file upload
4. **Error Handling**: Pengecekan data dan error message
5. **UI/UX**: 
   - CSS yang lebih baik
   - Responsive design
   - Form validation
6. **Database**: 
   - SQL file lengkap
   - Data default

### Fungsi yang Ditambahkan:

1. `cari_data()`: Mencari barang berdasarkan kode
2. `login()`: Validasi login user
3. `logout()`: Proses logout
4. `satuan_print()`: Mengambil data satuan untuk print
5. `tampil_data_print()`: Menampilkan semua data untuk print

## Best Practices

1. **SQL Injection**: Sebaiknya gunakan prepared statements
2. **File Upload**: Validasi tipe dan ukuran file
3. **Session**: Gunakan regenerate session ID
4. **Error Log**: Implementasikan error logging
5. **Security**: Gunakan HTTPS untuk production

## Cara Menggunakan

### Login
1. Akses `http://localhost/crud_oop_completed/`
2. Masukkan username dan password
3. Klik tombol Login

### Tambah Data Barang
1. Klik tombol "Tambah Data"
2. Isi form dengan data barang
3. Upload gambar (opsional)
4. Klik "Simpan Data"

### Edit Data Barang
1. Klik link "Edit" pada tabel
2. Ubah data yang diperlukan
3. Upload gambar baru jika diperlukan (opsional)
4. Klik "Update Data"

### Hapus Data Barang
1. Klik link "Hapus" pada tabel
2. Konfirmasi penghapusan
3. Data akan dihapus

### Cari Barang
1. Masukkan kode barang di form pencarian
2. Klik "Cari Data"
3. Hasil pencarian akan ditampilkan

### Print Laporan
1. **Print Semua**: Klik "Print Data Barang"
2. **Print Satuan**: Masukkan nama barang dan klik "Print Satuan Barang"

### Logout
1. Klik link "Keluar Aplikasi"
2. Session akan dihapus
3. Redirect ke halaman login

## Tips & Trik

- Gunakan browser autocomplete untuk username
- Backup database secara berkala
- Monitor ukuran folder gambar
- Gunakan naming convention yang konsisten
- Dokumentasikan setiap fitur baru

## Troubleshooting

### 1. Halaman Blank Setelah Login
- Periksa koneksi database
- Lihat error log di browser console (F12)

### 2. Gambar Tidak Muncul
- Pastikan folder `gambar/` sudah ada
- Periksa permission folder
- Verifikasi nama file gambar di database

### 3. Error SQL
 - Pastikan tabel `tb_barang` dan `user` (atau `tb_user` jika Anda punya versi yang lebih lama) sudah dibuat
- Import file `belajar_oop.sql` kembali
- Periksa kolom dan tipe data

### 4. Session Expired
- Periksa session timeout di `php.ini`
- Pastikan cookie sudah diterima browser

## Lisensi

Bebas digunakan untuk keperluan akademis dan komersial.

## Support

Untuk pertanyaan atau masalah, silakan hubungi developer.

---

**Dibuat dengan ❤ untuk pembelajaran OOP di PHP**
