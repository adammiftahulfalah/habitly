# 🌱 Habitly

> Habit tracker sederhana untuk membangun kebiasaan baik, satu hari dalam satu waktu.

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-3-FB70A9)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?logo=tailwindcss&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

Habitly membantu kamu mencatat kebiasaan harian, memantau streak, dan melihat progres lewat heatmap bergaya GitHub. Dibuat sebagai proyek belajar sekaligus portofolio dengan ekosistem Laravel modern.

## 📸 Tampilan

> Tambahkan screenshot atau GIF demo di sini setelah UI selesai.

| Dashboard | Daftar Habit | Heatmap |
|---|---|---|
| ![dashboard](docs/screenshots/dashboard.png) | ![habits](docs/screenshots/habits.png) | ![heatmap](docs/screenshots/heatmap.png) |

## ✨ Fitur

**MVP**
- [x] Registrasi dan login
- [ ] CRUD kebiasaan (nama, deskripsi, warna, frekuensi)
- [ ] Centang harian (check-in) dengan satu klik
- [ ] Streak saat ini dan streak terpanjang
- [ ] Heatmap kontribusi per kebiasaan
- [ ] Dashboard ringkas (total habit, selesai hari ini, persentase)

**Rencana berikutnya**
- [ ] Pengingat lewat email/notifikasi
- [ ] Target mingguan dan kategori
- [ ] Ringkasan mingguan dengan AI
- [ ] Dark mode
- [ ] Export data ke CSV

## 🛠️ Tech Stack

| Bagian | Teknologi |
|---|---|
| Backend | Laravel, PHP 8.3 |
| Frontend | Livewire, Tailwind CSS, Alpine.js |
| Database | MySQL / SQLite |
| Testing | Pest |
| CI | GitHub Actions |

## 🚀 Instalasi

### Prasyarat
- PHP >= 8.3
- Composer
- Node.js >= 20 dan npm
- MySQL atau SQLite

### Langkah

```bash
# 1. Clone repository
git clone https://github.com/adammiftahulfalah/habitly.git
cd habitly

# 2. Install dependency
composer install
npm install

# 3. Salin konfigurasi environment
cp .env.example .env
php artisan key:generate

# 4. Atur database di file .env, lalu jalankan migrasi
php artisan migrate --seed

# 5. Jalankan aplikasi
npm run dev
php artisan serve
```

Buka `http://localhost:8000` di browser.

> Jika memakai SQLite, buat file database dulu: `touch database/database.sqlite`, lalu set `DB_CONNECTION=sqlite` di `.env`.

## 🗄️ Skema Database

```
users (bawaan Laravel)
  └── habits
        ├── id, user_id, name, description
        ├── color, frequency (daily/weekly)
        ├── is_archived
        └── habit_logs
              ├── id, habit_id
              ├── completed_on (unique per habit_id)
              └── note
```

## 🧪 Testing

```bash
php artisan test
# atau
./vendor/bin/pest
```

## 📁 Struktur Proyek

```
app/
├── Livewire/Habits/   # Index, Form, Stats
├── Models/            # Habit, HabitLog
├── Policies/          # HabitPolicy
└── Services/          # StreakCalculator
tests/Feature/         # HabitCrud, HabitCheckIn, StreakCalculator
```

## 🗺️ Roadmap

Progres pengerjaan dilacak lewat [Issues](../../issues) dan [Projects](../../projects) di repository ini.

## 🤝 Kontribusi

Kontribusi, saran, dan laporan bug sangat diterima.

1. Fork repository ini
2. Buat branch baru: `git checkout -b feat/nama-fitur`
3. Commit perubahan: `git commit -m "feat: tambah fitur X"`
4. Push ke branch: `git push origin feat/nama-fitur`
5. Buka Pull Request

Gunakan format commit [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).

## 📄 Lisensi

Dirilis di bawah lisensi [MIT](LICENSE).

## 👤 Penulis

**Adam Miftahul Falah**

- GitHub: [@adammiftahulfalah](https://github.com/adammiftahulfalah)
- LinkedIn: [Adam Miftahul Falah](https://www.linkedin.com/in/adam-miftahul-falah-00789a33b)

---

⭐ Kalau proyek ini bermanfaat, jangan lupa kasih bintang!
