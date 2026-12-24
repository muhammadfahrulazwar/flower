# Stargazer Lily 3D — Cinema Edition

**[🌸 Buka live demo di GitHub Pages](https://muhammadfahrulazwar.github.io/flower/)**

Buket lili 3D interaktif yang mekar langsung di browser. Putar kamera untuk melihat serat kelopak, butiran embun, dan serbuk sari dari dekat, lalu ganti palet atau atur gerakan anginnya.

![Buket Stargazer dengan kelopak merah muda dan butiran embun](media/stargazer.webp)

## Demo video

[▶ Tonton demo MP4 di GitHub](media/orbit-sinematik.mp4). Video enam detik ini menampilkan orbit kamera dan pergantian palet dari kanvas 3D.

## Galeri

| Casablanca | Midnight Frost |
| :---: | :---: |
| ![Kelopak putih dengan aksen hijau](media/casablanca.webp) | ![Kelopak biru es](media/midnight-frost.webp) |
| **Sunset Flame** | **Cyber Violet** |
| ![Kelopak jingga keemasan](media/sunset-flame.webp) | ![Kelopak ungu dengan aksen sian](media/cyber-violet.webp) |
| **Makro Embun** | |
| ![Detail embun dan serat di kelopak Stargazer](media/macro.webp) | |

## Coba di browser

Jalankan dari folder repo dengan Python 3, lalu buka [localhost:8000](http://localhost:8000).

```bash
python -m http.server 8000
```

Gunakan browser dengan WebGL dan koneksi internet untuk memuat Three.js, Tailwind CSS, dan font dari CDN.

- **Kamera** — seret untuk mengorbit, gulir untuk zoom, atau pilih salah satu dari empat preset.
- **Mekar dan angin** — atur slider atau pilih **Ulang Mekar** untuk melihat animasi dari awal.
- **Mode Bersih** — sembunyikan panel untuk melihat buket penuh. Gunakan **Simpan PNG** untuk mengambil gambar adegan.

## Lisensi

Kode proyek ini tersedia di bawah [Lisensi MIT](LICENSE).
