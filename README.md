# TZD Dompet Digital

Aplikasi dompet digital berbasis web dalam satu file (`index.html`). Tanpa framework dan tanpa build step. Semua data disimpan di browser (localStorage).

> **Ini aplikasi demo.** Tidak ada uang sungguhan yang berpindah, nama penerima tidak diverifikasi, dan tidak ada server. Jangan dipakai untuk transaksi nyata.

Pemilik: Rezaldi

## Fitur

| Halaman | Isi |
|---|---|
| Beranda | Saldo, rekening, arus kas, tabungan, dan carousel promo |
| Transfer | Tiga tab: **Bank lain**, **Sesama TZD**, dan **P2P** |
| Promo TZD | Kartu promo yang bisa diklaim |
| Bayar dan Beli | Pembayaran dan pembelian |
| Mata Uang TZD | Dompet TZD, kurs, riwayat, dan kontak TZD |
| Jelajah Tabungan | Target dan tantangan menabung |
| Analitik | Grafik pemasukan dan pengeluaran |
| Jadwal Adzan | Waktu adzan dan hitung mundur |
| Berita, Notifikasi, Akun Saya | Pelengkap aplikasi |
| Rekening dan Pengaturan | Ringkasan rekening, ekspor data, pengaturan |

Fitur lain: mode siang/malam, pilihan warna, suara, PIN 6 digit untuk konfirmasi transaksi, dan bukti transaksi yang bisa disalin.

## Transfer

- **Bank lain:** kirim Rupiah ke rekening bank lokal (simulasi).
- **Sesama TZD:** kirim TZD ke pengguna lain, gratis dan instan.
- **P2P:** pasar jual beli TZD antar pengguna.
  - Pasang iklan jual atau beli dengan harga sendiri, dalam rentang ±10% dari kurs pasar. Maksimal 5 iklan aktif.
  - Dana ditahan (escrow) saat iklan dipasang: TZD untuk iklan jual, Rupiah untuk iklan beli. Dana kembali jika iklan dibatalkan.
  - Pembeli atau penjual bisa mengambil sebagian jumlah iklan.
  - Setiap transaksi dan pemasangan iklan meminta PIN.
  - Beranda berisi iklan contoh dari pengguna demo (Dewi, Budi, Rina) supaya pasar tidak kosong. Harganya mengikuti kurs.

Iklan P2P disimpan di localStorage (`rzd-p2p`), jadi hanya terlihat di browser yang sama. P2P antar perangkat sungguhan membutuhkan backend.

## Cara menjalankan

Cara paling cepat: buka `index.html` langsung di browser.

Untuk fitur PWA (service worker dan install ke layar utama), jalankan lewat `localhost` atau HTTPS:

```bash
# di folder proyek
python3 -m http.server 8080
# lalu buka http://localhost:8080
```

## Struktur file

```
index.html            # seluruh aplikasi (HTML, CSS, JS)
manifest.webmanifest  # opsional, untuk PWA
sw.js                 # opsional, service worker
icons/                # opsional, favicon-32.png dan apple-touch-icon.png
```

`index.html` tetap berjalan tanpa tiga file opsional di bawahnya. Yang hilang hanya ikon dan kemampuan PWA.

## Data dan penyimpanan

Kunci localStorage yang dipakai:

| Kunci | Isi |
|---|---|
| `rzd-users` | Daftar pengguna |
| `rzd-data-<id>` | Data per pengguna: rekening, transaksi, dompet TZD, notifikasi |
| `rzd-p2p` | Iklan P2P |
| `rzd-theme`, `rzd-pal`, `rzd-sound` | Tema, warna, dan suara |
| `rzd-adz-f` | Pengaturan jadwal adzan |

Untuk mengulang dari awal, hapus data situs di pengaturan browser, atau jalankan `localStorage.clear()` di konsol.

## Teknologi

- HTML, CSS, dan JavaScript murni dalam satu file
- Font Sora dan Cormorant Garamond dari Google Fonts
- Foto model iklan tertanam sebagai data URI (WebP) di dalam `index.html`

## Catatan pengembangan

- Slide promo didefinisikan di array `PR`. Foto model dipetakan lewat `MIMG` dan dipakai oleh properti `m` pada slide.
- Logika P2P ada di blok `/* ===== P2P TZD ===== */` (fungsi `p2pView`, `p2fill`, `p2exec`, `p2make`, `p2cancel`).
- Riwayat TZD memakai kode tipe: `buy`, `sell`, `in`, `out`, `bonus`, `pb` (beli P2P), `ps` (jual P2P), `lk` (escrow), `ul` (pengembalian escrow).

## Lisensi

Belum ditentukan. Tambahkan file `LICENSE` sesuai kebutuhan Anda.
