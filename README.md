## Analisis Regresi Linear Berganda menggunakan RStudio untuk mengidentifikasi faktor-faktor yang memengaruhi persentase penduduk miskin di kabupaten/kota Pulau Jawa tahun 2023.

## Penjelasan Kode

Script disusun secara bertahap untuk melakukan analisis regresi linear berganda menggunakan RStudio.

### 1. Install dan Load Package

```r
install.packages("readxl")
library(readxl)
```

Digunakan untuk menginstal dan memanggil package yang diperlukan selama proses analisis, seperti membaca data, visualisasi, statistik, dan pengujian model.

---

### 2. Import Dataset

```r
data <- read_excel("Dataset Regresi Linear Berganda.xlsx", skip = 1)
```

Membaca dataset dari file Excel dan melewati satu baris pertama agar header variabel dapat terbaca dengan benar.

---

### 3. Pengecekan Data

```r
head(data)
str(data)
summary(data)
```

Digunakan untuk melihat isi data, struktur variabel, tipe data, serta ringkasan statistik awal.

---

### 4. Missing Value

```r
colSums(is.na(data))
```

Mengecek apakah terdapat data yang hilang (missing value) pada setiap variabel.

---

### 5. Statistik Deskriptif

```r
psych::describe(...)
```

Menghasilkan statistik deskriptif seperti mean, median, standar deviasi, minimum, maksimum, skewness, dan kurtosis.

---

### 6. Analisis Korelasi

```r
cor(...)
```

Menghitung koefisien korelasi antar variabel untuk mengetahui arah dan kekuatan hubungan.

---

### 7. Visualisasi Data

```r
hist()
boxplot()
plot()
```

Membuat histogram, boxplot, dan scatterplot untuk melihat distribusi data, mendeteksi outlier, serta mengetahui hubungan antar variabel.

---

### 8. Model Regresi

```r
model <- lm(
Y ~ X1 + X2 + X3 + X4 + X5,
data = data
)
```

Membangun model Regresi Linear Berganda dengan satu variabel dependen (Y) dan lima variabel independen (X1–X5).

---

### 9. Evaluasi Model

```r
summary(model)
```

Menampilkan hasil regresi berupa persamaan regresi, koefisien, uji t, uji F, R², dan Adjusted R².

---

### 10. Prediksi dan RMSE

```r
prediksi <- predict(model)
```

Menghasilkan nilai prediksi berdasarkan model regresi.

```r
rmse <- sqrt(mean((data$Y - prediksi)^2))
```

Menghitung Root Mean Square Error (RMSE) sebagai ukuran tingkat kesalahan prediksi model.

---

### 11. Uji Normalitas

```r
shapiro.test(residuals(model))
```

Menguji apakah residual model berdistribusi normal menggunakan Shapiro-Wilk Test.

---

### 12. Uji Multikolinearitas

```r
vif(model)
```

Menghitung Variance Inflation Factor (VIF) untuk mengetahui apakah terdapat hubungan yang kuat antar variabel independen.

---

### 13. Uji Heteroskedastisitas

```r
bptest(model)
```

Melakukan uji Breusch-Pagan untuk mengetahui apakah varians residual bersifat konstan.

---

### 14. Uji Autokorelasi

```r
dwtest(model)
```

Melakukan uji Durbin-Watson untuk mengetahui apakah residual saling berkorelasi.

---

### 15. Plot Diagnostik

```r
plot(model)
```

Menampilkan empat grafik diagnostik yang digunakan untuk mengevaluasi kualitas model regresi, yaitu:
- Residuals vs Fitted
- Normal Q-Q Plot
- Scale-Location
- Residuals vs Leverage
