# Panduan Git dan GitHub Dasar

## Istilah
- **Repository:** tempat menyimpan file dan riwayat perubahan.
- **Git:** sistem version control.
- **GitHub:** layanan hosting repository.
- **Clone:** menyalin repository ke komputer.
- **Branch:** jalur kerja terpisah dari versi utama (`main`).
- **Commit:** rekaman perubahan.
- **Push:** mengirim commit lokal ke GitHub.
- **Pull Request (PR):** pengajuan agar perubahan di suatu branch ditinjau dan digabungkan.

## 1. Persiapan (sekali saja)
Pasang Git dari https://git-scm.com, lalu atur identitas. Gunakan email yang terdaftar di akun GitHub.

```bash
git config --global user.name "Nama Lengkap"
git config --global user.email "email@contoh.com"
```

GitHub tidak menerima kata sandi akun saat `git push`. Di Windows, Git akan membuka browser untuk masuk. Di macOS/Linux, pasang GitHub CLI lalu jalankan `gh auth login`.

## 2. Membuat repository dari template
Terima dulu undangan organization `inf-slr-iot` melalui email atau https://github.com/orgs/inf-slr-iot/invitation.

1. Buka https://github.com/inf-slr-iot/iot-slr-template.
2. Klik **Use this template** → **Create a new repository**.
3. Pada **Owner**, ganti akun pribadi menjadi **`inf-slr-iot`**. GitHub otomatis memilih akun pribadi, jadi jangan sampai terlewat.
4. Beri nama `iot-slr-NIM-nama` (huruf kecil, tanpa spasi).
5. Pilih visibilitas **Private**.
6. Klik **Create repository**.

Setelah selesai, pastikan alamatnya diawali `github.com/inf-slr-iot/`.

### Jika Owner telanjur salah
- **Belum mengerjakan apa pun:** buat ulang repository dengan Owner yang benar.
- **Sudah mengerjakan:** buka **Settings → General → Danger Zone → Transfer ownership**, lalu pindahkan ke `inf-slr-iot`. Setelah itu, perbarui alamat di komputer:

```bash
git remote set-url origin URL-REPOSITORY-BARU
```

Jika `inf-slr-iot` tidak muncul di pilihan Owner, pastikan undangan sudah diterima. Jika tetap tidak muncul, hubungi dosen.

## 3. Presensi P13: Pull Request pertama
```bash
git clone URL-REPOSITORY
cd iot-slr-NIM-nama
git switch -c presensi-p13
```

Isi bagian P13 di `PRESENSI.md`, lalu jalankan:

```bash
git status
git add PRESENSI.md
git commit -m "Mengisi presensi pertemuan 13"
git push -u origin presensi-p13
```

Kemudian di GitHub:
1. Pilih **Pull requests → New pull request**.
2. Pilih **base: `main`** dan **compare: `presensi-p13`**.
3. Beri judul `Presensi P13 - NIM - Nama`, centang bagian P13, lalu klik **Create pull request**.
4. Setelah PR terbuka, klik **Merge pull request → Confirm merge**.

Waktu yang dihitung sebagai presensi adalah waktu Pull Request dibuka di GitHub, bukan tanggal commit.

## 4. Presensi P14: Pull Request kedua
Perbarui `main` di komputer, lalu buat branch `laporan`:

```bash
git switch main
git pull
git switch -c laporan
```

Isi bagian P14 di `PRESENSI.md` dan matriks literatur untuk minimal 3 artikel, lalu jalankan:

```bash
git add PRESENSI.md literature/literature-matrix.csv
git commit -m "Mengisi presensi pertemuan 14 dan matriks awal"
git push -u origin laporan
```

Buka PR dengan **base: `main`** dan **compare: `laporan`**, berjudul `Mini-SLR IoT - NIM - Nama`. PR ini dipakai sampai tugas dinilai, jadi **jangan klik Merge atau Close**.

Branch `laporan` boleh dibuat dan diisi sejak P13 selesai. PR-nya juga boleh dibuka lebih awal, asalkan bagian P14 sudah lengkap sebelum batas waktu.

### Alternatif: presensi lewat browser
Gunakan cara ini jika Git di komputer belum siap.

1. Buka repository milikmu di GitHub, lalu klik `PRESENSI.md`.
2. Klik ikon pensil di kanan atas isi file, lalu isi bagian yang sesuai.
3. Klik **Commit changes...**. Sebuah jendela kecil akan muncul.
4. Isi pesan commit, misalnya `Mengisi presensi pertemuan 13`.
5. Pilih **Create a new branch for this commit and start a pull request**.
6. Pada kolom nama branch, tulis `presensi-p13` untuk P13 atau `laporan` untuk P14. Kolom ini **bukan** untuk judul Pull Request.
7. Klik **Propose changes**.
8. Pada halaman berikutnya, ganti judul `Update PRESENSI.md` sesuai pertemuan: `Presensi P13 - NIM - Nama` atau `Mini-SLR IoT - NIM - Nama`.
9. Klik **Create pull request**. Untuk P13, lanjutkan dengan merge. Untuk P14, jangan di-merge.

Untuk mengisi matriks lewat browser, ganti dulu branch dari `main` ke `laporan`, buka `literature/literature-matrix.csv`, edit, lalu pilih **Commit directly to the `laporan` branch**.

Jika branch `laporan` dibuat lewat browser, ambil di komputer dengan `git fetch`, lalu `git switch laporan` (tanpa `-c`).

**Jika ada yang keliru:**
- **Telanjur commit ke `main`:** ubah `PRESENSI.md` sekali lagi, lalu ulangi mulai langkah 3.
- **Nama branch berbeda:** presensi tetap sah. Lanjutkan memakai branch itu, dan sesuaikan nama branch pada perintah Git.
- **Judul PR belum diganti:** buka PR, klik ikon pensil atau **Edit** di sebelah judul, lalu perbaiki.
- **PR kedua telanjur di-merge:** beri tahu dosen, buat branch baru dari `main`, lalu buka PR baru dengan judul yang sama.

## 5. Menyimpan perubahan berikutnya
```bash
git status
git add search/search-strategy.md
git commit -m "Menambahkan strategi pencarian literatur"
git push
```

Ulangi untuk setiap kelompok perubahan yang bermakna. PR akan diperbarui otomatis.

### Contoh pesan commit
- `Mengisi identitas dan strategi pencarian`
- `Mencatat hasil pencarian IEEE Xplore`
- `Menambahkan hasil seleksi artikel`
- `Memperbarui matriks ekstraksi`
- `Menyusun analisis dan pembahasan RQ pertama`
- `Menambahkan laporan PDF dan pernyataan AI`

Hindari pesan seperti `update`, `revisi`, atau `fix` tanpa keterangan.

## 6. Mengumpulkan laporan akhir
1. Pastikan semua perubahan sudah di-push ke branch `laporan`.
2. Buka PR kedua (branch `laporan`), lalu centang daftar periksanya.
3. Ambil hash commit terakhir dengan `git rev-parse HEAD`.
4. Kirim tautan PR, hash commit, dan PDF ke email dosen yang dibagikan di grup WhatsApp kelas. Format email ada di `assignment/panduan-tugas.md`.

## 7. Tanya jawab setelah pengumpulan
Dosen menulis 2 pertanyaan sebagai komentar di PR kedua. Jawab lewat kolom komentar di PR yang sama sebelum batas waktu. Periksa notifikasi GitHub atau email.

Jika ada masukan dosen, perbaiki di branch `laporan`, commit, lalu push. **Jangan klik Merge sebelum tugas dinilai.**

## 8. Masalah yang sering muncul
| Gejala | Yang dilakukan |
|---|---|
| `Author identity unknown` | Jalankan `git config` pada langkah 1 |
| `Authentication failed` | Masuk ulang melalui browser atau `gh auth login` |
| `rejected ... fetch first` | Jalankan `git pull --rebase origin laporan`, lalu `git push` |
| Salah menambahkan file, belum commit | `git restore --staged NAMA-FILE` |
| Dosen tidak dapat melihat repository | Periksa Owner, lihat "Jika Owner telanjur salah" pada langkah 2 |
| Tidak ada perubahan saat membuat PR | Pastikan sudah commit dan push di branch yang benar |
| Isian P13 tidak ada di branch `laporan` | Merge PR P13, lalu di branch `laporan` jalankan `git pull origin main` |

Mahasiswa yang belum terbiasa dengan terminal dapat mengedit file melalui browser GitHub (tetap pilih branch `laporan`). Namun, untuk latihan Git, cobalah clone, add, commit, dan push.

**Keamanan:** jangan menyimpan password, access token, atau data rahasia dalam repository. Jika token terlanjur ter-push, segera cabut token itu di GitHub; menghapus filenya saja tidak cukup karena riwayatnya masih tersimpan.
