# GE Production Studio — Repo Rilis Publik

Repo ini **publik** dan isinya hanya file rilis + feed update. Kode sumber
tetap di repo privat. Developer GALUH ERLANGGA, ST.

## Cara update sampai ke pembeli (tanpa password admin)

1. File aplikasi (Setup.exe / APK / zip) diunggah sebagai aset **GitHub Releases**
   repo ini.
2. File `feeds/<produk>/latest.json` di repo ini diperbarui menunjuk aset itu,
   lengkap dengan **SHA-256** dan ukuran.
3. Server di `api.geproductionstudio.my.id` membaca feed itu, memvalidasinya
   (URL harus aset Releases repo ini, SHA-256 wajib 64 hex), lalu menyajikannya
   ke aplikasi. Aplikasi pembeli menampilkan pemberitahuan update sendiri.

Hanya pemilik repo yang bisa menulis di sini, jadi feed palsu tidak bisa
diterbitkan orang lain. Pembeli tidak pernah memasukkan password untuk update.

## Feed per produk

| Produk | File feed | Alamat yang dicek aplikasi |
|---|---|---|
| GE Production Studio desktop | `feeds/studio/latest.json` | `/update/latest.json` |
| GE Movie Recap desktop | `feeds/movie-recap/latest.json` | `/movie-recap/latest.json` |
| GE Movie Recap Android | `feeds/movie-recap-android/latest.json` | `/movie-recap/android/latest.json` |
| GE Affiliate Studio desktop | `feeds/affiliate/latest.json` | `/affiliate/latest.json` |
| GE Affiliate Studio Android | `feeds/affiliate-android/latest.json` | `/affiliate/android/latest.json` |

Produk baru: tambah folder `feeds/<produk>/` di sini + satu baris rute di server.

## Menerbitkan rilis baru

Satu perintah dari folder server (skrip menghitung SHA-256, mengunggah aset,
memperbarui feed, commit + push):

```bash
tools/terbit-update.sh movie-recap /path/GE-Movie-Recap-Setup-0.1.2.exe 0.1.2 "Perbaikan suara preview"
tools/terbit-update.sh movie-recap-android /path/GE-Movie-Recap-Android-0.1.1.apk 0.1.1 "Perbaikan suara preview"
```

Feed contoh di folder `feeds/` memakai SHA-256 contoh (bukan 64 hex) sehingga
**ditolak server** sampai diganti rilis sungguhan — aman kalau terunggah apa adanya.
