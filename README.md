# Deteksi dan Segmentasi Koin Rupiah
### Menggunakan Filter Canny dan Operasi Morfologi Berbasis OpenCV

> Proyek Akhir — Mata Kuliah Pengolahan Citra dan Visi Komputer
> Universitas Jember

---

## Deskripsi

Program ini mendeteksi, mensegmentasi, dan menghitung koin Rupiah pada citra digital menggunakan pendekatan klasik *computer vision*:

1. **Pra-pemrosesan** — konversi grayscale + Gaussian Blur (9×9) untuk meredam noise
2. **Deteksi Tepi** — algoritma Canny (30, 100) untuk menemukan batas tepi koin
3. **Operasi Morfologi** — Closing (Dilasi + Erosi) untuk menutup celah pada tepi
4. **Segmentasi** — pencarian kontur + filter luas & kebulatan untuk isolasi objek koin
5. **Anotasi** — penandaan setiap koin dengan nomor + penghitungan jumlah

Seluruh program berada dalam satu **Jupyter Notebook**: `coin_detection.ipynb`.

---

## Struktur Proyek

```
coin_detection/
├── coin_detection.ipynb        # Notebook utama (seluruh program)
├── gambar 1 (4 koin).jpeg      # Foto input — 4 koin (1200×1200)
├── gambar 2 (10 koin).jpeg     # Foto input — 10 koin (976×976)
├── gambar 3 (6 koin).jpeg      # Foto input — 6 koin (679×679)
├── output_pipeline.png         # Output: grid 6 tahap pipeline (otomatis)
├── hasil_semua_gambar.png      # Output: anotasi ketiga foto (otomatis)
├── DOKUMENTASI.md              # Dokumentasi lengkap proyek
├── README.md                   # File ini
└── requirements.txt            # Dependency
```

Semua file berada di **satu folder** — tidak ada subfolder.

---

## Instalasi

```bash
pip install -r requirements.txt
```

Dependency: `opencv-python`, `numpy`, `matplotlib`.

---

## Cara Menjalankan

1. Buka `coin_detection.ipynb` di **Jupyter Notebook**, **JupyterLab**, atau **VS Code**.
2. Klik **Run All** (Jalankan Semua).
3. Semua gambar hasil tampil inline di notebook, dan dua file PNG output dibuat otomatis di folder proyek.

### Mengganti / menambah foto

Edit daftar `IMAGE_LIST` di bagian parameter notebook:

```python
IMAGE_LIST = [
    'gambar 1 (4 koin).jpeg',
    'gambar 2 (10 koin).jpeg',
    'gambar 3 (6 koin).jpeg',
]
```

`IMAGE_PATH = IMAGE_LIST[0]` adalah gambar yang dipakai untuk walkthrough tahap-demi-tahap.

---

## Parameter

| Parameter            | Nilai            | Keterangan |
|----------------------|------------------|------------|
| `CANNY_LOW`          | 30               | Ambang bawah Canny |
| `CANNY_HIGH`         | 100              | Ambang atas Canny |
| Gaussian Blur        | 9×9, σ=2         | Peredaman noise sebelum Canny |
| `MIN_AREA_RATIO`     | 0.002 (0.2%)     | Luas minimum kontur relatif ukuran citra |
| Elemen struktural    | elips 5×5        | Untuk operasi morfologi |
| Iterasi Closing      | 2× (+ Dilasi 1×) | Menutup celah tepi |
| `CIRC_THRESH`        | 0.55             | Ambang kebulatan minimum |

> Untuk hasil meleset: turunkan `CANNY_LOW` jika tepi tak terdeteksi; naikkan `MIN_AREA_RATIO` atau `CIRC_THRESH` jika banyak noise ikut terhitung.

---

## Output

Program menghasilkan:

- **Grid visualisasi 6 tahap** (`output_pipeline.png`):

| Tahap | Keterangan |
|---|---|
| Citra Asli | Gambar input sebelum diproses |
| Grayscale | Konversi ke skala abu-abu |
| Canny Edge | Hasil deteksi tepi |
| Morfologi | Hasil Closing + Dilasi |
| Mask Segmentasi | Area koin yang tersegmentasi |
| Hasil Akhir | Koin teranotasi dengan jumlah & informasi |

- **Anotasi ketiga foto berdampingan** (`hasil_semua_gambar.png`).

### Hasil deteksi (terverifikasi)

| Gambar                   | Seharusnya | Terdeteksi |
|--------------------------|------------|------------|
| gambar 1 (4 koin).jpeg   | 4          | ✅ 4       |
| gambar 2 (10 koin).jpeg  | 10         | ✅ 10      |
| gambar 3 (6 koin).jpeg   | 6          | ✅ 6       |

Dokumentasi lengkap: lihat [`DOKUMENTASI.md`](DOKUMENTASI.md).

---

## Landasan Teori

### Filter Canny
Canny bekerja dalam 4 langkah:
1. Gaussian blur untuk meredam noise
2. Gradient magnitude & arah menggunakan operator Sobel
3. Non-maximum suppression untuk menipiskan tepi
4. Hysteresis thresholding dengan dua ambang batas

### Operasi Morfologi
- **Dilasi**: melebarkan piksel putih — menutup celah kecil pada tepi
- **Erosi**: mengikis piksel putih — mengembalikan ukuran objek
- **Closing** (Dilasi → Erosi): menghubungkan tepi yang terputus tanpa mengubah ukuran objek secara signifikan

### Filter Kebulatan
Setiap kontur difilter menggunakan rumus *circularity*:

```
circularity = (4π × area) / perimeter²
```

Nilai mendekati 1.0 = lingkaran sempurna. Kontur lolos jika luasnya ≥ `MIN_AREA` **dan** circularity > 0.55.

---

## Tips untuk Hasil Terbaik

- Foto koin di atas **latar belakang polos**
- Pastikan **pencahayaan merata** tanpa bayangan keras
- Koin tidak saling **bertumpuk atau menyentuh** satu sama lain
- Sesuaikan parameter Canny / `MIN_AREA_RATIO` / `CIRC_THRESH` bila perlu

---

## Referensi

- Gonzalez, R.C. & Woods, R.E. (2018). *Digital Image Processing*, 4th ed.
- OpenCV Documentation: https://docs.opencv.org
- Canny, J. (1986). A Computational Approach to Edge Detection. *IEEE TPAMI*.
