# Tugas Mandiri IoT Pertemuan ke-13 dan ke-14: Mini-SLR

**TinyML dan Edge AI pada IoT: Penerapan, Optimasi, dan Tantangan**

Setiap mahasiswa menyusun laporan Mini Systematic Literature Review (Mini-SLR) sepanjang 3–5 halaman dari minimal 5 artikel ilmiah. Tugas dikerjakan secara individu melalui GitHub.

| Keterangan | Isi |
| --- | --- |
| Mata kuliah | Internet of Things (IFT4133) |
| Program studi | Informatika |
| Bentuk tugas | Individu |
| Presensi pertemuan ke-13 | Selasa, 29 Desember 2026, pukul 23.59 WIB |
| Presensi pertemuan ke-14 | Selasa, 5 Januari 2027, pukul 23.59 WIB |
| Batas pengumpulan | Selasa, 12 Januari 2027, pukul 23.59 WIB |
| Batas menjawab pertanyaan | Selasa, 19 Januari 2027, pukul 23.59 WIB |
| Template | https://github.com/inf-slr-iot/iot-slr-template |

## A. Latar Belakang

TinyML dan Edge AI memungkinkan model kecerdasan buatan berjalan langsung di perangkat IoT atau di dekat sumber data. Pendekatan ini dapat mengurangi latensi dan pengiriman data ke cloud. Namun, memori, daya komputasi, dan energi perangkat terbatas, sehingga ada pertukaran antara akurasi dan efisiensi.

Melalui kajian literatur, mahasiswa menilai pertukaran tersebut berdasarkan hasil penelitian, bukan hanya klaim produk atau opini.

## B. Tujuan

Setelah menyelesaikan tugas ini, mahasiswa mampu:

1. Mencari dan memilih literatur ilmiah tentang TinyML dan Edge AI secara sistematis.
2. Membandingkan hasil penelitian dan menilai kekuatan buktinya.
3. Mengevaluasi kesesuaian Edge AI untuk suatu solusi IoT.
4. Mendokumentasikan proses pengerjaan dengan Git dan GitHub.

Tugas ini mendukung CPMK-1002, Sub-CPMK 3 (mengevaluasi solusi computing multi-platform).

## C. Pertanyaan Kajian

**Pilih 2 dari 4 Research Questions (RQ) berikut:**

- **RQ1:** Bagaimana TinyML/Edge AI diterapkan pada satu bidang IoT, dan apa model serta perangkat yang digunakan?
- **RQ2:** Bagaimana teknik optimasi model (kuantisasi, pruning, distilasi) memengaruhi akurasi, memori, latensi, dan energi?
- **RQ3:** Apa kelebihan dan kekurangan inferensi di perangkat edge dibandingkan di cloud?
- **RQ4:** Apa tantangan keamanan, privasi, dan pembaruan model pada perangkat Edge AI?

Pilihan RQ ditulis di `PRESENSI.md`. Pilihan boleh diganti sampai presensi pertemuan ke-14.

## D. Ketentuan Literatur

1. Gunakan minimal 5 artikel jurnal atau prosiding konferensi, diutamakan terbitan 2022–2026.
2. Cari melalui IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, atau Google Scholar.
3. Setiap artikel harus relevan dengan minimal satu RQ yang dipilih.
4. Dokumentasi teknis dan situs resmi boleh menjadi pendukung, tetapi tidak dihitung dalam 5 artikel.
5. Baca artikel aslinya, lalu cantumkan DOI atau URL yang dapat diverifikasi.
6. Jangan mengunggah PDF artikel orang lain ke GitHub karena dilindungi hak cipta.

Contoh kata kunci: TinyML, Edge AI for IoT, on-device inference, model quantization microcontroller, edge versus cloud inference, TinyML security.

## E. Tahapan Pengerjaan

1. Pilih 2 RQ, lalu tentukan kata kunci.
2. Cari dan seleksi artikel. Catat di `search/search-log.md`.
3. Isi `literature/literature-matrix.csv` untuk setiap artikel: tujuan, metode, perangkat atau dataset, temuan, dan keterbatasan.
4. Bandingkan hasil antarartikel.
5. Tulis laporan dan ekspor ke PDF.

## F. Struktur dan Format Laporan

1. **Pendahuluan:** latar belakang singkat dan 2 RQ yang dipilih.
2. **Metode:** database, kata kunci, kriteria, dan jumlah artikel.
3. **Hasil:** tabel ringkasan literatur.
4. **Pembahasan:** perbandingan antarartikel untuk tiap RQ, bukan ringkasan satu per satu.
5. **Relevansi dengan proyek:** satu paragraf tentang cocok atau tidaknya Edge AI untuk proyek IoT Anda sendiri, beserta alasannya.
6. **Kesimpulan:** jawaban atas 2 RQ.
7. **AI Acknowledgement.**
8. **Daftar pustaka** dengan gaya **IEEE**.

Tabel ringkasan literatur wajib memakai kolom berikut:

| No. | Penulis/Tahun | Fokus Penelitian | Metode | Temuan Utama |
| --- | --- | --- | --- | --- |
| 1 | … | … | … | … |

Ketentuan format:

- Panjang 3–5 halaman, tidak termasuk halaman judul dan daftar pustaka.
- Kertas A4, Times New Roman 12 pt, spasi 1,5.
- Margin kiri dan atas 3 cm; kanan dan bawah 2,5 cm.
- Nama file: `NIM_Nama_MiniSLR_IoT.pdf`, disimpan di folder `report/`.

## G. Presensi

Presensi dihitung dari waktu Pull Request (PR) dibuka dan isian `PRESENSI.md` yang lengkap.

### Persiapan

1. Kirim NIM, nama, dan username GitHub kepada dosen, lalu terima undangan organization `inf-slr-iot`.
2. Buat repository **privat** dari template dengan nama `iot-slr-NIM-nama`. Ganti Owner dari akun pribadi menjadi `inf-slr-iot`.

### Pertemuan ke-13

**Batas: Selasa, 29 Desember 2026, pukul 23.59 WIB**

1. Buat branch `presensi-p13`.
2. Isi bagian P13 pada `PRESENSI.md`: 2 RQ pilihan, alasannya, dan 2 kata kunci.
3. Commit, push, lalu buka PR ke `main` berjudul `Presensi P13 - NIM - Nama`.
4. Setelah PR terbuka, lakukan merge sendiri.

### Pertemuan ke-14

**Batas: Selasa, 5 Januari 2027, pukul 23.59 WIB**

1. Perbarui `main`, lalu buat branch `laporan`.
2. Isi bagian P14 pada `PRESENSI.md`: jumlah artikel yang sudah dipilih, satu temuan menarik, dan satu kendala.
3. Isi matriks literatur untuk minimal 3 artikel.
4. Commit, push, lalu buka PR ke `main` berjudul `Mini-SLR IoT - NIM - Nama`.

PR kedua dipakai sampai pengumpulan. Panduan langkah demi langkah ada di `docs/panduan-git-dasar.md`. Lanjutkan pekerjaan di branch `laporan` dan jangan melakukan merge sebelum dinilai.

## H. Pengumpulan

**Batas: Selasa, 12 Januari 2027, pukul 23.59 WIB**

Pastikan semua hasil sudah di-push ke branch `laporan`, lalu kirim email ke alamat dosen yang dibagikan di grup WhatsApp kelas:

- **Subjek:** `[MiniSLR-IoT] NIM - Nama`
- **Isi:** tautan PR dan hash commit terakhir
- **Lampiran:** `NIM_Nama_MiniSLR_IoT.pdf`

Versi yang dinilai adalah commit dengan hash yang dikirimkan.

### Tanya jawab di Pull Request

**Batas menjawab: Selasa, 19 Januari 2027, pukul 23.59 WIB**

Tanya jawab tertulis ini menggantikan presentasi.

1. Setelah pengumpulan, dosen menulis 2 pertanyaan tentang laporan sebagai komentar di PR.
2. Jawab setiap pertanyaan di PR yang sama, masing-masing 3–6 kalimat, dengan merujuk pada artikel atau bagian laporan yang sesuai.
3. Jawaban ditulis sendiri tanpa AI, karena tujuannya menguji pemahaman.

Periksa notifikasi GitHub atau email setelah mengumpulkan laporan. PR tetap dibiarkan terbuka sampai selesai dinilai.

## I. Penilaian

Tugas ini berbobot **20%** dari nilai akhir, menggantikan komponen Presentasi Project Akhir pada RPS: laporan Mini-SLR **15%** dan tanya jawab tertulis **5%**.

### Laporan Mini-SLR (15%)

Penilaian memakai rubrik Review Jurnal pada RPS:

| Aspek | Bobot |
| --- | --- |
| Validitas sumber | 10% |
| Peringkat jurnal | 10% |
| Ketepatan ringkasan | 30% |
| Analisis dan keterkaitan dengan teori atau studi kasus | 30% |
| Sistematika dan bahasa | 20% |

### Tanya jawab tertulis (5%)

| Aspek | Bobot |
| --- | --- |
| Ketepatan jawaban | 40% |
| Keterkaitan dengan isi laporan dan artikel | 40% |
| Kejelasan penjelasan dengan bahasa sendiri | 20% |

Pertanyaan yang tidak dijawab sampai batas waktu bernilai 0.

## J. Penggunaan AI

AI boleh digunakan untuk mencari kata kunci, memahami istilah atau bagian artikel yang sulit, merapikan tabel, dan memperbaiki bahasa.

AI tidak boleh digunakan untuk:

- membuat referensi, DOI, atau hasil penelitian fiktif;
- meringkas artikel tanpa membaca dan memeriksa artikel aslinya;
- membuat keseluruhan laporan tanpa kontribusi intelektual mahasiswa.

Penggunaan AI wajib dicantumkan dalam laporan: nama alat, tujuan, dan cara memeriksa hasilnya. Jika tidak menggunakan AI, nyatakan juga.

**AI Acknowledgement:** Lembar tugas ini disusun oleh dosen pengampu dengan bantuan Claude (Anthropic) berdasarkan RPS mata kuliah. Ketentuan tugas, penilaian, dan batas waktu ditetapkan oleh dosen, yang bertanggung jawab atas isi dokumen. Pernyataan ini tidak menggantikan AI Acknowledgement yang wajib ditulis mahasiswa dalam laporan.
