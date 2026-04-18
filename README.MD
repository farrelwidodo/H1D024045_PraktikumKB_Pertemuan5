# Sistem Pakar Diagnosa Penyakit THT

Aplikasi sistem pakar berbasis **Python** dan **Tkinter** untuk membantu diagnosa penyakit Telinga, Hidung, dan Tenggorokan (THT) berdasarkan gejala yang dialami pengguna.

---

## Deskripsi

Aplikasi ini menggunakan metode **forward chaining** (penalaran maju) dengan basis aturan (rule-based) untuk mencocokkan gejala yang dipilih pengguna dengan aturan penyakit yang telah tersimpan dalam database. Hasil akhirnya berupa diagnosa penyakit THT yang kemungkinan diderita.

---

## Struktur File

```
diagnosaTHT.py       # File utama aplikasi
README.md            # Dokumentasi proyek
```

---

## Kebutuhan Sistem

- Python **3.x**
- Library **tkinter** (sudah tersedia di instalasi Python standar)

---

## Cara Menjalankan

```bash
python diagnosaTHT.py
```

---

## Cara Penggunaan

1. Jalankan aplikasi
2. Klik tombol **"Mulai Diagnosa"**
3. Jawab setiap pertanyaan gejala yang muncul:
   - Klik **YA** (hijau) jika mengalami gejala tersebut
   - Klik **TIDAK** (merah) jika tidak mengalami gejala tersebut
4. Setelah semua pertanyaan selesai, hasil diagnosa akan ditampilkan
5. Klik **"Mulai Diagnosa"** lagi untuk memulai ulang
