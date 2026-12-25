# Mengekspor Laporan ke PDF

File `report/format-laporan.docx` sudah memuat format yang diminta: A4, Times New Roman 12 pt, spasi 1,5, margin kiri/atas 3 cm dan kanan/bawah 2,5 cm.

## Cara 1: Pandoc
1. Pasang Pandoc dari https://pandoc.org/installing.html.
2. Dari folder utama repository, jalankan dalam satu baris:

```bash
pandoc report/mini-slr.md -o report/mini-slr.docx --reference-doc=report/format-laporan.docx
```

3. Buka `report/mini-slr.docx` di Word atau LibreOffice.
4. Sisipkan *page break* sebelum "1. Pendahuluan" agar halaman judul terpisah, lalu periksa tabel.
5. Simpan sebagai PDF di folder `report/` dengan nama `NIM_Nama_MiniSLR_IoT.pdf`.

## Cara 2: Tanpa Pandoc
1. Buka `report/format-laporan.docx`, simpan sebagai file baru, lalu hapus teks contohnya.
2. Salin isi laporan ke file baru itu dan gunakan style yang tersedia (Heading 1, Heading 2, Body Text).
3. Simpan sebagai PDF dengan nama yang sama seperti di atas.

Jika isi diubah di Word, perbarui juga `report/mini-slr.md` agar keduanya sama.
