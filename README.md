# Tugas 6 - Flutter

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

## Identitas

| | |
|---|---|
| **Nama** | Sulthonika Mahfudz Al Mujahidin |
| **NIM** | 1202230023 |
| **Mata Kuliah** | APB (Aplikasi Perangkat Bergerak) |

## Deskripsi

Tugas ini meneruskan project minggu sebelumnya dengan menambahkan fitur navigasi antar halaman. Dibuat dua file utama: `main.dart` sebagai halaman daftar kontak dengan form tambah data, dan `tutorial_6.dart` sebagai halaman navigasi berbasis `PageView` dengan tiga tab. Dari tab pertama, pengguna bisa berpindah ke halaman `main.dart` menggunakan `Navigator.push`.

## Konsep Dasar yang Dipelajari

**PageView dan PageController**
`PageView` dipakai untuk membuat tampilan multi-halaman yang bisa digeser ke kiri atau kanan. `PageController` mengontrol halaman mana yang aktif secara programatik, misalnya saat pengguna menekan item di `BottomNavigationBar`. Method `animateToPage` dipakai agar perpindahan halaman terasa halus dengan animasi.

**BottomNavigationBar**
`BottomNavigationBar` menampilkan menu navigasi di bagian bawah layar. Properti `currentIndex` sinkron dengan state `selected` supaya ikon yang aktif selalu sesuai dengan halaman yang sedang ditampilkan. Warna background, ikon aktif, dan ikon tidak aktif bisa dikustomisasi masing-masing.

**Navigator dan MaterialPageRoute**
`Navigator.push` dipakai untuk berpindah ke halaman baru di atas stack navigasi. `MaterialPageRoute` membungkus widget tujuan dan menyediakan animasi transisi bawaan Flutter. Di tugas ini, teks "Go to Home page" saat ditekan akan membuka halaman `MyApp` dari `main.dart`.

**InkWell**
`InkWell` membungkus widget `Text` agar bisa merespons sentuhan. Berbeda dengan `GestureDetector`, `InkWell` memberikan efek ripple visual saat ditekan, sehingga lebih sesuai dengan panduan Material Design.

**SafeArea**
`SafeArea` memastikan konten tidak tertutup oleh elemen sistem seperti notch kamera atau status bar. Di tugas ini dipakai sebagai pembungkus `PageView` supaya tampilan tetap rapi di berbagai ukuran dan bentuk layar.

**Form dan TextFormField**
Di `main.dart`, form input menggunakan `Form` dengan `GlobalKey<FormState>` untuk mengelola validasi secara terpusat. `TextFormField` punya properti `validator` untuk memeriksa input dan `onSaved` untuk menyimpan nilainya. Method `_formKey.currentState!.validate()` dijalankan sebelum data disimpan agar tidak ada field yang kosong.

**CircleAvatar dan ListTile**
`CircleAvatar` menampilkan inisial nama sebagai avatar bulat di setiap item daftar. `ListTile` menyusun avatar, nama, nomor telepon, dan tombol hapus dalam satu baris yang rapi. Tombol hapus memanggil `setState` untuk memperbarui daftar secara langsung.

## Hasil Tampilan

<img width="328" height="636" alt="Screenshot 2026-04-15 041057" src="https://github.com/user-attachments/assets/a380d9d0-828c-49fc-8723-4a197c3b8e63" />

<img width="302" height="625" alt="Screenshot 2026-04-15 040701" src="https://github.com/user-attachments/assets/4455825c-d55f-464c-aa16-10f89ca78571" />

## Cara Jalankan

```bash
flutter pub get
flutter run
```
