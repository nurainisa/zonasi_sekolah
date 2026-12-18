# Backend GIS Zonasi Sekolah Bandung — Kelompok 7

Backend Flask lokal tanpa Docker. PostgreSQL 17 + PostGIS tetap berjalan di Windows.

## Cara menjalankan (Windows CMD di VS Code)
1. Ekstrak ZIP. Buka folder hasil ekstrak menggunakan File > Open Folder.
2. Edit `.env`: ganti `your_password` dengan password PostgreSQL lokal. Sesuaikan port jika bukan 5432. Jangan unggah `.env` ke GitHub.
3. Buka terminal Command Prompt di folder ini, lalu jalankan:

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r requirements.txt
python app.py
```

Jika `python` tidak ditemukan, coba `py -m venv .venv` untuk membuat lingkungan.
Jika sudah memiliki `.venv`, tidak perlu membuatnya lagi. Biarkan server berjalan saat menguji browser. Ctrl+C menghentikannya.

## Database
Gunakan database `zonasi_sekolah` yang telah dibuat. **Jangan jalankan ulang `sql/zonasi_sekolah_lengkap.sql` pada database yang sudah terisi.** Untuk komputer baru, buat database kosong dengan nama tersebut, pastikan PostGIS terpasang, lalu jalankan skrip SQL melalui pgAdmin. Folder data memuat GeoJSON sumber asli (belum dibersihkan), sebagai dokumentasi sumber OSM. Lokasi SMPN 30 masih perlu verifikasi sebagaimana komentar skrip import. Rumah adalah data sintetik.

## Pengujian browser
- http://127.0.0.1:5000/ — status Flask
- http://127.0.0.1:5000/api/test-db — koneksi database
- http://127.0.0.1:5000/api/statistik — target sekolah 39, rumah 500, kecamatan 30, jalan 1804
- http://127.0.0.1:5000/api/sekolah
- http://127.0.0.1:5000/api/rumah
- http://127.0.0.1:5000/api/kecamatan
- http://127.0.0.1:5000/api/jalan
- http://127.0.0.1:5000/api/jarak?id_rumah=1&id_sekolah=1
- http://127.0.0.1:5000/api/terdekat?lat=-6.91&lon=107.61
- http://127.0.0.1:5000/api/zonasi?radius=1500
- http://127.0.0.1:5000/api/rumah-zona?id_sekolah=1&radius=1500
- http://127.0.0.1:5000/api/lokasi-kecamatan?lat=-6.91&lon=107.61
- http://127.0.0.1:5000/api/rumah-per-kecamatan
- http://127.0.0.1:5000/api/luar-zona
- http://127.0.0.1:5000/api/cakupan — referensi hasil pgAdmin: 436 terjangkau, 64 tidak, 87.2%

Jarak KNN menggunakan model bola agar konsisten dengan operator `<->`; query jarak dan radius lainnya menggunakan spheroid default PostGIS. Hasil cakupan adalah simulasi untuk 39 sekolah, bukan aturan resmi penerimaan siswa.

Folder static dan templates disediakan untuk tahap frontend selanjutnya. Paket ini belum memuat website interaktif. Sintaks Python diperiksa, tetapi koneksi dan eksekusi SQL harus diuji pada PostgreSQL lokal. Server Flask ini untuk pengembangan lokal, bukan produksi.
