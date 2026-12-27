# Peta halaman dan formulir e-Kinerja

Diamati 27 Desember 2026 pada SKP pendekatan kuantitatif. Tampilan bisa berubah, jadi periksa dulu dan jangan memaksakan peta ini.

## Alamat

- Daftar SKP: `https://kinerja.bkn.go.id/skp`
- Daftar periode: `/skp/<id-skp>/penilaian`
- Rencana aksi: `/skp/<id-skp>/penilaian/<tahun>-<id-periode>/rencana_aksi`
- Bukti dan realisasi: `/skp/<id-skp>/penilaian/<tahun>-<id-periode>/eviden`

Ambil id dari tautan di halaman pengguna. Jangan menebak id.

## Kolom formulir

| Formulir | Tombol pembuka | Kolom (`name`) | Batas karakter |
|---|---|---|---|
| Tambah Rencana Aksi | Tambah, satu per RHK | `deskripsi`, `target` | 255, 255 |
| Tambah Bukti Dukung | Tambah, satu per indikator | `eviden` (nama), `bukti_eviden` (tautan) | 255, 600 |
| Edit Realisasi | Edit di kolom Realisasi, satu per indikator | `realisasi`, `sumber_data` | 45, 255 |

- Setiap RHK biasanya memiliki dua baris indikator: Kuantitas dan Waktu. Isi keduanya.
- Rencana aksi tidak ada di periode Final.
- Tombol **Edit** pertama di halaman bukti bukan milik tabel hasil kerja. Cari tombol lewat barisnya, bukan lewat urutan di halaman.
- "Saran dari periode lain" memuat isian periode sebelumnya. Jangan dipakai tanpa mencocokkan buktinya.

## Cara mengisi

Isi dengan klik dan ketik bila barisnya sedikit. Bila banyak, JavaScript di halaman boleh dipakai untuk mengisi formulir yang sama, setelah satu baris berhasil diuji dan isi seluruhnya disetujui pengguna.

Pola per baris:

1. Ambil baris tabel menurut teks RHK dan aspeknya. Lewati bila isiannya sudah ada, dan laporkan.
2. Klik tombolnya, tunggu 1-2 detik, dan pastikan hanya satu formulir terbuka.
3. Periksa panjang teks terhadap `maxLength`. Berhenti bila melebihi, jangan memotong diam-diam.
4. Isi nilai, lalu picu event `input` dan `change`. Tanpa event itu, aplikasi menganggap kolom kosong.
5. Klik **OK**, tunggu sampai formulir tertutup, dan baca ulang barisnya.
6. Berhenti pada kegagalan pertama dan catat baris terakhir yang tersimpan.

```js
const isi = (el, v) => {
  if (v.length > el.maxLength && el.maxLength > 0) throw new Error("terlalu panjang: " + el.name);
  Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, "value").set.call(el, v);
  el.dispatchEvent(new Event("input", { bubbles: true }));
  el.dispatchEvent(new Event("change", { bubbles: true }));
};
```

Untuk pekerjaan yang lama, simpan catatan kemajuan di halaman dan periksa berkala, supaya satu panggilan tidak kehabisan waktu. Hasil skrip bisa terpotong, jadi baca tabel per bagian.
