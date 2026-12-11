# Pintarika - Portal Perkalian 1-100

Website statis (HTML + Tailwind CDN). Tidak perlu install apa pun.

## Menjalankan di VS Code
1. Buka folder `pintarika-website` di VS Code (File > Open Folder).
2. Pasang ekstensi **Live Server** (Ritwick Dey).
3. Klik kanan `index.html` > **Open with Live Server**.

Butuh internet karena Tailwind, font, dan ikon dimuat dari CDN.

## Struktur
- `index.html` : pintu masuk, langsung ke halaman login
- `masuk-desktop/` : login
- `*-siswa-desktop/` : halaman siswa (beranda, capaian, tujuan, kuis, games, nilai)
- `dasbor-guru-desktop/`, `kelola-soal-guru-desktop/`, `data-siswa-guru-desktop/` : halaman guru
- `assets/logo.png` : logo
- `assets/pintarika-store.js` : akun, sesi, dan penyimpanan data (dipakai semua halaman)

## Akun
Siswa (NISN / PIN): 0001458288 Aisyah Putri 112233, 0001458291 Budi Santoso 223344, 0001458302 Dimas Pratama 334455, 0001458305 Nadia Kusuma 445566, 0001394112 Fajar Nugroho 556677.
Guru (NIP / PIN): 198503122010012001 Ibu Siti Aminah 654321, 197902152005011002 Bapak Ahmad Fauzi 765432, 198807202012022003 Ibu Rina Wulandari 876543, 198212052008012005 Ibu Maya Lestari 135790, 199001102015031004 Bapak Dedi Kurniawan 987654.
Daftar akun ada di bagian atas `assets/pintarika-store.js` (variabel `SW` dan `GR`).

## Kesesuaian dengan materi sekolah
Acuan: Capaian Pembelajaran Matematika Fase B (Kelas 3 SD), Kurikulum Merdeka: melakukan perkalian bilangan cacah sampai 100 dengan benda konkret, gambar, dan simbol, serta menyelesaikan masalah yang berkaitan dengan perkalian dan kelipatan.
- 100 fakta perkalian = tabel 1 sampai 10 (setiap tabel punya 10 fakta).
- Bab 1: tabel 1-5 (50 fakta, Level 1-50). Bab 2: tabel 6 dan 7 (20 fakta, Level 51-70). Bab 3: tabel 8, 9, dan 10 (30 fakta, Level 71-100).
- Soal cerita dan kalimat matematika (misalnya 7 x [ ] = 56) dilatih lewat kuis dan game, dihitung terpisah dari 100 fakta.
- Batas tuntas satu bab: nilai kuis minimal 80. Bab berikutnya terbuka setelah bab sebelumnya tuntas.
- Siswa berstatus Tuntas jika sudah menguasai minimal 80 dari 100 fakta; Bimbingan jika rata-rata nilai kuis di bawah 80.
- NISN memakai 10 digit sesuai format asli.

## Master akses guru
Setelah login sebagai guru, tombol "Master Akses" muncul di semua halaman guru. Guru bisa menambah, mengubah, dan menghapus materi (judul, bab, isi, status Aktif/Draf), serta mengubah nilai per bab dan catatan tiap siswa. Perubahan langsung tampil di akun siswa (tombol "Baca materi" di Beranda, nilai, dan catatan guru di halaman Nilai).

## Catatan
Data (materi, nilai, soal, bintang) tersimpan di localStorage browser, bukan database. Login hanya penghalang tampilan.

## Online
Upload seluruh folder ke Netlify, Vercel, GitHub Pages, atau hosting biasa. Jaga susunan folder.
