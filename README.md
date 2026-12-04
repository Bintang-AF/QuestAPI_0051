# MyDataSiswa (CRUD REST API MySQL)

Aplikasi Android sederhana menggunakan Kotlin dan Jetpack Compose untuk mengelola data siswa (lihat daftar, lihat detail, edit, dan hapus data) yang terhubung ke REST API PHP dan database MySQL.

## Tampilan & Fitur Aplikasi

* **Halaman Utama (`Data MySQL`)**: Menampilkan daftar data siswa yang diambil dari database (nama, alamat, dan nomor telepon) beserta tombol tambah (`+`) di pojok kanan bawah.
* **Halaman Detail (`Detail Siswa`)**: Menampilkan rincian informasi siswa yang dipilih, dilengkapi tombol **Hapus** dan tombol edit (ikon pensil) di pojok kanan bawah.
* **Halaman Ubah Data (`Edit Siswa`)**: Form untuk memperbarui data siswa (`Nama Siswa`, `Alamat Siswa`, dan `Telpon Siswa`) lalu menyimpannya dengan tombol **Submit**.
* **Konfirmasi Hapus**: Dialog konfirmasi (*"Apakah yakin akan menghapus ini ?"*) sebelum data siswa dihapus dari database.

## Teknologi yang Digunakan

* **Android**: Kotlin, Jetpack Compose (Material 3), Navigation Compose, ViewModel (MVVM)
* **Networking**: Retrofit2 & Kotlinx Serialization
* **Backend & Database**: PHP & MySQL


<img width="1080" height="2400" alt="Screenshot_20261204_101429" src="https://github.com/user-attachments/assets/b768f16f-4f71-4b77-91f2-b0d0b448435a" />
<img width="1080" height="2400" alt="Screenshot_20261204_101254" src="https://github.com/user-attachments/assets/f3937e10-0505-4053-8139-eff1e437cb8c" />
<img width="1080" height="2400" alt="Screenshot_20261204_101354" src="https://github.com/user-attachments/assets/dcbec98e-91d6-4154-8851-c8cc3c4664f1" />
<img width="1080" height="2400" alt="Screenshot_20261204_101406" src="https://github.com/user-attachments/assets/c04fac62-1948-4d2f-97aa-078406540ebc" />

<img width="1080" height="2400" alt="Screenshot_20261127_202402" src="https://github.com/user-attachments/assets/eff3b117-8371-4d38-ad8b-638df2e05ba5" />
<img width="1080" height="2400" alt="Screenshot_20261127_202246" src="https://github.com/user-attachments/assets/6ebb967e-3e56-4e32-9177-36a42c810f99" />
<img width="1080" height="2400" alt="Screenshot_20261127_202336" src="https://github.com/user-attachments/assets/fb1f3e29-bf95-42b6-8c5b-bb30f3b60fcc" />
