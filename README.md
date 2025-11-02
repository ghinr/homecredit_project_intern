Problem Research :
Membuat model prediksi risiko gagal bayar agar Home Credit bisa menyetujui kredit dengan lebih tepat, mengurangi nasabah gagal bayar, tapi tetap menjaga volume kredit.

Tujuan :
1. Membedakan nasabah berisiko tinggi dan rendah.
2. Menurunkan angka gagal bayar tanpa menurunkan volume persetujuan kredit.

Algoritma digunakan :
1. Logistic Regression (Baseline Model)
Sifatnya linear dan interpretatif.
Digunakan untuk pembanding performa dasar.
2. LightGBM (Final Model)
Model gradient boosting berbasis pohon keputusan.

Kesimpulan :
Model LightGBM berbasis 79 fitur hasil penggabungan data kredit historis memberikan performa AUC 0.776 dan bad rate turun ke 5.6%.
Dengan threshold 0.68, Home Credit dapat menolak otomatis 10% aplikasi berisiko tinggi, meminimalkan gagal bayar, dan menjaga pertumbuhan bisnis tetap optimal.
