User Story — FR-KZKS-01 Perhitungan Zakat Penghasilan

Modul: M1 | Prioritas FR: Must | Aktor utama: Pengguna (muzakki)
Dependensi: FR-KZKS-03 (parameter syariah), FR-KZKS-04 (dasar hukum), FR-KZKS-10 (validasi input)

Ringkasan
ID	Judul	Prioritas
US-01-01	Menghitung zakat penghasilan	Must
US-01-02	Mengetahui status belum wajib zakat	Must
US-01-03	Mendapat pesan kesalahan yang jelas	Must
US-01-04	Mengurangkan pengeluaran pokok (metode Neto)	Should
US-01-05	Memilih periode bulanan atau tahunan	Should
US-01-06	Melihat parameter yang dipakai pada hasil	Should
US-01-01 — Menghitung zakat penghasilan

Sebagai muzakki, saya ingin memasukkan penghasilan saya dan mendapat jumlah zakat penghasilan yang harus dibayar, sehingga saya dapat menunaikan zakat dengan nominal yang tepat.

Kriteria penerimaan

Diberikan parameter aktif nisab Rp 127.500.000/tahun dan kadar 2,5%, metode Neto, periode Bulanan, ketika saya mengisi penghasilan Rp 12.000.000, penghasilan lain Rp 2.000.000, pengeluaran Rp 3.000.000 lalu menekan Hitung Zakat, maka sistem menampilkan penghasilan neto Rp 11.000.000, nisab bulanan Rp 10.625.000, status Wajib zakat, dan zakat Rp 275.000.
Diberikan hasil sudah tampil, ketika saya melihat halaman hasil, maka terdapat ringkasan dasar hukum (FR-KZKS-04).
US-01-02 — Mengetahui status belum wajib zakat

Sebagai muzakki, saya ingin tahu apakah penghasilan saya belum mencapai nisab, sehingga saya paham bahwa saya belum wajib berzakat dan tidak salah membayar.

Kriteria penerimaan

Diberikan penghasilan neto bulanan Rp 8.000.000 (di bawah nisab bulanan Rp 10.625.000), ketika saya menekan Hitung Zakat, maka sistem menampilkan status Belum wajib zakat, zakat Rp 0, serta nilai nisab pembanding.
US-01-03 — Mendapat pesan kesalahan yang jelas

Sebagai muzakki, saya ingin pesan kesalahan yang spesifik pada setiap isian yang salah, sehingga saya bisa memperbaikinya dengan cepat.

Kriteria penerimaan

Diberikan penghasilan bulanan dikosongkan, ketika saya menekan Hitung Zakat, maka field berwarna merah dengan pesan "Penghasilan bulanan wajib diisi." dan hasil tidak ditampilkan.
Diberikan pengeluaran melebihi total penghasilan, ketika saya menekan Hitung Zakat, maka muncul pesan "Pengeluaran tidak boleh melebihi total penghasilan."
Diberikan ada lebih dari satu kesalahan, maka banner ringkasan menyebut jumlah isian yang harus diperbaiki.
US-01-04 — Mengurangkan pengeluaran pokok (metode Neto)

Sebagai muzakki, saya ingin memasukkan kebutuhan pokok atau cicilan utang jatuh tempo sebagai pengurang, sehingga zakat dihitung dari penghasilan neto sesuai metode yang berlaku.

Kriteria penerimaan

Diberikan metode parameter aktif = Neto, ketika saya mengisi pengeluaran, maka nilainya dikurangkan dari total penghasilan sebelum dibandingkan dengan nisab.
Diberikan metode parameter aktif = Bruto, maka field pengeluaran dinonaktifkan dan tidak memengaruhi hasil.
US-01-05 — Memilih periode bulanan atau tahunan

Sebagai muzakki, saya ingin memilih menghitung per bulan atau per tahun, sehingga perhitungan sesuai cara saya menunaikan zakat.

Kriteria penerimaan

Diberikan periode Bulanan, maka pembanding adalah nisab bulanan (nisab ÷ 12).
Diberikan periode Tahunan, maka pembanding adalah nisab tahunan dan nominal diisi sebagai total setahun.
Periode default adalah Bulanan.
US-01-06 — Melihat parameter yang dipakai pada hasil

Sebagai muzakki, saya ingin melihat nisab, kadar, metode, dan tanggal berlaku parameter yang dipakai, sehingga saya yakin hasilnya akurat dan dapat ditelusuri.

Kriteria penerimaan

Diberikan hasil perhitungan tampil, maka tertera nisab, kadar zakat, metode (Bruto/Neto), versi parameter, dan tanggal berlaku.
Diberikan administrator mengubah parameter (FR-KZKS-03), ketika saya menghitung ulang, maka hasil memakai parameter versi terbaru.