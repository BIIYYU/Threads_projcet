# MAUNYA.ID: Arsitektur Otomasi dan Rencana Implementasi

Status: rancangan. Belum ada kode atau integrasi yang dibangun.

## Alur

```
Riset topik ─┐
             ├─> Antrean ide ─> Penulis draf (LLM) ─> Cek otomatis ─> Persetujuan pemilik
Data produk ─┘                                                              │
(Open API / CSV)                                                            v
      ^                                                     Penjadwal ─> Threads API
      │                                                                     │
      └──── Review mingguan <── Laporan harian <── Analitik (Threads + Shopee)
```

## Komponen

| Modul | Fungsi | Sumber / batasan |
|---|---|---|
| Riset | Kumpulkan topik dan momentum, simpan URL sumber | Pencarian web, BMKG, kalender; tanpa scraping Shopee |
| Produk | Impor data, terapkan syarat lolos, tandai data basi | Open API resmi jika tersedia; jika tidak, CSV manual |
| Penulis | Buat draf per pilar | Hanya memakai fakta dari data produk dan sumber tersimpan |
| Pemeriksa | Panjang ≤500, ≤5 link, disclosure ada, domain link Shopee, kata terlarang, kemiripan dengan post lama, klaim pengalaman atau kesehatan | Gagal = tidak masuk antrean |
| Persetujuan | Status draf → disetujui/ditolak, diisi pemilik | Awal: spreadsheet atau file |
| Penerbit | Buat container, tunggu sekitar 30 detik, publish, simpan media ID, cek kuota | Hanya status "disetujui"; anti-duplikat |
| Token | Perbarui token sebelum 60 hari; peringatan jika gagal | Secret di `.env` |
| Analitik | Ambil insights pada umur post 24 jam dan 48 jam | Views masih "in development" |
| Laporan | Ringkasan harian dan review mingguan | Aktual dan estimasi dipisah |

**Teknologi (usulan):** Node.js, SQLite, cron atau Windows Task Scheduler, API LLM. Server dan API LLM menimbulkan biaya, jadi perlu persetujuan.

## Data inti

- `products`: kolom produk.csv
- `posts`: id, pilar, niche, teks, product_id, status, jadwal, media_id, link
- `metrics`: post_id, waktu_ambil, views, likes, replies, reposts, quotes, shares
- `commissions`: tanggal, sub_id, klik, pesanan, komisi, status

## Atribusi

Threads tidak memberi klik per post, hanya klik per URL di level akun. Karena itu tiap post afiliasi memakai link unik dengan sub ID (misalnya `th_p09`). Dukungan sub ID perlu dikonfirmasi di dashboard Indonesia.

## Pengaman

- Tidak ada like, follow, atau balasan otomatis.
- Tombol berhenti: satu pengaturan mematikan penerbit.
- Gagal terbit tidak diulang tanpa memeriksa apakah post sudah tayang.
- Harga tidak ditulis di post kecuali dicek hari itu.
- Teks dibuat dengan bantuan AI. Threads API menyediakan penanda `is_made_with_ai`; pemilik memutuskan kebijakannya.

## Tahapan

| Tahap | Waktu | Isi | Syarat lanjut |
|---|---|---|---|
| 0. Akses | Minggu 1 | Akun, Shopee Affiliate, Meta app | Akses aktif |
| 1. Manual | Minggu 1-2 | Posting manual dari draf; isi produk.csv; catat metrik | 10 post terbit, 5 produk lolos |
| 2. Penerbit | Minggu 2-3 | Antrean, persetujuan, publish API | 1 minggu tanpa salah terbit |
| 3. Analitik | Minggu 3-4 | Insights dan laporan otomatis | Angka cocok dengan aplikasi |
| 4. Auto-publish | Paling cepat minggu 5 | Hanya Ngobrol dan Nemu; afiliasi tetap disetujui manual | Persetujuan tertulis pemilik |

Review mingguan pertama: Minggu, 6 Desember. Draf Harbolnas disiapkan sebelum 8 Desember dan hanya memuat diskon yang sudah diverifikasi.
