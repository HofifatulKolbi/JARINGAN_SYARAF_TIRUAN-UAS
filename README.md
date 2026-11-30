# Jaringan Syaraf Tiruan - UAS

Implementasi **Single-Layer Perceptron** dari nol (tanpa pustaka machine learning) untuk memutuskan **pompa penyiraman tanaman otomatis menyala atau mati** berdasarkan data dua sensor: kelembapan tanah dan suhu udara.

Proyek ini merupakan tugas Ujian Akhir Semester (UAS) mata kuliah Jaringan Syaraf Tiruan.

## Deskripsi

Model menerima dua masukan dan menghasilkan satu keluaran biner:

| Variabel | Kolom pada dataset | Keterangan |
|---|---|---|
| x1 | `ADC_Tanah_A1` | Nilai ADC sensor kelembapan tanah (0 - 1023, Arduino Uno) |
| x2 | `Suhu_Udara_C` | Suhu udara dalam derajat Celsius |
| y | `Keputusan_Pompa_Y` | 0 = Pompa OFF, 1 = Pompa ON |

Dataset berisi 1.200 sampel yang berasal dari simulasi sensor (Tinkercad).

## Struktur Repositori

```
JARINGAN_SYARAF_TIRUAN-UAS/
├── README.md
└── PROJECT AKHIR/
    ├── dataset.csv        # Dataset 2 sensor (1.200 sampel)
    └── Eksperimen.ipynb   # Notebook prapemrosesan, pelatihan, dan evaluasi
```

## Metode

1. **Prapemrosesan**
   - Normalisasi Min-Max ke rentang [0, 1]: tanah dibagi 1023, suhu dengan rentang 20 - 38 °C.
   - Pembagian data acak 80% data latih dan 20% data uji (`seed = 42`).
2. **Model Single-Layer Perceptron**
   - Kombinasi linier: `y_in = x1·w1 + x2·w2 + b`
   - Aktivasi batas tegas: `y = 1` jika `y_in >= 0`, selain itu `y = 0`
   - Aturan pembelajaran: `w ← w + α·(target − prediksi)·x` dan `b ← b + α·(target − prediksi)`
3. **Eksperimen 4 konfigurasi**

   | Model | Learning rate (α) | Epoch maks |
   |---|---|---|
   | A | 0,05 | 100 |
   | B | 0,01 | 100 |
   | C | 0,05 | 50 |
   | D | 0,01 | 50 |

4. **Evaluasi** pada data uji: confusion matrix, akurasi, presisi, recall, F1-score, dan FP Rate.

## Target Kinerja

Sebuah model dinyatakan memenuhi target jika:

- Akurasi uji >= 92%
- Presisi >= 90%
- False Positive Rate < 5%

## Visualisasi

Notebook menghasilkan:

- Grafik konvergensi galat per epoch untuk setiap konfigurasi
- Confusion matrix (heatmap) data uji
- Decision boundary 2D (garis pemisah linier) pada data uji

## Cara Menjalankan

1. Pastikan Python 3 terpasang, lalu pasang pustaka yang dibutuhkan:

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

2. Clone repositori ini:

   ```bash
   git clone https://github.com/USERNAME/JARINGAN_SYARAF_TIRUAN-UAS.git
   cd "JARINGAN_SYARAF_TIRUAN-UAS/PROJECT AKHIR"
   ```

3. Buka dan jalankan notebook:

   ```bash
   jupyter notebook Eksperimen.ipynb
   ```

   Pastikan `dataset.csv` berada di folder yang sama dengan notebook. Jalankan semua sel secara berurutan.