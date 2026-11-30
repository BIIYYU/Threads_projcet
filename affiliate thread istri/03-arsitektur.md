# Akun Fashion & Makeup Perempuan: Arsitektur dan Tahapan

Memakai rancangan yang sama dengan [MAUNYA.ID](../maunya/03-arsitektur.md). Belum ada kode yang dibangun; posting masih manual.

## Yang terpisah per akun

| Hal | Akun ini |
|---|---|
| Folder, draf, dan produk.csv | `affiliate thread istri/` |
| Token Threads | Token sendiri di `.env` |
| Sub ID | Awalan sendiri |
| Laporan | Tidak digabung dengan akun lain |
| Jam posting | 06.30, 11.45, 19.00 |

Pemeriksa otomatis nantinya menolak klaim kosmetik terlarang dan konten yang mirip dengan akun lain.

## Tahapan

1. Tentukan nama akun, pemilik akun affiliate, dan persetujuan gaya bahasa.
2. Posting manual draf non-afiliasi.
3. Isi produk.csv, mulai dari P01, P11, P05.
4. Review pertama: Senin, 7 Desember.
5. Otomasi menyusul setelah akses Threads API siap.
