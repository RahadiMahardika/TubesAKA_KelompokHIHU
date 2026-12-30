# Implementasi Binary Search Iteratif dan Rekursif untuk Pencarian Destinasi Wisata Berdasarkan Rating

## 1. Identitas Anggota

| NIM | Nama Lengkap |
|---|---|
| Fadhlan Noor Fawwaz          | 103022500108 |
| Rahardi Mahardika Wiranggana | [Nama Anggota 2] |
| Achmad Fasha Hidayat         | [Nama Anggota 3] |

## 2. Deskripsi Studi Kasus

Studi kasus yang digunakan dalam proyek ini adalah pencarian data destinasi wisata berdasarkan rating. Sistem ini dibuat untuk membantu pengguna menemukan destinasi wisata berdasarkan nilai rating tertentu dari kumpulan data destinasi wisata yang tersedia. Setiap destinasi wisata memiliki informasi berupa nama tempat wisata, kota, dan rating yang digunakan sebagai dasar pencarian.

Permasalahan yang dihadapi adalah bagaimana melakukan pencarian data destinasi wisata secara efisien ketika jumlah data semakin banyak. Untuk mengatasi permasalahan tersebut, digunakan algoritma Binary Search dengan dua pendekatan, yaitu iteratif dan rekursif. Sebelum proses pencarian dilakukan, seluruh data destinasi wisata diurutkan berdasarkan rating menggunakan algoritma Merge Sort. Dengan demikian, proses pencarian dapat dilakukan secara lebih efisien dibandingkan pencarian secara berurutan.

## 3. Deskripsi Algoritma

### 3.1 Merge Sort

Merge Sort merupakan algoritma pengurutan yang menggunakan konsep Divide and Conquer, yaitu membagi data menjadi beberapa bagian kecil, mengurutkannya, kemudian menggabungkan kembali bagian tersebut hingga menghasilkan data yang terurut.

Pada proyek ini, Merge Sort digunakan untuk mengurutkan seluruh data destinasi wisata berdasarkan rating secara ascending (terkecil ke terbesar). Pengurutan ini diperlukan karena Binary Search hanya dapat bekerja dengan benar pada data yang sudah terurut.

**Kompleksitas waktu:** O(n log n)

### 3.2 Binary Search Iteratif

Binary Search Iteratif merupakan algoritma pencarian yang bekerja dengan membagi ruang pencarian menjadi dua bagian secara berulang menggunakan perulangan (loop). Pada setiap proses, algoritma membandingkan nilai tengah data dengan nilai target yang dicari.

Jika nilai tengah lebih kecil dari target, pencarian dilanjutkan ke bagian kanan. Sebaliknya, jika nilai tengah lebih besar dari target, pencarian dilanjutkan ke bagian kiri. Proses tersebut dilakukan hingga data ditemukan atau ruang pencarian habis.

Pada proyek ini, Binary Search Iteratif digunakan untuk mencari destinasi wisata berdasarkan rating tertentu. Algoritma juga mencari posisi pertama dari rating yang sesuai, kemudian mengambil seluruh destinasi yang memiliki rating sama.

**Kompleksitas waktu:** O(log n) untuk pencarian posisi pertama.

### 3.3 Binary Search Rekursif

Binary Search Rekursif merupakan algoritma pencarian yang menggunakan konsep pemanggilan fungsi secara berulang (rekursi). Algoritma ini memiliki prinsip kerja yang sama dengan Binary Search Iteratif, yaitu membagi ruang pencarian menjadi dua bagian berdasarkan perbandingan nilai tengah dengan target.

Perbedaannya terletak pada mekanisme pengulangan. Binary Search Rekursif menggunakan pemanggilan fungsi terhadap bagian data yang lebih kecil hingga data ditemukan atau kondisi penghentian terpenuhi.

Pada proyek ini, Binary Search Rekursif digunakan untuk mencari posisi pertama dari rating yang sesuai. Setelah posisi ditemukan, sistem mengambil seluruh destinasi wisata yang memiliki rating tersebut.

**Kompleksitas waktu:** O(log n) untuk pencarian posisi pertama.

### 3.4 Alasan Pemilihan Algoritma

Merge Sort dipilih karena mampu mengurutkan data dengan kompleksitas waktu O(n log n), sehingga cocok digunakan untuk mempersiapkan data sebelum proses pencarian.

Binary Search Iteratif dan Rekursif dipilih karena keduanya memiliki prinsip pencarian yang sama tetapi menggunakan mekanisme pengulangan yang berbeda. Dengan membandingkan kedua pendekatan tersebut, dapat diketahui perbedaan waktu eksekusi dan penggunaan memori dalam menyelesaikan permasalahan pencarian data destinasi wisata.

## 4. Cara Menjalankan Aplikasi

Aplikasi ini dikembangkan menggunakan Python dengan framework Flask dan library Pandas. Berikut langkah-langkah untuk menjalankan aplikasi secara lokal.

### 4.1 Persyaratan Sistem

- Python 3.x
- Flask
- Pandas
- Web browser

### 4.2 Instalasi

**1. Clone atau download repository project.**

**2. Buka terminal atau CMD dan masuk ke direktori project.**

```bash
cd tubes_aka
```

**3. Install library yang dibutuhkan.**

```bash
python -m pip install flask pandas
```

**4. Pastikan dataset tersedia pada direktori `data` dengan nama `tourism.csv`.**

**5. Jalankan aplikasi.**

```bash
python src/script.py
```

**6. Buka aplikasi melalui browser.**

```text
http://127.0.0.1:5000
```

### 4.3 Struktur Direktori Project

```text
tubes_aka/
│
├── data/
│   └── tourism.csv
│
├── src/
│   ├── script.py
│   ├── Style.css
│   └── templates/
│       ├── index.html
│       └── benchmark.html
│
└── README.md
```

## 5. Screenshot Aplikasi dan Penjelasan

### 5.1 Tampilan Halaman Utama

[Masukkan screenshot halaman utama aplikasi di sini]

**Penjelasan:**

Halaman utama merupakan tampilan awal aplikasi yang digunakan untuk melakukan pencarian destinasi wisata berdasarkan rating. Pengguna dapat memasukkan nilai rating yang ingin dicari dan memilih metode pencarian, yaitu Binary Search Iteratif atau Binary Search Rekursif.

### 5.2 Tampilan Hasil Pencarian

[Masukkan screenshot hasil pencarian di sini]

**Penjelasan:**

Halaman hasil pencarian menampilkan daftar destinasi wisata yang memiliki rating sesuai dengan nilai yang dimasukkan pengguna. Informasi yang ditampilkan meliputi nama destinasi, kota, dan rating. Aplikasi juga menampilkan waktu eksekusi proses pencarian.

### 5.3 Tampilan Benchmark

[Masukkan screenshot halaman benchmark di sini]

**Penjelasan:**

Halaman benchmark digunakan untuk membandingkan performa Binary Search Iteratif dan Rekursif berdasarkan ukuran data yang berbeda. Pengujian dilakukan pada beberapa ukuran input untuk mengetahui perubahan waktu eksekusi kedua algoritma.

## 6. Grafik Perbandingan Running Time

[Masukkan gambar grafik perbandingan running time Binary Search Iteratif dan Rekursif di sini]

**Penjelasan:**

Grafik digunakan untuk memperlihatkan perbandingan waktu eksekusi antara algoritma Binary Search Iteratif dan Binary Search Rekursif pada berbagai ukuran data. Pengujian dilakukan terhadap pencarian yang berhasil maupun pencarian yang tidak berhasil.

Waktu eksekusi diukur menggunakan fungsi `time.perf_counter_ns()` dengan beberapa kali pengulangan untuk memperoleh rata-rata waktu pencarian.

Berdasarkan grafik tersebut, dapat diamati perbedaan performa kedua algoritma ketika ukuran data bertambah.

## 7. Analisis Kompleksitas Algoritma

Kompleksitas algoritma dianalisis berdasarkan jumlah operasi yang dilakukan terhadap ukuran data (n).

| Algoritma | Best Case | Average Case | Worst Case | Kompleksitas Ruang |
|---|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Binary Search Iteratif | O(1) | O(log n) | O(log n) | O(1) |
| Binary Search Rekursif | O(1) | O(log n) | O(log n) | O(log n) |

**Keterangan:**

- O(1): Waktu eksekusi relatif konstan.
- O(log n): Waktu eksekusi bertambah secara logaritmik terhadap ukuran data.
- O(n log n): Waktu eksekusi bertambah berdasarkan proses pembagian dan penggabungan data.
- O(n): Penggunaan ruang tambahan sebanding dengan jumlah data.
- O(log n): Penggunaan ruang tambahan berdasarkan kedalaman pemanggilan rekursif.

Catatan: Kompleksitas Binary Search di atas mengacu pada pencarian posisi pertama. Proses mengambil seluruh destinasi dengan rating yang sama membutuhkan tambahan O(k), dengan k merupakan jumlah hasil yang ditemukan.

## 8. Analisis Perbandingan Kedua Algoritma

Berdasarkan implementasi dan pengujian yang dilakukan, Binary Search Iteratif dan Binary Search Rekursif memiliki prinsip kerja serta kompleksitas waktu yang sama, yaitu O(log n). Kedua algoritma mampu mempersempit ruang pencarian menjadi setengah pada setiap langkah sehingga pencarian dapat dilakukan secara efisien pada data yang telah diurutkan.

Perbedaan kedua algoritma terletak pada mekanisme pengulangannya. Binary Search Iteratif menggunakan perulangan sehingga tidak membutuhkan pemanggilan fungsi secara berulang dan memiliki kompleksitas ruang O(1). Sementara itu, Binary Search Rekursif menggunakan pemanggilan fungsi terhadap bagian data yang lebih kecil sehingga membutuhkan ruang tambahan untuk menyimpan informasi pemanggilan fungsi dengan kompleksitas ruang O(log n).

Hasil pengujian running time dapat menunjukkan perbedaan performa kedua algoritma meskipun secara teori keduanya memiliki kompleksitas waktu yang sama. Perbedaan tersebut dapat dipengaruhi oleh overhead pemanggilan fungsi rekursif, kondisi perangkat, ukuran data, dan proses pengukuran waktu. Oleh karena itu, hasil empiris tidak harus menunjukkan waktu eksekusi yang identik.

Secara keseluruhan, Binary Search Iteratif dan Rekursif sama-sama sesuai digunakan untuk pencarian destinasi wisata berdasarkan rating. Namun, pendekatan iteratif memiliki keunggulan dalam penggunaan memori, sedangkan pendekatan rekursif memberikan implementasi yang lebih sederhana dalam menggambarkan konsep Divide and Conquer.

## 9. Referensi

[Isi referensi jurnal, buku, dokumentasi, dan sumber dataset yang digunakan di sini.]
