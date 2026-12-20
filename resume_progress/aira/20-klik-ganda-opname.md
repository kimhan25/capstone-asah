# 20. Klik Ganda Opname dan Perpindahan Form (Aira)

Branch: `fitur/opname-klik-ganda` (dari `main` `e41c388`)
Tanggal: 20 Desember 2026
Acuan: catatan review Andrew di PR #27 dan #31

**Status:** selesai, menunggu review Andrew.

---

## 1. Yang diperbaiki

| Bagian | Perubahan |
|---|---|
| Opname baru (`layar-opname.tsx`) | Dua klik cepat hanya mengirim satu permintaan, jadi tidak ada lagi toast gagal padahal opname berhasil dibuat. Tombol tetap terkunci sampai halaman detail siap. |
| Form pengajuan harga, barang masuk, tambah produk | Form lama tetap tampil dengan tombol terkunci sampai halaman detail siap (`useTransition`), jadi form kosong tidak terlihat sekilas. |
| Halaman batas minimum (`layar-batas.tsx`) | "1–50 dari 500 produk" menjadi "1 s.d. 50 dari 500 produk". |

## 2. Keputusan

1. Di ketiga form, kunci klik ganda hanya dilepas saat isian tidak sah atau server menolak. Setelah sukses, form diganti yang
   baru, jadi tidak ada celah dokumen ganda selama pindah halaman.
2. Tombol Opname baru tidak diganti setelah sukses, jadi kuncinya dilepas setelah permintaan selesai dan tombol dijaga
   `useTransition` selama pindah halaman.

## 3. File milik orang lain yang tersentuh

Tidak ada. Klik ganda di Kelola pengguna (Andrew) dan teks "Close" di `dialog.tsx`/`sheet.tsx` tidak dikerjakan di sini.

## 4. Hasil uji

- `npm run lint`, `npm run typecheck`, `npm run build`: lulus.
- Seluruh tes dengan `asah_uji`, berurutan: 406 lulus, 0 gagal.
- Chrome headless 1280 px pada hasil build, respons simpan ditiru (data lokal tidak berubah), navigasi diperlambat:
  - ketiga form: klik ganda 1 permintaan, form kosong tidak terlihat sebelum pindah, galat server mempertahankan
    isian, form kosong saat dibuka lagi, simpan kedua berhasil;
  - opname baru: klik ganda 1 permintaan tanpa toast gagal, tombol aktif lagi setelah gagal dan setelah kembali.
- **Belum:** tes otomatis di repo untuk perilaku klik ini, dan ponsel sungguhan.
