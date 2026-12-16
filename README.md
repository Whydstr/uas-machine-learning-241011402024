# UAS Machine Learning – K-Means, PCA, & Q-Learning

**Nama:** Wahyu Adi Satrio  
**NIM:** 241011402024  
**Kelas:** Reg B 
**Random State:** 24

## Ringkasan Hasil

### A. K-Means Clustering – Kopi_Data.csv

- Inertia dari 10 nilai `random_state` berada pada rentang **23,69–105,25**. Penggunaan `kmeans_best` dengan `n_init=10` menghasilkan inertia terbaik sebesar **23,69**.
- Jumlah cluster terbaik adalah **K = 4**, berdasarkan metode Elbow dan Silhouette Score.
- Silhouette Score yang diperoleh sebesar **0,6325**.
- Hasil clustering membagi pelanggan menjadi empat kelompok:
  - Harian hemat: 35 pelanggan.
  - Reguler menengah: 31 pelanggan.
  - Jarang berkunjung: 30 pelanggan.
  - Premium: 24 pelanggan.
- Prediksi pelanggan baru:
  - P1: Harian hemat.
  - P2: Jarang berkunjung.
  - P3: Premium.
  - P4: Reguler menengah.
  - P5: Premium, tetapi posisinya cukup dekat dengan cluster Reguler menengah.

### B. PCA + K-Means – Smartphone_Data.csv

- Explained variance PC1 sebesar **44,52%** dan PC2 sebesar **34,43%**, sehingga dua komponen menjelaskan **78,95%** variasi data.
- Tiga komponen utama diperlukan untuk mencapai explained variance sebesar **85,81%**.
- Interpretasi komponen:
  - PC1 menggambarkan kelas spesifikasi smartphone, terutama Harga, RAM, Storage, dan Kamera.
  - PC2 menggambarkan karakteristik fisik, yaitu Berat, Baterai, dan Layar.
- Jumlah cluster terbaik adalah **K = 4**, dengan Silhouette Score sebesar **0,7091** pada data hasil PCA.
- Hasil clustering PCA hanya berbeda pada **3 dari 120 smartphone** dibandingkan K-Means menggunakan tujuh fitur.
- Empat segmen smartphone yang terbentuk:
  - Entry-level: 30 smartphone.
  - Mid-range kamera baik & ringkas: 33 smartphone.
  - Performa & baterai besar: 30 smartphone.
  - Flagship: 27 smartphone.
- Prediksi smartphone baru:
  - H1: Entry-level.
  - H2: Flagship.
  - H3: Performa & baterai besar.
  - H4: Mid-range.

### C. Q-Learning – Maze_Map.csv

- Perbandingan jalur manual:
  - Jalur melalui lumpur: 8 langkah dengan total reward **+4**.
  - Jalur memutar: 10 langkah dengan total reward **+11**.
- Random Agent menghasilkan:
  - 49 kali mencapai goal.
  - 920 kali jatuh ke lubang.
  - 31 kali mengalami timeout.
  - Total pengujian: 1.000 episode.
- Training Q-Learning menggunakan parameter α = 0,1 dan γ = 0,9.
- Rata-rata reward meningkat dari **−48,76** pada 50 episode pertama menjadi **+9,34** pada 50 episode terakhir.
- Agent mulai hampir selalu mencapai goal pada blok episode **151–200**.
- Policy terbaik menghasilkan jalur 10 langkah dengan reward **+11**, tanpa melewati lumpur.
- Eksperimen reward lumpur menunjukkan:
  - Reward −1 dan −2: agent memilih melewati lumpur.
  - Reward −5 dan −10: agent memilih jalur memutar.
  - Titik impas berada pada reward lumpur −3.
- Pengujian hyperparameter menunjukkan bahwa α = 0,01 menyebabkan agent kesulitan menyelesaikan maze, sedangkan `epsilon_decay = 0,999` menghasilkan reward training yang rendah meskipun jalur akhir yang dipelajari sudah benar.

### D. Analisis Konsep dan Bonus

- Pembahasan konsep terkait K-Means, PCA, dan Q-Learning tersedia pada notebook.
- Implementasi manual dibandingkan dengan hasil dari library `scikit-learn`.
- Hasil pengujian menunjukkan kesesuaian antara implementasi sendiri dan `scikit-learn`.
- Perbedaan yang ditemukan hanya berupa urutan label cluster dan tanda loading PCA, tanpa mengubah interpretasi hasil.

## Struktur Repositori
```
uts-machine-learning-241011402024/
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
├── Maze_Map.csv
└── README.md
```


Keterangan:

tugas_UAS.ipynb – Notebook utama yang berisi implementasi, pengujian, visualisasi, dan analisis.

Kopi_Data.csv – Dataset pelanggan kafe untuk penerapan K-Means.

Smartphone_Data.csv – Dataset spesifikasi smartphone untuk penerapan PCA dan K-Means.

Maze_Map.csv – Dataset peta labirin untuk penerapan Q-Learning.

README.md – Dokumentasi proyek dan ringkasan hasil pengerjaan.

