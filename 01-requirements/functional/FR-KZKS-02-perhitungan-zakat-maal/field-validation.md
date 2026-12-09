# Field Validation — FR-KZKS-02 Perhitungan Zakat Maal

**Modul:** M1 | **Prioritas:** Must | **Referensi layar:** `ui-mockup.png` (label F1–F7)

## 1. Konvensi Umum

| Item | Ketentuan |
|---|---|
| Lapisan validasi | (a) **Client-side**: real-time saat *blur* dan saat tombol Hitung ditekan; (b) **Server-side**: validasi ulang yang otoritatif (FR-KZKS-10). |
| Format rupiah | Titik sebagai pemisah ribuan, integer, tanpa pecahan. Dikirim ke server tanpa pemisah. |
| Format gram | Koma sebagai pemisah desimal, maksimal 3 angka di belakang koma (`50` atau `50,25`). |
| Normalisasi | Spasi awal/akhir dibuang; nol di depan dihapus; field opsional kosong dianggap 0. |
| Batas maksimum rupiah | Rp 999.999.999.999 per field |
| Batas maksimum emas | 99.999,999 gram |

## 2. Daftar Field

| ID | Label | Tipe | Wajib | Format / Rentang | Default | Aturan Validasi | Pesan Kesalahan |
|---|---|---|---|---|---|---|---|
| F1 | Uang tunai, tabungan, deposito | Numerik (Rp, integer) | Tidak | 0 – 999.999.999.999 | 0 | Hanya digit; tidak negatif | "Hanya boleh berisi angka."<br>"Nilai tidak boleh negatif."<br>"Nilai melebihi batas maksimum Rp 999.999.999.999." |
| F2 | Emas, perak & logam mulia | Numerik (gram, desimal) | Tidak | 0 – 99.999,999 | 0 | Hanya digit dan satu koma; maks 3 desimal; nilai rupiah dikonversi dengan harga emas pada parameter aktif dan ditampilkan sebagai petunjuk | "Masukkan angka gram yang valid (contoh 50 atau 50,25)."<br>"Maksimal 3 angka di belakang koma."<br>"Nilai melebihi batas maksimum 99.999,999 gram." |
| F3 | Saham, surat berharga, reksa dana | Numerik (Rp, integer) | Tidak | 0 – 999.999.999.999 | 0 | Sama dengan F1; nilai pasar saat ini | Sama dengan F1 |
| F4 | Properti / aset investasi | Numerik (Rp, integer) | Tidak | 0 – 999.999.999.999 | 0 | Sama dengan F1; hanya aset yang diperdagangkan / disewakan | Sama dengan F1 |
| F5 | Piutang lancar | Numerik (Rp, integer) | Tidak | 0 – 999.999.999.999 | 0 | Sama dengan F1; hanya piutang yang diharapkan dapat ditagih | Sama dengan F1 |
| F6 | Utang jatuh tempo | Numerik (Rp, integer) | Tidak | 0 – 999.999.999.999 | 0 | Sama dengan F1; menjadi pengurang total harta | Sama dengan F1 |
| F7 | Konfirmasi haul (dimiliki ≥ 12 bulan) | Boolean (checkbox) | Tidak (boleh tidak dicentang) | `true` / `false` | `false` | Tidak dicentang bukan kesalahan: sistem menampilkan status belum wajib beserta estimasi informasi (BR-03). Lama haul mengikuti parameter aktif. | Tidak ada. Dipakai catatan informasi: "Haul belum terpenuhi, zakat belum wajib dibayar." |

## 3. Aturan Validasi Lintas-Field dan Sistem

| ID | Aturan | Perilaku | Pesan |
|---|---|---|---|
| V-01 | Minimal satu komponen harta (F1–F5) bernilai > 0 | Hitung ditolak | "Isi minimal satu komponen harta." |
| V-02 | Total harta = F1 + (F2 × harga emas) + F3 + F4 + F5 ≤ Rp 999.999.999.999 | Hitung ditolak | "Total harta melebihi batas maksimum." |
| V-03 | Harta bersih = max(0, total harta − F6) | Bila F6 melebihi total harta, harta bersih dianggap Rp 0 dan status belum wajib | "Utang jatuh tempo melebihi total harta, harta bersih dihitung Rp 0." (informasi, bukan error) |
| V-04 | Parameter aktif (harga emas, nisab, kadar, lama haul) harus tersedia | Tombol Hitung dinonaktifkan | "Parameter syariah belum tersedia. Hubungi administrator." |
| V-05 | Wajib zakat bila **harta bersih ≥ nisab dan haul terpenuhi** (F7 = true) | Bila salah satu tidak terpenuhi, status belum wajib dan alasan ditampilkan | "Belum wajib zakat: haul belum terpenuhi." / "Belum wajib zakat: harta bersih belum mencapai nisab." |
| V-06 | Input desimal pada field rupiah | Ditolak | "Masukkan nominal rupiah tanpa pecahan." |
| V-07 | Server menerima nilai invalid yang lolos client | Respons 422 dengan daftar error per field | Pesan sama seperti tabel field |

## 4. Skenario Uji Validasi

| ID | Field | Input | Hasil yang Diharapkan |
|---|---|---|---|
| TC-01 | F1–F5 | Semua kosong | Error "Isi minimal satu komponen harta." |
| TC-02 | F1 | `abc` | Error "Hanya boleh berisi angka." |
| TC-03 | F1 | `-1.000` | Error "Nilai tidak boleh negatif." |
| TC-04 | F2 | `50,25` | Valid |
| TC-05 | F2 | `50,2555` | Error "Maksimal 3 angka di belakang koma." |
| TC-06 | F2 | `1,2,3` | Error "Masukkan angka gram yang valid (contoh 50 atau 50,25)." |
| TC-07 | F2 | `100.000` | Error melebihi batas maksimum gram |
| TC-08 | F6 | `300.000.000` dengan total harta 250.000.000 | Harta bersih Rp 0, status belum wajib, informasi tampil |
| TC-09 | F7 | Tidak dicentang, harta bersih ≥ nisab | Status belum wajib (haul), estimasi zakat tampil sebagai informasi |
| TC-10 | F1–F7 | Contoh mockup: 150.000.000; 50 g; 20.000.000; 0; 5.000.000; 10.000.000; haul dicentang | Harta bersih Rp 240.000.000, wajib zakat Rp 6.000.000 |
| TC-11 | Sistem | Parameter syariah belum ada | Tombol Hitung nonaktif dan pesan parameter belum tersedia |