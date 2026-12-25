# Skills Cerita Anak 2D

Repo ini berisi skill, katalog pilihan karakter, template naskah, contoh naskah orisinal, prompt gambar, prompt video, panduan SEO lima teknik, dan ceklist QC untuk membuat video cerita anak animasi full 2D.

Ceritanya aman untuk anak, memakai bahasa sederhana, konflik ringan, dialog pendek, pengulangan kata yang mudah diingat, dan akhir hangat. Pesan moral disampaikan lewat tindakan tokoh, bukan ceramah panjang dan tanpa menggurui.

Produksi memakai gambar AI yang digerakkan, bukan video teks langsung. Urutannya adalah kunci tokoh, kunci latar, gambar tiap shot, gerakan tiap shot, lalu QC. Cara ini menjaga tokoh tetap sama antar shot dan mencegah hasil berubah menjadi 3D.

## Status jujur

- Isi repo adalah panduan dan template produksi.
- Repo ini bukan aplikasi dan tidak menjalankan generator gambar atau video.
- Hasil akhir tetap bergantung pada tool gambar dan tool video yang dipakai.
- Setiap frame wajib melewati QC keamanan anak dan konsistensi tokoh sebelum digerakkan.
- Contoh naskah di repo ini orisinal dan bebas dipakai sebagai titik awal.
- Lagu, suara, dan gambar tambahan hanya boleh dipakai bila hak pakainya jelas.

## Cara pakai di agent AI

1. Tempel isi `SKILL.md` ke agent AI sebagai instruksi skill.
2. Beri agent satu tema cerita dan rentang usia penonton.
3. Minta agent menawarkan tiga konsep cerita, lalu pilih satu.
4. Pilih satu karakter utama dan karakter pendukung dari `karakter/README.md`.
5. Kunci kartu tokoh dan kartu latar sebelum storyboard.
6. Pilih format Shorts 9:16 durasi 35-45 detik atau long 16:9 durasi 6-8 menit.
7. Gunakan template naskah yang sesuai format.
8. Buat gambar tiap shot memakai prompt gambar.
9. Periksa tiap gambar dengan ceklist QC.
10. Gerakkan hanya gambar yang lolos QC memakai prompt video.
11. Susun judul, deskripsi, thumbnail, dan subtitle memakai panduan SEO.
12. Terbitkan hanya sesudah persetujuan pemilik kanal.

## Struktur folder

```text
.
├── README.md
├── SKILL.md
├── karakter/
│   ├── README.md
│   ├── 01-anak-ceria.md
│   ├── 02-kelinci-pemberani.md
│   ├── 03-kucing-lucu.md
│   ├── 04-burung-kecil.md
│   ├── 05-nenek-pendongeng.md
│   └── 06-bintang-sahabat.md
├── naskah/
│   ├── template-naskah-shorts.md
│   ├── template-naskah-long.md
│   ├── contoh-naskah-shorts.md
│   └── contoh-naskah-long.md
├── prompt/
│   ├── prompt-gambar-per-shot.md
│   ├── prompt-video-per-shot.md
│   ├── prompt-shorts.md
│   └── prompt-long.md
├── seo/
│   └── lima-teknik-seo.md
└── qc/
    └── ceklist-qc.md
```

## Alur produksi

### 1. Brief cerita

Tentukan usia penonton, satu pesan moral, tokoh utama, masalah ringan, dan akhir hangat. Satu video hanya membawa satu pesan utama agar anak mudah mengikuti.

### 2. Kunci tokoh

Pilih karakter dari katalog atau buat kartu tokoh baru. Catat bentuk wajah, warna pakaian, aksesori, ciri khas, dan ekspresi. Ciri tokoh tidak berubah antar shot.

### 3. Kunci latar

Buat latar tanpa tokoh untuk tiap lokasi. Warna cerah lembut, benda besar mudah dikenali, dan posisi benda tetap antar shot.

### 4. Storyboard dan naskah

Hook terlihat pada 0-3 detik. Dialog pendek. Kata penting diulang dengan cara alami. Tokoh mencoba, membuat kesalahan kecil, belajar, lalu memperbaiki keadaan.

### 5. Gambar tiap shot

Satu prompt mandiri per shot. Urutannya gaya full 2D, tokoh terkunci, aksi, ekspresi, latar, komposisi, lalu negatif anti 3D dan anti menakutkan.

### 6. Gerakan tiap shot

Satu prompt video per shot dari gambar yang sudah lolos QC. Gerakan lembut, jelas, dan aman ditiru anak.

### 7. QC dan SEO

Periksa keamanan anak, konsistensi tokoh, anti 3D, audio, dan teks. Sesudah itu siapkan judul, deskripsi, thumbnail, subtitle, dan label konten anak serta AI sesuai aturan platform.

## Aturan utama

- Full 2D datar. Dilarang model 3D, CGI bervolume, tekstur realistis, dan pencahayaan fotorealistik.
- Cerita, tokoh, adegan, dan naskah wajib orisinal. Jangan menyalin karya orang.
- Tidak menakutkan, tidak ada kekerasan, tidak ada ejekan, dan tidak ada iklan terselubung.
- Konflik ringan dan selesai dengan cara baik.
- Pesan moral jelas lewat tindakan, bukan menggurui.
- Sebut pendampingan orang tua bila kegiatan dalam cerita perlu diawasi.
- Demo satu shot dulu sebelum produksi besar.
- Produksi besar dan publikasi menunggu persetujuan pemilik kanal.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk gerakan lembut dan keajaiban visual yang aman untuk anak.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
