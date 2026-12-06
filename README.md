# Smart PDWK Pemutus Mikro

Kalkulator untuk mensimulasikan **Smart PDWK** pemutus kredit mikro. Masukkan angka dari dashboard, lalu kalkulator menampilkan kategori PDWK dan perkiraan limit.

Dibuat oleh **Micro Modelling and Analysis Department · Micro Risk Group**.

## Cara pakai

1. Buka link kalkulator.
2. Pilih jabatan: **Kaunit**, **MBM**, atau **Pinca**.
3. Isi 4 indikator. Kalau angkanya belum ada, cukup pilih status warnanya.
4. Hasilnya langsung muncul. Buka halaman **Evaluasi** untuk melihat apa yang perlu diperbaiki supaya naik kategori.

## Aturan singkat

**1. Gate lagging**
Lolos bila LAR+WO 24 bulan terakhir **< 7%**.

**2. Leading indicators**
Indikator dihitung terpenuhi bila statusnya hijau atau kuning.

| Indikator | Hijau | Kuning | Merah |
|---|---|---|---|
| Saving < 1 angsuran | ≤ 10% | ≤ 35% | > 35% |
| ETL / Disbursement KUR | ≤ 50% | ≤ 75% | > 75% |
| KUR tidak eligible | 0% | ≤ 6% | > 6% |

**3. Kategori PDWK**

| Gate | Leading terpenuhi | PDWK |
|---|---|---|
| Lolos | ≥ 1 | 100% |
| Lolos | 0 | 75% |
| Tidak lolos | 3 | 75% |
| Tidak lolos | 1–2 | 40% |
| Tidak lolos | 0 | Stop |

**Limit = limit normal × PDWK.** Limit normal: Kaunit Rp100 jt, MBM Rp250 jt, Pinca Rp500 jt.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Kalkulator (semua tampilan dan logika ada di sini) |
| `manifest.json`, `sw.js` | Supaya bisa dipasang di layar HP seperti aplikasi |
| `icon-192.png`, `icon-512.png` | Ikon aplikasi |

## Update kalkulator

Kalau ada perubahan, ganti filenya di repo ini lalu upload ulang folder ke Netlify (tab **Deploys** → seret folder). Link kalkulator tidak berubah.

## Catatan

Ini hanya simulasi berdasarkan aturan *rule-based* Smart PDWK. Kategori resmi tetap mengikuti hasil perhitungan MRM.
