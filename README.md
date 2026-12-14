# AI Camp – Dasar Pemrograman Python untuk Data Science

Repositori ini berisi dua notebook pembelajaran dasar Python: pengenalan bahasa, konsep dasar dan struktur data, kemudian control flow, fungsi, dan unit testing. Keduanya dilengkapi latihan opsional menggunakan data transaksi penjualan sintetis untuk menghubungkan materi dengan data science.

## Tujuan pembelajaran

- Menggunakan variabel, operator, tipe data, dan konversi tipe di Python.
- Menyimpan dan mengolah data menggunakan list, dictionary, string, tuple, dan set.
- Menggunakan percabangan, perulangan, `break`, `continue`, dan penanganan exception.
- Membuat fungsi yang dapat digunakan kembali dan mengujinya dengan `unittest`.
- Menghitung pendapatan transaksi, memeriksa nilai yang tidak valid, dan merangkum pendapatan per kategori.
- Menginterpretasikan hasil sesuai keterbatasan data: pendapatan berbeda dari laba, dan sampel kecil tidak mewakili seluruh penjualan.

## Notebook dan urutan belajar

1. **[Introduction, Basic Concept, and Data Structure](./%5BAI_Camp%5D_Introduction%2C_Basic_Concept%2C_and_Data_Structure.ipynb)**: pengenalan Python, variabel, operator, tipe data, list, dictionary, serta materi bonus string, tuple, dan set. Latihan opsional menggunakan list dan dictionary untuk menghitung pendapatan satu transaksi.
2. **[Control Flow, Sub-Programs, dan Unit Testing](./%5BAI_Camp%5D_Control_Flow%2C_Sub_Programs%2C_dan_Unit_Testing.ipynb)**: percabangan, perulangan, exception handling, fungsi, modul pustaka standar, dan unit testing. Latihan opsional melanjutkan kasus transaksi dengan validasi harga/jumlah, ringkasan pendapatan per kategori, dan pengujian fungsi perhitungan.

## Struktur direktori

```text
ilt-datascience/
├── [AI_Camp]_Introduction,_Basic_Concept,_and_Data_Structure.ipynb
├── [AI_Camp]_Control_Flow,_Sub_Programs,_dan_Unit_Testing.ipynb
├── README.md
└── requirements.txt
```

Data transaksi sudah ditulis langsung di dalam notebook. Tidak diperlukan dataset atau file CSV tambahan.

## Menjalankan di Google Colab

1. Buka [Google Colab](https://colab.research.google.com/).
2. Pilih **Open notebook → GitHub**, lalu masukkan `https://github.com/dicodingacademy/ilt-datascience`. Alternatifnya, gunakan **Upload** untuk membuka file notebook lokal.
3. Buka notebook pertama, kemudian lanjutkan ke notebook kedua.
4. Jalankan sel satu per satu sesuai urutan dan baca penjelasan di sekitarnya.

Kode pembelajaran hanya menggunakan fitur Python dan pustaka standar; tidak perlu memasang dependensi tambahan di Colab. Beberapa ilustrasi menggunakan tautan gambar eksternal sehingga memerlukan koneksi internet untuk ditampilkan.

## Menjalankan secara lokal

Siapkan Python 3 dan jalankan perintah berikut dari PowerShell di folder proyek:

```powershell
cd C:\Users\Dicoding\ilt-datascience
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Di JupyterLab, buka notebook dan pilih kernel Python dari lingkungan `.venv`. `requirements.txt` menyediakan JupyterLab dan IPython kernel untuk menjalankan notebook secara lokal. Modul `os`, `datetime`, `re`, dan `unittest` sudah termasuk dalam pustaka standar Python.

## Catatan saat menjalankan sel

- Beberapa sel sengaja memperlihatkan kesalahan, misalnya penggunaan reserved keyword sebagai variabel dan perubahan karakter string yang bersifat immutable. Baca penjelasannya, amati error, lalu lanjutkan ke sel berikutnya. **Run All** dapat berhenti pada contoh tersebut.
- Bagian `while` memuat contoh kondisi yang salah dan dapat menyebabkan infinite loop jika nilai awal `x` positif. Gunakan **Interrupt Kernel** atau tombol stop jika perulangan tidak berhenti.
- Sel `! python3 -V` bergantung pada tersedianya perintah `python3`. Jika tidak tersedia di Windows, gunakan sel `! python --version`.
- Contoh modul `os` membuat lalu menghapus folder `new_directory` di direktori kerja. Pastikan nama tersebut belum digunakan sebelum menjalankan sel itu.
- Sel yang memakai variabel atau fungsi dari sel sebelumnya perlu dijalankan sesuai urutan. Setelah restart kernel, jalankan kembali sel prasyaratnya.
- Bagian opsional menyediakan data transaksinya sendiri pada masing-masing notebook; jalankan sel bagian itu secara berurutan. Data bersifat sintetis, dan perhitungan pendapatan tidak mencakup diskon, pajak, biaya, atau retur.
