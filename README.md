# Tugas UAS Machine Learning

Repositori ini berisi penyelesaian tugas Ujian Akhir Semester (UAS) mata kuliah Machine Learning pada notebook `tugas_UAS.ipynb` menggunakan **Python**, **NumPy**, **Pandas**, dan **Matplotlib**, dengan `RANDOM_STATE = 53` serta implementasi mandiri untuk algoritma dan metrik inti (kecuali pada bagian Bonus untuk perbandingan dengan `scikit-learn`).

## Identitas Mahasiswa
* **Nama:** Regina Ramadhani
* **NIM:** 241011400353
* **Folder Proyek:** `241011400353_Regina Ramadhani_UAS_MC`
* **Random State:** `53`

## Struktur Folder & File
* `tugas_UAS.ipynb` — Notebook utama berisi kode, visualisasi, dan analisis seluruh bagian tugas (Bagian A–D serta Bonus).
* `Kopi_Data.csv` — Dataset pelanggan kedai kopi untuk analisis klasterisasi (Bagian A).
* `Smartphone_Data.csv` — Dataset spesifikasi smartphone untuk PCA dan klasterisasi (Bagian B).
* `Maze_Map.csv` — Peta labirin `7x9` untuk eksperimen Q-Learning (Bagian C).
* `.gitignore` — Daftar file/folder sementara yang dikecualikan dari Git.
* `README.md` — Dokumentasi proyek.

## Rincian Eksperimen & Pembahasan

### Bagian A (`Kopi_Data.csv`) — K-Means Clustering
* Eksplorasi data pelanggan kedai kopi dan standardisasi fitur sebelum pemodelan jarak.
* Pengujian sensitivitas posisi centroid awal serta pemilihan jumlah cluster optimal ($K = 4$) menggunakan *Elbow Method* dan *Silhouette Score*.
* *Profiling* karakteristik tiap cluster untuk memahami pola perilaku pelanggan serta prediksi data pelanggan baru.

### Bagian B (`Smartphone_Data.csv`) — PCA & K-Means
* Analisis matriks korelasi antar fitur spesifikasi smartphone dan standardisasi data.
* Evaluasi *scree plot* dan *explained variance ratio* untuk reduksi dimensi ke 2 komponen utama (`PC1` dan `PC2`).
* Klasterisasi ($K = 4$) pada ruang PCA dan pembandingannya terhadap klasterisasi pada 7 fitur ter-scaling, dilengkapi *heatmap* z-score, *biplot*, dan prediksi smartphone baru.

### Bagian C (`Maze_Map.csv`) — Q-Learning
* Pemetaan dan analisis grid labirin `7x9` beserta perhitungan jalur manual.
* Simulasi *random agent* sebagai pembanding baseline sebelum pelatihan Q-Learning.
* Visualisasi nilai state $V(s)$, *policy* terbaik, dan lintasan gerak agent, diikuti eksperimen perubahan `mud_reward` (`-10` vs `-2`) serta uji performa dari berbagai titik awal valid.

### Bagian D — Pemahaman Konsep
* Perbedaan paradigma pembelajaran mesin (seperti *supervised*, *unsupervised*, dan *reinforcement learning*).
* Karakteristik dan trade-off antara *inertia* dan *silhouette score* dalam mengevaluasi cluster.
* Informasi yang berpotensi hilang pada PCA serta pentingnya menginterpretasikan hasil kembali ke fitur aslinya.
* Dilema *exploration vs exploitation* dan prinsip perancangan *reward* pada *reinforcement learning*.

### Bonus (+5) — Perbandingan dengan `scikit-learn`
* Perbandingan hasil *scaling*, K-Means, PCA, metrik evaluasi, *loading*, dan tabulasi silang pembagian cluster (`pd.crosstab`) antara implementasi NumPy mandiri dan `scikit-learn`.
* Analisis teknis mengenai sumber perbedaan hasil (seperti inisialisasi, tanda/orientasi komponen, atau detail perhitungan numerik).

## Cara Menjalankan Notebook
1. Unduh atau *clone* repositori ini ke komputer lokal, lalu buka folder `241011400353_Regina Ramadhani_UAS_MC` di **Visual Studio Code**.
2. Pastikan pustaka `numpy`, `pandas`, `matplotlib`, dan `scikit-learn` sudah terpasang di *environment* Python yang digunakan.
3. Buka `tugas_UAS.ipynb`, pilih kernel Python yang sesuai, lalu jalankan **Restart & Run All** agar seluruh output dan grafik tampil berurutan.

## Catatan Pengumpulan
* Seluruh berkas diunggah ke repositori GitHub untuk kebutuhan penilaian UAS sesuai ketentuan mata kuliah.
