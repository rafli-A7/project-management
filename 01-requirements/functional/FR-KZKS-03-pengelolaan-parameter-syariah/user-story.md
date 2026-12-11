User Story — FR-KZKS-03 Pengelolaan Parameter Syariah

Modul: M4 | Prioritas FR: Must | Aktor utama: Administrator
Dependensi: FR-KZKS-08 (autentikasi), FR-KZKS-11 (log audit), FR-KZKS-12 (pengesahan ahli syariah)

Ringkasan
ID	Judul	Prioritas
US-03-01	Melihat parameter aktif dan riwayat versi	Must
US-03-02	Mengubah parameter dengan tanggal berlaku	Must
US-03-03	Nisab dihitung ulang otomatis	Must
US-03-04	Mempertahankan riwayat versi	Must
US-03-05	Membatasi akses hanya untuk administrator	Must
US-03-06	Mendapat pesan kesalahan yang jelas	Should
US-03-07	Perubahan tercatat pada log audit	Should
US-03-01 — Melihat parameter aktif dan riwayat versi

Sebagai administrator, saya ingin melihat seluruh parameter aktif beserta riwayat versinya, sehingga saya tahu nilai mana yang sedang dipakai kalkulator.

Kriteria penerimaan

Diberikan saya login sebagai administrator, ketika membuka Parameter Syariah, maka tampil daftar harga emas, nisab emas, nisab (Rp), kadar penghasilan, kadar maal, lama haul, dan metode penghasilan, masing-masing dengan nilai aktif, tanggal berlaku, sumber, dan status.
Ketika saya memilih parameter, maka tampil riwayat versinya (versi, nilai, tanggal berlaku, pengubah, status).
US-03-02 — Mengubah parameter dengan tanggal berlaku

Sebagai administrator, saya ingin mengubah nilai parameter dengan menentukan tanggal mulai berlaku dan sumber referensi, sehingga perubahan ketentuan syariah dapat diterapkan tanpa mengubah kode program.

Kriteria penerimaan

Diberikan harga emas aktif Rp 1.500.000, ketika saya mengisi Rp 1.520.000, tanggal berlaku 10 Des 2026, sumber terisi, lalu Simpan Versi Baru, maka versi baru tersimpan dan perhitungan setelah tanggal berlaku memakai nilai baru.
Diberikan nilai sama dengan versi aktif, maka penyimpanan ditolak dengan pesan tidak ada perubahan nilai.
US-03-03 — Nisab dihitung ulang otomatis

Sebagai administrator, saya ingin nilai nisab dalam rupiah dihitung otomatis dari harga emas dan nisab emas, sehingga tidak ada kesalahan hitung manual.

Kriteria penerimaan

Diberikan harga emas Rp 1.520.000 dan nisab emas 85 gram, maka nisab (Rp) menjadi Rp 129.200.000 dan field ini tidak dapat diedit manual.
US-03-04 — Mempertahankan riwayat versi

Sebagai administrator, saya ingin versi lama dinonaktifkan tanpa dihapus, sehingga riwayat perhitungan tetap dapat ditelusuri.

Kriteria penerimaan

Diberikan versi baru berlaku, maka versi sebelumnya berstatus Nonaktif dan tetap tampil pada riwayat.
Tidak tersedia fungsi hapus untuk versi parameter.
US-03-05 — Membatasi akses hanya untuk administrator

Sebagai pemilik sistem, saya ingin hanya administrator yang dapat mengubah parameter, sehingga ketentuan syariah tidak diubah pihak yang tidak berwenang.

Kriteria penerimaan

Diberikan pengguna non-administrator, ketika mencoba membuka halaman atau memanggil endpoint ubah parameter, maka akses ditolak (403) dan perubahan tidak tersimpan.
US-03-06 — Mendapat pesan kesalahan yang jelas

Sebagai administrator, saya ingin pesan kesalahan spesifik saat nilai tidak valid, sehingga saya dapat memperbaikinya sebelum menyimpan.

Kriteria penerimaan

Diberikan harga emas -1.500.000, tanggal berlaku lebih awal dari versi aktif, dan sumber kosong, ketika menekan Simpan Versi Baru, maka ketiga field ditandai merah dengan pesan masing-masing dan banner ringkasan "Periksa 3 isian yang bertanda merah".
Diberikan kadar zakat 120%, maka muncul pesan "Kadar harus antara 0,01% dan 100%."
US-03-07 — Perubahan tercatat pada log audit

Sebagai auditor/administrator, saya ingin setiap perubahan parameter tercatat, sehingga perubahan dapat dipertanggungjawabkan.

Kriteria penerimaan

Diberikan perubahan berhasil disimpan, maka log audit (FR-KZKS-11) memuat pengguna, waktu, nilai lama, nilai baru, dan sumber referensi.
Diberikan kebijakan pengesahan ahli syariah aktif (FR-KZKS-12), maka versi berstatus "Menunggu pengesahan" sampai disahkan.