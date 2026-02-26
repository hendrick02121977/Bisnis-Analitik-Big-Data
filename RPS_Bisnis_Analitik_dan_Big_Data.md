# RENCANA PEMBELAJARAN SEMESTER (RPS)
## Mata Kuliah: Bisnis Analitik & Big Data

### 1. Identitas Mata Kuliah
- Program Studi : (isi)
- Fakultas      : (isi)
- Perguruan Tinggi : (isi)
- Kode MK       : (isi)
- Nama MK       : Bisnis Analitik & Big Data
- SKS           : 3 (2-1) / 3 (3-0) *(pilih & sesuaikan)*
- Semester      : (isi)
- Mata Kuliah Prasyarat : Pengantar Sistem Informasi / Statistika Dasar / Basis Data (disarankan)
- Dosen Pengampu: (isi)
- Tahun Ajaran  : 2025/2026 (atau sesuai)

---

### 2. Deskripsi Mata Kuliah
Mata kuliah ini membahas konsep, metode, dan praktik **analitik bisnis** serta pengelolaan **big data** untuk mendukung pengambilan keputusan berbasis data. Mahasiswa mempelajari siklus analitik (problem framing → data acquisition → data preparation → modeling → evaluation → deployment), arsitektur data (data warehouse/data lake), teknik analitik deskriptif-diagnostik-prediktif-preskriptif, dasar machine learning untuk kasus bisnis, serta aspek etika, privasi, dan tata kelola data. Pada akhir perkuliahan, mahasiswa mampu menghasilkan insight dan rekomendasi bisnis melalui mini-project berbasis data.

---

### 3. Capaian Pembelajaran Mata Kuliah (CPMK)
Setelah mengikuti mata kuliah ini, mahasiswa mampu:
1. Menjelaskan konsep **business analytics** dan **big data** serta perannya dalam strategi dan proses bisnis.
2. Merumuskan masalah bisnis menjadi pertanyaan analitik, KPI, dan kebutuhan data.
3. Mengidentifikasi sumber data (internal/eksternal), tipe data (terstruktur/semi/tidak terstruktur), serta isu kualitas data.
4. Melakukan **data preparation**: pembersihan, transformasi, integrasi, dan eksplorasi data (EDA) untuk kebutuhan analitik.
5. Menerapkan teknik analitik deskriptif dan visualisasi untuk menyampaikan insight bisnis.
6. Membangun model prediktif dasar (mis. regresi/klasifikasi) dan mengevaluasi kinerjanya untuk konteks bisnis.
7. Menyusun rekomendasi keputusan (preskriptif sederhana) berdasarkan hasil analitik dan mempertimbangkan trade-off.
8. Mengomunikasikan hasil analitik dalam bentuk laporan/dasbor/storytelling yang jelas dan meyakinkan.
9. Menerapkan prinsip **etika data, privasi, keamanan, dan governance** pada studi kasus.
10. Menyelesaikan proyek analitik end-to-end menggunakan dataset nyata/simulasi dan menyajikan output profesional.

---

### 4. Bahan Kajian / Pokok Bahasan
- Konsep Business Analytics (descriptive, diagnostic, predictive, prescriptive)
- Big Data: karakteristik (5V), ekosistem dan arsitektur (DW, Data Lake, ETL/ELT)
- Data sources & data understanding (CRM/ERP, log, social, IoT, open data)
- Data quality, cleaning, preprocessing
- Exploratory Data Analysis (EDA) & statistik ringkas untuk bisnis
- Visualisasi data & dashboarding; data storytelling
- Dasar machine learning untuk bisnis: regresi, klasifikasi, clustering (opsional)
- Evaluasi model (train/test split, metrics, overfitting) dan interpretasi bisnis
- A/B testing & eksperimen (pengantar) *(opsional sesuai waktu)*
- Governance, privacy, ethics, bias & fairness
- Deploy/operasionalisasi insight (pengantar: monitoring KPI/model)

---

### 5. Metode Pembelajaran
- Ceramah interaktif + diskusi kasus
- Praktikum/lab (Python/Spreadsheet/BI tool)
- Studi kasus kelompok
- Project-based learning (mini-project akhir)
- Presentasi dan peer review

---

### 6. Media/Perangkat dan Perangkat Lunak (Disarankan)
- Bahasa/Tool: Python (pandas, numpy, scikit-learn, matplotlib/seaborn) **atau** Spreadsheet (Excel/Google Sheets) + BI (Power BI/Tableau/Looker Studio)
- Notebook: Jupyter/Colab
- Repository: GitHub (opsional untuk versioning)
- Dataset: Kaggle/Open Data/Simulasi perusahaan

---

### 7. Strategi Penilaian (Contoh – dapat disesuaikan)
- Kehadiran & partisipasi (diskusi/kuis singkat): 10%
- Tugas individu (EDA/visualisasi/ringkasan insight): 20%
- Tugas kelompok (studi kasus/mini assignment): 20%
- UTS (studi kasus + analisis): 20%
- UAS/Proyek Akhir (end-to-end analytics + presentasi): 30%

**Kriteria umum rubrik proyek akhir:**
- Problem framing & KPI (20%)
- Data preparation & EDA (25%)
- Modeling/analisis & evaluasi (25%)
- Insight & rekomendasi bisnis (20%)
- Komunikasi (dashboard/laporan/presentasi) (10%)

---

### 8. Rencana Pembelajaran Mingguan (16 Pertemuan)
> Format dapat disesuaikan (14/16 pertemuan). Praktikum bisa digabung dengan pertemuan teori.

| Minggu | Sub-CPMK | Materi | Metode | Penugasan/Asesmen | Referensi |
|---|---|---|---|---|---|
| 1 | (1) | Kontrak kuliah, pengantar BA & Big Data, contoh use case industri | Ceramah, diskusi | Kuis diagnostik + memilih domain proyek | R1, R2 |
| 2 | (2) | Business problem framing: objective, KPI, pertanyaan analitik, hipotesis | Studi kasus | Tugas 1: problem statement + KPI | R1 |
| 3 | (3) | Data understanding: jenis data, sumber data, data pipeline, konsep ETL/ELT | Ceramah, demo | Latihan: mapping data sources | R2 |
| 4 | (4) | Data quality: missing, outlier, duplikasi, integritas; cleaning dasar | Praktikum | Tugas 2: cleaning dataset | R3 |
| 5 | (4)(5) | EDA: statistik ringkas, segmentasi sederhana, pivot, korelasi (dasar) | Praktikum | Notebook/lembar kerja EDA | R3 |
| 6 | (5)(8) | Visualisasi & data storytelling: prinsip chart, dashboard, narasi insight | Praktikum, peer review | Tugas 3: dashboard/infografik insight | R4 |
| 7 | (6) | Prediktif 1: regresi (konsep bisnis, fitur, evaluasi RMSE/MAE) | Ceramah + lab | Latihan regresi sederhana | R3, R5 |
| 8 | (1-6) | **UTS**: studi kasus analitik (problem framing → EDA → insight) | Asesmen | UTS | - |
| 9 | (6) | Prediktif 2: klasifikasi (confusion matrix, precision/recall, ROC-AUC) | Ceramah + lab | Latihan klasifikasi | R5 |
| 10 | (6)(7) | Model interpretability (dasar), trade-off bisnis, thresholding | Diskusi kasus | Kuis + refleksi bisnis | R5 |
| 11 | (7) | Preskriptif sederhana: skenario, what-if, aturan keputusan, optimasi ringan (opsional) | Praktikum | Latihan what-if / rekomendasi | R1 |
| 12 | (9) | Etika data: privasi, consent, keamanan, bias, fairness, governance | Diskusi, studi kasus | Tugas 4: analisis etika pada proyek | R6 |
| 13 | (10) | Workshop proyek: review data, metodologi, baseline model/analisis | Coaching | Progress report 1 | - |
| 14 | (10) | Workshop proyek: perbaikan model/insight, validasi, dashboard final | Coaching | Progress report 2 | - |
| 15 | (8)(10) | Presentasi proyek (pitch insight & rekomendasi) | Presentasi | Penilaian presentasi + peer review | - |
| 16 | (10) | **UAS**: laporan final + repositori/notebook + refleksi pembelajaran | Asesmen | UAS/Final Project submission | - |

---

### 9. Referensi Utama (Contoh)
- R1. Davenport, T. H., & Harris, J. G. *Competing on Analytics*.
- R2. Provost, F., & Fawcett, T. *Data Science for Business*.
- R3. McKinney, W. *Python for Data Analysis*.
- R4. Knaflic, C. N. *Storytelling with Data*.
- R5. Géron, A. *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* (bab dasar).
- R6. Referensi regulasi/etika: GDPR/UU PDP (Indonesia) dan pedoman etika AI/data (sesuaikan).

---

### 10. Ketentuan Tambahan (Opsional)
- Kebijakan keterlambatan tugas: (isi)
- Aturan kolaborasi & plagiarisme: (isi)
- Format pengumpulan: link notebook + laporan PDF + dashboard link
- Standar minimal dataset untuk proyek: ≥ 5.000 baris (atau sesuai), dengan data dictionary

---
**Disusun pada:** 2026-02-26  
**Dosen:** (isi)