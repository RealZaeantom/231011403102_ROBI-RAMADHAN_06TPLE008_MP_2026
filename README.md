# UTS  ROBI RAMADHAN Mobile Programming 2026

## Soal 1 — Desain Layout
  Saya merancang sebuah halaman aplikasi Flutter untuk menampilkan **informasi workshop kampus**.
  Desain dibuat sederhana dengan fokus pada keterbacaan dan kemudahan interaksi.

### Komponen yang digunakan:
- **AppBar** → menampilkan judul aplikasi "Workshop Kampus".
- **Card** → membungkus informasi workshop agar terlihat rapi dan terpisah dari background.
- **Column** → menyusun teks informasi secara vertikal.
- **Text** → menampilkan detail workshop (judul, tanggal, lokasi, kuota).
- **ElevatedButton** → tombol aksi untuk mendaftar.

### Alasan Desain & UX:
- **Rapi dan mudah dibaca**: informasi workshop ditampilkan dalam satu kartu dengan jarak antar elemen yang cukup.
- **Hierarki visual jelas**: judul workshop ditampilkan dengan font lebih besar dan tebal.
- **Interaktif**: tombol "Daftar" memudahkan pengguna melakukan aksi langsung.
- **Responsif**: menggunakan `ListView` agar tampilan tetap bisa di-scroll jika konten bertambah.

---

## Soal 2 — Implementasi Layout Flutter
Kode implementasi ada di file `lib/main.dart`.
Hasil run aplikasi menampilkan halaman dengan judul "Workshop Kampus" dan kartu informasi workshop sesuai desain.

Soal 2 – Implementasi Layout Flutter dengan keterangan bahwa kode ada di lib/main.dart
