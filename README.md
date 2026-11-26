# Transformasi-Linier-dan-Pengembangannya
Modul interaktif Mg.14–Mg.15: eksplorasi transformasi linier, representasi matriks, komposisi, invers, kernel, image, rank, isomorfisme, serta solusi umum sistem linier melalui kasus rekayasa nyata.
from pathlib import Path
import zipfile

base = Path("/mnt/data")
html_path = base / "Modul_Interaktif_Transformasi_Linier_Mg14_Mg15.html"
if not html_path.exists():
    raise FileNotFoundError("File HTML modul tidak ditemukan pada lokasi kerja.")

readme = """# DASAR TRANSFORMASI LINIER & PENGEMBANGANNYA
**BY JOHAN ALFIAN PRADANA**

Modul pembelajaran interaktif Matematika Teknik untuk materi Mg.14–Mg.15, dengan cakupan subbab 5.1–5.9.

## 1. Isi Paket

- `Modul_Interaktif_Transformasi_Linier_Mg14_Mg15.html` — aplikasi pembelajaran interaktif yang dijalankan melalui browser.
- `README.md` — petunjuk instalasi, penggunaan, dan keterangan fitur.

## 2. Persyaratan

- Komputer atau laptop dengan browser modern: Google Chrome, Microsoft Edge, atau Firefox.
- Resolusi layar yang disarankan minimal 1280 × 720; tampilan tetap responsif pada tablet dan ponsel.
- Koneksi internet diperlukan untuk memuat pustaka jsPDF dari CDN pada fitur unduh PDF. Jika pustaka tidak termuat, gunakan opsi **Cetak / Print** lalu pilih **Save as PDF**.
- Tidak diperlukan instalasi Python, R, Node.js, atau server untuk penggunaan lokal.

## 3. Cara Membuka Modul

1. Unduh file HTML ke komputer.
2. Simpan file pada folder yang mudah ditemukan, misalnya `Matematika Teknik/Transformasi Linier`.
3. Klik dua kali file HTML, atau klik kanan → **Open with** → Google Chrome/Microsoft Edge.
4. Tunggu sampai halaman modul tampil.
5. Pastikan judul **DASAR TRANSFORMASI LINIER & PENGEMBANGANNYA** muncul pada bagian header.

Modul dapat dijalankan secara lokal. Jangan mengubah ekstensi `.html` menjadi `.txt` atau `.doc`.

## 4. Tahapan Penggunaan oleh Mahasiswa

### Tahap 1 — Mengisi identitas

Pada bagian **Identitas Mahasiswa**, isi:
- **NIM**: nomor induk mahasiswa.
- **NAMA**: nama lengkap.
- **PRODI**: program studi.

Isi identitas sebelum menyimpan laporan agar nama file PDF terbentuk sesuai identitas.

### Tahap 2 — Memilih studi kasus

1. Buka tab **Laboratorium**.
2. Pada pilihan **Pilih studi kasus**, tentukan kasus yang akan dianalisis.
3. Modul akan memuat dimensi, matriks transformasi, vektor masukan, serta penjelasan kasus.
4. Baca deskripsi kasus dan materi terkait sebelum melakukan perubahan data.

Bank kasus mencakup aplikasi manufaktur, teknik sipil, teknik elektro, teknik industri, ekonomi, dan interdisipliner.

### Tahap 3 — Memahami dimensi model

Pilih:
- **2D — ℝ²** untuk vektor dengan dua komponen dan matriks 2 × 2.
- **3D — ℝ³** untuk vektor dengan tiga komponen dan matriks 3 × 3.

Matriks dan vektor harus memiliki dimensi yang sesuai. Jika dimensi diganti, modul menyiapkan input awal baru.

### Tahap 4 — Mengubah matriks dan vektor

1. Temukan bagian **Matriks transformasi A**.
2. Masukkan koefisien pada setiap elemen matriks.
3. Masukkan komponen pada bagian **Vektor masukan x**.
4. Gunakan titik (`.`) sebagai pemisah desimal, misalnya `1.25`.
5. Hasil komputasi dan grafik akan diperbarui secara otomatis ketika nilai input berubah.

Model utama yang dihitung adalah:

\\[
T(\\mathbf{x})=A\\mathbf{x}=\\mathbf{y}
\\]

Setiap baris matriks menghasilkan satu komponen vektor keluaran. Setiap kolom matriks merupakan citra vektor basis standar untuk transformasi pada ruang berdimensi sama.

### Tahap 5 — Menjalankan simulasi

Tekan tombol **RUN SIMULASI** untuk menjalankan ulang perhitungan dan visualisasi.

Panel hasil menampilkan, sesuai data:
- vektor awal dan vektor hasil;
- determinan matriks;
- rank matriks;
- norma vektor hasil;
- status keterbalikan matriks;
- visualisasi vektor awal, vektor hasil, dan citra vektor basis.

Tombol **Reset nilai kasus** mengembalikan matriks dan vektor ke nilai awal kasus yang dipilih. Tombol **Acak data** membuat contoh angka baru untuk eksplorasi.

### Tahap 6 — Mencoba jenis transformasi

Pada pilihan **Jenis transformasi**, mahasiswa dapat mencoba:
- matriks umum;
- rotasi 2D;
- refleksi 2D terhadap sumbu-X;
- penskalaan;
- shear/geser 2D.

Untuk rotasi, masukkan sudut dalam derajat. Pilihan transformasi khusus yang tersedia bergantung pada dimensi; rotasi, refleksi, dan shear pada modul ini disediakan untuk 2D.

### Tahap 7 — Melakukan analisis lanjutan

Pada bagian **Analisis**, pilih salah satu operasi:

1. **Aksi transformasi: y = Ax** — menghitung citra vektor masukan.
2. **Komposisi: B(Ax)** — menghitung transformasi A terlebih dahulu, kemudian B. Matriks komposisinya adalah `BA`.
3. **Uji invers / pra-citra** — masukkan vektor target `b` dan periksa apakah terdapat solusi `Ax = b`.
4. **Kernel dan image** — menghitung rank dan nullity serta memberikan interpretasi awal kernel dan image. Untuk kasus 3D, modul menampilkan dimensi kernel; penentuan basis secara lengkap dapat dilakukan dengan eliminasi baris secara manual.
5. **Sistem Ax = b** — menguji apakah sistem memiliki solusi tunggal, banyak solusi, atau tidak konsisten.

Jika operasi membutuhkan matriks B atau vektor target, kolom input tambahan akan muncul.

### Tahap 8 — Membaca grafik

- Grafik 2D menampilkan vektor pada bidang koordinat.
- Grafik 3D menggunakan **proyeksi 3D ke bidang layar 2D** untuk membantu melihat hubungan spasial vektor.
- Panah `x` menunjukkan vektor masukan.
- Panah `Ax` menunjukkan vektor hasil transformasi.
- Panah `Ae1`, `Ae2`, dan `Ae3` menunjukkan citra basis standar.

Grafik 3D pada versi ini bukan rotasi kamera 3D interaktif/WebGL. Visualisasi dimaksudkan untuk mendukung interpretasi geometri, bukan menggantikan perangkat CAD atau analisis elemen hingga.

### Tahap 9 — Menyimpan laporan PDF

1. Pastikan NIM, nama, dan prodi sudah terisi.
2. Pilih kasus dan jalankan analisis yang akan dilaporkan.
3. Periksa kembali data input, hasil komputasi, dan interpretasi.
4. Tekan **SIMPAN LAPORAN PDF**.
5. Jika pustaka PDF berhasil dimuat, file PDF akan diunduh otomatis.
6. Nama file mengikuti format:

   `NIM_NAMA_PRODI.pdf`

7. Jika unduh PDF langsung tidak tersedia, tekan **Cetak / Print**, lalu pilih **Save as PDF** pada dialog cetak browser. Simpan dengan nama file sesuai format tersebut.

Sebelum mengumpulkan tugas, buka kembali PDF dan pastikan identitas, hasil, serta nama file sudah benar.

## 5. Cakupan Materi

| Subbab | Materi | Aktivitas dalam modul |
|---|---|---|
| 5.1 | Transformasi linier | Menghitung pemetaan vektor `T(x)=Ax` |
| 5.2 | Matriks transformasi I | Mengamati matriks dan citra basis |
| 5.3 | Sifat transformasi linier | Menguji aksi dan komposisi transformasi |
| 5.4 | Transformasi khusus di ℝ² | Rotasi, refleksi, penskalaan, dan shear |
| 5.5 | One-to-one dan onto | Menggunakan rank dan uji invers pada kasus persegi |
| 5.6 | Isomorfisme | Mengidentifikasi transformasi bijektif pada ruang berdimensi sama |
| 5.7 | Kernel dan image | Mengamati rank, nullity, dan interpretasi kernel/image |
| 5.8 | Matriks transformasi II | Pengantar representasi matriks dan perubahan basis |
| 5.9 | Solusi umum sistem linier | Menguji sistem `Ax=b` dan hubungan dengan kernel |

**Catatan cakupan:** antarmuka visual utama menggunakan matriks persegi 2 × 2 atau 3 × 3. Beberapa teori 5.5–5.9 berlaku lebih umum untuk matriks berukuran `m × n`. Perubahan basis 5.8 dan penentuan basis kernel/image secara lengkap masih memerlukan pengerjaan aljabar tambahan di luar fitur otomatis modul.

## 6. Saran Format Laporan Tugas

Laporan mahasiswa sebaiknya memuat:
1. Identitas mahasiswa.
2. Judul dan deskripsi studi kasus.
3. Definisi variabel dan satuan.
4. Matriks transformasi dan vektor masukan.
5. Perhitungan `Ax`.
6. Determinan, rank, dan status invers.
7. Grafik sebelum dan sesudah transformasi.
8. Analisis kernel/image atau sistem `Ax=b` jika relevan.
9. Interpretasi hasil dalam bidang rekayasa.
10. Kesimpulan dan rekomendasi.

PDF otomatis dari modul merupakan ringkasan hasil komputasi. Mahasiswa tetap perlu menambahkan penjelasan matematis dan interpretasi sesuai instruksi dosen apabila diminta.

## 7. Pemecahan Masalah

**Halaman tidak terbuka**
- Pastikan file berakhiran `.html`.
- Buka menggunakan Chrome, Edge, atau Firefox.
- Coba klik kanan file dan pilih browser.

**Grafik atau hasil tidak berubah**
- Pastikan semua kolom input berisi angka.
- Periksa apakah jumlah komponen vektor sama dengan dimensi matriks.
- Tekan **RUN SIMULASI**.

**Tombol PDF tidak mengunduh**
- Periksa koneksi internet karena jsPDF dimuat dari CDN.
- Izinkan unduhan dan popup untuk file lokal jika browser memblokirnya.
- Gunakan **Cetak / Print** → **Save as PDF** sebagai alternatif.

**Suara tidak terdengar**
- Klik tombol **Suara aktif** untuk mengaktifkan suara.
- Periksa volume perangkat dan izin audio browser. Browser dapat mensyaratkan interaksi pengguna sebelum memutar audio.

## 8. Keamanan dan Privasi

- Versi ini dirancang untuk penggunaan lokal di browser dan tidak mengirim identitas mahasiswa ke server aplikasi.
- Jangan memasukkan kata sandi, data pribadi sensitif, atau informasi rahasia ke dalam modul.
- File HTML dapat dibaca dan diubah oleh pengguna yang memiliki salinannya. Karena itu, source code tidak dapat dianggap anti-salin atau anti-rekayasa balik.
- Jika modul dipublikasikan pada server institusi, gunakan HTTPS, kontrol akses, pembaruan dependensi, kebijakan keamanan konten (CSP) yang sesuai, serta validasi sisi server bila kelak ditambahkan penyimpanan data.
- Simpan salinan master source code di lokasi yang aman.

## 9. Hak Penggunaan Akademik

Modul ini disusun sebagai media pembelajaran dan eksplorasi komputasi Matematika Teknik. Hasil simulasi perlu ditafsirkan berdasarkan asumsi, definisi variabel, satuan, dan batasan model pada masing-masing kasus. Koefisien pada kasus ilustratif merupakan data latihan, bukan data eksperimen atau standar desain teknik.

---
**DASAR TRANSFORMASI LINIER & PENGEMBANGANNYA**  
**BY JOHAN ALFIAN PRADANA**
"""

readme_path = base / "README_Panduan_Penggunaan_Transformasi_Linier.md"
readme_path.write_text(readme, encoding="utf-8")

zip_path = base / "Paket_Modul_Transformasi_Linier_Mg14_Mg15.zip"
with zipfile.ZipFile(zip_path, "w", compression=zipfile.ZIP_DEFLATED) as z:
    z.write(html_path, arcname=html_path.name)
    z.write(readme_path, arcname="README.md")

print("README dan paket ZIP berhasil dibuat:")
print(readme_path)
print(zip_path)
