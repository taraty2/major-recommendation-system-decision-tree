# Sistem Rekomendasi Jurusan Berdasarkan Minat

## Deskripsi Proyek

Sistem Rekomendasi Jurusan Berdasarkan Minat merupakan aplikasi berbasis Machine Learning yang dirancang untuk membantu pengguna menemukan rekomendasi jurusan pendidikan berdasarkan minat dan minat spesifik yang dimiliki.

Aplikasi menggunakan algoritma **Decision Tree Classifier** untuk memprediksi jurusan yang sesuai berdasarkan data yang tersedia. Hasil rekomendasi dilengkapi dengan informasi deskripsi jurusan, prospek kerja, dan akreditasi untuk membantu pengguna mengenal jurusan yang direkomendasikan.

## Tujuan Proyek

- Membantu pengguna menemukan rekomendasi jurusan berdasarkan minat.
- Menerapkan algoritma Decision Tree untuk klasifikasi dan prediksi jurusan.
- Menyediakan informasi jurusan, prospek kerja, dan akreditasi.
- Mengembangkan aplikasi rekomendasi berbasis antarmuka grafis yang interaktif.

## Fitur Aplikasi

- Pemilihan minat utama pengguna.
- Pemilihan minat spesifik berdasarkan minat utama.
- Prediksi rekomendasi jurusan menggunakan Decision Tree.
- Menampilkan detail jurusan yang direkomendasikan.
- Informasi deskripsi jurusan, prospek kerja, dan akreditasi.
- Antarmuka aplikasi berbasis GUI.

## Teknologi yang Digunakan

- Python
- Pandas
- Scikit-learn
- Label Encoding
- Decision Tree Classifier
- Tkinter
- Pillow (PIL)
- Excel sebagai sumber dataset

## Alur Sistem

1. Membaca dataset jurusan dari file Excel.
2. Melakukan encoding pada data kategori minat, minat spesifik, dan jurusan.
3. Melatih model Decision Tree Classifier menggunakan data yang tersedia.
4. Pengguna memilih minat utama dan minat spesifik melalui aplikasi.
5. Model memprediksi jurusan berdasarkan input pengguna.
6. Aplikasi menampilkan hasil rekomendasi.
7. Pengguna dapat melihat detail jurusan, prospek kerja, dan akreditasi.

## Cara Menjalankan Aplikasi

1. Clone repository ini atau unduh file proyek.
2. Pastikan Python sudah terinstal.
3. Instal library yang dibutuhkan:

   ```bash
   pip install pandas scikit-learn pillow openpyxl
   ```

4. Pastikan file dataset `jurusan.xlsx` dan gambar background tersedia di direktori proyek.
5. Jalankan file Python utama:

   ```bash
   python main.py
   ```

6. Pilih minat dan minat spesifik untuk mendapatkan rekomendasi jurusan.

## Struktur Proyek

```text
sistem-rekomendasi-jurusan/
├── main.py
├── jurusan.xlsx
├── assets/
│   └── background/
├── README.md
└── requirements.txt
```

## Catatan

Hasil rekomendasi bergantung pada data jurusan yang digunakan untuk melatih model. Sistem ini dapat digunakan sebagai alat bantu eksplorasi jurusan dan bukan sebagai satu-satunya dasar dalam menentukan pilihan pendidikan.

## Penulis

Mahasiswa Sains Data | Minat Machine Learning, Artificial Intelligence, dan Data Analytics

