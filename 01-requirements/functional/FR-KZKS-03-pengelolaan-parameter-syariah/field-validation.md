# Field Validation — FR-KZKS-03 Pengelolaan Parameter Syariah

**Modul:** M4 | **Prioritas:** Must | **Aktor:** Administrator | **Referensi layar:** `ui-mockup.png` (label F1–F8)

## 1. Konvensi Umum

| Item | Ketentuan |
|---|---|
| Lapisan validasi | (a) **Client-side**: real-time saat *blur* dan saat Simpan; (b) **Server-side**: otoritatif, termasuk pemeriksaan hak akses. |
| Otorisasi | Hanya peran **Administrator**. Peran lain menerima HTTP 403 dan pesan "Anda tidak memiliki hak akses ke halaman ini." |
| Format angka | Titik pemisah ribuan, koma pemisah desimal pada tampilan; dikirim ke server tanpa pemisah. |
| Normalisasi | Spasi awal/akhir dibuang; teks disanitasi dari tag HTML/skrip. |
| Pengelolaan versi | Setiap penyimpanan membuat **versi baru**; versi lama dinonaktifkan, tidak dihapus. |
| Audit | Setiap perubahan dicatat (FR-KZKS-11): pengguna, waktu, nilai lama, nilai baru, sumber. |

## 2. Daftar Field

| ID | Label | Tipe | Wajib | Format / Rentang | Default | Aturan Validasi | Pesan Kesalahan |
|---|---|---|---|---|---|---|---|
| F1 | Harga emas per gram | Numerik (Rp, integer) | Ya | 1 – 100.000.000 | Nilai versi aktif | Tidak boleh kosong; hanya digit; harus > 0; ≤ batas maksimum | Kosong: "Harga emas per gram wajib diisi."<br>Bukan angka: "Hanya boleh berisi angka."<br>≤ 0: "Nilai harus berupa angka lebih dari 0."<br>> maks: "Nilai melebihi batas maksimum Rp 100.000.000." |
| F2 | Nisab emas (gram) | Numerik (desimal) | Ya | 0,01 – 10.000; maks 2 desimal | 85 | Tidak kosong; > 0; maks 2 desimal | "Nisab emas wajib diisi."<br>"Nilai harus lebih dari 0."<br>"Maksimal 2 angka di belakang koma." |
| F3 | Kadar zakat penghasilan (%) | Numerik (persen, desimal) | Ya | 0,01 – 100; maks 2 desimal | 2,5 | Tidak kosong; > 0 dan ≤ 100 | "Kadar zakat penghasilan wajib diisi."<br>"Kadar harus antara 0,01% dan 100%." |
| F4 | Kadar zakat maal (%) | Numerik (persen, desimal) | Ya | 0,01 – 100; maks 2 desimal | 2,5 | Sama dengan F3 | "Kadar zakat maal wajib diisi."<br>"Kadar harus antara 0,01% dan 100%." |
| F5 | Lama haul (bulan) | Numerik (integer) | Ya | 1 – 36 | 12 | Tidak kosong; bilangan bulat | "Lama haul wajib diisi."<br>"Masukkan bilangan bulat antara 1 dan 36." |
| F6 | Metode perhitungan penghasilan | Pilihan tunggal | Ya | `BRUTO` / `NETO` | `NETO` | Harus salah satu nilai yang valid | "Pilih metode perhitungan penghasilan." |
| F7 | Tanggal mulai berlaku | Tanggal | Ya | Format `DD MMM YYYY`; dikirim `YYYY-MM-DD` | Hari ini | Tidak kosong; tanggal valid; **≥ tanggal berlaku versi aktif**; ≤ hari ini + 365 hari; unik per parameter (tidak boleh sama dengan versi lain) | "Tanggal mulai berlaku wajib diisi."<br>"Format tanggal tidak valid."<br>"Tanggal tidak boleh lebih awal dari versi aktif saat ini ({tanggal})."<br>"Tanggal tidak boleh lebih dari 1 tahun ke depan."<br>"Sudah ada versi dengan tanggal berlaku yang sama." |
| F8 | Sumber / referensi | Teks | Ya | 5 – 255 karakter | Kosong | Tidak kosong setelah *trim*; panjang 5–255; tanpa tag HTML | "Sumber / referensi wajib diisi."<br>"Minimal 5 karakter."<br>"Maksimal 255 karakter." |

**Field otomatis (read-only):** Nisab (Rp) = F2 × F1, dihitung ulang setiap F1 atau F2 berubah dan tidak dapat diedit manual.

## 3. Aturan Validasi Lintas-Field dan Sistem

| ID | Aturan | Perilaku | Pesan |
|---|---|---|---|
| V-01 | Nilai baru harus berbeda dari versi aktif | Simpan ditolak | "Tidak ada perubahan nilai dibanding versi aktif." |
| V-02 | Setiap penyimpanan wajib menyertakan F7 dan F8 | Simpan ditolak | Pesan per field |
| V-03 | Konflik edit (*optimistic locking*): parameter diubah pengguna lain sejak halaman dimuat | Simpan ditolak | "Parameter telah diubah pengguna lain. Muat ulang halaman lalu coba lagi." |
| V-04 | Pengguna bukan Administrator | HTTP 403, form tidak dapat diakses | "Anda tidak memiliki hak akses ke halaman ini." |
| V-05 | Perubahan F1/F2 memicu hitung ulang nisab (Rp) | Otomatis saat simpan | Ditampilkan pada konfirmasi |
| V-06 | Versi lama tidak boleh dihapus | Tombol/endpoint hapus tidak tersedia | — |
| V-07 | Bila kebijakan pengesahan ahli syariah aktif (FR-KZKS-12) | Versi berstatus "Menunggu pengesahan" sampai disahkan | "Perubahan disimpan dan menunggu pengesahan ahli syariah." |
| V-08 | Jumlah error > 1 | Tampilkan banner ringkasan | "Perubahan belum disimpan. Periksa {n} isian yang bertanda merah." |

## 4. Skenario Uji Validasi

| ID | Field | Input | Hasil yang Diharapkan |
|---|---|---|---|
| TC-01 | F1 | (kosong) | Error "Harga emas per gram wajib diisi." |
| TC-02 | F1 | `-1.500.000` | Error "Nilai harus berupa angka lebih dari 0." |
| TC-03 | F1 | `1.520.000` | Valid; nisab (Rp) menjadi Rp 129.200.000 |
| TC-04 | F2 | `85,555` | Error "Maksimal 2 angka di belakang koma." |
| TC-05 | F3 | `120` | Error "Kadar harus antara 0,01% dan 100%." |
| TC-06 | F3 | `2,5` | Valid |
| TC-07 | F5 | `12,5` | Error "Masukkan bilangan bulat antara 1 dan 36." |
| TC-08 | F6 | Tidak dipilih | Error "Pilih metode perhitungan penghasilan." |
| TC-09 | F7 | `25 Nov 2026` dengan versi aktif berlaku 01 Des 2026 | Error "Tanggal tidak boleh lebih awal dari versi aktif saat ini (01 Des 2026)." |
| TC-10 | F7 | `01 Des 2026` (sudah ada versi dengan tanggal sama) | Error "Sudah ada versi dengan tanggal berlaku yang sama." |
| TC-11 | F7 | Tanggal > 1 tahun ke depan | Error "Tanggal tidak boleh lebih dari 1 tahun ke depan." |
| TC-12 | F8 | (kosong) | Error "Sumber / referensi wajib diisi." |
| TC-13 | F8 | `<script>x</script>` | Tag dibuang / ditolak; teks disanitasi |
| TC-14 | Semua | Nilai sama dengan versi aktif | Error "Tidak ada perubahan nilai dibanding versi aktif." |
| TC-15 | Akses | Pengguna non-administrator membuka halaman | HTTP 403 dan pesan tidak punya hak akses |
| TC-16 | Simpan valid | F1 = 1.520.000, F7 = 10 Des 2026, F8 terisi | Versi baru tersimpan, versi lama nonaktif, nisab dihitung ulang, log audit tercatat |