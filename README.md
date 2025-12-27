# Deep Learning Based YouTube Comment Sentiment Analysis

## Deskripsi

Proyek ini bertujuan untuk melakukan analisis sentimen pada komentar YouTube menggunakan pendekatan machine learning dan deep learning. Model yang digunakan meliputi Naive Bayes, SVM, dan BiLSTM (Bidirectional LSTM) untuk mengklasifikasikan sentimen komentar menjadi positif, netral, atau negatif.

## Fitur Utama

- Scraping komentar YouTube
- Preprocessing teks (cleaning, stopwords removal, stemming)
- Labeling sentimen otomatis
- Eksperimen model: Naive Bayes, SVM, dan BiLSTM
- Evaluasi dan perbandingan performa model
- Inference model untuk prediksi sentimen baru

## Struktur File

- `sentiment_analysis.ipynb`: Notebook utama berisi seluruh pipeline analisis dan eksperimen model
- `scrapping.py`: Script untuk scraping komentar YouTube
- `dataset_youtube_comments.csv`: Dataset hasil scraping
- `requirements.txt`: Daftar dependensi Python
- `best_bilstm.keras`, `best_bilstm_final.keras`: Model BiLSTM hasil training
- `label_encoder.joblib`: Encoder label sentimen

## Cara Menjalankan

1. **Clone repository**
   ```bash
   git clone https://github.com/Altheeiya/Deep-Learning-Based-YouTube-Comment-Sentiment-Analysis.git
   cd Deep-Learning-Based-YouTube-Comment-Sentiment-Analysis
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Jalankan notebook**
   Buka `sentiment_analysis.ipynb` di Jupyter Notebook atau Google Colab.

4. **(Opsional) Scraping data baru**
   Jalankan `scrapping.py` untuk mengambil komentar YouTube baru.

## Model & Evaluasi

- Model baseline: Naive Bayes dan SVM dengan fitur TF-IDF
- Model utama: BiLSTM dengan embedding
- Evaluasi menggunakan akurasi dan classification report

## Lisensi

Proyek ini menggunakan lisensi MIT. Silakan gunakan dan modifikasi sesuai kebutuhan.

## Kontributor

- Altheeiya

---
