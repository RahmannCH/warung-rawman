<p align="center">
  <img src="docs/readme/readme-banner.svg" alt="Banner Warung Rawman" width="100%" />
</p>

<h1 align="center">Warung Rawman</h1>

<p align="center">
  <strong>Kasir warung offline-first dalam satu PWA ringan.</strong><br>
  <em>Kasir, stok, laporan, dan struk dari browser, data tersimpan lokal di perangkat.</em>
</p>

<p align="center">
  <a href="https://warung-rawman.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang

Warung Rawman adalah aplikasi kasir untuk warung kecil yang berjalan sebagai Progressive Web App. Antarmukanya punya empat layar utama, Kasir, Stok, Laporan, dan Pengaturan, dengan navigasi bawah yang ramah layar HP. Aturan teknis repo, `RULES.md`, menetapkan stack vanilla tanpa build tool dan penyimpanan lokal IndexedDB agar operasi kasir tidak bergantung pada jaringan.

Demo publik berjalan di [warung-rawman.vercel.app](https://warung-rawman.vercel.app/).

## Visualisasi

![Tampilan Hero Kasir](docs/readme/01-hero-kasir.svg)

*Hero Kasir dari demo publik.*

![Tampilan Checkout](docs/readme/02-checkout.svg)

*Checkout dari demo publik.*

![Tampilan Stok](docs/readme/03-stok.svg)

*Stok dari demo publik.*

![Tampilan Laporan](docs/readme/04-laporan.svg)

*Laporan dari demo publik.*

![Tampilan Kasir Mobile](docs/readme/05-kasir-mobile.svg)

*Kasir Mobile dari demo publik.*

Screenshot asli dari demo publik, diurutkan dari layar utama ke layar pendukung.

## Fitur Utama

### 1. Kasir dan Keranjang

- Cari barang, saring per kategori Sembako, Minuman, Makanan, Sabun dan Dapur, atau Stok Menipis.
- Tombol cepat untuk item langganan dan tambah item manual dengan nama serta harga.
- Keranjang menampilkan isi dan total, lalu pembayaran tunai membuka modal checkout.

### 2. Pembayaran Tunai dan Struk

- Input uang tunai dengan chip nominal dan tombol uang pas, kembalian dihitung di modal yang sama.
- Selesai transaksi bisa lanjut cetak struk, kirim lewat WhatsApp, atau selesai tanpa cetak, sesuai tombol pada modal.
- Struk terakhir bisa dicetak ulang dari layar Kasir.

### 3. Stok Barang

- Tabel stok dengan pencarian dan form tambah barang berisi harga beli, harga jual, dan jumlah stok.
- Kategori Stok Menipis pada layar Kasir membantu melihat barang yang perlu dicek.

### 4. Laporan Harian

- Pilih tanggal untuk melihat omset, jumlah transaksi, dan laba, plus daftar transaksi tanggal itu.
- Laporan bisa diunduh sebagai CSV untuk dibuka di spreadsheet.

### 5. Pengaturan, Cadangan, dan Perangkat

- Pengaturan nama warung, alamat, nomor WhatsApp, footer struk, PIN kasir, dan endpoint sinkronisasi.
- Ekspor dan impor cadangan data dari layar Pengaturan.
- Kontrol koneksi printer dan cetak uji tersedia pada antarmuka, hasil akhirnya bergantung perangkat dan konfigurasi yang dipakai.

## Cara Memakai

1. Buka live demo atau jalankan lokal, lalu masuk layar Kasir.
2. Tambahkan barang dari katalog, tombol cepat, atau form manual sampai keranjang terisi.
3. Tekan tombol bayar, masukkan uang tunai, dan periksa kembalian.
4. Selesaikan transaksi dengan cetak struk, kirim WhatsApp, atau selesai saja.
5. Cek layar Stok untuk barang menipis dan layar Laporan untuk rekap tanggal berjalan.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Antarmuka | HTML5, CSS3, JavaScript ES6 Modules | Shell SPA satu file index.html, tanpa build tool |
| Data lokal | IndexedDB | Barang, transaksi, dan pengaturan di perangkat |
| Offline | PWA manifest dan service worker | Mode standalone dan caching aset |
| Struk dan suara | CSS print 58mm, Web Audio API | Format struk thermal dan bunyi umpan balik |
| Tes | Node.js assert | Script npm test pada package.json |

## Arsitektur

Alur datanya lokal. `index.html` menjadi shell empat layar, `js/app.js` mengendalikan interaksi dan state, `js/db.js` menjadi layer IndexedDB, `js/receipt.js` memformat struk dan tautan WhatsApp, dan `js/audio.js` menangani bunyi. `RULES.md` mewajibkan idempotency key per transaksi, pemotongan stok dalam transaksi IndexedDB yang sama dengan penyimpanan transaksi, dan PIN yang hanya disimpan sebagai hash SHA-256. Aturan itu adalah kontrak teknis repo, perilaku ujung ke ujungnya tetap perlu diuji di perangkat nyata sebelum dipakai untuk warung sungguhan.

## Struktur Direktori

```text
warung-rawman/
├── index.html       # Shell SPA empat layar
├── manifest.json    # PWA manifest
├── sw.js            # Service worker
├── RULES.md         # Aturan teknis repo
├── package.json     # Runner tes
├── css/             # Style dan CSS print struk
├── js/              # Controller, IndexedDB, audio, struk
├── icons/           # Ikon aplikasi
├── reference/       # Referensi pendukung
└── tests/           # Tes otomatis
```

## Menjalankan Lokal

```bash
git clone https://github.com/RahmannCH/warung-rawman.git
cd warung-rawman
python -m http.server 8000
```

Buka `http://localhost:8000`. Server lokal dipakai agar ES modules dan service worker berjalan seperti di deployment. Tidak ada environment variable yang dibutuhkan untuk mode lokal.

Tes otomatis yang terdaftar di `package.json`:

```bash
npm test
```

## Status dan Batasan

- Status: aplikasi kasir fungsional di antarmuka, data utama lokal di browser perangkat.
- Sinkronisasi dan printer bergantung endpoint serta perangkat yang dikonfigurasi, bukan layanan bawaan repo ini.
- Data lokal bisa hilang bila data browser dibersihkan, jadi ekspor cadangan secara berkala.
- Belum ada klaim pemakaian di warung nyata atau uji beban pada README ini.

## Lisensi

MIT, lihat file [LICENSE](LICENSE).
