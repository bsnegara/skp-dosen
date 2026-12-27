# SKP Dosen

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25689747.svg)](https://doi.org/10.5281/zenodo.25689747)

![SKP Dosen, skill agentic Claude untuk mengisi SKP di e-Kinerja BKN](assets/thumbnail.png)

Skill agentic Claude untuk dosen ASN yang mengisi SKP di e-Kinerja BKN. Skill ini membantu menyusun RHK, mencari bukti, mendraf rencana aksi dan realisasi, memeriksa isian, dan mengisikannya lewat Chrome setelah Anda setujui.

Skill ini bukan produk resmi BKN atau kementerian.

## Isi

| Skill | Kegunaan |
|---|---|
| `skp-dosen` | Menyusun, mendraf, dan memeriksa SKP, serta memperkirakan angka kredit |
| `isi-ekinerja` | Mengisi e-Kinerja lewat Chrome dan merapikan bukti di Google Drive |

## Persiapan

1. Pasang skill agentic ini dengan salah satu cara:
   - **Claude di web atau desktop:** unduh [skp-dosen-1.0.0.zip](https://github.com/bsnegara/skp-dosen/raw/main/dist/skp-dosen-1.0.0.zip), buka claude.ai/customize, pilih tab **Plugins**, lalu unggah zip-nya dan aktifkan.
   - **Claude Code:** jalankan `/plugin install skp-dosen --marketplace bsnegara/skp-dosen`.
2. Pasang ekstensi **Claude in Chrome**, lalu hubungkan dengan akun Claude Anda. Ini diperlukan untuk membuka dan mengisi e-Kinerja.
3. Hubungkan **Google Drive** di pengaturan konektor Claude, supaya bukti bisa dicarikan.
4. Masuk sendiri ke e-Kinerja di Chrome. Claude tidak mengetik kata sandi atau kode MFA Anda.

Tanpa ekstensi Chrome, skill ini tetap bisa membuat draf yang Anda tempel sendiri.

## Contoh permintaan

- "Cek SKP 2026 saya di e-Kinerja, apa yang belum lengkap?"
- "Buat draf Triwulan 1 sampai Final, polanya sama dengan tahun lalu."
- "Carikan bukti untuk setiap RHK di folder Drive ini."
- "Isikan draf ini ke e-Kinerja."
- "Berapa perkiraan angka kredit saya kalau predikatnya Baik?"

## Yang perlu Anda ketahui

- Claude menunjukkan isian dan meminta persetujuan sebelum menyimpan. Anda tetap bertanggung jawab atas isi SKP.
- Bila bukti belum ada, realisasi ditulis "belum ada realisasi". Skill ini tidak dibuat untuk mengarang capaian.
- Predikat ditentukan Pejabat Penilai. Angka kredit dari skill ini hanya perkiraan.
- Isian yang tersimpan mungkin langsung terlihat oleh atasan.
- Folder bukti yang terbuka lewat tautan bisa dilihat siapa saja. Tutup NIM, nilai, dan data peserta.
- Aturan diperiksa 27 Desember 2026. Ikuti edaran kampus Anda bila berbeda.

## Perubahan

**1.0.0**: rilis pertama.

## Cara mengutip

Negara, B. S. (2026). *SKP Dosen* (Versi 1.0.0) [Perangkat lunak]. Zenodo. https://doi.org/10.5281/zenodo.25689747

DOI di atas menunjuk ke versi 1.0.0. Untuk merujuk semua versi, pakai https://doi.org/10.5281/zenodo.25689746.

## Pembuat dan lisensi

Dibuat oleh Benny Sukma Negara. Lisensi MIT: boleh dipakai, diubah, dan dibagikan dengan tetap mencantumkan berkas LICENSE.
