User Story — FR-KZKS-04 Dasar Hukum pada Setiap Hasil

Modul: M3 | Prioritas FR: Should | Aktor utama: Pengguna (muzakki)
Dependensi: FR-KZKS-01, FR-KZKS-02 (hasil perhitungan), FR-KZKS-09 (pengelolaan konten dasar hukum)

Ringkasan
ID	Judul	Prioritas
US-04-01	Melihat dasar hukum pada hasil zakat	Should
US-04-02	Memahami hubungan dasar hukum dengan komponen hasil	Should
US-04-03	Memfilter dasar hukum per kategori	Could
US-04-04	Melihat sumber rujukan setiap dasar hukum	Should
US-04-05	Tetap mendapat hasil bila dasar hukum tidak tersedia	Should
US-04-01 — Melihat dasar hukum pada hasil zakat

Sebagai muzakki, saya ingin melihat dasar hukum di setiap hasil perhitungan, sehingga saya yakin kewajiban dan besaran zakat saya memiliki landasan syar'i yang jelas.

Kriteria penerimaan

Diberikan hasil zakat penghasilan tampil, maka bagian Dasar Hukum menampilkan dalil, fatwa, dan regulasi yang relevan dengan zakat penghasilan.
Diberikan hasil zakat maal tampil, maka bagian Dasar Hukum menampilkan dasar hukum zakat maal.
Setiap hasil menampilkan minimal satu dasar hukum bila konten tersedia.
US-04-02 — Memahami hubungan dasar hukum dengan komponen hasil

Sebagai muzakki, saya ingin tahu dasar hukum mana yang melandasi nisab, haul, dan kadar pada hasil saya, sehingga saya memahami alasan di balik angka yang tampil.

Kriteria penerimaan

Diberikan hasil tampil, maka tersedia penjelasan singkat hubungan dasar hukum dengan komponen nisab, kadar, dan haul (atau tanpa haul untuk zakat penghasilan).
Setiap item dasar hukum menampilkan tag komponen terkait.
US-04-03 — Memfilter dasar hukum per kategori

Sebagai muzakki, saya ingin menyaring dasar hukum menurut kategori (Al-Qur'an & Hadis, Fatwa, Regulasi), sehingga saya cepat menemukan jenis rujukan yang saya cari.

Kriteria penerimaan

Filter default adalah Semua.
Ketika saya memilih Fatwa, maka hanya item kategori fatwa tampil.
Diberikan kategori tidak memiliki item, maka muncul pesan "Belum ada dasar hukum pada kategori ini."
US-04-04 — Melihat sumber rujukan setiap dasar hukum

Sebagai muzakki, saya ingin setiap dasar hukum mencantumkan sumbernya, sehingga saya dapat memverifikasi sendiri.

Kriteria penerimaan

Setiap item menampilkan sumber/rujukan (mis. nama fatwa, undang-undang, atau surat dan ayat).
Item tanpa sumber tidak ditampilkan.
Konten yang tampil sesuai jenis zakat dan versi parameter yang dipakai pada hasil.
US-04-05 — Tetap mendapat hasil bila dasar hukum tidak tersedia

Sebagai muzakki, saya ingin hasil perhitungan tetap muncul walaupun dasar hukum belum tersedia atau gagal dimuat, sehingga saya tidak kehilangan hasil utama.

Kriteria penerimaan

Diberikan konten dasar hukum tidak tersedia, maka hasil perhitungan tetap tampil lengkap dan bagian Dasar Hukum menampilkan catatan "Dasar hukum untuk jenis zakat ini belum tersedia."
Diberikan konten gagal dimuat, maka tersedia tombol Muat ulang dasar hukum tanpa mengulang perhitungan.