# Field Validation — FR-KZKS-04 Dasar Hukum pada Setiap Hasil

**Modul:** M3 | **Prioritas:** Should | **Referensi layar:** `ui-mockup.png`

FR ini adalah fitur **tampilan** (bukan form input). Validasi mencakup (a) kontrol filter yang dipakai pengguna, (b) **data konten dasar hukum** yang ditampilkan (dikelola melalui FR-KZKS-09), dan (c) aturan penyajian pada halaman hasil.

## 1. Kontrol Pengguna

| ID | Label | Tipe | Wajib | Format / Rentang | Default | Aturan Validasi | Pesan Kesalahan |
|---|---|---|---|---|---|---|---|
| T1 | Filter dasar hukum (tab) | Pilihan tunggal | Ya | `SEMUA` / `ALQURAN_HADIS` / `FATWA` / `REGULASI` | `SEMUA` | Harus salah satu nilai yang valid; nilai tidak dikenal dikembalikan ke `SEMUA` | Tidak ada pesan; bila kategori tidak berisi item: "Belum ada dasar hukum pada kategori ini." |

## 2. Data Konten Dasar Hukum (validasi sebelum ditampilkan)

| ID | Atribut | Tipe | Wajib | Format / Rentang | Aturan Validasi | Pesan / Perilaku bila Tidak Valid |
|---|---|---|---|---|---|---|
| K1 | Jenis zakat | Enum | Ya | `PENGHASILAN` / `MAAL` | Harus sesuai jenis zakat pada hasil | Konten tidak ditampilkan pada jenis zakat lain |
| K2 | Kategori | Enum | Ya | `ALQURAN`, `HADIS`, `FATWA`, `REGULASI` | Salah satu nilai valid | Konten dilewati dan dicatat sebagai kesalahan data |
| K3 | Judul | Teks | Ya | 5 – 200 karakter | Tidak kosong; tanpa tag HTML | Konten dilewati |
| K4 | Ringkasan isi | Teks | Ya | 20 – 600 karakter | Tidak kosong; tanpa tag HTML | Konten dilewati |
| K5 | Sumber / rujukan | Teks | Ya | 5 – 255 karakter | Tidak kosong (BR-03: setiap dasar hukum wajib bersumber jelas) | Konten tidak ditampilkan |
| K6 | Komponen terkait | Multi-pilihan | Ya (minimal 1) | `KEWAJIBAN`, `NISAB`, `HAUL`, `KADAR` | Minimal satu komponen; dipakai untuk memetakan dasar hukum ke komponen hasil | Konten tetap tampil tanpa pemetaan dan dicatat sebagai peringatan |
| K7 | Status konten | Enum | Ya | `AKTIF` / `NONAKTIF` | Hanya konten `AKTIF` ditampilkan | Konten nonaktif disembunyikan |
| K8 | Berlaku untuk versi parameter | Rentang tanggal | Tidak | Tanggal mulai ≤ tanggal selesai | Bila diisi, tanggal mulai tidak boleh lebih akhir dari tanggal selesai | Konten dipakai hanya bila versi parameter hasil berada pada rentang |

## 3. Aturan Penyajian dan Sistem

| ID | Aturan | Perilaku | Pesan |
|---|---|---|---|
| V-01 | Setiap hasil perhitungan wajib menampilkan minimal satu dasar hukum (BR-01) | Tampilkan seluruh konten AKTIF yang cocok dengan jenis zakat dan versi parameter | — |
| V-02 | Konten harus sesuai jenis zakat dan versi parameter yang dipakai (BR-02) | Filter otomatis | — |
| V-03 | Setiap item wajib mencantumkan sumber (BR-03) | Item tanpa sumber tidak ditampilkan | — |
| V-04 | Jika tidak ada konten tersedia atau gagal dimuat (BR-04) | **Hasil perhitungan tetap ditampilkan**; bagian Dasar Hukum menampilkan catatan | "Dasar hukum untuk jenis zakat ini belum tersedia. Hasil perhitungan tetap valid." |
| V-05 | Kegagalan memuat konten tidak boleh menggagalkan hasil | Kegagalan terisolasi; tombol "Muat ulang dasar hukum" tersedia | "Dasar hukum gagal dimuat. Coba muat ulang." |
| V-06 | Teks konten dirender sebagai teks (bukan HTML) | Sanitasi keluaran | — |
| V-07 | Urutan tampilan: Al-Qur'an, Hadis, Fatwa, Regulasi | Pengurutan tetap | — |

## 4. Skenario Uji Validasi

| ID | Skenario | Hasil yang Diharapkan |
|---|---|---|
| TC-01 | Hasil zakat penghasilan dengan konten tersedia | Menampilkan dasar hukum zakat penghasilan |
| TC-02 | Hasil zakat maal dengan konten tersedia | Menampilkan dasar hukum zakat maal |
| TC-03 | Item tanpa sumber (K5 kosong) | Item tidak ditampilkan |
| TC-04 | Item berstatus NONAKTIF | Item tidak ditampilkan |
| TC-05 | Tidak ada konten untuk jenis zakat | Hasil tetap tampil + catatan dasar hukum belum tersedia |
| TC-06 | Layanan konten gagal dimuat | Hasil tetap tampil + pesan gagal muat + tombol muat ulang |
| TC-07 | Tab "Fatwa" dipilih | Hanya item kategori FATWA tampil |
| TC-08 | Tab dipilih tetapi kategori kosong | Pesan "Belum ada dasar hukum pada kategori ini." |
| TC-09 | Nilai filter tidak dikenal pada URL | Kembali ke `SEMUA` |
| TC-10 | Konten berisi tag HTML | Ditampilkan sebagai teks biasa |