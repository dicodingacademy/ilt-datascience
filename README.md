# AI Camp – ILT 1: Eksplorasi Daily Task Data Scientist

Hands-on pengenalan alur kerja data scientist melalui kasus **pola keselamatan penumpang Titanic**. Materi mencakup konteks masalah, eksplorasi data, persiapan fitur, pemodelan Random Forest, evaluasi, inference, dan kesimpulan.

> Karakteristik apa yang berkaitan dengan keselamatan penumpang, dan seberapa baik informasi tersebut dapat digunakan untuk memprediksi status keselamatan?

## Tujuan pembelajaran

- Memahami pertanyaan analisis, stakeholder, dan output proyek.
- Memeriksa struktur, kelengkapan, distribusi, serta hubungan dalam data.
- Menyiapkan fitur dan melatih model klasifikasi Random Forest.
- Membaca accuracy, precision, recall, F1-score, dan confusion matrix.
- Mencoba prediksi profil penumpang dan menjelaskan hasil beserta keterbatasannya.

## Struktur direktori

```text
ilt-datascience/
├── [AI Camp - ILT 1] Eksplorasi Daily Task Data Scientist.ipynb
├── Titanic-Dataset.csv
├── README.md
└── requirements.txt
```

## Menjalankan di Google Colab

1. Buka [Google Colab](https://colab.research.google.com/).
2. Pilih **Open notebook → GitHub**, lalu masukkan alamat repositori `https://github.com/dicodingacademy/ilt-datascience`. Alternatifnya, unduh notebook dari repositori dan pilih **Upload**.
3. Buka `[AI Camp - ILT 1] Eksplorasi Daily Task Data Scientist.ipynb`.
4. Unggah `Titanic-Dataset.csv` dari repositori ke penyimpanan sesi melalui panel **Files** di Colab.
5. Jalankan sel berurutan dari atas ke bawah. Notebook membaca CSV dengan `pd.read_csv('Titanic-Dataset.csv')`, sehingga nama file dan lokasinya perlu sesuai.

Library utama notebook tersedia pada runtime standar Colab. `requirements.txt` disediakan untuk menyiapkan lingkungan lokal. Jika sesi Colab dimulai ulang, unggah kembali CSV bila file tersebut sudah tidak tersedia.

## Menjalankan secara lokal

Contoh berikut menggunakan Python 3.12 pada Windows.

```powershell
git clone https://github.com/dicodingacademy/ilt-datascience.git
cd ilt-datascience
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Jika repositori sudah tersedia, mulai dari folder proyek tanpa melakukan clone ulang. Di JupyterLab, buka notebook dan gunakan kernel dari lingkungan `.venv`. Pertahankan CSV di folder yang sama dengan notebook. Jalankan sel secara berurutan karena sel berikutnya menggunakan variabel dan hasil pengolahan dari sel sebelumnya.

## Alur notebook

1. **Business Understanding**: mengingat tujuan dan rencana proyek dari mini hands-on.
2. **Import Library dan Muat Data**: membaca dataset Titanic.
3. **Data Understanding**: memeriksa kualitas data dan mengeksplorasi pola keselamatan.
4. **Data Preparation**: memilih fitur, memeriksa duplikasi, menangani nilai kosong, melakukan encoding dan scaling, serta menyiapkan data latih/uji.
5. **Modeling dan Evaluating**: melatih Random Forest, membaca learning curve, dan mengevaluasi prediksi.
6. **Inference**: memprediksi status keselamatan untuk profil contoh.
7. **Kesimpulan**: merangkum temuan, hasil model, dan keterbatasan analisis.

## Dataset dan keterbatasan

`Titanic-Dataset.csv` berisi 891 baris dan 12 kolom. Target `Survived` bernilai `0` untuk tidak selamat dan `1` untuk selamat. Kolom lainnya mencakup identitas, kelas tiket, jenis kelamin, usia, keluarga yang ikut bepergian, harga tiket, kabin, dan pelabuhan keberangkatan.

Dataset ini mewakili sebagian penumpang Titanic. Hubungan yang terlihat pada grafik belum membuktikan sebab-akibat. Prediksi profil contoh merupakan simulasi pembelajaran dan bukan kepastian nasib seseorang.