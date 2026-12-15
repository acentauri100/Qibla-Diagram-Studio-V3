# Qibla Diagram Studio V3 — dimensi dan simulasi praktik

Pembaruan V3 mempertahankan algoritma astronomi V2 dan menambahkan `practice.js`. Unggah **semua file** dalam paket ini ke root repository GitHub Pages.

## Fitur baru

- Preset diameter alas 200, 250, 300, 400, 500, 600 mm. Mode proporsional mengikuti rasio 36:33:40:45; mode mandiri memungkinkan diameter dial, diameter diagram dalam, diameter alas, panjang dan lebar alidade diubah dalam batas geometris. Kontur SVG mengikuti input, bukan ukuran halaman.
- Tabel spesifikasi fisik: jarak waktu radial, jarak busur dan tali busur kalender, jarak azimut, lebar cincin dan dimensi komponen; ekspor `06_Spesifikasi.csv`.
- Gnomon: tinggi efektif, diameter, batas area tertutup, panjang minimum, margin tepi, bidang penerima (dial, alas sebidang, atau eksternal), ketidakpastian baca melintang. Simulasi pada tanggal yang dipilih, masing-masing kejadian rashdul atau waktu manual.
- L = H / tan(h), untuk pusat Matahari di atas ufuk geometris. Status OK/CAUTION/SHORT/LONG/NO_RANGE/NO_SUN/NO_EVENT. Minimum default 50 mm dan margin 2 mm merupakan kriteria rekayasa yang dapat diubah, bukan hasil validasi lapangan. Tinggi yang disarankan = Lmin tan(h) sampai Lmax tan(h).
- CSV data harian mencakup kelayakan bayangan dan estimasi galat baca melintang saja (atan(error/L)). Bukan akurasi keseluruhan.
- Berkas JSON V2 dapat dimuat; parameter baru diisi dengan nilai default.
- Bidang alas hanya sah jika bidang penerima sebidang, tidak terhalang dial; tinggi gnomon diukur dari permukaan penerima. Pratinjau bayangan bukan file cetak.
- SVG tidak menulis CDR native. Impor ke CorelDRAW, ukur kontur nominal dan cetak 100%, periksa garis kalibrasi.

## Dokumentasi versi sebelumnya (fitur yang dipertahankan)

# Qibla Diagram Studio — Desain Parametrik V2

Generator instrumen falak parametrik, berbasis penelitian Muhammad Thoyfur, SH. (2021) dan Qibla Diagram V.3. Versi ini adalah paket situs statis dari Qibla Diagram Studio HTML, dengan kode dipisahkan untuk memudahkan pemeliharaan. Tidak memerlukan npm, server aplikasi, database, API key, atau CDN.

## Struktur

```text
index.html     Antarmuka, input, dan pratinjau
style.css      Tampilan responsif
astronomy.js   Koordinat, azimut, model Matahari, data rashdul harian
design.js      Palet, warna individual, ukuran teks dan garis per komponen
vector.js      Geometri mm, kalender, dial, alas azimut, alidade, lembar cetak
app.js         Interaksi, audit harian, GPS, SVG/CSV/JSON/ZIP
.nojekyll      Penanda agar Pages menyajikan file statis tanpa Jekyll
README.md      Panduan ini
```

Jaga nama file dan urutan script pada `index.html`; keempat script berbagi fungsi dan konstanta. Semua rujukan aset menggunakan path relatif agar berfungsi di root maupun subfolder. Buka `index.html` untuk penggunaan lokal; atau jalankan `python -m http.server 8000` dari folder ini dan buka `http://localhost:8000/`. GPS memerlukan izin browser dan konteks yang didukung (HTTPS/localhost); masukan manual selalu tersedia.

## Publikasi GitHub Pages (repository baru, disarankan)

1. Ekstrak ZIP terlebih dahulu, jangan unggah ZIP sebagai satu file.
2. Buat repository publik bernama `Qibla-Diagram-Studio` di GitHub (atau nama lain).
3. Di tab Code pilih Add file > Upload files. Unggah isi folder hasil ekstrak, termasuk `.nojekyll`, ke root repository (bukan folder pembungkus ZIP). Jika berkas tersembunyi tidak terlihat, aktifkan tampilan hidden files atau buat `.nojekyll` kosong dengan Add file > Create new file. Untuk paket statis sederhana ini, `.nojekyll` bersifat opsional.
4. Commit changes ke `main`.
5. Buka Settings > Pages. Pada Build and deployment, Source pilih Deploy from a branch; Branch pilih `main`, folder `/(root)`, lalu Save.
6. Setelah deploy sukses (lihat tab Actions atau Settings > Pages), buka URL yang ditampilkan GitHub, misalnya `https://acentauri100.github.io/Qibla-Diagram-Studio/` jika repository dibuat dengan akun dan nama tersebut.

Dokumentasi resmi: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Menambahkan ke Qibla Diagram V.3 tanpa menimpa situs lama

Jika situs lama sudah berjalan pada GitHub Pages, gunakan branch dan folder publikasi yang aktif. Buat subfolder `studio/` di dalam folder publikasi tersebut, lalu masukkan `index.html`, `style.css`, `astronomy.js`, `design.js`, `vector.js`, dan `app.js` ke dalamnya. Tidak perlu menimpa file root atau pengaturan Pages lama. `.nojekyll` hanya diperlukan di root publikasi bila ingin menonaktifkan Jekyll; jangan mengubah konfigurasi lama tanpa memeriksa kebutuhannya. Dengan URL V.3 yang sudah ada, alamat baru akan menjadi `https://acentauri100.github.io/Qibla-Diagram-V.3/studio/`. Tambahkan tautan berikut pada halaman lama jika diinginkan:

```html
<a href="./studio/">Buka Qibla Diagram Studio</a>
```

## Pembaruan dari versi sebelumnya

Unggah `index.html`, `style.css`, `design.js` (file baru), `vector.js`, `app.js`, dan `README.md` ke folder publikasi yang sama. `astronomy.js` tidak berubah; boleh diunggah ulang. `.nojekyll` tetap opsional. Jangan mengganti file lain di repository V.3 apabila Studio berada di subfolder.

### Desain komponen

- Pilih satu dari enam palet untuk semua komponen atau untuk masing-masing dial, alas dan alidade. Warna individual dapat dipilih melalui color picker. Palet hanya mengubah warna, tidak menghapus ukuran kustom.
- Ukuran teks, panjang tanda skala dan ketebalan garis diisi dalam mm nominal pada diameter 360 mm. Nilai aktual ditampilkan; semua mengikuti faktor diameter/360. Garis minor mengikuti proporsi terhadap garis mayor. Posisi sudut dan koordinat data tidak berubah.
- Alas azimut memuat nama lokasi, lintang dan bujur DMS, serta judul Qibla Diagram di area yang tertutup dial putar. Nama panjang dibungkus dan jika diperlukan diperkecil agar tidak terpotong. Ukuran identitas dapat dibatasi oleh ruang tersedia.
- Semua pengaturan desain diterapkan pada pratinjau, SVG komponen, lembar cetak, ZIP, dan JSON. JSON versi lama masih dapat dimuat (menggunakan desain standar). Reset komponen dan reset seluruh desain tidak mengubah data astronomis.
- Ukuran garis/teks yang besar, skala yang rapat atau kombinasi warna dengan kontras rendah dapat menurunkan keterbacaan. Periksa hasil akhir di CorelDRAW dan lakukan uji cetak. Palet gelap memerlukan lebih banyak tinta. Ukur dimensi nominal dari kontur tengah garis, bukan batas luar stroke.

## Penggunaan dan produksi

- Ubah lintang, bujur, lokasi, tahun (2006–2050), koordinat Kakbah, zona UTC, dan ketinggian. Zona waktu manual, tanpa penyesuaian DST otomatis. Default: Semarang, 2027, UTC+7.
- Ubah diameter dial (120–1000 mm), diameter poros, interval waktu dan rentang jam. Grafik dan ukuran vektor dihitung ulang.
- Pilih komponen dial putar, alas azimut, alidade, atau simulasi rakitan. Ekspor SVG individual atau ZIP berisi semua komponen, lembar cetak, data CSV, dan pengaturan JSON.
- Impor SVG di CorelDRAW, periksa ukuran kontur (halaman SVG memiliki margin minimal 1 mm), lalu Save As CDR. Ekspor CDR native tidak tersedia dari browser.
- Cetak pada skala 100% (actual size), ukur dua garis kalibrasi 100 mm pada lembar cetak, dan pastikan sumbu X serta Y konsisten.
- Semua perhitungan dilakukan di browser. Kode ini tidak mengirim koordinat ke server aplikasi. Situs GitHub Pages bersifat publik; jangan unggah informasi pribadi atau dokumen penelitian yang tidak dimaksudkan untuk publikasi.

## Batasan ilmiah

Model Matahari menggunakan pendekatan V.3 dan pencarian numerik. Azimut berdasarkan segitiga bola; terbit/terbenam menggunakan model ufuk terbuka. Tidak ada koreksi DST otomatis, penghalang setempat, atau refraksi untuk waktu rashdul. Validasi ephemeris independen dan uji lapangan tetap diperlukan; ketelitian hitungan tidak sama dengan ketelitian pembacaan alat cetak.

Rujukan aplikasi V.3: https://acentauri100.github.io/Qibla-Diagram-V.3/

Paket ini tidak menetapkan lisensi baru atas penelitian atau kode; pemilik repository dapat menentukan lisensi sesuai hak yang dimiliki.
