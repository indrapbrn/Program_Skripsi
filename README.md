# Peramalan Multivariat Harga Saham BBRI Menggunakan LSTM dengan Fitur Eksternal Inflasi dan BI Rate

Repositori ini berisi source code skripsi dengan judul **"Peramalan Multivariat Harga Saham BBRI Menggunakan LSTM dengan Fitur Eksternal Inflasi dan BI Rate"**.

| | |
|---|---|
| **Nama** | Kadek Indra Pebriana |
| **Program Studi** | Informatika |
| **Institusi** | Institut Bisnis dan Teknologi Indonesia, Bali |
| **Repositori GitHub** | [github.com/indrapbrn/Program_Skripsi](https://github.com/indrapbrn/Program_Skripsi) |

> **Menerima file dalam format ZIP?** README ini disertakan di dalam ZIP sebagai panduan. Jika ada yang kurang jelas atau file tidak lengkap, buka repositori GitHub di atas: https://github.com/indrapbrn/Program_Skripsi

---

## Persiapan Data

Program dijalankan di **Google Colab** dan membaca data dari **Google Drive**. Sebelum menjalankan kode, unggah data berikut ke Google Drive dengan path persis seperti di bawah ini.

### 1. Data Inflasi

| Keterangan | Nilai |
|---|---|
| Nama file | `data_inflasi.xlsx` |
| Path di Google Drive | `MyDrive/data_inflasi.xlsx` |

### 2. Data BI Rate

| Keterangan | Nilai |
|---|---|
| Nama file | `bi_rate_2016.csv` sampai dengan `bi_rate_2026.csv` |
| Path di Google Drive | `MyDrive/bi-rate/` |

Contoh: `MyDrive/bi-rate/bi_rate_2016.csv`, `MyDrive/bi-rate/bi_rate_2017.csv`, dan seterusnya sampai `MyDrive/bi-rate/bi_rate_2026.csv`.

### 3. Model Hasil Tuning (opsional, agar tidak perlu training ulang)

Unduh **seluruh isi folder `tuning_final`**, lalu unggah ke Google Drive pada path:

```
MyDrive/tuning_final/
```

### Struktur Folder di Google Drive

```
MyDrive/
├── data_inflasi.xlsx
├── bi-rate/
│   ├── bi_rate_2016.csv
│   ├── bi_rate_2017.csv
│   ├── ...
│   └── bi_rate_2026.csv
└── tuning_final/
    └── (seluruh isi folder tuning_final)
```

---

## Cara Menjalankan

1. Unggah semua data ke Google Drive sesuai struktur di atas.
2. Buka notebook pada Google Colab.
3. Hubungkan Google Drive (mount drive) saat diminta.
4. Jalankan seluruh sel secara berurutan (`Runtime` > `Run all`).

Secara bawaan, program memakai sel **Data Backup Training** yang memuat model hasil tuning dari folder `tuning_final`, sehingga **tidak perlu melakukan training ulang**.

---

## Training Ulang Model (opsional)

Jika ingin melatih ulang model dari awal:

1. **Matikan atau hapus** sel berjudul **Data Backup Training**.
2. Buka sel **Training** yang kodenya masih dalam bentuk komentar.
3. Blok seluruh kode pada sel tersebut dengan `Ctrl + A`.
4. Tekan `Ctrl + /` untuk menghilangkan seluruh tanda komentar (`#`).
5. Jalankan sel Training, lalu lanjutkan ke sel-sel berikutnya.

> **Catatan:** Proses training ulang membutuhkan waktu lebih lama. Disarankan menggunakan GPU di Google Colab (`Runtime` > `Change runtime type` > `GPU`).

---

## Kontak

**Kadek Indra Pebriana**
Program Studi Informatika, Institut Bisnis dan Teknologi Indonesia, Bali

| | |
|---|---|
| **Email** | [kadekindra784@gmail.com](mailto:kadekindra784@gmail.com) |
| **WhatsApp** | [+62 895-3971-19339](https://wa.me/62895397119339) |
| **GitHub** | [github.com/indrapbrn/Program_Skripsi](https://github.com/indrapbrn/Program_Skripsi) |
