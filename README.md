# Pengayaan Mandiri KKA — Audit Data, EDA, & Eksplorasi Modeling AI

Repositori ini berisi pengerjaan **Lembar Kerja Pengayaan Mandiri (Job Sheet)** mata pelajaran **Koding dan Kecerdasan Artifisial (KKA) — Fase F (Kelas XI RPL, SMK Telkom Malang)** menggunakan studi kasus resmi **LKS AI Jatim 2026 (`data_set.csv` — Klasifikasi Rentang Harga Ponsel)**.

## Daftar File
- `Pengayaan_KKA_XI_RPL_NamaLengkap.ipynb` — Notebook utama (sudah dieksekusi lengkap beserta tabel output, 9 visualisasi grafik, analisis Data Storytelling, dan pemodelan Machine Learning).
- `data_set.csv` — Dataset resmi LKS AI Jatim 2026 (`2.000` baris, `21` kolom).

## Ringkasan Tahapan Pengerjaan (Level Eksplorasi Lanjutan: Tahap 1–5)
1. **Tahap 1 — Data Loading & Inspection:** Memuat `data_set.csv`, inspeksi `shape`, `head()`, `info()`, `describe()`, serta identifikasi 20 fitur hardware (`X`) dan target `price_range` (`y`).
2. **Tahap 2 — Audit Kualitas Data & Deteksi Outlier:** Audit missing value (`820` sel kosong pada `686` baris), duplikat (`0` baris), anomali nilai nol tidak logis (`sc_w == 0` sebanyak `178` baris, `px_height == 0` sebanyak `2` baris), serta deteksi outlier menggunakan rumus IQR dan Boxplot.
3. **Tahap 3 — Analisis Distribusi & Perbandingan Fitur:** Pengecekan keseimbangan kelas (`value_counts()`) dan perbandingan `mean` serta `median` antar-kelas menggunakan `groupby('price_range')`.
4. **Tahap 4 — Visualisasi Data & Data Storytelling:** Menyajikan 6 grafik utama (Bar Chart distribusi kelas, Histogram + KDE, Boxplot antar-kelas, Scatter Plot `ram` vs `battery_power`, Heatmap matriks korelasi, dan Multi-panel Bar Chart rata-rata fitur) beserta kesimpulan utama.
5. **Tahap 5 — Eksplorasi Mandiri Machine Learning (`Scikit-Learn`):** Pembagian data `train_test_split` 80:20 (`stratify=y`), pelatihan dan perbandingan 4 model klasifikasi (`SVC Linear`, `RandomForestClassifier`, `DecisionTreeClassifier`, `KNeighborsClassifier`) dalam `Pipeline`, evaluasi `Classification Report`, `Confusion Matrix`, dan `Feature Importance`.

## Catatan Sebelum Pengumpulan
- Lengkapi **Nama Lengkap**, **No. Absen**, dan **Kelas** pada sel Markdown pertama di notebook, serta sesuaikan nama file menjadi `Pengayaan_KKA_[Kelas]_[NamaLengkap].ipynb`.
- Untuk mencetak (Print) dari Google Colab, buka notebook di Google Colab lalu pilih **File -> Print** (atau **Ctrl+P -> Save as PDF**) dan pastikan seluruh kode, output tabel, serta grafik tampil jelas.
