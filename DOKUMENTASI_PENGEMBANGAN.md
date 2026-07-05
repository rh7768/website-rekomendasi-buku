# Dokumentasi Singkat Pengembangan BookAI

Tanggal dokumen: 30 Juni 2026

## 1. Gambaran Umum

BookAI adalah website rekomendasi buku berbasis Django. Aplikasi ini digunakan untuk mencari buku dari OpenLibrary, menyimpan buku favorit, melihat buku populer, membuat ringkasan buku dengan AI, serta mengirim feedback ke admin.

Fitur utama:

- Pencarian buku berdasarkan judul.
- Detail buku dalam modal.
- Favorit atau wishlist buku.
- Buku populer berdasarkan jumlah wishlist.
- Ringkasan buku dengan AI.
- Login, register, logout, dan login Google.
- Feedback user dan balasan admin.

## 2. Teknologi

| Bagian | Teknologi |
| --- | --- |
| Backend | Python, Django 4.2.23 |
| Frontend | Django Template, HTML, CSS, JavaScript |
| Database | MySQL `db_buku3` |
| API Buku | OpenLibrary API |
| AI | Groq SDK |
| Login Google | django-allauth |
| Testing | Django TestCase |

## 3. Struktur Project Penting

```text
website_rekomendasi_buku_fix/
  manage.py
  requirements.txt
  website_rekomendasi_buku/
    settings.py
    urls.py
  main/
    models.py
    views.py
    urls.py
    admin.py
    tests.py
    templates/
    static/
```

Keterangan:

- `settings.py`: konfigurasi project, database, email, API key, dan static files.
- `main/models.py`: struktur tabel database.
- `main/views.py`: logika halaman, API, login, wishlist, AI, dan feedback.
- `main/urls.py`: daftar route aplikasi.
- `main/templates/`: file HTML.
- `main/static/`: CSS dan JavaScript.

## 4. Cara Menjalankan Project

Aktifkan virtual environment:

```powershell
venv\Scripts\Activate.ps1
```

Install dependency:

```powershell
pip install -r requirements.txt
```

Buat database MySQL:

```sql
CREATE DATABASE db_buku3 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Jalankan migration:

```powershell
python manage.py migrate
```

Buat admin:

```powershell
python manage.py createsuperuser
```

Jalankan server:

```powershell
python manage.py runserver
```

Buka:

```text
http://127.0.0.1:8000/
```

## 5. Konfigurasi Penting

Konfigurasi utama ada di:

```text
website_rekomendasi_buku/settings.py
```

Database aktif:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'db_buku3',
        'USER': 'root',
        'PASSWORD': '',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

Contoh `.env`:

```env
GROQ_API_KEY=isi_api_key_groq
REQUIRE_EMAIL_VERIFICATION=False
```

Catatan penting:

- Fitur ringkasan AI memakai `GROQ_API_KEY`.
- Jangan simpan API key, password email, atau secret key langsung di repository.
- Untuk produksi, ubah `DEBUG = False` dan isi `ALLOWED_HOSTS`.

## 6. Model Database Utama

| Model | Fungsi |
| --- | --- |
| `Wishlist` | Menyimpan buku favorit user dan hasil ringkasan AI |
| `LoginHistory` | Menyimpan riwayat login user |
| `SearchHistory` | Menyimpan riwayat pencarian user |
| `Contact` | Menyimpan feedback user dan balasan admin |
| `EmailOTP` | Menyimpan kode OTP verifikasi email |
| `AIRecommendation` | Model rekomendasi AI, belum aktif dipakai |
| `SavedSummary` | Model ringkasan tersimpan, belum aktif dipakai |

## 7. Route Halaman

| URL | Fungsi | Login |
| --- | --- | --- |
| `/` | Home dan pencarian buku | Tidak |
| `/ringkasan-ai/` | Membuat ringkasan buku dengan AI | Ya |
| `/popular-books/` | Daftar buku populer | Ya |
| `/favorites/` | Daftar favorit user | Ya |
| `/contact/` | Form feedback user | Ya |
| `/messages/` | Pesan user atau semua pesan admin | Ya |
| `/about/` | Halaman tentang aplikasi | Tidak |
| `/login/` | Login manual | Tidak |
| `/register/` | Register manual | Tidak |
| `/logout/` | Logout | Tidak |
| `/admin/` | Django Admin | Admin |

## 8. Route API

| URL | Method | Fungsi |
| --- | --- | --- |
| `/api/search/?q=<query>` | GET | Mencari buku dari OpenLibrary |
| `/api/popular/?limit=<n>` | GET | Mengambil buku populer |
| `/api/book-detail/?title=<judul>&key=<key>` | GET | Mengambil detail buku |
| `/api/favorite/toggle/` | POST | Tambah atau hapus favorit |

## 9. Alur Fitur Penting

### Pencarian Buku

1. User mengetik judul buku di home.
2. JavaScript memanggil `/api/search/`.
3. Backend mengambil data dari OpenLibrary.
4. Hasil buku ditampilkan sebagai kartu.

### Favorit Buku

1. User login.
2. User membuka detail buku.
3. User klik tambah favorit.
4. Data disimpan ke model `Wishlist`.

### Buku Populer

1. Backend menghitung jumlah wishlist per buku.
2. Buku dengan jumlah wishlist terbanyak ditampilkan sebagai buku populer.

### Ringkasan AI

1. User login dan membuka `/ringkasan-ai/`.
2. User memasukkan judul buku.
3. Backend memanggil Groq AI.
4. Hasil ringkasan, poin penting, dan target pembaca disimpan ke `Wishlist`.

### Feedback

1. User login dan mengirim feedback di `/contact/`.
2. Data disimpan ke model `Contact`.
3. Admin melihat pesan di `/messages/`.
4. Admin bisa membalas atau menghapus pesan.

## 10. Testing

Jalankan test:

```powershell
python manage.py test main
```

Test yang sudah ada:

- Register user.
- Login user.
- Validasi login salah.
- Validasi username duplikat.
- Akses halaman feedback untuk user.
- Redirect feedback untuk admin.
- Navbar feedback disembunyikan dari admin.

## 11. Catatan Penting Pengembangan

- Database aktif saat ini adalah MySQL, bukan SQLite.
- Register manual saat ini langsung mengaktifkan user, jadi OTP belum aktif pada alur register.
- Ringkasan AI memakai Groq, tetapi beberapa teks template masih menyebut Gemini atau DeepSeek.
- `AIRecommendation` dan `SavedSummary` sudah ada, tetapi belum dipakai oleh view aktif.
- `Wishlist` sebaiknya diberi unique constraint untuk kombinasi `user` dan `book_key`.
- Beberapa request ke OpenLibrary sebaiknya ditambah `timeout`.
- Untuk produksi, pindahkan `SECRET_KEY`, email, dan API key ke environment variable.

## 12. Perintah Cepat

```powershell
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
python manage.py test main
```
