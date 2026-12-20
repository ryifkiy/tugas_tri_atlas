# ATLAS (Aplikasi Terpadu Logistik dan Absensi Sport) — Inventaris, Peminjaman, dan Absensi

Aplikasi satu halaman (HTML, CSS, JavaScript) tanpa XAMPP, server, atau database.

## Menjalankan
Buka `index.html` di browser (klik dua kali). Bisa juga dibuka di HP dengan memindahkan berkas ini ke HP.

## Isi
- **Dashboard**: barang yang sedang di luar, peminjaman terlambat, ringkasan angka.
- **Peminjaman**: catat pinjam (cek stok), tandai kembali, daftar inventaris (tambah barang, stok + dan −, ubah nama, hapus).
- **Riwayat**: otomatis terisi setelah barang dikembalikan, lengkap dengan status Tepat waktu / Terlambat.
- **Absensi**: tambah dan hapus nama anggota, buat sesi kegiatan, lalu pilih status Hadir, Izin, Sakit, Alpa. Nama anggota juga dipakai sebagai pilihan peminjam.
- **Akun**: hanya ada satu akun, yaitu admin. Nama, username, dan password bisa diubah.

## Akun awal
Username `admin`, password `admin123`. Segera ganti password di halaman Akun setelah masuk pertama kali.

## Catatan
- Data tersimpan di browser (localStorage), jadi tidak dibagi antarperangkat. Tombol **Kembalikan ke data contoh** ada di halaman Akun.
- Halaman masuk hanya pembatas tampilan di sisi browser, bukan pengamanan sungguhan.
- Saat dibuka lewat tautan yang dipublikasikan, data tersinkron antarperangkat untuk pembuka yang punya akses tulis. Selain itu data hanya tersimpan di perangkat masing-masing.
- `Laporan_Web_ATLAS.docx` memuat alur, tampilan, aturan validasi, dan hasil pengujian; `screenshot/` berisi semua gambar.
