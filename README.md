Smart Transportation Real-Time Dashboard 🚖
Proyek ini mengimplementasikan pipeline data Real-Time Analytics untuk sistem transportasi cerdas. Fokus utama praktikum ini adalah optimasi visualisasi data skala besar (Big Data) agar dashboard tetap ringan dan responsif.

🛠️ Fitur Utama
Streaming Pipeline: Trip Generator → Spark Streaming → Parquet Data Lake.
Big Data Optimization:
Sampling: Menampilkan 1000 data terbaru (.tail(1000)) untuk mencegah lag.
Window Aggregation: Meringkas data per menit (.resample()) untuk analisis tren yang lebih bersih.
Decision-Oriented: Visualisasi untuk keputusan Real-Time, Taktis, dan Strategis.

📁 Struktur Folder
scripts/: Berisi generator data dan logic Spark Streaming.
analytics/: Modul pengolahan data (Aggregation & Anomaly Detection).
dashboard/: Antarmuka visual menggunakan Streamlit.
data/: Folder penyimpanan format Parquet (Data Lake).

🚀 Cara Menjalankan
Jalankan perintah berikut di 3 terminal berbeda:
Terminal 1 (Spark):
spark-submit scripts/transportation/streaming_trip_layer.py
Terminal 2 (Generator):
python scripts/transportation/trip_generator.py
Terminal 3 (Dashboard):

streamlit run dashboard/dashboard_transportation.py
📊 Hasil Analisis
Dashboard menyediakan metrik total perjalanan, pendapatan per lokasi, distribusi jenis kendaraan, serta peringatan otomatis jika ditemukan tarif abnormal (> Rp 80.000).
