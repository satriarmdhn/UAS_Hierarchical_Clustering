# Hierarchical Clustering Kabupaten/Kota Pulau Jawa

Analisis hierarchical clustering pada 119 kabupaten/kota di Pulau Jawa. Data yang dipakai berisi indikator kemiskinan dan sosial ekonomi tahun 2021. Tujuannya mengelompokkan wilayah yang punya kondisi serupa, lalu melihat apa yang membedakan tiap kelompok.

Tugas UAS Pengantar Sains Data, Program Studi Statistika, Universitas Matana.

- **Penulis:** Satria Ramadhani (20264920010)
- **Laporan online (RPubs):** https://rpubs.com/satriarmdhn/UAS_Hierarchichal-Clustering_SatriaRamadhani

## Ringkasan hasil

Wilayah Jawa terbagi menjadi tiga cluster:

| Cluster | Jumlah | Kemiskinan | Lama sekolah | Pengeluaran (Rp juta/tahun) | IPM | Pengangguran | Ciri utama |
|---|---|---|---|---|---|---|---|
| 1 | 65 | 12,74% | 7,56 thn | 10,5 | 70,68 | 5,03% | Kemiskinan tertinggi, pendapatan dan pendidikan terendah |
| 2 | 35 | 6,34% | 10,49 thn | 15,0 | 79,66 | 8,60% | Kondisi paling baik |
| 3 | 19 | 9,48% | 7,65 thn | 10,2 | 68,88 | 9,93% | Pengangguran paling tinggi |

Cluster 1 didominasi kabupaten di Jawa Tengah dan Jawa Timur. Cluster 2 berisi kota besar dan wilayah maju dari enam provinsi. Cluster 3 sebagian besar berasal dari Jawa Barat dan Banten.

## Cara analisis dilakukan

1. **Data.** Kami memakai 514 kabupaten/kota dari Kaggle, kemudian menyaring 119 wilayah di Pulau Jawa.
2. **Variabel.** Enam indikator dipakai: persentase penduduk miskin, lama sekolah, pengeluaran per kapita, IPM, umur harapan hidup, dan tingkat pengangguran terbuka.
3. **Standardisasi.** Setiap variabel diubah menjadi z-score, supaya pengeluaran yang bernilai ribuan tidak mendominasi jarak.
4. **Clustering.** Jarak Euclidean dihitung antarwilayah, lalu hierarchical clustering dengan metode Ward membentuk dendrogram.
5. **Pemilihan jumlah cluster.** Silhouette tertinggi ada di k = 2, tetapi k = 3 dipilih karena memberi pembagian yang lebih kaya dan mudah dijelaskan.

## Temuan utama

- Kemiskinan dan pengangguran adalah dua indikator yang paling bervariasi antarwilayah.
- Cluster 1 punya kemiskinan tinggi, tetapi pengangguran justru terendah. Masalahnya ada pada pendapatan dan pendidikan, bukan pada tidak adanya pekerjaan.
- Cluster 3 punya pengangguran tertinggi. Di sini kesempatan kerja menjadi masalah utama.

## Keterbatasan

- IPM berkorelasi kuat dengan lama sekolah (sekitar 0,94) dan pengeluaran (sekitar 0,89), sehingga aspek pendidikan dan pendapatan ikut terhitung dua kali.
- Data hanya satu tahun dan hanya mencakup Pulau Jawa.
- Pilihan k = 3 bersifat interpretatif, karena silhouette tertinggi ada di k = 2.

## Isi repo

| Path | Keterangan |
|---|---|
| `UAS_Hierarchical_Clustering_Kemiskinan.Rmd` | Kode dan narasi analisis |
| `UAS_Hierarchical_Clustering_Kemiskinan.docx` | Laporan hasil compile Word |
| `data/Klasifikasi Tingkat Kemiskinan di Indonesia.csv` | Dataset mentah |

## Sumber data

Dataset **Klasifikasi Tingkat Kemiskinan di Indonesia** dari Kaggle, diunggah oleh `ermila`: https://www.kaggle.com/datasets/ermila/klasifikasi-tingkat-kemiskinan-di-indonesia

Menurut keterangan pengunggah, data disusun dari publikasi BPS.

## Cara menjalankan

1. Clone repo ini atau unduh sebagai ZIP.
2. Buka file `.Rmd` di RStudio. Pastikan working directory berada di folder repo.
3. Install paket yang dibutuhkan jika belum ada:
   ```r
   install.packages(c("tidyverse", "knitr", "cluster"))
   ```
4. Klik **Knit** untuk menghasilkan HTML atau Word.
