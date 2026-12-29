# FitQuest — Gamified Fitness App + Laravel Admin Dashboard

A complete rebuild of the **DTQuiz v1.7 "42 Screens"** gamified app design as a **fitness challenge platform**:
13 fitness modes, guided workout challenges, form & fuel checks, live 1v1/group battles, tournaments,
fitness assessments, FitCoins wallet/store, premium plans, spin & win, referrals, achievements,
notifications, and all loading / empty / offline / error states — plus a Laravel REST API and admin dashboard.

## Structure

| Folder | Description |
| --- | --- |
| `mobile/` | React Native + Expo SDK 58 app (TypeScript, Expo Router, dark-purple/gold theme) |
| `backend/` | Laravel 12 REST API (`/api/v1`, Sanctum) + admin dashboard (`/admin`) |
| `SPEC.md` | Shared design system, screen inventory, game rules, and API contract |

## Quick start — Mobile (standalone demo)

The mobile app is **offline-first**: with no backend configured it uses a rich seeded fitness
dataset and persists your progress locally (AsyncStorage), so every game and challenge works out of the box.

```bash
cd mobile
npm install
npm start            # Expo Go / dev server
npm run android      # Android
npm run ios          # iOS (macOS)
npm run web          # Web preview
```

To connect to the Laravel backend:

```bash
cp .env.example .env
# edit EXPO_PUBLIC_API_URL to your Laravel /api/v1 base URL
```

Demo login: `rahul.sharma@fitquest.app` / `password` (or use OTP `1234`).
Demo profile: Rahul Sharma · 2,450 FitCoins · 5-day streak · rank #128.

## Quick start — Laravel backend + dashboard

Requires PHP 8.2+, Composer, and SQLite (or MySQL/Postgres).

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

- API base: `http://127.0.0.1:8000/api/v1`
- Admin dashboard: `http://127.0.0.1:8000/admin`
- Admin login: `admin@fitquest.app` / `password`
- Demo player: `rahul@fitquest.app` / `password`

When running the Android emulator, use `EXPO_PUBLIC_API_URL=http://10.0.2.2:8000/api/v1`.

## Feature map (42 screens)

- **Onboarding & Auth**: onboarding, goal setup, welcome back/login, signup, OTP login
- **Core**: home, contests, leaderboard, profile, categories, select level, select skill
- **Games**: contest details, interactive workout player (exercise timer + rep logging + form checks),
  well-done rewards, workout review, battle question, live battle arena, group battle room, battle result,
  lucky, tournaments & rounds, exam zone, assessment detail
- **Economy & Social**: wallet, coins store, premium, spin & win, refer & earn, achievements,
  battle room chat, notifications, edit profile, delete account
- **States**: offline, insufficient coins, watch-to-earn, contest completed, get-ready countdown,
  branded loading, empty states

All FitCoins mutations are authoritative on the Laravel server (DB transactions + unique reference keys);
in standalone demo mode the client applies the same rules locally.
# final-staging-
# Body-Reward
