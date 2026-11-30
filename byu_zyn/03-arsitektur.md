# byu_zyn: Arsitektur dan Tahapan

Memakai rancangan yang sama dengan [MAUNYA.ID](../maunya/03-arsitektur.md). Belum ada kode yang dibangun; posting masih manual.

## Yang terpisah per akun

| Hal | byu_zyn |
|---|---|
| Folder, draf, dan produk.csv | `byu_zyn/` |
| Token Threads | Token sendiri di `.env` |
| Sub ID | Awalan `byu_` |
| Laporan | Tidak digabung dengan MAUNYA.ID |
| Jam posting | 07.00, 12.30, 19.30 |

Pemeriksa konten otomatis nantinya juga membandingkan kemiripan **antar akun** supaya tidak ada konten yang disalin.

## Tahapan

1. Pemilik menyetujui identitas, lalu posting manual.
2. Isi produk.csv, mulai dari B01, B05, B09.
3. Review pertama: Senin, 7 Desember.
4. Otomasi menyusul setelah akses Threads API siap.
