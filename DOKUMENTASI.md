# Dokumentasi Proyek — Deteksi dan Segmentasi Koin

**Judul:** Deteksi dan Segmentasi Objek pada Citra Koin menggunakan Filter Canny dan Operasi Morfologi Berbasis OpenCV
**Mata Kuliah:** Pengolahan Citra dan Visi Komputer — Universitas Jember
**Terakhir diperbarui:** 11 Juni 2026

---

## 1. Lokasi & Struktur Folder

**Path folder proyek:** `D:\projek sendiri\coin_detection`

Semua file berada di **satu folder yang sama** — **tidak ada subfolder** untuk kode/gambar/output. (Folder `sample_images/` berisi dataset Kaggle sudah dihapus dan tidak dipakai lagi.)

```
coin_detection/
├── coin_detection.ipynb        # Notebook utama (seluruh program ada di sini)
├── gambar 1 (4 koin).jpeg      # Foto input — 4 koin
├── gambar 2 (10 koin).jpeg     # Foto input — 10 koin
├── gambar 3 (6 koin).jpeg      # Foto input — 6 koin
├── output_pipeline.png         # Output: visualisasi 6 tahap pipeline (dihasilkan otomatis)
├── hasil_semua_gambar.png      # Output: anotasi ketiga foto (dihasilkan otomatis)
├── DOKUMENTASI.md              # File ini
├── README.md                   # Catatan: berisi struktur lama (main.py dll) — TIDAK dipakai
└── requirements.txt            # Daftar dependency
```

> **Catatan penting:** Program berbentuk **Jupyter Notebook** (`.ipynb`), bukan skrip Python (`.py`). Abaikan penyebutan `main.py`, `detector.py`, `utils.py` di `README.md` — file-file itu tidak ada; seluruh kode berada di dalam notebook.

---

## 2. Dataset (Foto Input)

Tiga foto koin Rupiah hasil foto sendiri, disimpan **di folder yang sama** dengan notebook (bukan di subfolder):

| No | Nama File (persis, dengan ekstensi) | Resolusi   | Jumlah Koin Sebenarnya |
|----|-------------------------------------|------------|------------------------|
| 1  | `gambar 1 (4 koin).jpeg`            | 1200×1200  | 4                      |
| 2  | `gambar 2 (10 koin).jpeg`           | 976×976    | 10                     |
| 3  | `gambar 3 (6 koin).jpeg`            | 679×679    | 6                      |

Isi koin: pecahan Rp100, Rp200, Rp500, Rp1000 (tahun 2016), difoto di atas latar abu-abu polos.

---

## 3. Parameter Pipeline (sudah dituning untuk ketiga foto)

Parameter didefinisikan di bagian **"DAFTAR FOTO KOIN"** pada notebook.

| Parameter            | Nilai            | Keterangan |
|----------------------|------------------|------------|
| `CANNY_LOW`          | **30**           | Ambang bawah Canny (hysteresis) |
| `CANNY_HIGH`         | **100**          | Ambang atas Canny (hysteresis) |
| Gaussian Blur kernel | **9×9**, σ=2     | Meredam tekstur & noise sebelum Canny |
| `MIN_AREA_RATIO`     | **0.002** (0.2%) | Luas minimum kontur = 0.2% × total piksel citra |
| Elemen struktural    | **elips 5×5**    | `cv2.MORPH_ELLIPSE`, untuk operasi morfologi |
| Iterasi Closing      | **2×**           | `cv2.morphologyEx(..., MORPH_CLOSE, iterations=2)` |
| Iterasi Dilasi akhir | **1×**           | Tambahan setelah Closing agar kontur solid |
| `CIRC_THRESH`        | **0.55**         | Ambang kebulatan minimum agar dianggap koin |

### Tentang `MIN_AREA`
Tidak memakai angka tetap, melainkan **relatif terhadap ukuran citra** supaya konsisten di foto beda resolusi. Nilai aktual per gambar:

| Gambar      | Resolusi  | MIN_AREA (= 0.2% piksel) |
|-------------|-----------|--------------------------|
| gambar 1    | 1200×1200 | 2.880 px²                |
| gambar 2    | 976×976   | 1.905 px²                |
| gambar 3    | 679×679   | 922 px²                  |

---

## 4. Alur Pipeline (5 Tahap)

```
Gambar Input
    ↓
[1] Pra-pemrosesan  →  Grayscale + Gaussian Blur (9×9, σ=2)
    ↓
[2] Deteksi Tepi    →  Filter Canny (30, 100)
    ↓
[3] Morfologi       →  Closing (elips 5×5, 2×) + Dilasi (1×)
    ↓
[4] Segmentasi      →  Cari Kontur + Filter Luas & Kebulatan (>0.55)
    ↓
[5] Anotasi         →  Lingkari + nomori + hitung jumlah koin
```

**Rumus kebulatan (circularity):**
```
circularity = (4π × area) / perimeter²
```
Nilai 1.0 = lingkaran sempurna. Kontur lolos jika `area ≥ MIN_AREA` **dan** `circularity > 0.55`.

---

## 5. Struktur Notebook (per Bagian)

Notebook memakai penomoran **Bagian** (judul markdown), bukan nomor cell eksekusi.

| Bagian | Isi |
|--------|-----|
| 0 | Import library (OpenCV, NumPy, Matplotlib) |
| 1 | Load gambar walkthrough (`IMAGE_PATH` = gambar 1) + tampilkan |
| 2 | Pra-pemrosesan: Grayscale + Gaussian Blur |
| 3 | Deteksi Tepi Canny (+ perbandingan threshold) |
| 4 | Operasi Morfologi (Dilasi, Erosi, Closing) |
| 5 | Segmentasi kontur + **tabel detail tiap kontur** (Luas, Keliling, Circularity, Status) |
| 6 | Hasil akhir: mask segmentasi + anotasi |
| 7 | **Tabel ringkasan tiap koin** (pusat, radius, luas, circularity) |
| 8 | Visualisasi grid 6 tahap → simpan `output_pipeline.png` |
| 9 | **Batch**: jalankan pipeline ke ketiga foto → simpan `hasil_semua_gambar.png` |

> Bagian 2–8 berjalan pada **gambar 1** (gambar walkthrough). Bagian 9 memproses **ketiga** foto sekaligus.

---

## 6. Output yang Dihasilkan

| Tipe | Detail |
|------|--------|
| Tabel di Bagian 5 | Per-kontur: `No \| Luas \| Keliling \| Circularity \| Status (✓ KOIN / ✗ buang)` |
| Tabel di Bagian 7 | Per-koin (gambar 1): `pusat (x,y) \| radius \| luas \| circularity` |
| Tabel di Bagian 9 | Jumlah koin tiap gambar: 4 / 10 / 6 |
| File PNG | `output_pipeline.png` — grid 6 tahap pipeline (gambar 1) |
| File PNG | `hasil_semua_gambar.png` — anotasi ketiga foto berdampingan |

Kedua file PNG disimpan **di folder proyek** (`D:\projek sendiri\coin_detection`), bukan di subfolder.

### Hasil deteksi (terverifikasi)

| Gambar                    | Seharusnya | Terdeteksi |
|---------------------------|------------|------------|
| gambar 1 (4 koin).jpeg    | 4          | ✅ 4       |
| gambar 2 (10 koin).jpeg   | 10         | ✅ 10      |
| gambar 3 (6 koin).jpeg    | 6          | ✅ 6       |

---

## 7. Cara Menjalankan

1. Pasang dependency:
   ```bash
   pip install -r requirements.txt
   ```
   Isi `requirements.txt`: `opencv-python>=4.8.0`, `numpy>=1.24.0`, `matplotlib>=3.7.0`.

2. Buka `coin_detection.ipynb` di **Jupyter Notebook**, **JupyterLab**, atau **VS Code**.

3. Klik **Run All** (Jalankan Semua). Semua gambar hasil tampil inline, dan 2 file PNG output dibuat otomatis.

### Mengganti / menambah foto
Edit daftar `IMAGE_LIST` di bagian parameter notebook:
```python
IMAGE_LIST = [
    'gambar 1 (4 koin).jpeg',
    'gambar 2 (10 koin).jpeg',
    'gambar 3 (6 koin).jpeg',
]
```
`IMAGE_PATH = IMAGE_LIST[0]` adalah gambar untuk walkthrough Bagian 2–8.

### Jika jumlah koin meleset
- Koin tak terdeteksi → turunkan `CANNY_LOW` atau perbesar iterasi Closing.
- Banyak noise ikut terhitung → naikkan `MIN_AREA_RATIO` atau `CIRC_THRESH`.

---

## 8. Lingkungan

- **OS:** Windows 11
- **Python:** 3.14
- **OpenCV:** 4.13.0
- **NumPy:** 2.4.3
- **Matplotlib** untuk visualisasi inline

---

## 9. Landasan Teori Singkat

**Filter Canny** (4 langkah): Gaussian blur → gradient Sobel → non-maximum suppression → hysteresis thresholding (dua ambang `CANNY_LOW`/`CANNY_HIGH`).

**Operasi Morfologi:**
- *Dilasi* — melebarkan piksel putih, menutup celah tepi.
- *Erosi* — mengikis piksel putih, mengembalikan ukuran.
- *Closing* (Dilasi → Erosi) — menyambung tepi terputus tanpa banyak mengubah ukuran objek.

**Filter Kebulatan** — memastikan hanya objek bulat (koin) yang lolos, memakai rumus circularity di atas.

---

## 10. Referensi

- Gonzalez, R.C. & Woods, R.E. (2018). *Digital Image Processing*, 4th ed.
- OpenCV Documentation: https://docs.opencv.org
- Canny, J. (1986). A Computational Approach to Edge Detection. *IEEE TPAMI*.
