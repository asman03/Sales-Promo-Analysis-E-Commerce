# 📊 Sales Promo Analysis E-Commerce

Analisis perilaku pelanggan, tren penjualan, dan efektivitas diskon berdasarkan dataset transaksi e-commerce (`ecommerce_customer_behavior_dataset_v2.csv`) yang mencakup **3.239 transaksi** dari **2.334 pelanggan** di 10 kota di Turki pada periode **1 Januari 2024 hingga 25 Maret 2024**.

---

## 🎯 Latar Belakang & Tujuan Proyek
Pemberian diskon (`Discount_Amount`) sering dipakai untuk mendorong pembelian, tetapi dampaknya terhadap nilai transaksi (`Total_Amount`), loyalitas pelanggan (`Is_Returning_Customer`), dan kepuasan (`Customer_Rating`) perlu diuji secara empiris.

**Pertanyaan Bisnis Utama:**
1. Bagaimana tren transaksi dan nilai penjualan bulanan dari Januari–Maret 2024?
2. Bagaimana distribusi penjualan dan penggunaan diskon di tiap kategori produk (`Product_Category`) dan kota (`City`)?
3. Sejauh mana `Discount_Amount` berhubungan dengan `Quantity`, `Total_Amount`, dan `Is_Returning_Customer`?
4. Apakah pemberian diskon berdampak pada kepuasan pelanggan yang tercermin dari (`Customer_Rating`)?
5. Bagaimana perbandingan nilai rata-rata transaksi (`Total_Amount`) dan rata-rata kuantitas antara transaksi berdiskon dan transaksi tanpa diskon??

---


**🛠️ Tech Stack & Tools**

- Bahasa Pemrograman: Python
- Manipulasi & Analisis Data: Pandas, NumPy
- Visualisasi Data: Matplotlib, Seaborn.
- Dashboard : Streamlite, Google Data Studio.



**🔍 Metodologi Analisis**

1. Data Cleaning & Validation: Konversi kolom Date ke format datetime, verifikasi ketiadaan missing values dan duplikasi, serta pemeriksaan outliers pada Unit_Price, dan Discount_Amount.

2. Exploratory Data Analysis (EDA): Analisis tren bulanan (termasuk fokus periode Januari–Maret 2024), perbandingan 8 kategori produk, 10 kota, 5 metode pembayaran, dan 3 jenis perangkat.

3. Promotional Impact & Customer Behavior: Membandingkan transaksi berdiskon vs. tanpa diskon.

4. Actionable Recommendations: Merumuskan saran penargetan promo dan efisiensi operasional berdasarkan temuan data.
