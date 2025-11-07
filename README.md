
**Penjelasan:**
- 📁 **Dataset/** → berisi file dataset mentah (`Narkotika.zip`) yang berisi data putusan MA terkait kasus narkotika.  
- 📁 **Overview/** → berisi ringkasan hasil eksplorasi dataset (`Overview.xlsx`) yang mencakup statistik awal, jumlah kasus, dan variabel penting.  
- 🧾 **README.md** → berisi dokumentasi proyek, deskripsi dataset, dan langkah penelitian.

---

## 📊 Deskripsi Dataset
- **Sumber Data:** Direktori Putusan Mahkamah Agung RI (https://putusan.mahkamahagung.go.id)
- **Format:** CSV (dikompresi dalam `Narkotika.zip`)
- **Jumlah Data:** 50 putusan kasus narkotika
- **Variabel Utama:**
 | Kolom | Deskripsi |
|--------|------------|
| `no_perkara` | Nomor unik dari putusan perkara di Mahkamah Agung atau pengadilan terkait. |
| `lembaga_pengadilan` | Nama lembaga peradilan yang memutus perkara (misalnya: Pengadilan Negeri, Pengadilan Tinggi, Mahkamah Agung). |
| `barang_bukti` | Jenis dan jumlah barang bukti narkotika yang ditemukan dalam perkara. |
| `amar_putusan` | Ringkasan atau inti keputusan hakim (misalnya: pidana penjara, rehabilitasi, denda). |
| `dokumen` | Tautan atau sumber dokumen putusan dalam bentuk PDF dari situs Direktori Putusan Mahkamah Agung. |

 

---

## 🎯 Tujuan Penelitian
1. Mengidentifikasi variabel apa saja yang paling berpengaruh terhadap lamanya hukuman.  
2. Mengetahui pola distribusi hukuman berdasarkan jenis narkotika dan jumlah barang bukti.  
3. Membangun model **prediksi lamanya hukuman** menggunakan algoritma regresi/data mining.  
4. Menyediakan hasil visualisasi dan laporan dalam format Excel (`Overview.xlsx`).

---

---

## 🧩 Tools dan Teknologi
| Kategori | Teknologi |
|-----------|------------|
| Bahasa Pemrograman | Python 3.12 |
| Library | pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost |
| Analisis Manual | Microsoft Excel (Overview.xlsx) |
| Dokumentasi | GitHub (README.md) |

---

## 📈 Hasil Ringkasan (Overview.xlsx)
File `Overview.xlsx` berisi:
- Statistik deskriptif tiap variabel  
- Distribusi lamanya hukuman berdasarkan jenis narkotika  
- Korelasi antarvariabel  
- Rangkuman hasil eksplorasi awal sebelum modeling  

---

## 👩‍💻 Penulis
**Anggota 1:** Nurlina Ambon (202210370311057)
**Anggota 2:** Ida Khoiriyah (202210370311163) 
**Universitas:** Universitas Muhammadiyah Malang  
**Mata Kuliah:** Temu Kembali Informasi
**Dosen Pengampu:** *[Ir Galih Wasis Wicaksono, S.kom,. M.Cs.]*  

---

## 🪪 Lisensi dan Penggunaan
Dataset ini digunakan **hanya untuk keperluan akademik dan penelitian**.  
Seluruh data berasal dari sumber publik resmi *Direktori Putusan Mahkamah Agung RI*.  
Tidak digunakan untuk tujuan komersial.

---

## ⭐ Catatan Tambahan
Jika ingin menjalankan analisis:
1. Ekstrak file `Narkotika.zip` ke folder kerja.  
2. Jalankan file `tugas_uts.ipynb` atau notebook Python yang berisi kode analisis.  
3. Simpan hasil evaluasi dan visualisasi ke folder `Overview/`.

---

© 2025 — *Proyek UTS oleh Nurlina Ambon & Ida Khoiriyah*
