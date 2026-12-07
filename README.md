# QIRA'ATI — Latihan Maharah Qira'ah

Website latihan membaca dan memahami 20 teks bahasa Arab.

## Fitur
- 20 bacaan dalam tiga tingkat: **Mudah, Sedang, dan Sulit**.
- Judul setiap bacaan ditampilkan dalam bahasa Arab dan terjemahan Indonesia.
- Ilustrasi adegan tematik dengan latar, suasana, objek, dan keterangan yang mengikuti isi cerita.
- Ringkasan bahasa Indonesia yang dapat dibuka sebagai bantuan memahami bacaan.
- Lima soal pilihan ganda ditampilkan pada halaman bacaan yang sama.
- Empat pilihan jawaban unik untuk setiap soal. Pengecoh dibuat dari bank opsi umum, bukan mengambil kunci jawaban bacaan lain.
- Setiap jawaban benar bernilai 20 poin; total poin kumulatif disimpan di `localStorage` browser.
- Riwayat hasil latihan, tampilan harakat, dan kosakata.

## Menjalankan secara lokal
Buka `index.html` melalui browser atau jalankan server statis dari folder ini, misalnya:

```bash
python -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

## Deploy ke Vercel
Unggah isi folder proyek ini ke repository GitHub dan hubungkan repository tersebut ke Vercel. Konfigurasi `vercel.json` sudah disertakan.

## Catatan penyimpanan poin
Poin kumulatif dan riwayat disimpan pada browser/perangkat pengguna menggunakan `localStorage`. Data tidak otomatis tersinkron antarperangkat atau browser.
