# Evomi Live Stream Background

Background animasi untuk **TikTok Live / Shopee Live** (portrait 9:16, 1080 × 1920) bertema parfum **Evomi — Every Version of Me**. Seluruh animasi dibuat hanya dengan **HTML, CSS, dan JavaScript murni** — tanpa framework, tanpa library, tanpa proses build.

Proyek ini adalah hasil belajar membuat background live stream dengan bantuan [Claude](https://claude.com/claude-code).

<p align="center">
  <img src="evomi-live-background.png" alt="Preview Evomi Live Background" width="320">
</p>

<p align="center">
  <a href="https://ramadhan42.github.io/Live-Stream-Belajar/"><b>🔴 Lihat Live Preview</b></a>
  &nbsp;·&nbsp;
  <a href="evomi-live-background.mp4">▶️ Lihat versi video (MP4)</a>
</p>

## 🔴 Live preview

Ingin melihat animasinya langsung tanpa mengunduh apa pun? Buka tautan ini di browser:

**👉 https://ramadhan42.github.io/Live-Stream-Belajar/**

| Tautan | Tampilan |
| --- | --- |
| [ramadhan42.github.io/Live-Stream-Belajar/](https://ramadhan42.github.io/Live-Stream-Belajar/) | Otomatis — di HP memenuhi layar, di komputer 9:16 di tengah |
| [ramadhan42.github.io/Live-Stream-Belajar/?fit=contain](https://ramadhan42.github.io/Live-Stream-Belajar/?fit=contain) | Selalu 9:16 utuh (contain) |
| [ramadhan42.github.io/Live-Stream-Belajar/?fit=cover](https://ramadhan42.github.io/Live-Stream-Belajar/?fit=cover) | 9:16 memenuhi layar, tepinya terpotong (cover) |

Tips:

- Di **HP**, buka tautannya dengan posisi layar tegak (portrait). Tampilan otomatis memenuhi layar di berbagai rasio layar (9:16, 18:9, 19.5:9, 20:9, 21:9), tanpa bidang kosong dan tanpa terpotong.
- Di **komputer**, animasi tampil di tengah layar dengan rasio 9:16.
- Tautan ini juga bisa langsung dipakai sebagai **URL Browser Source** di OBS / TikTok Live Studio (ukuran 1080 × 1920), tanpa perlu mengunduh file.

Live preview disajikan lewat [GitHub Pages](https://pages.github.com/) dari branch `gh-pages`.

## ✨ Fitur

- **Seamless loop 30 detik** — semua durasi animasi adalah pembagi 30 detik, jadi putarannya menyambung mulus tanpa "loncat".
- **Sorotan bergantian** — tiap varian parfum disorot selama 7,5 detik: membesar, muncul cincin cahaya, maskot melompat, dan balon teks keluar.
- **Latar berlapis** — sinar berputar, awan dua lapis (efek parallax), partikel bentuk yang naik, kilau berkedip, dan ombak warna di bagian bawah.
- **Pita berjalan (marquee)** berisi nama varian dan tagline.
- **Responsif di HP** — di layar tegak, panggung dibuat sebentuk dengan layar: di HP yang lebih jangkung dari 9:16 isi diberi jarak dan sedikit dibesarkan, di layar yang lebih lebar latarnya ikut melebar. Di ukuran 1080 × 1920 (OBS / TikTok Live Studio) tampilannya tetap sama persis.
- **Ringan** — satu file HTML, semua bentuk digambar dengan SVG yang dibuat lewat JavaScript.

## 🧴 Varian yang ditampilkan

| Varian | Bentuk | Warna | Balon teks |
| --- | --- | --- | --- |
| Purpose Prestige | Bintang | Biru | Buat kamu yang **optimis** |
| Peaceful Calm | Lingkaran | Hijau | Buat kamu yang **tenang** |
| Rebel Brave | Segitiga | Merah | Buat kamu yang **berani** |
| Sweet Shy | Hati | Pink | Buat kamu yang **manis** |

## 🚀 Cara pakai

### 1. Lihat langsung di browser

Unduh atau clone repository ini, lalu buka `evomi-live-background.html` di browser.

```bash
git clone git@github.com:ramadhan42/Live-Stream-Belajar.git
```

> Folder `assets` harus tetap berada di sebelah file HTML, karena gambar dan font dimuat dari sana.

### 2. Sebagai Browser Source (OBS / TikTok Live Studio)

1. Tambahkan source baru bertipe **Browser**.
2. Centang **Local file**, lalu pilih `evomi-live-background.html`.
3. Isi ukuran: **Width `1080`**, **Height `1920`**.
4. Taruh source ini di lapisan paling bawah, di belakang kamera dan elemen lain.

### 3. Sebagai video

Kalau aplikasi live kamu tidak mendukung Browser Source, pakai `evomi-live-background.mp4` sebagai Media Source dan aktifkan opsi **Loop**.

### Opsi tampilan

| URL | Hasil |
| --- | --- |
| `evomi-live-background.html` | **otomatis** (default) — di layar tegak (HP/tablet) tata letak menyesuaikan dan memenuhi layar; di layar lain panggung 9:16 tampil utuh di tengah |
| `evomi-live-background.html?fit=contain` | **contain** — selalu panggung 9:16 utuh, sisi kosong diisi warna biru |
| `evomi-live-background.html?fit=cover` | **cover** — panggung 9:16 memenuhi layar, bagian tepi terpotong |

## 📁 Struktur folder

```
.
├── index.html                   # Halaman depan live preview (langsung membuka file utama)
├── evomi-live-background.html   # Background animasi (file utama)
├── evomi-live-background.mp4    # Versi video
├── evomi-live-background.png    # Gambar preview
└── assets/
    ├── bottle-*.png             # Botol parfum tiap varian
    ├── mascot-*.png             # Maskot tiap varian
    ├── logo-*.png               # Logo Evomi
    └── fonts/                   # Font 8-Heavy dan Parkinsans
```

## 🎨 Cara mengubah

Semua pengaturan ada di `evomi-live-background.html`:

| Yang ingin diubah | Lokasi di file |
| --- | --- |
| Nama varian, kata di balon teks, posisi, warna | Array `products` di bagian `<script>` |
| Perilaku responsif (batas rasio, besar pembesaran) | Fungsi `fit()` di bagian `// ---- skala + tata letak responsif ----` |
| Palet warna | `:root` di CSS dan objek `C` di JavaScript |
| Isi pita berjalan | Daftar di bagian `// ---- pita berjalan ----` |
| Tagline | Elemen `<div class="tagline">` |
| Gambar botol dan maskot | Ganti file di `assets/` dengan nama yang sama (`bottle-<id>.png`, `mascot-<id>.png`) |

**Menjaga loop tetap mulus:** saat mengubah durasi animasi, pakai angka yang habis membagi 30 detik (misalnya 30, 15, 10, 7,5, 5, 3, 2,5, 1,5). Untuk animasi `alternate`, satu siklus penuh adalah dua kali durasinya.

## 🛠️ Teknologi

- HTML5 + CSS3 (`@keyframes`, `conic-gradient`, `mask-image`, `drop-shadow`)
- JavaScript murni untuk membuat SVG, awan, partikel, dan ombak
- Posisi partikel memakai angka acak ber-*seed*, sehingga tampilannya selalu sama setiap kali dibuka

## 📝 Catatan

Logo, botol, maskot, dan nama **Evomi** adalah milik pemilik merek masing-masing. Repository ini dibuat untuk keperluan belajar.
