# Distraction Tracker

Program untuk mengklasifikasikan tingkat distraksi mahasiswa (**rendah / sedang / tinggi**) dari kebiasaan harian: media sosial, YouTube, game, jam belajar, dan pemakaian HP. Modelnya **Decision Tree dengan kriteria entropy (information gain)** yang ditulis sendiri, hanya memakai library bawaan Python.

Proyek akhir mata kuliah Artificial Intelligence (supervised learning).

## Fitur

- Decision tree buatan sendiri (entropy dan information gain, seperti ID3), tanpa scikit-learn atau library pihak ketiga.
- Menu terminal: ringkasan dataset, latih model, demo skenario, dan UI.
- UI web lokal di browser: geser lima isian, lihat tingkat distraksi, keyakinan model, jalur keputusan ("alasan model"), dan saran.
- Evaluasi lengkap: akurasi, baseline, precision/recall/F1, confusion matrix, dan pentingnya fitur.
- Aturan pohon bisa dibaca manusia (`aturan_pohon_distraction_tracker.txt`).

## Struktur folder

```
.
├── distraction_tracker.py                              # program utama
├── distraction_tracker_catatan.py                      # kode yang sama dengan catatan penjelasan per baris
├── ui_distraction_tracker.html                         # tampilan UI web
├── student_productivity_distraction_dataset_20000.csv  # dataset (Kaggle)
├── model_distraction_tracker.json                      # dibuat otomatis saat training
└── aturan_pohon_distraction_tracker.txt                # dibuat otomatis saat training
```

`distraction_tracker_catatan.py` isinya identik dengan `distraction_tracker.py`; bedanya hanya ditambah komentar yang menjelaskan kode, terutama bagian `entropi()` dan `build_tree()`. Cocok untuk belajar atau presentasi.

## Cara menjalankan

Syarat: Python 3.7 atau lebih baru. Tidak perlu `pip install`.

1. Taruh `distraction_tracker.py`, `ui_distraction_tracker.html`, dan file CSV dataset di folder yang sama.
2. Jalankan:

```bash
python distraction_tracker.py
```

Menu yang muncul:

| Menu | Fungsi |
|---|---|
| 1 | Ringkasan dataset |
| 2 | Latih model (jalankan pertama kali) |
| 3 | Demo 7 skenario |
| 4 | Buka UI di browser |
| 0 | Keluar |

Kalau model belum ada, program melatihnya otomatis. Model lama yang dibuat dengan fitur, bobot, atau kriteria yang berbeda juga dilatih ulang otomatis.

### Perintah langsung

```bash
python distraction_tracker.py info                # ringkasan dataset
python distraction_tracker.py train               # latih model
python distraction_tracker.py demo                # demo skenario
python distraction_tracker.py ui                  # buka UI
python distraction_tracker.py train --depth 4     # kedalaman pohon lain (default 5)
python distraction_tracker.py train --batas 6 9   # ambang skor tetap (default persentil 33/67)
python distraction_tracker.py train --csv data.csv
```

### Dataset

Dataset: `student_productivity_distraction_dataset_20000.csv` dari Kaggle (20.000 baris). Kolom yang dipakai:

`social_media_hours`, `youtube_hours`, `gaming_hours`, `study_hours_per_day`, `phone_usage_hours`

## Cara kerja

**1. Label dari rumus.** Dataset tidak punya kolom "tingkat distraksi", jadi label dibuat dari skor berbobot (jam per hari):

```
skor = 1 x media sosial + 0,5 x YouTube + 1 x game + 0,25 x HP - 0,5 x belajar
```

Skor dibagi dengan persentil 33% dan 67%: `rendah <= 5,9`, `sedang <= 8,96`, `tinggi > 8,96`. Bobot dapat diubah di variabel `BOBOT`.

**2. Fitur untuk pohon.** Tiga fitur: `hiburan_efektif` (media sosial + 0,5 x YouTube + game), jam belajar, dan pemakaian HP.

**3. Decision tree (entropy).** Di setiap node, program mencoba semua fitur dan semua titik potong, lalu memilih yang information gain-nya terbesar:

```
Entropy(D) = -jumlah(p_i x log2 p_i)
Gain(D, x) = Entropy(D) - jumlah(|Dv| / |D| x Entropy(Dv))
```

Pembelahan diulang secara rekursif sampai node murni, kedalaman 5, atau datanya terlalu sedikit (minimal 80 data per cabang). Karena fitur berupa angka, pemisahannya memakai ambang (`<=` dan `>`), bukan satu cabang per nilai.

**4. Pelatihan dan evaluasi.** Data diacak (seed 42) lalu dibagi 80% latih (16.000) dan 20% uji (4.000).

**5. Prediksi.** Data baru ditelusuri dari akar sampai daun. Persen di UI adalah **keyakinan model**, yaitu porsi kelas mayoritas di daun tempat data jatuh. Itu bukan "persentase distraksi".

## Hasil

| Ukuran | Nilai |
|---|---|
| Akurasi data uji | 87,60% (3.504 dari 4.000) |
| Akurasi data latih | 87,20% |
| Baseline (tebak kelas terbanyak) | 34,05% |
| Entropy akar | 1,585 bit |
| Split pertama | `hiburan_efektif <= 8,31` |
| Information gain split pertama | 0,476 bit |
| Jumlah daun | 31 |

Pentingnya fitur: hiburan efektif 63,5%, jam belajar 25,8%, pemakaian HP 10,7%.

Confusion matrix (baris = aktual, kolom = prediksi):

| | rendah | sedang | tinggi |
|---|---|---|---|
| rendah | 1.213 | 134 | 0 |
| sedang | 126 | 1.056 | 109 |
| tinggi | 0 | 127 | 1.235 |

Tidak ada kesalahan langsung antara rendah dan tinggi; semua salah tebak melibatkan kelas "sedang". Hasil ini juga sudah dicocokkan dengan scikit-learn (`criterion="entropy"`, data dan split sama) dan angkanya sama, tetapi program ini tidak memakai scikit-learn.

## Keterbatasan

- **Label berasal dari rumus buatan sendiri.** Akurasi menunjukkan seberapa baik pohon mendekati aturan pelabelan itu, bukan bukti bahwa model menebak distraksi yang sebenarnya.
- **Bobot rumus adalah asumsi**, bukan hasil pengukuran. Mengubah bobot akan mengubah labelnya.
- **Dataset kemungkinan sintetis**: korelasi antar kolom hampir nol, dan rata-rata jam hiburan mentah (sekitar 10 jam per hari) tidak realistis.
- Pada percobaan awal, pohon yang memprediksi skor fokus bawaan dataset hanya mencapai sekitar 33% (setara tebakan acak). Ini alasan tingkat distraksi didefinisikan lewat rumus berbobot.
- Kedalaman pohon dibatasi 5 supaya tidak menghafal data latih; sebagian daun masih campur sehingga keyakinannya rendah (misalnya 53%).

## Catatan teknis

- UI berjalan di `127.0.0.1` dengan port acak dan token acak, jadi hanya bisa diakses dari komputer yang sama.
- Untuk berhenti: tekan `Ctrl+C` di terminal atau tombol keluar di UI.
- Model disimpan sebagai JSON, termasuk pohon dan hasil evaluasi, sehingga demo dan UI tidak perlu melatih ulang.
