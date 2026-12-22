# BGAP POS PRO

Aplikasi kasir (POS) offline-first untuk toko, dengan versi **Android** dan **Desktop (Windows)**.
Data disimpan lokal (SQLite). Satu PC dapat menjadi server bagi beberapa HP kasir di toko yang sama.

> **Status:** fitur bertanda 🆕 ditambahkan belakangan dan **belum pernah di-compile atau dites di perangkat**.
> Jalankan build, lalu tes dengan data kecil sebelum dipakai untuk transaksi sebenarnya.

---

## Daftar isi

- [Fitur yang sudah ada](#fitur-yang-sudah-ada)
- [Pusat & cabang (2 toko)](#pusat--cabang-2-toko)
- [Cara build](#cara-build)
- [Setup pusat & cabang](#setup-pusat--cabang)
- [To do](#to-do)
- [Batasan yang perlu diketahui](#batasan-yang-perlu-diketahui)

---

## Fitur yang sudah ada

### Inti toko
- **Kasir / Penjualan:** scan barcode (kamera), pilih tingkat harga (harga jual, toko, grosir), diskon, metode bayar, tahan nota, cetak struk.
- **Barang, Jasa, dan Paket:** stok, harga bertingkat, kategori, supplier, rak, garansi, barang ber-IMEI.
- **Pembelian dan PO:** pembelian, PO, penerimaan barang (termasuk IMEI).
- **Servis:** terima dan pantau servis, suku cadang.
- **Pelanggan, Retur, Garansi, Stok Opname.**
- **Keuangan:** kas masuk dan keluar, utang dan piutang, cicilan.
- **Riwayat Jual:** cetak ulang dan batalkan nota.
- **Laporan harian** per toko: omzet, laba, metode bayar, barang terlaris, stok menipis.
- **Akun staf** dengan hak akses per menu.
- **Backup otomatis** dan pulihkan data, pengingat, cetak label barang.

### Jaringan satu toko (PC + HP)
- PC mode **Server**, HP mode **Client** (pairing lewat QR / PIN).
- HP kasir tetap bisa jualan saat offline, lalu sinkron otomatis.
- Alamat cadangan (mis. Tailscale), struk dicetak lewat printer PC.

### Perubahan di sesi pengembangan ini 🆕
| Fitur | Keterangan |
|---|---|
| **Daftar barang di kasir berbentuk list** 🆕 | Nama dan stok di kiri, harga di kanan. Muat lebih banyak barang per layar. Berlaku untuk Barang, Jasa, dan Paket. |
| **Tanda "Harga belum diisi"** 🆕 | Barang, Jasa, dan Paket dengan harga 0 tampil merah di daftar kasir. Penjualan Rp 0 tetap ditolak saat Bayar (aturan ini sudah ada sebelumnya). |
| **Kasir desktop berbentuk tabel** 🆕 | Di layar lebar: kolom Nama, Stok, Harga. Panah ↑ ↓ menyorot baris (kolom cari harus aktif), **Enter** menambah barang yang disorot ke keranjang. Tanpa sorotan, Enter tetap scan barcode seperti biasa. |

---

## Pusat & cabang (2 toko)

Setiap toko punya PC server dan databasenya sendiri. Stok dan kas **tidak tercampur**.
Pusat memantau dan mengirim stok ke cabang lewat jaringan (disarankan **Tailscale**).
Semua fitur di bawah ini ada di **Lainnya → Toko Cabang** (hanya akun master).

### 🆕 Pemantauan langsung
- Daftar cabang (nama, alamat server, PIN koneksi cabang).
- Satu layar: **gabungan hari ini** + kartu tiap toko (omzet hari ini, omzet bulan ini, stok menipis, servis berjalan).
- Muat ulang otomatis tiap 60 detik. Cabang offline ditandai merah dan menampilkan data terakhir yang berhasil diambil.

### 🆕 Laporan Pusat & Cabang
- Periode: Hari ini, Kemarin, 7 hari, Bulan ini, Bulan lalu, atau pilih tanggal.
- Filter: semua toko atau satu toko.
- Omzet (dengan persentase naik atau turun dari periode sebelumnya), laba dan margin, jumlah transaksi, rata-rata nota.
- Perbandingan toko, tren harian (grafik), metode pembayaran, barang terlaris.
- Kas masuk dan keluar, piutang, diskon, kondisi stok dan servis saat ini.
- Bagikan sebagai **PDF**.
- Laba dihitung sama dengan menu Laporan: omzet dikurangi modal barang terjual.

### 🆕 Transfer stok pusat → cabang
- **Dari PC pusat:** cari barang, atur jumlah, kirim.
- **Dari HP (mode client):** HP mengirim permintaan ke PC pusat; PC pusat yang mengurangi stok dan meneruskan ke cabang.
- **Barang ber-IMEI:** pilih IMEI satu per satu. Di pusat berstatus **Dipindah**, di cabang terdaftar **Tersedia** (warna dan spesifikasi ikut).
- Barang dicocokkan di cabang berdasarkan barcode, lalu kode, lalu nama. Kalau belum ada, dibuat otomatis dengan harga dari pusat.
- Tercatat di cabang sebagai pembelian "Transfer dari Pusat" sebesar harga beli (tanpa utang atau kas).
- **Aman diulang:** kiriman memakai uuid, cabang menolak duplikat. Gagal kirim → status **Menunggu** → *Kirim ulang* atau *Batalkan* (batal hanya jika cabang dipastikan belum menerima).
- Riwayat kiriman ada di PC pusat.
- **Saran kirim stok** 🆕: ambil barang non-IMEI yang menipis di cabang, cocokkan dengan stok pusat, lalu tambahkan ke keranjang (jumlah = sampai 2x stok minimum, dibatasi stok pusat). Tetap perlu diperiksa sebelum Kirim.

### 🆕 Transfer cabang → pusat
Tidak butuh fitur terpisah: kirim stok bekerja ke arah mana pun. Di **PC cabang**, tambahkan **Pusat** sebagai toko di Lainnya → Toko Cabang (nama, alamat Tailscale PC pusat, PIN koneksi pusat), lalu pakai ikon truk seperti biasa. PC pusat harus mode **Server**. Konsekuensinya, PC cabang menyimpan PIN pusat dan bisa melihat ringkasan serta laporan pusat.

---

## Cara build

Repo ini membangun aplikasi dari berkas `BGAP.zip` lewat GitHub Actions (workflow **Build dari ZIP**).

1. Ganti `BGAP.zip` di repo dengan versi terbaru.
2. Jalankan workflow **Build dari ZIP** di tab *Actions*.
3. Unduh hasil build (APK / Windows) dari artifact workflow.

> Bila build gagal, kirim pesan error-nya. Perubahan terbaru belum pernah dikompilasi, jadi kemungkinan ada kesalahan kecil.

---

## Setup pusat & cabang

1. Pasang versi terbaru di **PC pusat, PC cabang, dan HP**.
2. Di **PC cabang**: Pengaturan → mode jaringan **Server**, isi **PIN koneksi**.
3. Pasang **Tailscale** di PC pusat dan PC cabang; catat alamat Tailscale PC cabang (bentuk `100.x.x.x:8765`).
4. Di **pusat**: Lainnya → Toko Cabang → ikon **+** → isi nama cabang, alamat, dan PIN cabang.
5. Untuk kirim stok dari HP: HP harus sudah dipairing ke PC pusat (mode client).
6. **Jangan** pairing HP cabang ke server pusat, karena stoknya akan tergabung.
7. Aktifkan backup otomatis di kedua PC dan pastikan PC cabang menyala selama jam buka.

---

## To do

### Prioritas tinggi
- [ ] **Build dan tes semua fitur 🆕** di perangkat nyata (PC dan HP), mulai dari 1–2 barang murah.
- [ ] Cocokkan angka **Laporan Toko** dengan menu **Laporan** di tiap toko.
- [ ] Isi harga jual semua barang (sekarang masih Rp 0 di beberapa barang).

### Fitur berikutnya
- [ ] Laporan toko: nota per cabang, laba per barang, kas dan piutang per toko lebih rinci, ekspor Excel.
- [ ] Notifikasi untuk pemilik (cabang offline, stok kritis, selisih kas).
- [ ] Konfirmasi terima di cabang (opsional, jika suatu saat barang tidak langsung sampai).
- [ ] Penjualan dari HP pemilik langsung ke server cabang tertentu.

### Kasir dan desktop
- [ ] Muat daftar barang bertahap (sekarang dibatasi 60 per pencarian).
- [ ] Layar kasir: ringkas judul dan filter, lebarkan kolom scan yang terpotong.

### Kecepatan dan keamanan
- [ ] Riwayat pembelian: batasi data dan hindari query per baris.
- [ ] Enkripsi **PIN cabang** dan PIN koneksi di penyimpanan.
- [ ] Autentikasi lebih kuat untuk akses antartoko (selain PIN).

---

## Batasan yang perlu diketahui

- **Server harus aktif:** PC cabang harus menyala dengan aplikasi terbuka agar bisa dipantau atau menerima kiriman.
- **Data "Pusat" di HP** adalah salinan hasil sinkron; untuk angka paling akurat, buka laporan dari PC pusat.
- **Stok di layar HP** adalah data terakhir yang tersinkron; kiriman ditolak bila di PC stok atau IMEI ternyata tidak cukup atau berubah.
- **Transfer satu arah:** pusat → cabang. Pengembalian masih dicatat manual.
- **PIN cabang** tersimpan di pengaturan tanpa enkripsi. Gunakan Tailscale dan jangan membuka port ke internet umum.
- **PDF** memakai font standar, sehingga karakter khusus bisa tampil kurang rapi.
- Fitur 🆕 belum dikompilasi atau dites di perangkat.
