# 1001 RESEP

Website resep publik **1001 RESEP** — 100 resep lengkap (kue, masakan, minuman,
jajanan pasar, dan internasional) dengan pencarian, kategori bahan, favorit,
takaran yang bisa disesuaikan, dan mode **Buat Sekarang**.

Dibuat oleh **KEVIN EL RAFIF** bersama **SPARK**.

🌐 **Website:** https://kev999-scp.github.io/1001-resep/

## Hosting gratis di GitHub Pages

Situs ini statis murni (HTML/CSS/JavaScript + gambar), di-hosting gratis
sebagai website publik lewat GitHub Pages dari repository publik ini.
Setiap push ke branch `main` menjalankan workflow
`.github/workflows/pages.yml` yang merakit situs dan men-deploy-nya.

Foto resep disimpan sebagai teks base64 di folder `encoded/assets/` karena
jalur upload yang dipakai hanya menerima file teks; workflow mengembalikan
foto-foto itu menjadi file `.jpg` biasa di folder `assets/` pada situs yang
ter-deploy, jadi pengunjung tetap menerima gambar normal.

## Catatan data pengunjung

Tidak ada server/database. **Favorit** dan progres **Buat Sekarang** tersimpan
di `localStorage` browser masing-masing pengunjung: tetap awet setelah browser
ditutup, tetapi tidak tersinkron antarperangkat dan hilang bila data browser
dibersihkan.
