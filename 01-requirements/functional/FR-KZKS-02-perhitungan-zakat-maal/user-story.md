User Story — FR-KZKS-02 Perhitungan Zakat Maal

Modul: M1 | Prioritas FR: Must | Aktor utama: Pengguna (muzakki)
Dependensi: FR-KZKS-03 (parameter syariah), FR-KZKS-04 (dasar hukum), FR-KZKS-10 (validasi input)

Ringkasan
ID	Judul	Prioritas
US-02-01	Menghitung zakat maal	Must
US-02-02	Mengisi berbagai jenis harta termasuk emas	Must
US-02-03	Mengurangkan utang jatuh tempo	Must
US-02-04	Mengonfirmasi haul dan memahami status belum wajib	Must
US-02-05	Melihat rincian perhitungan	Should
US-02-06	Mendapat pesan kesalahan yang jelas	Must
US-02-01 — Menghitung zakat maal

Sebagai muzakki, saya ingin memasukkan harta saya dan mendapat jumlah zakat maal yang harus dibayar, sehingga saya dapat menunaikan zakat harta dengan tepat.

Kriteria penerimaan

Diberikan harta bersih Rp 240.000.000 (di atas nisab Rp 127.500.000) dan haul terpenuhi, ketika saya menekan Hitung Zakat, maka sistem menampilkan status Wajib zakat dan zakat Rp 6.000.000 (2,5%).
Hasil menyertakan ringkasan dasar hukum (FR-KZKS-04).
US-02-02 — Mengisi berbagai jenis harta termasuk emas

Sebagai muzakki, saya ingin mengisi tabungan, emas, saham, properti investasi, dan piutang, sehingga seluruh harta wajib zakat saya terhitung.

Kriteria penerimaan

Diberikan saya mengisi emas 50 gram, maka sistem menampilkan petunjuk nilai rupiah (50 × harga emas parameter aktif) dan memakainya dalam total harta.
Diberikan hanya sebagian komponen yang saya isi, maka komponen kosong dianggap Rp 0.
Diberikan semua komponen harta kosong, maka muncul pesan "Isi minimal satu komponen harta."
US-02-03 — Mengurangkan utang jatuh tempo

Sebagai muzakki, saya ingin memasukkan utang jatuh tempo, sehingga zakat dihitung dari harta bersih.

Kriteria penerimaan

Diberikan total harta Rp 250.000.000 dan utang Rp 10.000.000, maka harta bersih yang dihitung adalah Rp 240.000.000.
Diberikan utang melebihi total harta, maka harta bersih dihitung Rp 0 dan sistem menampilkan informasi penjelasan (bukan error).
US-02-04 — Mengonfirmasi haul dan memahami status belum wajib

Sebagai muzakki, saya ingin menyatakan apakah hartaku sudah dimiliki 12 bulan, sehingga sistem menentukan kewajiban zakat dengan benar.

Kriteria penerimaan

Diberikan harta bersih ≥ nisab tetapi haul tidak dicentang, maka status Belum wajib zakat, zakat saat ini Rp 0, dengan alasan "haul belum terpenuhi" dan estimasi informasi Rp 6.000.000.
Diberikan haul dicentang tetapi harta bersih < nisab, maka status Belum wajib zakat dengan alasan "belum mencapai nisab".
Lama haul mengikuti parameter aktif (default 12 bulan).
US-02-05 — Melihat rincian perhitungan

Sebagai muzakki, saya ingin melihat rincian tiap komponen harta, utang, nisab, dan kadar, sehingga saya dapat memeriksa dan memahami hasil.

Kriteria penerimaan

Diberikan hasil tampil, maka tersedia rincian komponen harta, utang, harta bersih, nisab, status haul, kadar, serta versi dan tanggal berlaku parameter.
US-02-06 — Mendapat pesan kesalahan yang jelas

Sebagai muzakki, saya ingin pesan kesalahan spesifik pada isian yang salah, sehingga saya dapat memperbaikinya dengan cepat.

Kriteria penerimaan

Diberikan input emas 50,2555, maka muncul pesan "Maksimal 3 angka di belakang koma."
Diberikan input non-angka atau negatif pada field rupiah, maka muncul pesan sesuai aturan pada field-validation.md.
Diberikan parameter syariah belum tersedia, maka tombol Hitung nonaktif dengan pesan yang menjelaskan penyebabnya.