# Requirement — Fitur Login

## REQ-01: Autentikasi dengan Email dan Password

Pengguna dapat masuk ke dalam sistem menggunakan kombinasi email dan password yang telah
terdaftar. Sistem harus memvalidasi kedua field sebelum memproses permintaan login.

## REQ-02: Panjang Minimum Password

Password yang digunakan untuk login maupun pendaftaran akun harus memiliki panjang minimal
8 karakter. Sistem menolak password yang kurang dari ketentuan ini dan menampilkan pesan
kesalahan yang sesuai.

## REQ-03: Penguncian Akun Setelah Percobaan Login Gagal

Jika pengguna memasukkan password yang salah sebanyak 3 kali secara berurutan, sistem akan
mengunci akun tersebut selama 15 menit. Selama periode penguncian, pengguna tidak dapat
melakukan percobaan login. Sistem menampilkan informasi bahwa akun terkunci beserta durasi
sisa waktu penguncian.

## REQ-04: Fitur Lupa Password via Email

Sistem menyediakan fitur "Lupa Password" yang memungkinkan pengguna mereset password melalui
email terdaftar. Alur yang diharapkan:

1. Pengguna mengklik tautan "Lupa Password" di halaman login.
2. Pengguna memasukkan alamat email yang terdaftar.
3. Sistem mengirimkan email berisi tautan reset password ke alamat tersebut.
4. Pengguna mengklik tautan di email dan diarahkan ke halaman untuk membuat password baru.
5. Setelah password baru berhasil disimpan, pengguna dapat login menggunakan password baru.
