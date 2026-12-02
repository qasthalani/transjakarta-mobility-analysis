# Analisis Mobilitas & Segmentasi Penumpang Transjakarta

Analisis data transaksi Transjakarta periode **April 2023** untuk mengidentifikasi rute dan halte tersibuk, pola jam sibuk (*peak hour*), perilaku pembayaran, dan segmentasi penumpang, lengkap dengan rekomendasi bagi manajemen.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-Dashboard-4285F4?logo=looker&logoColor=white)

---

## Latar Belakang

Transjakarta menerapkan sistem *tap-in* dan *tap-out* menggunakan kartu pembayaran elektronik, sehingga setiap perjalanan terekam sebagai data transaksi. Data ini dapat dimanfaatkan untuk memahami bagaimana penumpang bergerak di Jakarta dan mendukung keputusan operasional, seperti penambahan armada, perbaikan halte, dan strategi layanan.

## Tujuan Analisis

1. Mengetahui koridor dan halte tersibuk.
2. Mengidentifikasi pola kepadatan pada jam sibuk pagi (05.00–09.00) dan sore (16.00–20.00).
3. Membandingkan volume penumpang layanan Transjakarta dan JakLingko.
4. Melakukan segmentasi penumpang (gender dan generasi) serta mempelajari perilakunya, termasuk preferensi kartu pembayaran.
5. Memberikan rekomendasi berbasis data kepada manajemen.

## Dataset

- **Sumber:** [Link](https://www.kaggle.com/datasets/dikisahkan/transjakarta-transportation-transaction)
- **Ukuran awal:** 37.900 baris × 22 kolom
- **Ukuran setelah pembersihan:** 35.351 baris

| Kelompok | Kolom |
|---|---|
| Identitas transaksi & pengguna | `transID`, `payCardID`, `payCardBank`, `payCardName`, `payCardSex`, `payCardBirthDate` |
| Informasi rute | `corridorID`, `corridorName`, `direction` |
| Tap-in | `tapInStops`, `tapInStopsName`, `tapInStopsLat`, `tapInStopsLon`, `stopStartSeq`, `tapInTime` |
| Tap-out & tarif | `tapOutStops`, `tapOutStopsName`, `tapOutStopsLat`, `tapOutStopsLon`, `stopEndSeq`, `tapOutTime`, `payAmount` |

> **Catatan:** pada analisis ini, "jumlah penumpang" dihitung dari jumlah transaksi (tap-in), bukan jumlah individu unik.

## Tools & Library

| Tahap | Tools |
|---|---|
| Pengolahan & analisis data | Python, Jupyter Notebook, Pandas, NumPy |
| Eksplorasi visual | Matplotlib, Seaborn |
| Dashboard | Google Looker Studio/Google Data Studio|

## Alur Pengerjaan

1. **Data Understanding**: memahami struktur dan atribut dataset.
2. **Data Preprocessing**
   - Menghapus kolom yang tidak diperlukan (koordinat halte, kode halte, urutan halte).
   - Mengisi `corridorName` yang kosong berdasarkan pemetaan `corridorID`.
   - Mengisi `payAmount` kosong dengan `0` untuk rute JakLingko (koridor berawalan `JAK`, tarif gratis).
   - Mengisi sisa `payAmount` kosong dengan modus (Rp3.500, sesuai tarif Transjakarta).
   - Menghapus baris dengan missing value yang tersisa.
   - Memisahkan kolom tanggal dan waktu, serta mengubah tipe data ke `datetime`.
   - Memeriksa duplikat dan outlier (tidak ditemukan).
3. **Analisis & Pengolahan Data**: perhitungan koridor/halte terpadat, peak hour, perbandingan layanan, segmentasi gender dan generasi, serta preferensi kartu pembayaran.
4. **Visualisasi Data**: eksplorasi dengan Matplotlib dan dashboard interaktif di Looker Studio.
5. **Insight & Rekomendasi.**

## Dashboard

![Dashboard Transjakarta](dashboard/Transjakarta_Dashboard_Analysis.png)

[**Link Dashboard**](https://datastudio.google.com/reporting/20b4dd77-bf11-4d56-bff3-82f2787f07b3)

### Ringkasan KPI

| Metrik | Nilai |
|---|---|
| Total transaksi (penumpang) | 35.351 |
| Total koridor aktif | 221 |
| Total penumpang jam sibuk pagi (05.00–09.00) | 13.866 |
| Total penumpang jam sibuk sore (16.00–20.00) | 12.805 |

## Temuan Utama

### 1. Layanan: Transjakarta vs JakLingko
| Layanan | Jumlah Transaksi |
|---|---|
| Transjakarta | 22.384 |
| JakLingko | 12.967 |

Volume Transjakarta hampir **2× lipat** JakLingko.

### 2. Koridor Terpadat (Top 5)
| Peringkat | Koridor | Jumlah Penumpang |
|---|---|---|
| 1 | 1T | 384 |
| 2 | S21 | 376 |
| 3 | JIS3 | 332 |
| 4 | JAK.06 | 327 |
| 5 | 11P | 323 |

Koridor **1T** juga menjadi yang terpadat pada jam sibuk **pagi (152)** maupun **sore (142)**.

### 3. Halte Terpadat (Top 5, berdasarkan tap-in)
| Peringkat | Halte | Jumlah Penumpang |
|---|---|---|
| 1 | Penjaringan | 227 |
| 2 | Garuda Taman Mini | 197 |
| 3 | BKN | 159 |
| 4 | BNN LRT | 144 |
| 5 | Pejaten | 144 |

### 4. Pola Jam Sibuk
Penumpang di jam sibuk pagi (13.866) sedikit lebih banyak dibanding sore (12.805). Dari 35.351 transaksi, sekitar **75%** terjadi pada dua jendela jam sibuk tersebut.

### 5. Segmentasi Penumpang
**Gender:** Perempuan 53,2% (18.805) • Laki-laki 46,8% (16.546)

**Generasi:**
| Generasi | Jumlah | Persentase |
|---|---|---|
| Millennials | 17.296 | 48,9% |
| Gen Z | 11.224 | 31,8% |
| Gen X | 6.062 | 17,1% |
| Baby Boomers | 769 | 2,2% |

Millennials dan Gen Z mendominasi **lebih dari 80%** penumpang.

### 6. Preferensi Kartu Pembayaran
| Kartu | Jumlah | Persentase |
|---|---|---|
| DKI | 17.464 | 49,4% |
| e-Money | 6.428 | 18,2% |
| Brizzi | 3.281 | 9,3% |
| Flazz | 3.006 | 8,5% |
| Online | 2.675 | 7,6% |
| BNI | 2.497 | 7,1% |

Hampir separuh penumpang memakai kartu DKI, sedangkan pembayaran via aplikasi (*online*) baru **7,6%**.

## Rekomendasi untuk Manajemen

1. **Tambah armada di koridor padat** (mis. 1T, S21, JIS3) agar tidak terjadi penumpukan penumpang.
2. **Optimalkan frekuensi saat jam sibuk** pagi dan sore untuk mencegah penumpukan di halte.
3. **Revitalisasi halte terpadat** (mis. Penjaringan, Garuda Taman Mini) agar kapasitas tampung bertambah dan antrean tidak meluber ke jalan raya.
4. **Pertimbangkan penambahan bus khusus perempuan** untuk kenyamanan lansia, ibu hamil, dan perempuan yang membawa anak.
5. **Evaluasi sistem pembayaran berbasis aplikasi** (kecepatan pemindaian, kestabilan koneksi, alur penggunaan), didukung edukasi dan insentif promosi untuk mendorong adopsi pembayaran digital.
6. **Evaluasi integrasi rute dan *headway* JakLingko** agar lebih efektif menarik penumpang dari permukiman menuju halte utama.
7. **Manfaatkan dominasi Millennials & Gen Z** dengan informasi jadwal bus *real-time* serta fasilitas penunjang seperti *charging station* dan Wi-Fi di halte padat.

## Struktur Repository

```
├── data/
│   └──data_transjakarta_clean.xlsx    # dataset hasil pembersihan
│   └──dfTransjakarta.csv   # dataset raw
├── notebook/
│   └── transjakarta_analysis.ipynb     # proses analisis (Python)
├── dashboard/
│   └── Transjakarta_Dashboard_Analysis.pdf
└── README.md
```

## Cara Menjalankan

1. Clone repository ini
   ```bash
   git clone https://github.com/<qasthalani>/<transjakarta_mobility_analysis>.git
   cd <transjakarta_mobility_analysis>
   ```
2. Install dependensi
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```
3. Letakkan file dataset (`dfTransjakarta.csv`) pada folder `data/`, lalu sesuaikan path pada sel `pd.read_csv(...)` di notebook (default: `/content/dfTransjakarta.csv`, path Google Colab).
4. Jalankan notebook
   ```bash
   jupyter notebook notebook/transjakarta_analysis.ipynb
   ```

## Keterbatasan

- Data hanya mencakup **satu bulan** (April 2023), sehingga pola musiman belum terlihat.
- "Jumlah penumpang" dihitung dari **transaksi**, bukan penumpang unik.
- Sebanyak 2.549 baris (±6,7%) dihapus karena missing value pada koridor atau data tap-out.
- Klasifikasi layanan JakLingko didasarkan pada awalan `JAK` pada `corridorID`.

## Author

**Nabilah Yasmin Qasthalani** • [LinkedIn](https://www.linkedin.com/in/qasthalani/) • [Email](qasthalaani@gmail.com) • [GitHub](github.com/qasthalani/)
