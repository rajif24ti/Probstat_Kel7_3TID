# Analisis Perbandingan, Korelasi, dan Regresi Linear pada Data Kualitas Udara Kota Pekanbaru

Proyek UAS Probabilitas dan Statistika, Kelompok 7
Program Studi Teknik Informatika, Politeknik Caltex Riau (2026/2027)
Dosen: Mona Elviyenti, S.Si., M.Si.

## Anggota Kelompok
1. M. Rajif Dauta Abimanyu (2455301095)
2. Maya Syafana (2455301107)
3. Rey Vinsen (2455301167)
4. Valentina Rohani Lumban Batu (2455301190)

## Deskripsi Singkat
Analisis konsentrasi PM2,5 di Kota Pekanbaru selama 19 Juli – 19 Oktober 2026
menggunakan statistik non-parametrik (Jalur A) dan regresi linear dengan uji
asumsi klasik (Jalur B).

Pertanyaan yang dijawab:
1. Apakah PM2,5 berbeda signifikan antarbulan? (K-S, Levene, Kruskal-Wallis, Mann-Whitney)
2. Seberapa kuat hubungan PM2,5 dengan CO? (korelasi Spearman)
3. Seberapa besar pengaruh CO, NO₂, SO₂, dan O₃ terhadap PM2,5, dan apakah asumsi
   klasik terpenuhi? (regresi OLS, diagnostik, HC3/HAC)

## Isi Repository
| File | Keterangan |
|---|---|
| `CodePython_Kel7_KualitasUdaraPekanbaru_UAS.ipynb` | Notebook analisis (Tahap 1–5) |
| `3TID_07_KualitasUdaraPekanbaru.xlsx` | Dataset (sheet `Data_Bersih`) |
| `README.md` | Dokumentasi ini |

## Dataset
- Sumber: Open-Meteo Air Quality API (model CAMS), koordinat 0,50° LU, 101,40° BT
- Periode: 19 Juli 2026 – 19 Oktober 2026, per jam
- Ukuran: 2.232 baris × 14 kolom, tanpa missing value dan duplikat
- Variabel: waktu, tanggal, jam, hari, bulan, waktu_hari, pm10, pm2_5, co, no2, so2, o3, us_aqi, kategori_aqi
- Catatan: data hasil pemodelan atmosfer, bukan pengukuran stasiun darat

## Cara Menjalankan
1. Buka notebook di Google Colab atau Jupyter.
2. Pastikan file dataset berada di folder yang sama dengan notebook.
3. Pasang pustaka bila belum ada: `pip install pandas numpy scipy statsmodels matplotlib openpyxl`
4. Jalankan semua sel dari atas ke bawah (Runtime → Run all).

## Ringkasan Hasil
- Kruskal-Wallis: H = 636,00; p < 0,001; η²_H = 0,284 (median PM2,5 naik dari 21,0 ke 70,5 µg/m³)
- Spearman PM2,5–CO: ρ = 0,602; p < 0,001
- Regresi OLS: F = 910,1; Adjusted R² = 0,620
- Asumsi klasik: heteroskedastisitas dan autokorelasi dilanggar, diperbaiki dengan SE robust (HC3/HAC)

## Pustaka
Python 3, pandas, numpy, scipy, statsmodels, matplotlib, openpyxl
