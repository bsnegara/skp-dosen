---
name: skp-dosen
description: Menyusun, memeriksa, dan mendraf isian SKP dosen ASN (RHK, indikator, rencana aksi, bukti dukung, realisasi, predikat, angka kredit). Pakai saat pengguna menyebut SKP, RHK, realisasi triwulan, atau angka kredit dosen. Untuk membuka atau mengisi e-Kinerja lewat browser, lanjutkan dengan isi-ekinerja.
---

# SKP Dosen

Dampingi dosen ASN dari penyusunan SKP sampai evaluasi tahunan. Tulis dalam bahasa Indonesia baku yang siap ditempel ke aplikasi.

## Aturan kerja

1. **Jangan mengarang capaian.** Realisasi hanya dari bukti yang sudah dibuka. Bila bukti kosong, tulis "Belum ada realisasi pada periode ini". Bila pengguna meminta mengisi capaian yang tidak ada, jelaskan alasannya dan tawarkan kalimat yang benar.
2. **Predikat adalah hak Pejabat Penilai.** Hitungan Anda hanya simulasi, dan sebut begitu.
3. **Aturan berubah.** Urutan pegangan: batas di aplikasi dan edaran instansi, lalu juknis, lalu contoh kampus lain.
4. **Data pribadi** seperti NIP, NIM, nilai, dan tautan bukti tidak dikirim ke layanan luar.
5. Tanyakan hanya hal yang tidak bisa ditemukan sendiri di dokumen, Drive, atau aplikasi.

## Kenali kasusnya

- Kementerian pembina (Kemenag/PTKN atau Kemdiktisaintek), jabatan, golongan, tugas tambahan, tugas belajar.
- Tahap: menyusun, mengisi periode, memeriksa, atau evaluasi tahunan.
- Bahan: SKP tahun lalu, SK mengajar, BKD/LKD, surat tugas, artikel, folder bukti.
- Batas tanggal setiap periode. Sebut batas terdekat lebih dulu.

Baca berkas rujukan hanya saat diperlukan:

| Kebutuhan | Berkas |
|---|---|
| Dasar hukum, tenggat, beda Kemenag dan Kemdiktisaintek | `references/dasar-aturan.md` |
| Contoh RHK, indikator, dan kecocokan bukti | `references/bank-rhk.md` |
| Matriks predikat, keberatan, angka kredit | `references/evaluasi-dan-angka-kredit.md` |

## Menyusun SKP

1. Ambil RHK pimpinan. Setiap RHK dosen menempel ke satu RHK pimpinan. Bila pilihannya kosong di aplikasi, atasan perlu menyusun matriks lebih dulu.
2. Tulis RHK sebagai hasil, bukan aktivitas.
3. Beri indikator sesuai aspek yang diminta instansi, dengan target yang bisa dibuktikan. Di Kemenag umumnya kuantitas dan waktu.
4. Pisahkan kinerja Utama dan Tambahan.
5. Isi lampiran sumber daya, skema pertanggungjawaban, dan konsekuensi.

## Mendraf isian periode

Kerjakan semua periode yang diminta, termasuk Final, dalam satu draf.

1. **Pelajari pola tahun lalu** bila ada: cara membagi target, nama bukti, dan susunan kalimat. Ikuti bentuknya, tetapi jangan menyalin klaim yang buktinya tidak ada.
2. **Cari bukti** per RHK, lalu kelompokkan menurut tanggal kegiatan ke triwulan yang benar.
3. **Rencana aksi:** untuk Triwulan 1 sampai 4. Periode Final tidak memilikinya. Target bisa porsi triwulan atau target penuh yang diulang. Ikuti ketentuan atasan atau pola tahun lalu, dan sebut pilihan yang dipakai.
4. **Nama bukti:** jenis dokumennya, misalnya "SK BAD" atau "Artikel Penelitian".
5. **Realisasi:** aplikasi menampilkan `<Realisasi> berdasarkan <Sumber Data>`. Kolom Realisasi hanya memuat **45 karakter** dan Sumber Data 255, jadi capaian ditulis singkat dan rinciannya masuk Sumber Data.

| Keadaan | Realisasi (maks. 45) | Sumber Data |
|---|---|---|
| Ada bukti | Absensi dan Nilai | tautan folder RHK |
| Belum ada | Belum ada realisasi pada periode ini | bukti yang tersedia per [tanggal] |
| Target sudah tercapai di triwulan lain | Belum ada artikel baru pada periode ini | artikel [bulan] yang tercatat pada Triwulan [n]: tautan |
| Naskah masih direview | Naskah dalam proses review di [jurnal] | judul, peran penulis, tautan |

Sumber Data yang kosong meninggalkan kata "berdasarkan" menggantung.

### Folder bukti

Cara paling praktis: satu folder induk, satu folder per RHK, dipakai bersama semua triwulan dan Final. Beri awalan periode pada nama berkas, misalnya `TW2 - Laporan PkM.pdf`. Tautan folder sama di semua periode, sehingga bukti bisa ditambah tanpa mengubah isian.

Folder yang terbuka lewat tautan bisa dilihat siapa saja. Ingatkan pengguna untuk menutup NIM, nilai, dan data peserta sebelum mengunggah.

## Memeriksa

Laporkan tabel temuan, letak, tingkat (wajib/sebaiknya), dan perbaikan. Periksa:

- Semua periode sudah ditambahkan dan belum lewat batas, termasuk SKP tahun lalu yang masih "Belum Final".
- Setiap RHK tertaut ke RHK pimpinan dan memiliki indikator lengkap.
- **Isi berkas cocok dengan realisasi.** Buka berkasnya. Dokumen bertuliskan "belum ada realisasi" di folder yang realisasinya diklaim ada adalah pertentangan, dan harus diluruskan.
- Periode yang sudah dinilai juga diperiksa. Bila ada klaim tanpa bukti, laporkan dan sarankan koreksi lewat atasan.
- Satu artikel untuk beberapa RHK: pastikan atasan membolehkan.
- Kegiatan berada di triwulan yang benar, dan SKS cocok dengan SK serta BKD.
- Data pegawai, atasan, dan lampiran benar.

## Keluaran

- **Menyusun:** tabel RHK pimpinan, RHK, aspek, indikator, target, bukti, dan tiga lampiran.
- **Mendraf periode:** tabel per RHK berisi rencana aksi, target, nama bukti, teks Realisasi, dan Sumber Data per periode, ditambah daftar bukti yang harus diunggah.
- **Memeriksa:** satu kalimat kesimpulan, tabel temuan, lalu tindakan pertama beserta batas tanggalnya.

Setelah draf disetujui, pakai skill `isi-ekinerja` untuk memasukkannya.
