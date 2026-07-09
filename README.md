# 📚 e-Rapor Modern – Frontend Static HTML

> Sistem Manajemen Rapor Digital berbasis Laravel 11 + Tailwind CSS + Livewire 3
> Warna dasar: **Hijau (#16a34a)** & **Orange (#ea580c)** · Dark Mode · Responsif

---

## 📁 Struktur File Frontend

```
erapor/
├── index.html                  ← Halaman Login (multi-role)
├── dashboard.html              ← Dashboard utama + ApexCharts
├── master-tahunajaran.html     ← Master Tahun Ajaran
├── master-kelas.html           ← Master Kelas (Grid + List view)
├── master-siswa.html           ← Master Siswa (CRUD + filter)
├── master-guru.html            ← Master Guru (CRUD + filter)
├── master-mapel.html           ← Master Mata Pelajaran (KKM)
├── input-nilai.html            ← Input Nilai (hitung otomatis)
├── rekap-nilai.html            ← Rekap Nilai + chart
├── cetak-rapor.html            ← Preview & Cetak Rapor PDF
├── export-excel.html           ← Export Excel (Laravel Excel)
├── users.html                  ← Manajemen User + Permission
├── log-aktivitas.html          ← Log Aktivitas sistem
└── backup.html                 ← Backup & Restore Database
```

---

## 🖥️ Cara Buka Frontend (Static HTML)

Cukup buka file `index.html` di browser, atau jalankan server lokal:
```bash
# Python
python3 -m http.server 8000

# Node.js (npx)
npx serve .

# PHP
php -S localhost:8000
```
Lalu akses: `http://localhost:8000`

---

## 🚀 Instalasi Laravel (Backend)

### 1. Kebutuhan Server
```
PHP >= 8.2
MySQL >= 8.0
Node.js >= 18
Composer >= 2.x
Redis (untuk Reverb/queues)
wkhtmltopdf (untuk Browsershot PDF)
```

### 2. Clone & Install
```bash
git clone https://github.com/youruser/erapor.git
cd erapor

# Install PHP dependencies
composer install

# Install Node dependencies
npm install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 3. Konfigurasi `.env`
```env
APP_NAME="e-Rapor Modern"
APP_URL=https://erapor.sekolahku.sch.id

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=erapor_db
DB_USERNAME=erapor_user
DB_PASSWORD=rahasia_password

# Redis (untuk queue & broadcasting)
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# Queue
QUEUE_CONNECTION=redis

# Broadcasting (Reverb)
BROADCAST_DRIVER=reverb
REVERB_APP_ID=my-app-id
REVERB_APP_KEY=my-app-key
REVERB_APP_SECRET=my-app-secret
REVERB_HOST=localhost
REVERB_PORT=8080

# Mail (notifikasi)
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=noreply@sekolahku.sch.id
MAIL_PASSWORD=app_password
MAIL_FROM_ADDRESS=noreply@sekolahku.sch.id
MAIL_FROM_NAME="e-Rapor Modern"

# Browsershot / Puppeteer
BROWSERSHOT_NODE_BINARY=/usr/bin/node
BROWSERSHOT_NPM_BINARY=/usr/bin/npm
```

### 4. Migrate & Seed Database
```bash
# Buat database
mysql -u root -p -e "CREATE DATABASE erapor_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# Jalankan migrasi
php artisan migrate

# Seed data awal (admin, role, permission)
php artisan db:seed

# Atau fresh install
php artisan migrate:fresh --seed
```

### 5. Install Package Utama
```bash
# Spatie Permission (multi-role)
composer require spatie/laravel-permission

# Livewire 3
composer require livewire/livewire

# Laravel Excel
composer require maatwebsite/excel

# Browsershot (cetak PDF)
composer require spatie/browsershot
npm install puppeteer

# Activity Log
composer require spatie/laravel-activitylog

# Laravel Reverb (real-time)
php artisan install:broadcasting
composer require laravel/reverb

# Laravel Backup
composer require spatie/laravel-backup

# Publish configs
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"
php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider"
php artisan vendor:publish --tag="reverb-config"
```

### 6. Build Assets
```bash
# Development
npm run dev

# Production
npm run build
```

### 7. Jalankan Semua Service
```bash
# Terminal 1: Web server
php artisan serve

# Terminal 2: Queue worker (notifikasi, export, backup)
php artisan queue:work --queue=default,exports,notifications

# Terminal 3: Reverb WebSocket server (notifikasi real-time)
php artisan reverb:start

# Terminal 4: Schedule (backup otomatis, dll)
php artisan schedule:work
```

---

## 📦 Struktur Migrasi (Urutan)

```
migrations/
├── create_users_table.php
├── create_roles_permissions_tables.php   ← Spatie
├── create_tahun_ajaran_table.php
├── create_kelas_table.php
├── create_siswa_table.php
├── create_guru_table.php
├── create_mata_pelajaran_table.php
├── create_nilai_table.php                ← harian, UTS, UAS, final
├── create_absensi_table.php
├── create_catatan_wali_table.php
└── create_activity_log_table.php         ← Spatie
```

---

## 🏗️ Struktur Livewire Components

```
app/Livewire/
├── Auth/
│   └── Login.php
├── Dashboard/
│   └── DashboardIndex.php
├── Master/
│   ├── TahunAjaran/TahunAjaranIndex.php
│   ├── Kelas/KelasIndex.php
│   ├── Siswa/SiswaIndex.php
│   ├── Guru/GuruIndex.php
│   └── Mapel/MapelIndex.php
├── Nilai/
│   ├── InputNilai.php
│   └── RekapNilai.php
├── Rapor/
│   ├── CetakRapor.php
│   └── ExportExcel.php
└── Sistem/
    ├── Users/UserIndex.php
    ├── LogAktivitas.php
    └── Backup.php
```

---

## 🎨 Migrasi Blade Template

Cara mengkonversi HTML static ke Blade Livewire:

```blade
{{-- resources/views/components/layouts/app.blade.php --}}
<!DOCTYPE html>
<html lang="id" x-data="{ darkMode: false }" :class="{ 'dark': darkMode }">
<head>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
    @livewireStyles
</head>
<body class="bg-[var(--bg)]">
    @include('components.sidebar')
    <div id="main" class="ml-[260px]">
        @include('components.topbar')
        <main class="p-6">
            {{ $slot }}
        </main>
    </div>
    @livewireScripts
    @stack('scripts')
</body>
</html>
```

### Contoh Livewire Component (Input Nilai):
```php
// app/Livewire/Nilai/InputNilai.php
namespace App\Livewire\Nilai;

use Livewire\Component;
use App\Models\Nilai;
use App\Models\Siswa;

class InputNilai extends Component
{
    public $kelas_id, $mapel_id, $semester;
    public $nilaiData = [];

    // Formula: (rata_harian × 0.2) + (uts × 0.3) + (uas × 0.5)
    public function hitungNilaiAkhir($siswaId): float
    {
        $n = $this->nilaiData[$siswaId];
        $harian = array_filter([$n['h1'],$n['h2'],$n['h3'],$n['h4']]);
        $rataHarian = count($harian) ? array_sum($harian)/count($harian) : 0;
        return round(($rataHarian * 0.2) + ($n['uts'] * 0.3) + ($n['uas'] * 0.5), 1);
    }

    public function simpan()
    {
        foreach ($this->nilaiData as $siswaId => $nilai) {
            Nilai::updateOrCreate(
                ['siswa_id' => $siswaId, 'mapel_id' => $this->mapel_id],
                array_merge($nilai, ['nilai_akhir' => $this->hitungNilaiAkhir($siswaId)])
            );
        }
        $this->dispatch('nilai-disimpan');
        session()->flash('success', 'Nilai berhasil disimpan!');
    }

    public function render()
    {
        return view('livewire.nilai.input-nilai');
    }
}
```

---

## 🔐 Setup Role & Permission (Spatie)

```php
// database/seeders/RolePermissionSeeder.php
use Spatie\Permission\Models\Role;
use Spatie\Permission\Models\Permission;

$permissions = [
    'dashboard.view', 'siswa.view', 'siswa.manage',
    'guru.manage', 'mapel.manage',
    'nilai.input', 'nilai.view', 'nilai.manage',
    'rapor.view', 'rapor.cetak',
    'users.manage', 'backup.manage', 'log.view',
];

foreach ($permissions as $perm) {
    Permission::create(['name' => $perm]);
}

$roles = [
    'Admin'      => $permissions,  // semua akses
    'Guru'       => ['dashboard.view','nilai.input','nilai.view','rapor.view'],
    'Wali Kelas' => ['dashboard.view','siswa.view','nilai.view','rapor.cetak'],
    'Orang Tua'  => ['rapor.view'],
];

foreach ($roles as $roleName => $perms) {
    $role = Role::create(['name' => $roleName]);
    $role->givePermissionTo($perms);
}
```

---

## 📄 Cetak Rapor PDF (Browsershot)

```php
// app/Jobs/GenerateRaporPDF.php
use Spatie\Browsershot\Browsershot;

public function handle()
{
    $html = view('rapor.template-k13', [
        'siswa'  => $this->siswa,
        'nilai'  => $this->nilaiData,
        'ta'     => $this->tahunAjaran,
    ])->render();

    Browsershot::html($html)
        ->format('A4')
        ->margins(15, 15, 15, 15)
        ->showBackground()
        ->save(storage_path("app/rapor/rapor_{$this->siswa->nis}.pdf"));
}
```

---

## 📊 Export Excel (Laravel Excel)

```php
// app/Exports/RekapNilaiExport.php
use Maatwebsite\Excel\Concerns\FromCollection;
use Maatwebsite\Excel\Concerns\WithHeadings;
use Maatwebsite\Excel\Concerns\WithStyles;

class RekapNilaiExport implements FromCollection, WithHeadings, WithStyles
{
    public function headings(): array
    {
        return ['No','NIS','Nama','MTK','IPA','IPS','B.IND','B.ING','Rata-rata','Predikat','Rank'];
    }

    public function styles(Worksheet $sheet): array
    {
        return [
            1 => ['font' => ['bold' => true], 'fill' => ['fillType' => Fill::FILL_SOLID, 'startColor' => ['rgb' => 'D1FAE5']]],
        ];
    }
}
```

---

## 🔔 Notifikasi Real-time (Reverb)

```php
// app/Events/NilaiDipublikasi.php
use Illuminate\Broadcasting\Channel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;

class NilaiDipublikasi implements ShouldBroadcast
{
    public function broadcastOn(): Channel
    {
        return new Channel('notifikasi');
    }

    public function broadcastWith(): array
    {
        return ['message' => "Nilai kelas {$this->kelas} telah dipublikasi"];
    }
}
```

---

## 🌐 Deploy ke VPS (Ubuntu 22.04)

### 1. Persiapan Server
```bash
# Update & install dependencies
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx mysql-server php8.2-fpm php8.2-mysql \
    php8.2-redis php8.2-mbstring php8.2-xml php8.2-curl \
    php8.2-gd php8.2-zip redis-server nodejs npm supervisor

# Install Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# Install wkhtmltopdf (untuk Browsershot)
sudo apt install -y wkhtmltopdf
npm install -g puppeteer
```

### 2. Setup Nginx
```nginx
# /etc/nginx/sites-available/erapor
server {
    listen 80;
    server_name erapor.sekolahku.sch.id;
    root /var/www/erapor/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # WebSocket proxy untuk Reverb
    location /app {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
    }
}
```

### 3. Setup Supervisor (Queue + Reverb)
```ini
# /etc/supervisor/conf.d/erapor-worker.conf
[program:erapor-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/erapor/artisan queue:work redis --sleep=3 --tries=3
autostart=true
autorestart=true
numprocs=2
user=www-data

[program:erapor-reverb]
command=php /var/www/erapor/artisan reverb:start
autostart=true
autorestart=true
user=www-data
```

### 4. Setup SSL (Let's Encrypt)
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d erapor.sekolahku.sch.id
```

### 5. Cron Job (Backup & Schedule)
```bash
# crontab -e
* * * * * cd /var/www/erapor && php artisan schedule:run >> /dev/null 2>&1
```

### 6. Permission & Deploy
```bash
cd /var/www/erapor
composer install --optimize-autoloader --no-dev
npm run build
php artisan migrate --force
php artisan db:seed --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan storage:link

sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

---

## 🗂️ Daftar Halaman Frontend

| Halaman | File | Fitur Utama |
|---------|------|-------------|
| Login | `index.html` | Multi-role selector, dark mode |
| Dashboard | `dashboard.html` | 4 stat cards, 3 ApexCharts, ranking |
| Tahun Ajaran | `master-tahunajaran.html` | Progress bar, CRUD semester |
| Kelas | `master-kelas.html` | Grid/List view, toggle tampilan |
| Siswa | `master-siswa.html` | Filter, paginate, CRUD modal |
| Guru | `master-guru.html` | Filter mapel/status, CRUD |
| Mapel | `master-mapel.html` | Cards + tabel, KKM per mapel |
| Input Nilai | `input-nilai.html` | Hitung otomatis, auto-fill demo |
| Rekap Nilai | `rekap-nilai.html` | Tabel multi-kolom + chart |
| Cetak Rapor | `cetak-rapor.html` | Preview rapor real, print CSS |
| Export Excel | `export-excel.html` | 6 tipe export, progress bar |
| Users | `users.html` | Role card, permission matrix |
| Log Aktivitas | `log-aktivitas.html` | Filter chip, timeline, paginate |
| Backup | `backup.html` | Progress animasi, riwayat file |

---

## 🧩 Formula Nilai

```
Nilai Akhir = (Rata-rata Harian × 20%) + (UTS × 30%) + (UAS × 50%)

Predikat:
  A (Sangat Baik) : 86 – 100
  B (Baik)        : 71 – 85
  C (Cukup)       : 56 – 70
  D (Kurang)      : 0  – 55
```

---

## 📞 Support

- **Email**: support@erapor.id
- **Dokumentasi**: https://docs.erapor.id
- **WhatsApp**: +62 812-xxxx-xxxx

---

*© 2024 e-Rapor Modern · Laravel 11 + Livewire 3 + Tailwind CSS*
