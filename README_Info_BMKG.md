# Analisis Sentimen Ulasan Aplikasi Info BMKG

## Identitas Mahasiswa

| Keterangan | Data |
|---|---|
| Nama | Muhammad Ilham Riyadi |
| NIM | 14022300009 |
| Kelas | 6B |
| Program Studi | Bisnis Digital |
| Fakultas | Fakultas Ilmu Komputer |

---

## Deskripsi Tugas

Tugas ini membahas analisis sentimen terhadap ulasan pengguna aplikasi **Info BMKG** yang tersedia di Google Play Store. Analisis dilakukan untuk mengetahui kecenderungan opini pengguna berdasarkan komentar atau ulasan yang diberikan pada aplikasi tersebut.

Data ulasan diambil menggunakan library `google-play-scraper`, kemudian dianalisis menggunakan model **Indonesian RoBERTa dari Wilson Wongso**. Hasil analisis dikelompokkan ke dalam kategori sentimen **positif**, **negatif**, dan **netral**.

---

## Aplikasi yang Dianalisis

| Keterangan | Data |
|---|---|
| Nama Aplikasi | Info BMKG |
| Developer | Badan Meteorologi Klimatologi dan Geofisika |
| Platform | Google Play Store |
| ID Aplikasi | `com.Info_BMKG` |
| Jumlah Data Ulasan | 100 ulasan terbaru |
| Bahasa Ulasan | Bahasa Indonesia |
| Negara | Indonesia |

---

## Tujuan Analisis

Tujuan dari tugas analisis sentimen ini adalah:

1. Mengambil data ulasan pengguna aplikasi Info BMKG dari Google Play Store.
2. Menyimpan data ulasan ke dalam file CSV.
3. Melakukan analisis sentimen terhadap isi komentar pengguna.
4. Mengelompokkan hasil sentimen menjadi kategori positif, negatif, dan netral.
5. Menampilkan hasil analisis dalam bentuk tabel, persentase, dan grafik.
6. Menarik kesimpulan berdasarkan hasil analisis sentimen.

---

## Tools dan Library yang Digunakan

| Tools / Library | Fungsi |
|---|---|
| Google Colab | Menjalankan kode Python secara online |
| Python | Bahasa pemrograman utama |
| google-play-scraper | Mengambil ulasan aplikasi dari Google Play Store |
| pandas | Membaca dan mengolah data CSV |
| transformers | Menjalankan model analisis sentimen |
| torch | Mendukung proses machine learning |
| matplotlib | Membuat grafik hasil analisis |
| GitHub | Menyimpan dan mengumpulkan hasil tugas |

---

## Dataset Ulasan

Dataset yang digunakan berasal dari 100 ulasan terbaru aplikasi **Info BMKG** di Google Play Store. Data ulasan disimpan ke dalam file:

```text
ulasan_info_bmkg.csv
```

Kolom data yang digunakan antara lain:

| Kolom | Keterangan |
|---|---|
| userName | Nama pengguna yang memberikan ulasan |
| score | Rating atau nilai bintang dari pengguna |
| at | Waktu ulasan diberikan |
| content | Isi komentar atau ulasan pengguna |

---

## Model Analisis Sentimen

Model yang digunakan dalam analisis ini adalah:

```text
w11wo/indonesian-roberta-base-prdect-id
```

Model tersebut digunakan untuk menganalisis teks ulasan berbahasa Indonesia. Hasil dari model berupa label emosi atau sentimen seperti `Happy`, `Anger`, `Fear`, dan label lainnya. Setelah itu, label tersebut dikelompokkan menjadi kategori sentimen umum.

Pengelompokan kategori sentimen yang digunakan adalah:

| Label Model | Kategori Sentimen |
|---|---|
| Happy, Love | Positif |
| Anger, Fear, Sadness, Disgust | Negatif |
| Label lainnya | Netral |

---

## Alur Pengerjaan

Tahapan pengerjaan tugas ini adalah sebagai berikut:

1. Membuka Google Colab.
2. Menginstall library `google-play-scraper`.
3. Mengambil 100 ulasan terbaru dari aplikasi **Info BMKG**.
4. Menyimpan data ulasan ke file `ulasan_info_bmkg.csv`.
5. Membaca file CSV menggunakan library `pandas`.
6. Menginstall library `transformers`, `pandas`, dan `torch`.
7. Melakukan analisis sentimen menggunakan model Indonesian RoBERTa dari Wilson Wongso.
8. Mengubah label emosi menjadi kategori sentimen umum.
9. Menampilkan grafik distribusi sentimen.
10. Menghitung persentase hasil sentimen.
11. Menyimpan hasil analisis ke file `hasil_analisis_sentimen_info_bmkg.csv`.
12. Membuat kesimpulan berdasarkan hasil analisis.
13. Mengupload file notebook dan dataset ke GitHub.

---

## Hasil Analisis Sentimen

Berdasarkan hasil analisis terhadap 100 ulasan terbaru aplikasi **Info BMKG**, diperoleh hasil sebagai berikut:

| Kategori Sentimen | Jumlah Ulasan | Persentase |
|---|---:|---:|
| Negatif | 62 | 62% |
| Positif | 38 | 38% |
| Netral | 0 | 0% |
| **Total** | **100** | **100%** |

Hasil tersebut menunjukkan bahwa ulasan pengguna terhadap aplikasi **Info BMKG** cenderung lebih banyak bersentimen negatif dibandingkan positif.

---

## Interpretasi Hasil

Berdasarkan hasil analisis, sebanyak **62% ulasan termasuk kategori negatif**. Hal ini menunjukkan bahwa sebagian besar pengguna memberikan tanggapan yang kurang puas terhadap aplikasi **Info BMKG**. Ulasan negatif dapat berkaitan dengan keluhan pengguna terhadap performa aplikasi, kendala akses, bug, notifikasi, tampilan, atau fitur yang belum berjalan sesuai harapan.

Sementara itu, sebanyak **38% ulasan termasuk kategori positif**. Ulasan positif menunjukkan bahwa sebagian pengguna masih merasa aplikasi ini bermanfaat, terutama karena aplikasi Info BMKG menyediakan informasi cuaca, peringatan dini, gempa bumi, dan informasi kebencanaan yang penting bagi masyarakat.

Dengan demikian, hasil analisis ini dapat menjadi gambaran umum mengenai respon pengguna terhadap aplikasi dan dapat digunakan sebagai bahan evaluasi bagi pengembang untuk meningkatkan kualitas aplikasi.

---

## Kesimpulan

Berdasarkan hasil analisis sentimen terhadap 100 ulasan terbaru aplikasi **Info BMKG** di Google Play Store, diperoleh hasil bahwa sebanyak **62% ulasan termasuk ke dalam kategori sentimen negatif** dan **38% ulasan termasuk ke dalam kategori sentimen positif**.

Hasil tersebut menunjukkan bahwa mayoritas pengguna memberikan tanggapan negatif terhadap aplikasi **Info BMKG**. Hal ini menandakan bahwa masih terdapat beberapa kendala atau kekurangan yang dirasakan oleh pengguna dalam penggunaan aplikasi.

Meskipun demikian, masih terdapat 38% ulasan positif yang menunjukkan bahwa aplikasi Info BMKG tetap dinilai bermanfaat oleh sebagian pengguna, terutama dalam memberikan informasi cuaca, gempa bumi, dan peringatan dini. Oleh karena itu, pengembang perlu memperhatikan masukan dari pengguna, seperti memperbaiki bug, meningkatkan kestabilan aplikasi, mempercepat akses informasi, dan meningkatkan kenyamanan penggunaan aplikasi.

Analisis sentimen ini dilakukan menggunakan model Indonesian RoBERTa dari Wilson Wongso. Dengan adanya analisis ini, komentar pengguna yang awalnya berbentuk teks dapat diolah menjadi informasi yang lebih mudah dipahami, sehingga dapat membantu mengetahui tingkat kepuasan pengguna terhadap aplikasi.

---

## Struktur File Repository

Repository ini berisi file-file berikut:

```text
UTS_ANALISIS_SENTIMEN_INFO_BMKG/
│
├── README.md
├── uts_MuhammadIlhamRiyadi_14022300009_analisis_sentimen_info_bmkg.ipynb
├── ulasan_info_bmkg.csv
└── hasil_analisis_sentimen_info_bmkg.csv
```

Keterangan file:

| Nama File | Keterangan |
|---|---|
| `README.md` | Penjelasan lengkap mengenai tugas dan hasil analisis |
| `.ipynb` | File notebook Google Colab yang berisi kode analisis |
| `ulasan_info_bmkg.csv` | Data mentah ulasan dari Google Play Store |
| `hasil_analisis_sentimen_info_bmkg.csv` | Data ulasan yang sudah ditambahkan hasil sentimen |

---

## Cara Menjalankan Notebook

Untuk menjalankan notebook ini:

1. Buka file `.ipynb` menggunakan Google Colab.
2. Jalankan cell kode dari atas ke bawah.
3. Pastikan library yang dibutuhkan sudah terinstall.
4. Jalankan proses pengambilan ulasan dari Google Play Store.
5. Jalankan proses analisis sentimen menggunakan model Wilson Wongso.
6. Lihat hasil tabel, grafik, persentase, dan kesimpulan.

---

## Penutup

Tugas ini menunjukkan bahwa ulasan pengguna dari Google Play Store dapat dianalisis menggunakan metode analisis sentimen. Dengan bantuan model machine learning, komentar pengguna dapat dikelompokkan menjadi sentimen positif dan negatif. Hasil analisis ini dapat membantu mengetahui gambaran umum kepuasan pengguna terhadap aplikasi **Info BMKG**.

---

**Dibuat oleh:**  
**Muhammad Ilham Riyadi**  
**NIM: 14022300009**
