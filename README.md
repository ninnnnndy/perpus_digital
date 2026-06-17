# Sistem Informasi Perpustakaan Digital

## Deskripsi
Sistem Informasi Perpustakaan Digital adalah aplikasi berbasis web untuk mengelola aktivitas perpustakaan secara terkomputerisasi. Dibangun dengan **Laravel 13** dan **Filament 5**.

## ERD Database

![ERD Perpustakaan Digital](erd-perpus.png)

## FlowChart

![FlowChart Perpustakaan Digital](flowchart.png)

## Fitur Utama

### 👑 Admin
- Dashboard Statistik
- Manajemen Buku (CRUD)
- Manajemen Kategori
- Manajemen Anggota
- Manajemen User
- Transaksi Peminjaman & Pengembalian
- Monitoring Stok Buku

### 👤 Petugas
- Dashboard Statistik
- Lihat Data Buku & Anggota
- Input Peminjaman & Pengembalian
- Riwayat Transaksi

### 📖 Member
- Dashboard Pribadi
- Katalog Buku
- Riwayat Peminjaman

### Struktur Database (6 Tabel Utama)

| Tabel | Keterangan |
|-------|------------|
| **users** | Admin, Petugas, Member |
| **categories** | Kategori Buku |
| **books** | Data Buku |
| **members** | Data Anggota |
| **borrowings** | Transaksi Peminjaman |
| **borrowing_details** | Detail Peminjaman |

## Teknologi

- **Framework**: Laravel 13
- **Admin Panel**: Filament 5
- **Database**: MySQL
- **PHP**: 8.4+
- **Package**: Composer, Node.js, NPM

## Instalasi

```bash
# 1. Clone project
git clone [repository-url]
cd perpustakaan-digital

# 2. Install dependencies
composer install
npm install

# 3. Setup environment
cp .env.example .env
php artisan key:generate

# 4. Konfigurasi database di .env
DB_DATABASE=db_perpus
DB_USERNAME=root
DB_PASSWORD=

# 5. Migrasi database
php artisan migrate --seed

# 6. Build assets
npm run build

# 7. Jalankan server
php artisan serve
```

## Akun Demo

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@perpustakaan.com | password |
| Petugas | petugas@perpustakaan.com | password |
| Member | ahmad@member.com | password |

## Akses URL

| Halaman | URL |
|---------|-----|
| Login Admin/Petugas | `/admin/login` |
| Login Member | `/member/login` |
| Dashboard Admin | `/admin` |
| Dashboard Member | `/member` |


## Fitur Member

- ✅ Dashboard Statistik Pribadi
- ✅ Katalog Buku (Cari & Filter)
- ✅ Riwayat Peminjaman
- ✅ Status Peminjaman Aktif

## Fitur Admin

- ✅ CRUD Buku & Kategori
- ✅ CRUD Anggota
- ✅ CRUD User
- ✅ Transaksi Peminjaman
- ✅ Monitoring Stok
- ✅ Dashboard Statistik

## Troubleshooting

```bash
# Clear cache
php artisan cache:clear
php artisan config:clear
php artisan view:clear
php artisan route:clear

# Reset database
php artisan migrate:fresh --seed
```

## License

MIT

---

**Dibuat dengan ❤️ untuk Perpustakaan Digital**
