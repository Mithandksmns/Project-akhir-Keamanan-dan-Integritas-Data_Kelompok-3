# Project Akhir Keamanan dan Integritas Data - Kelompok 3

Log audit keuangan koperasi mahasiswa yang dilindungi hash chain, Merkle tree, HMAC-SHA256, dan tanda tangan digital Ed25519. Sistem ini kami serang sendiri dengan 9 skenario, lalu kami ukur seberapa baik tiga verifikator mendeteksinya.

## Tujuan
- Membangun log audit sintetis berisi 2.025 transaksi simpan-pinjam (`id`, `timestamp`, `data`, `prev_hash`, `hash`, `hmac`).
- Membentuk Merkle tree per batch (300 entri per batch, 7 checkpoint). Root, jumlah entri, dan waktu checkpoint ditandatangani bendahara dengan Ed25519.
- Membandingkan tiga verifikator: **V-hash** (hash chain saja), **V-hmac** (hash chain + HMAC), dan **V-ttd** (hash chain + tanda tangan checkpoint).
- Menguji tiap verifikator terhadap serangan A1-A7 dari panduan, ditambah dua serangan pendalaman pilihan kelompok:
  - **A8:** checkpoint ditandatangani kunci privat palsu milik penyerang.
  - **A9:** truncation satu batch utuh beserta checkpoint-nya.
- Mengukur akurasi lokalisasi, waktu verifikasi, dan overhead penyimpanan.

### Konfigurasi
| Parameter | Nilai |
|---|---|
| Seed | 3025 |
| Jumlah entri | 2.025 |
| Ukuran batch Merkle | 300 |
| Algoritma tanda tangan | Ed25519 |
| Penanganan daun ganjil Merkle | Gandakan daun terakhir |
| ID konfigurasi | 48f5cb89 |

### Ringkasan hasil
| Serangan | V-hash | V-hmac | V-ttd |
|---|---|---|---|
| A1-A4 (ubah, hapus, sisip, tukar) | terdeteksi | terdeteksi | terdeteksi |
| A5 recompute tanpa kunci | lolos | terdeteksi | terdeteksi |
| A6 recompute + kunci HMAC bocor | lolos | lolos | terdeteksi |
| A7 truncation | lolos | lolos | terdeteksi |
| A8 checkpoint kunci palsu | lolos | lolos | terdeteksi |
| A9 truncation batch utuh + checkpoint | lolos | lolos | lolos |

- V-ttd menangkap 8 dari 9 serangan. A9 hanya bisa dicegah dari luar log, misalnya dengan menyimpan atau mengumumkan checkpoint terbaru secara rutin.
- Lokalisasi V-hash tepat pada entri sasaran (indeks 1012, toleransi ±1).
- Overhead: 96 byte per entri (hash, prev_hash, HMAC) dan 448 byte tanda tangan untuk seluruh log.
- Waktu verifikasi penuh sekitar 5,1 ms (1.000 entri) dan 59 ms (10.000 entri), sedangkan bukti Merkle satu entri sekitar 0,16-0,19 ms. Angka ini berubah sedikit pada tiap eksekusi.

## Isi Repository
- `kelompok_3_Project_KID.ipynb` - notebook utama: primitif kriptografi, pembangunan log dan checkpoint, verifikator, serangan A1-A9, analisis, Grafik 1 dan 2, serta interpretasi.
- `konfig_kelompok.json` - identitas dan konfigurasi kelompok, dihasilkan oleh notebook.
- `grafik1_deteksi.png` - Grafik 1: matriks deteksi serangan per verifikator.
- `grafik2_waktu.png` - Grafik 2: waktu verifikasi penuh vs bukti Merkle satu entri.
- `Laporan_Kelompok_3.pdf` - laporan evaluasi keamanan (maks. 15 halaman).
- `README.md` - dokumen ini.

## Cara Menjalankan
```bash
pip install cryptography pandas matplotlib
jupyter notebook kelompok_3_Project_KID.ipynb
```
Jalankan lewat *Restart & Run all*. Python 3.10+. Waktu eksekusi pada Grafik 2 bergantung pada mesin.

## Anggota Kelompok
- Hasinatuzzahro' Athira (25031554052) - Bagian A: identitas, konfigurasi, dan empat fungsi primitif (`serialisasi`, `hash_entri`, `hmac_entri`, `merkle_root`)
- Anisa Nur Laila (25031554027) - Bagian B: `verifikasi_rantai` dan pengecekan log asli lolos tiga verifikator
- Sasmitha Prihatining Tyas (25031554002) - Bagian C: serangan A5 dan A6, serta dua serangan pendalaman (A8 dan A9)
- Dian Febriyanti (25031554022) - Bagian D: Grafik 2, interpretasi, kesimpulan, dan README
