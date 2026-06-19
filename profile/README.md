# Selamat datang di Accel Radius

Kami membangun solusi operasional untuk **penyedia layanan internet (ISP)** dan **operator jaringan**.

## Produk utama

### Accel Radius

Accel Radius adalah platform billing & operasi all-in-one untuk ISP. Platform ini menyatukan semua kebutuhan utama sebuah ISP — mulai dari pencatatan pelanggan, pembuatan tagihan, penerimaan pembayaran, kontrol akses internet, komunikasi pelanggan, hingga pelaporan — dalam satu sistem yang terintegrasi.

Dengan Accel Radius, Anda tidak perlu lagi mengelola data di spreadsheet terpisah atau menghubungkan banyak aplikasi dari vendor berbeda. Semua berjalan dalam satu dashboard, terhubung secara realtime, dan siap membantu tim operasional Anda bekerja lebih cepat.

#### Fitur utama

- **Manajemen pelanggan** — data pelanggan, profil, riwayat status, impor/ekspor, dan akses internet.
- **Tagihan & faktur** — tagihan berulang, faktur manual maupun otomatis, tambahan layanan, tagihan prorata, dan pengingat pembayaran.
- **Pembayaran online** — gateway pembayaran, pembayaran dari portal pelanggan, pemberitahuan status, dan pencocokan transaksi.
- **Jaringan & kontrol akses** — profil internet, perangkat jaringan, autentikasi pelanggan, dan pemutusan sesi.
- **Notifikasi WhatsApp** — WhatsApp multi-akun, template pesan, pesan massal, dan riwayat pesan.
- **Tiket dukungan** — pengelolaan tiket untuk admin dan portal self-service untuk pelanggan.
- **Laporan & analitik** — laporan keuangan, pembayaran, dan pelanggan.
- **Operasi & administrasi** — catatan aktivitas, pekerjaan latar belakang, manajemen pengguna, pengaturan tampilan, dan lisensi.
- **Portal klien** — portal mandiri untuk cek tagihan, bayar, dan buat tiket.

Lihat repositori rilis dan panduan instalasi di [**Accel-Radius/radius**](https://github.com/Accel-Radius/radius).

---

## Cara install Accel Radius

### Persiapan

Anda membutuhkan:

- Server dengan sistem operasi Linux (misalnya Ubuntu atau Debian).
- Akses root atau sudo pada server.
- Koneksi internet untuk mengunduh installer.

### Langkah instalasi

1. Login ke server Linux Anda.
2. Jalankan perintah berikut:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/Accel-Radius/radius/main/install.sh | sudo bash
   ```

3. Installer akan mendeteksi jenis prosesor server, mengunduh rilis Accel Radius terbaru, menyiapkan layanan, dan menjalankan konfigurasi awal.
4. Setelah proses selesai, akses dashboard Accel Radius melalui browser sesuai petunjuk yang muncul di terminal.

Untuk menggunakan rilis tertentu:

```bash
ACCELRAD_RELEASE_BASE_URL="https://github.com/Accel-Radius/radius/releases/download/v1.0.0" \
  curl -fsSL https://raw.githubusercontent.com/Accel-Radius/radius/main/install.sh | sudo bash
```

### Pembaruan

Untuk memperbarui ke versi terbaru, jalankan ulang installer yang sama:

```bash
curl -fsSL https://raw.githubusercontent.com/Accel-Radius/radius/main/install.sh | sudo bash
```

Sebelum memperbarui, disarankan untuk mencadangkan database Anda.

---

## Dukungan

Untuk bantuan instalasi, lisensi, dan dukungan komersial, hubungi tim dukungan Accel Radius.

---

## Lisensi

Accel Radius adalah perangkat lunak berlisensi tertutup. Hak cipta dilindungi.
