# Algoritma Pemrograman – Pemesanan Menu Restoran Lanjutan 🍽️

Repositori ini berisi tugas lanjutan pemrograman untuk membuat aplikasi pemesanan menu restoran berbasis Java sebagai bagian dari mata kuliah *Algoritma & Pemrograman*. Kode sumbernya terletak di dalam folder `Tugas 2 PBD` dan merupakan aplikasi konsol.

## 📌 Deskripsi Proyek

Program ini adalah aplikasi pemesanan menu restoran yang berjalan melalui terminal atau konsol. Aplikasi ini dirancang untuk membantu pengguna dalam memilih menu makanan dan minuman, menghitung total harga berdasarkan jumlah porsi yang dipesan, serta menampilkan ringkasan pesanan secara detail.

### Fitur Utama ✨

- 📄 **Menampilkan Daftar Menu**: Menyajikan daftar lengkap menu restoran beserta harganya.
- 🖱️ **Pemilihan Menu**: Memungkinkan pengguna untuk memilih menu yang diinginkan.
- 🔢 **Input Jumlah Porsi**: Meminta pengguna memasukkan jumlah porsi untuk setiap item menu yang dipilih.
- 💰 **Perhitungan Total Pembayaran**: Menghitung secara otomatis total harga pesanan.
- 💸 **Menampilkan Kembalian**: Menghitung dan menampilkan jumlah kembalian setelah pembayaran.

Aplikasi ini sangat berguna untuk simulasi restoran sederhana atau sebagai latihan dalam mengimplementasikan logika pemrograman.

---

## 📋 Table of Contents

- [📌 Deskripsi Proyek](#-deskripsi-proyek)
- [Fitur Utama](#fitur-utama-✨)
- [Tech Stack 💻](#tech-stack-💻)
- [📥 Prasyarat](#-prasyarat)
- [🚀 Instalasi](#-instalasi)
- [🎮 Penggunaan](#-penggunaan)
- [Struktur Direktori 📁](#struktur-direktori-📁)
- [Tujuan Pembelajaran 🧠](#tujuan-pembelajaran-🧠)
- [Kontribusi 🤝](#kontribusi-🤝)
- [Lisensi 📄](#lisensi-📄)
- [Footer 👣](#footer-👣)

---

## Tech Stack 💻

- **Bahasa Pemrograman**: Java
- **Frameworks/Libraries**: Standar Java (no external dependencies detected).
- **IDE/Editor**: IntelliJ IDEA, Eclipse, NetBeans, VSCode (with Java Extension Pack).

---

## 📥 Prasyarat

Sebelum menjalankan program ini, pastikan Anda telah menginstal:

- 📦 **Java Development Kit (JDK)**: Disarankan versi 8 atau yang lebih baru.
- 🛠 **Editor atau IDE**: Seperti IntelliJ IDEA, Eclipse, NetBeans, atau VSCode dengan ekstensi Java terpasang.
- 📁 **Folder Kode Program**: Memiliki salinan lengkap dari kode program ini.

---

## 🚀 Instalasi

Karena ini adalah aplikasi Java konsol sederhana, tidak ada proses instalasi yang kompleks. Cukup unduh atau clone repositori ini ke komputer Anda.

1.  **Clone Repositori**: 
    ```bash
    git clone https://github.com/Rizalnendian/Algoritma-pemrograman-pemesanan-menu-restoran-lanjutan.git
    ```
2.  **Navigasi ke Direktori Proyek**: 
    ```bash
    cd Algoritma-pemrograman-pemesanan-menu-restoran-lanjutan
    ```
3.  **Kompilasi Kode Java**: Buka folder `Tugas 2 PBD/src/` di terminal Anda dan kompilasi file `Main.java`.
    ```bash
    javac Main.java
    ```
    *(Catatan: Anda mungkin perlu menyesuaikan perintah kompilasi tergantung pada struktur direktori proyek Anda dan pengaturan IDE.)*

---

## 🎮 Penggunaan

Program ini dijalankan melalui terminal. Setelah berhasil dikompilasi, Anda dapat menjalankan aplikasi menggunakan perintah `java` dari direktori `Tugas 2 PBD/src/`:

```bash
java Main
```

### Alur Penggunaan:

1.  **Menu Utama**: Saat program dimulai, Anda akan disambut dengan menu utama.
    *   Pilih `1` untuk masuk ke menu pemesanan pelanggan.
    *   Pilih `2` untuk masuk ke menu manajemen pemilik (menambah, mengubah, menghapus menu).
    *   Pilih `3` untuk keluar dari aplikasi.

2.  **Menu Pelanggan**: 
    *   Daftar menu akan ditampilkan beserta harganya.
    *   Masukkan nama menu yang ingin dipesan.
    *   Masukkan jumlah porsi untuk menu tersebut.
    *   Ketik `selesai` untuk mengakhiri pemesanan.
    *   Struk pembayaran akan dicetak dengan rincian subtotal, pajak, biaya layanan, diskon (jika berlaku), dan total akhir.

3.  **Menu Pemilik**: 
    *   **Tambah Menu**: Masukkan nama, harga, dan kategori menu baru.
    *   **Ubah Harga Menu**: Pilih menu berdasarkan nomor urut dan masukkan harga baru.
    *   **Hapus Menu**: Pilih menu berdasarkan nomor urut untuk dihapus.
    *   **Lihat Daftar Menu**: Menampilkan kembali daftar menu yang ada.
    *   Pilih `5` untuk kembali ke menu utama.

**Contoh Skenario Pemesanan:**

1.  Jalankan aplikasi: `java Main`
2.  Pilih `1` (Menu Pelanggan).
3.  Pesan `Katsu Ramen` sebanyak `2` porsi.
4.  Pesan `Matcha Latte` sebanyak `1` porsi.
5.  Ketik `selesai`.
6.  Program akan menampilkan struk pembayaran.

---

## Struktur Direktori 📁

```plaintext
Algoritma-pemrograman-pemesanan-menu-restoran-lanjutan/
│
├── Tugas 2 PBD/
│   ├── src/
│   │   └── Main.java
│   └── Tugas 2 PBD.iml
│
└── README.md
```

---

## Tujuan Pembelajaran 🧠

Proyek ini dirancang untuk melatih pemahaman mengenai:

*   **Struktur Kontrol Java**: Penggunaan `loop` (seperti `while` dan `for`) dan `switch statement`.
*   **Input/Output Console**: Mengelola interaksi pengguna melalui terminal.
*   **Logika Bisnis Sederhana**: Implementasi perhitungan harga, diskon, dan kembalian.
*   **Struktur Data**: Penggunaan `ArrayList` untuk menyimpan data menu dan pesanan.

---

## Kontribusi 🤝

Kontribusi selalu diterima! Jika Anda memiliki ide untuk meningkatkan aplikasi ini atau menemukan bug, silakan buka *issue* atau *pull request*.

---

## Lisensi 📄

Proyek ini tidak memiliki lisensi yang ditentukan. Silakan gunakan sesuai kebutuhan Anda.

---

## Footer 👣

**Dibuat dengan ❤️ oleh Rizalnendian**

- Repositori: [Algoritma-pemrograman-pemesanan-menu-restoran-lanjutan](https://github.com/Rizalnendian/Algoritma-pemrograman-pemesanan-menu-restoran-lanjutan)
- Bintang ⭐: 1
- Fork 🍴: 0

*Jika Anda menyukai proyek ini, jangan ragu untuk memberi bintang, melakukan fork, atau melaporkan isu!* 


---
**<p align="center">Generated by [ReadmeCodeGen](https://www.readmecodegen.com/)</p>**