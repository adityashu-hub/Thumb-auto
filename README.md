# KMB RRI Bogor Thumb

Pembuat thumbnail otomatis untuk clipper video pendek (TikTok, Reels, YouTube Shorts). Berjalan 100% di browser, tanpa server dan tanpa proses build. Video tidak pernah diunggah ke mana pun.

## Fitur

- Ambil 14 frame dari video lalu beri skor otomatis (ketajaman, kontras, saturasi, pencahayaan). Frame terbaik dipilih otomatis.
- Pilih frame sendiri dengan penggeser video, termasuk lompat 0,1 detik.
- 10 opsi hook dalam 5 bahasa (Indonesia, English, Melayu, Español, Português).
- 6 tampilan visual: foto penuh, blur + kartu, kartu miring, lingkaran, duotone, komik halftone.
- 7 font, 6 gaya teks, dan pilihan warna teks.
- Template platform TikTok, Reels, Shorts, YouTube dengan penanda zona aman.
- Unduh PNG, atau ZIP berisi semua versi platform.

## Struktur

```
index.html                   seluruh aplikasi (HTML + CSS + JS)
.nojekyll                    mematikan pemrosesan Jekyll di GitHub Pages
.github/workflows/pages.yml  deploy otomatis (opsional)
```

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `kmb-rri-bogor-thumb`.
2. Unggah semua file di folder ini (termasuk `.nojekyll` dan folder `.github`).
3. Pilih salah satu cara aktivasi:
   - **Tanpa workflow:** Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)`.
   - **Dengan workflow:** Settings → Pages → Source: *GitHub Actions*. Setiap push ke `main` akan deploy otomatis.
4. Tunggu 1–2 menit. Alamatnya: `https://<username>.github.io/<nama-repo>/`.

Lewat terminal:

```bash
git init
git add .
git commit -m "KMB RRI Bogor Thumb"
git branch -M main
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

## Menjalankan di komputer sendiri

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

Font Google dan pustaka JSZip dimuat dari CDN, jadi butuh koneksi internet.

## Hook AI

Tanpa pengaturan apa pun, tombol **10 hook AI** memakai template bawaan (dikocok acak, dan memakai kolom "Topik klip" jika diisi).

Untuk hook yang dibuat AI dan membaca frame yang dipilih:

1. Buka **Pengaturan AI (opsional)** di panel kanan.
2. Tempel API key Anthropic milikmu lalu klik **Simpan**.

Catatan keamanan:

- Key disimpan di `localStorage` browser pengguna dan dikirim langsung dari browser ke `api.anthropic.com`. Jangan menanam key di dalam kode dan jangan membagikan key ke orang lain.
- Cocok untuk dipakai sendiri atau tim kecil. Untuk situs publik yang dipakai banyak orang, buat server perantara kecil (proxy) supaya key tidak berada di browser.
- Nama model ada di konstanta `AI_MODEL` pada `index.html`. Ganti jika model tersebut tidak tersedia di akunmu.
- Jika API gagal, aplikasi otomatis kembali memakai template bawaan.

## Kustomisasi cepat

Semua ada di `index.html`:

| Yang ingin diubah | Cari |
| --- | --- |
| Nama dan judul | `<title>` dan `<h1>` |
| Warna antarmuka | variabel di blok `:root` |
| Zona aman platform | konstanta `PLAT` |
| Daftar font | `FONTS` dan tag `<link>` Google Fonts |
| Template hook bawaan | konstanta `HOOKS` |
| Jumlah frame otomatis | `N = 14` di fungsi `load` |

## Keterbatasan

- Format video harus didukung browser (MP4 H.264 paling aman).
- Pengambilan frame di video resolusi tinggi atau durasi panjang bisa terasa lambat.
- Penyesuaian kecerahan, kontras, dan saturasi memakai `ctx.filter`, yang belum didukung penuh di Safari lama.
- Batas zona aman adalah perkiraan, bukan angka resmi platform.
