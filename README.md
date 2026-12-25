# Rifky Alfarizky — Personal Portfolio

Website portofolio statis menggunakan **HTML, CSS, dan JavaScript**. Tidak membutuhkan PHP, database, atau proses build.

## Struktur folder

```text
rifky-portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    └── rifky-profile.webp
```

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka folder `rifky-portfolio`.
3. Jalankan `index.html` di browser. Untuk pengalaman pengembangan yang lebih baik, gunakan ekstensi Live Server di VS Code.

## Hosting melalui GitHub Pages
1. Buat repository baru di GitHub, misalnya `rifky-portfolio`.
2. Upload seluruh isi folder ini ke root repository (pastikan `index.html` berada di root, bukan di dalam folder tambahan).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai. GitHub akan memberikan URL website pada halaman Pages.

## Catatan
- Foto profil disimpan lokal di `assets/rifky-profile.webp`.
- Font Google Fonts dan ikon teknologi Devicon menggunakan CDN, sehingga koneksi internet diperlukan agar tampil optimal.
- Tautan media sosial sudah diisi berdasarkan informasi yang diberikan.
- Bagian Resume diarahkan ke Contact karena belum ada file CV yang diberikan. Ganti tautan tersebut jika CV sudah tersedia.
- Untuk mengganti foto, timpa `assets/rifky-profile.webp` dengan foto baru dan gunakan nama file yang sama.
