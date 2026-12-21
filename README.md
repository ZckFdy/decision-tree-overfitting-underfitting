# Underfitting dan overfitting pada pohon keputusan

Dua eksperimen ini memperlihatkan bagaimana kedalaman pohon memengaruhi hasil pada data latih dan data uji. Angka berikut berasal dari keluaran masing-masing notebook.

## 1. Ketika pohon terlalu sederhana

[Notebook klasifikasi](Underfitting.ipynb) menggunakan dataset bawaan `load_breast_cancer` dari scikit-learn.

| Kedalaman maksimum | Akurasi latih | Akurasi uji |
| ---: | ---: | ---: |
| 1 | 92,46% | 89,47% |
| 5 | 99,50% | 95,32% |
| 10 | 100% | 94,15% |

Menambah kedalaman dari 1 ke 5 meningkatkan akurasi uji. Pada kedalaman 10, model mengklasifikasikan semua contoh latih dengan benar, tetapi akurasi ujinya turun.

## 2. Ketika galat latih hampir nol

[Notebook regresi](overfitting.ipynb) menggunakan California Housing. Metrik yang dipakai adalah mean squared error (MSE). Nilai yang lebih kecil menunjukkan galat yang lebih rendah.

| Model | MSE latih | MSE uji |
| --- | ---: | ---: |
| Pohon dengan kedalaman maksimum 50 | ≈ 0 | 0,527 |
| Pohon dengan kedalaman maksimum 5 | 0,493 | 0,521 |
| Random Forest | 0,169 | 0,294 |

Galat latih yang hampir nol masih disertai galat uji yang tinggi. Pada percobaan ini, Random Forest menghasilkan MSE uji terendah di antara ketiga konfigurasi tersebut.

## Cara mencoba

Jalankan kedua notebook secara terpisah di Jupyter atau Colab. Data perumahan memerlukan koneksi internet saat pertama kali diunduh. Untuk menguji pengaruh kedalaman, ubah `max_depth` dan pertahankan pembagian data yang sama.
