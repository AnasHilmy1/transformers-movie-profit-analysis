# The Profit Paradox: Movie Data Portfolio (SQL to Pandas Pipeline) 🎬🤖

Proyek analisis data komprehensif untuk membedah anomali bisnis pada franchise film **Transformers** menggunakan integrasi database relasional dan manipulasi visual berbasis Python.

## 📌 Deskripsi Kasus & Latar Belakang
Secara umum, industri kreatif mengasumsikan kualitas narasi (rating tinggi) berbanding lurus dengan kesuksesan komersial. Proyek ini membuktikan fenomena paradoks pasar: kelompok sekuel film Transformers secara konsisten mengumpulkan kritik tajam (rating di bawah rata-rata industri), namun berhasil meraup keuntungan finansial masif di kancah global.

## 🛠️ Arsitektur Teknologi (Data Pipeline)
- **Data Source:** TMDB 5000 Movie Dataset (Kaggle).
- **Data Storage:** MySQL (Melakukan efisiensi filter awal melalui SQL Statement).
- **Data Ingestion:** SQLAlchemy Python (`create_engine`) untuk pipa integrasi data.
- **Data Wrangling:** Pandas DataFrame (Mengeliminasi data sampah bernilai `0` pada anggaran & pendapatan).
- **Data Visualization:** Matplotlib & Seaborn (Teknik kontras visual tingkat lanjut untuk penonjolan data target).

## 📊 Visualisasi Hasil Analisis
![Analisis Paradoks Transformers](transformers_paradox_analysis.png)

## 💡 Temuan Utama (Business Insights)
1. **Peta Anomali Pasar (Kuadran Kiri-Atas):** Franchise Transformers (titik merah) secara konsisten berkumpul di bawah batas rata-rata rating global (6.09), namun menempati posisi puncak secara vertikal dalam capaian profitabilitas miliaran dolar.
2. **Kompensasi Cerita dengan Skala CGI (Analisis Diameter Titik):** Ukuran diameter titik mencerminkan besaran *budget*. Studio membalikkan sentimen negatif pengamat cerita film dengan menggelontorkan modal fantastis pada efek visual (CGI) berkualitas tinggi demi memanjakan pasar penonton global (*popcorn movie market*).
3. **Kesimpulan Strategis:** Proyek ini membuktikan kepada stakeholder bisnis bahwa kekuatan merek (*brand awareness*) global dan pemenuhan ekspektasi hiburan visual sanggup mematahkan dominasi penilaian kualitas subjektif kritikus film.