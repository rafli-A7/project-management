# Field Validation — FR-KZKS-01 Perhitungan Zakat Penghasilan

**Modul:** M1 | **Prioritas:** Must | **Referensi layar:** `ui-mockup.png` (label F1–F4)

## 1. Konvensi Umum

| Item | Ketentuan |
|---|---|
| Lapisan validasi | (a) **Client-side**: real-time saat *blur* dan saat tombol Hitung ditekan; (b) **Server-side**: validasi ulang yang bersifat otoritatif (FR-KZKS-10). |
| Format angka | Tampilan Indonesia: titik sebagai pemisah ribuan (`12.000.000`). Pemisah ribuan ditambahkan otomatis saat mengetik; nilai dikirim ke server sebagai bilangan bulat tanpa pemisah. |
| Mata uang | Rupiah bulat, tanpa pecahan sen. |
| Normalisasi | Spasi di awal/akhir dibuang; angka nol di depan dihapus (`00123` menjadi `123`). |
| Batas maksimum nominal | Rp 999.999.999.999 (kurang dari Rp 1 triliun). |
| Bahasa pesan | Bahasa Indonesia, singkat, menyebut nama field dan cara memperbaiki. |

## 2. Daftar Field

| ID | Label | Tipe | Wajib | Format / Rentang | Default | Aturan Validasi | Pesan Kesalahan |
|---|---|---|---|---|---|---|---|
| F1 | Penghasilan bulanan (gaji/honor) | Numerik (Rp, integer) | Ya | 1 – 999.999.999.999 | Kosong | Tidak boleh kosong; hanya digit; harus > 0; ≤ batas maksimum | Kosong: "Penghasilan bulanan wajib diisi."<br>Bukan angka: "Hanya boleh berisi angka."<br>≤ 0: "Penghasilan bulanan harus lebih dari Rp 0."<br>> maks: "Nilai melebihi batas maksimum Rp 999.999.999.999." |
| F2 | Penghasilan lain | Numerik (Rp, integer) | Tidak | 0 – 999.999.999.999 | 0 | Kosong dianggap 0; hanya digit; tidak boleh negatif | Bukan angka: "Hanya boleh berisi angka."<br>Negatif: "Nilai tidak boleh negatif."<br>> maks: "Nilai melebihi batas maksimum Rp 999.999.999.999." |
| F3 | Pengeluaran kebutuhan pokok / cicilan utang jatuh tempo | Numerik (Rp, integer) | Tidak | 0 – (F1 + F2) | 0 | Kosong dianggap 0; hanya digit; tidak negatif; **tidak boleh melebihi F1 + F2**. Hanya diperhitungkan bila metode parameter aktif = Neto; bila metode = Bruto, field dinonaktifkan dan nilainya diabaikan. | Bukan angka: "Hanya boleh berisi angka."<br>Negatif: "Nilai tidak boleh negatif."<br>Melebihi: "Pengeluaran tidak boleh melebihi total penghasilan." |
| F4 | Periode perhitungan | Pilihan tunggal (radio) | Ya | `BULANAN` / `TAHUNAN` | `BULANAN` | Harus salah satu nilai yang valid | "Pilih periode perhitungan." |

**Makna periode:** `BULANAN` berarti nilai F1–F3 adalah nominal per bulan dan dibandingkan dengan nisab bulanan (nisab ÷ 12). `TAHUNAN` berarti nilai F1–F3 adalah total setahun dan dibandingkan dengan nisab tahunan.

## 3. Aturan Validasi Lintas-Field dan Sistem

| ID | Aturan | Perilaku | Pesan |
|---|---|---|---|
| V-01 | F1 + F2 harus > 0 | Hitung ditolak | "Total penghasilan harus lebih dari Rp 0." |
| V-02 | F3 ≤ F1 + F2 (metode Neto) | Hitung ditolak, field F3 ditandai merah | "Pengeluaran tidak boleh melebihi total penghasilan." |
| V-03 | Parameter syariah aktif (harga emas, nisab, kadar) harus tersedia | Tombol Hitung dinonaktifkan | "Parameter syariah belum tersedia. Hubungi administrator." |
| V-04 | Input desimal pada field rupiah | Ditolak | "Masukkan nominal rupiah tanpa pecahan." |
| V-05 | Bila ada lebih dari satu error | Tampilkan banner ringkasan dan error per field | "Periksa {n} isian yang bertanda merah sebelum menghitung." |
| V-06 | Server menerima nilai yang lolos client tetapi invalid (mis. dimanipulasi) | Respons 422 dengan daftar error per field | Pesan sama seperti tabel field |

## 4. Skenario Uji Validasi

| ID | Field | Input | Hasil yang Diharapkan |
|---|---|---|---|
| TC-01 | F1 | (kosong) | Error "Penghasilan bulanan wajib diisi." |
| TC-02 | F1 | `abc` | Error "Hanya boleh berisi angka." |
| TC-03 | F1 | `0` | Error "Penghasilan bulanan harus lebih dari Rp 0." |
| TC-04 | F1 | `1.000.000.000.000` | Error melebihi batas maksimum |
| TC-05 | F1 | `12.000.000` | Valid |
| TC-06 | F2 | (kosong) | Valid, dianggap 0 |
| TC-07 | F2 | `-500.000` | Error "Nilai tidak boleh negatif." |
| TC-08 | F3 | `20.000.000` dengan F1 = 0 dan F2 = 2.000.000 | Error "Pengeluaran tidak boleh melebihi total penghasilan." |
| TC-09 | F3 | `3.000.000` dengan F1 + F2 = 14.000.000 | Valid |
| TC-10 | F3 | Metode parameter = Bruto | Field nonaktif, nilai diabaikan |
| TC-11 | F4 | Tidak ada pilihan terkirim | Error "Pilih periode perhitungan." |
| TC-12 | F1, F2, F3 | `1.500,5` | Error "Masukkan nominal rupiah tanpa pecahan." |
| TC-13 | Sistem | Parameter syariah belum ada | Tombol Hitung nonaktif dan pesan parameter belum tersedia |