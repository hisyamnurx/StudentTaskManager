# Student Task Manager

Aplikasi web manajemen tugas kuliah untuk tugas mata kuliah Komputasi Awan dan Terdistribusi. Dibuat oleh kelompok **Assalam 5G** (IF-12-01 - Telkom University Purwokerto).

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript vanilla (`public/`)
- **Backend:** Python Flask REST API (`app.py`, `backend/`)
- **Penyimpanan:** In-memory pakai Python `list` & `dict` (tanpa database)

## Fitur Utama
- Login (pakai email atau NIM), Register, Logout, dan proteksi halaman/API
- Dashboard ringkasan statistik tugas, completion rate, dan deadline terdekat
- CRUD Tasks + search, filter, sort deadline, dan indikator Overdue / Due Today
- CRUD Courses & Students + search, filter SKS, dan proteksi hapus kalau masih ada tugas aktif
- Halaman profil kelompok (`/team.html`) yang bisa diakses langsung tanpa login

## Cara Menjalankan di Lokal
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
Buka `http://127.0.0.1:5000` di browser. Untuk menjalankan test API:
```powershell
.\.venv\Scripts\python.exe tests/test_api.py
```

**Akun Demo (In-Memory):**
- Email: `demo@student.example.ac.id` atau NIM: `220101000`
- Password: `demo12345`

## Catatan Deploy Vercel (`stm.eclyzer.com`)
- Tambahkan environment variable `SECRET_KEY` di project Vercel (wajib di production agar token login aman dan tidak logout saat cold start).
- Arahkan subdomain `stm.eclyzer.com` lewat DNS record `CNAME` sesuai target dari Vercel Dashboard.
- **Keterbatasan prototype:** Data tugas, mahasiswa, mata kuliah, dan akun baru tersimpan di memori sehingga bisa reset ke data awal saat server restart atau cold start di Vercel. Fitur logout membersihkan sesi di browser dan worker aktif, sementara signed token masih berlaku maksimal 12 jam jika disalin ke worker baru.
