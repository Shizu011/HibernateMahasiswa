#aplikasi CRUD Mahasiswa
Aplikasi data mahasiswa menggunakan Java, Hibernate, dan JasperReports

##fitur
-Create, Read, Update, Delete (CRUD) Data mahasiswa
-Koneksi database Menggunaka Hibernate ORM
-Cetak Laporan dengan JasperReports
-Export Laporan ke PDF
##Teknologi
-netbeans IDE 8.2
-
##Database
-Mysql
- CREATE TABLE mahasiswa (
    id INT(11) PRIMARY KEY AUTO_INCREMENT,
    npm VARCHAR(20) NOT NULL,
    nama VARCHAR(100) NOT NULL,
    jurusan VARCHAR(50) NOT NULL
);
- id - INT(11)

Primary Key
Auto Increment
Nomor urut unik mahasiswa

npm - VARCHAR(20)

Nomor Pokok Mahasiswa
Maksimal 20 karakter
Not Null (wajib diisi)

nama - VARCHAR(100)

Nama lengkap mahasiswa
Maksimal 100 karakter
Not Null (wajib diisi)


jurusan - VARCHAR(50)

Program studi/jurusan mahasiswa
Maksimal 50 karakter
Not Null (wajib diisi)

##Setup
- 
##Author
[Darell Moehammad Afrinal_50422383] 
