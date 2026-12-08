# 🛕 Canddu — Belajar Candi lewat AR

Web edukasi untuk mengenal candi Nusantara dalam bentuk 3D dan Augmented Reality, langsung dari browser tanpa instal aplikasi.

**Coba di sini:** https://clinquant-cendol-86df60.netlify.app

## Fitur
- Model 3D **Candi Borobudur**, **Candi Siwa (Prambanan)**, dan **Candi Apit**
- Mode AR: letakkan candi di lantai atau meja
- Titik informasi (hotspot) yang bisa diketuk
- Info lokasi, masa pembangunan, dan ringkasan tiap candi
- Link langsung per candi, cocok untuk QR code

## Cara Pakai
1. Buka web atau scan QR code.
2. Pilih candi. Geser untuk memutar, cubit untuk zoom.
3. Ketuk titik kuning untuk membaca penjelasannya.
4. Tekan **Lihat di AR**, arahkan kamera ke permukaan datar, lalu ketuk saat lingkaran muncul.

| Candi | Link langsung |
|---|---|
| Borobudur | `/?candi=borobudur` |
| Siwa (Prambanan) | `/?candi=siwa_prambanan` |
| Apit | `/?candi=apit` |

## Perangkat
Mode AR membutuhkan browser dengan dukungan WebXR, misalnya Chrome di HP Android yang mendukung ARCore. Di perangkat tanpa dukungan AR, model 3D tetap bisa dilihat.

## Teknologi
HTML, JavaScript, [Three.js](https://threejs.org) 0.160, WebXR (hit-test), dan model GLB. Tanpa proses build.

## Struktur Proyek
```
├── index.html    # tampilan dan logika 3D/AR
├── candi.json    # data candi dan hotspot
└── assets/       # model 3D (.glb)
```

## Menjalankan Secara Lokal
```bash
python -m http.server 8000
```
Buka `http://localhost:8000`. Untuk mencoba AR di HP, gunakan hosting HTTPS.

## Kredit Model 3D
Berlisensi CC Attribution dan sudah dimodifikasi (disederhanakan).

- [Candi Borobudur](https://sketchfab.com/3d-models/candi-borobudur-d42b4ad2e4fd443e838df1d8df1830d0) oleh PixForge (dibuat dengan AI)
- [Candi Siwa Prambanan](https://sketchfab.com/3d-models/candi-siwa-prambanan-d7d633ba14be4ba7aeef1500f32e13f0) oleh PixForge (dibuat dengan AI)
- [Candi Apit](https://sketchfab.com/3d-models/candi-apit-be4a9fe23f5a483e8e79093565ea4155) oleh dekahobby
