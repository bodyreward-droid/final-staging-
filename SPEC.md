# FitQuest — Product & Technical Spec

Reference image: DTQuiz v1.7 "42 Screens" showcase (dark purple + gold gamified quiz app).
This project reimplements the same screen inventory, navigation structure, and visual design language
as a **fitness challenge app**, backed by a **Laravel API + admin dashboard**.

## Branding

- App name: **FitQuest**
- Currency: **FitCoins** (replaces DTCoins)
- Tagline: "Play 13 fitness modes"
- Demo user: Rahul Sharma (`RS`), 2,450 FitCoins, rank #128, 7-day streak

## Visual system (taken from reference image)

- Canvas: deep purple-black `#0E0520` / `#16082E`
- Elevated surface: `#241146`, card `#2D1654`, border `#432373`
- Primary purple: `#7B3FE4`, bright purple `#9B5CFF`
- Gold / coins: `#F5C542`, amber `#FF9F1C`
- Accent energy coral (fitness intensity): `#FF5C8A`; success lime `#B4FF39`
- Text: `#FFFFFF`, muted `#B9A8D4`, faint `#7C6A9E`
- Rounded cards 18–24px, pill buttons, subtle purple radial glows, gold coin chips in headers,
  bottom tab bar with 5 tabs and a raised center "Play" button.

## Screen inventory (maps 1:1 to the 42 screens in the image)

### Onboarding & Auth
1. `onboarding` — "FitQuest / Play 13 fitness modes", Next
2. `onboarding-goal` — "Create your fitness profile" (goal, level, weekly target)
3. `login` — "Welcome back", email + password
4. `signup` — "Create your account"
5. `otp` — OTP login, "Send OTP" / verify

### Core
6. `home` — "Hi, Rahul", FitCoins pill, streak, Daily Challenge, General Workouts, Fitness Contests, mode grid
7. `contests` — Featured contests ("Sunrise Sweat Sunday", "Step Marathon")
8. `leaderboard` — Weekly/All-time, ranks, points, FitCoins
9. `coins` — FitCoins balance, "Day 5 of 7" daily streak rewards, Free / Lucky
10. `profile` — Rahul Sharma, RS, stats, Account, Premium, Edit Profile
11. `select-category` — Strength, Cardio, Core, Mobility, Yoga, Nutrition, Recovery
12. `select-level` — "3 of 16 levels" (Beginner → Elite), unlock with FitCoins
13. `select-skill` — Focus areas (Endurance, Balance, Power, Flexibility, Form)

### Challenges & Assessments
14. `contest-details` — "How it works", entry fee, duration, "Pay & Play Now"
15. `play` — Active workout step: exercise title, rep/target, timer, form tip, "Complete Set" / "Next"
16. `well-done` — "+50 FitCoins", "Collect & Next Level", "Review Workout"
17. `review` — Review completed sets & form choices, correct/incorrect, rewards
18. `battle-question` — 1v1 live workout duel turn ("Which form is correct?" / "Complete 20 squats")
19. `live-battle` — "Live Battle Arena", create room / "No opponent yet? may be later"
20. `battle-room` — "Group Battle Room", code `FQ7K2P`, joined players, countdown, "Start Battle"
21. `battle-result` — "You Won!", 80–60 score, +18 FitCoins, Battle History, Play Again
22. `lucky` — "Try Your Luck", free daily spin
23. `tournaments` — "Step Championship", "Core Cup", "Monsoon 10K", prize pools, Join Tournament, View Rounds
24. `exam-zone` — Fitness assessments ("Mock Test", "Check Score", score reports)
25. `banking` — "Banking Aptitude" → "Cardio Aptitude" (82%, endurance test)
26. `wallet` — Balance, transaction history, Redeem Now
27. `coins-store` — 500 / 5,000 / 12,000 FitCoins packs, Paytm/UPI, Redeem Now
28. `premium` — FitQuest Premium, ₹199 / 30 days, benefits, Buy Premium

### Rewards, Social & Edge States
29. `spin` — "Spin and Win", free daily spin, prize wheel
30. `refer` — "Refer Your Friend / Earn Reward", code `FQ-RAHUL9`, SHARE, your invites
31. `achievements` — "6 of 9 badges" unlocked, badge grid
32. `notifications` — Inbox with read/unread and claim actions
33. `offline` — "You're offline / Check your Wi-Fi or data", Retry
34. `insufficient-coins` — "Not enough FitCoins", Buy Coins, Try again
35. `edit-profile` — Name, handle, email, phone, city, bio, Save
36. `chat` — Battle room chat ("Chee...", "send")
37. `watch-ad` — "WATCH" rewarded video (double coins / free spin)
38. `delete-account` — "Delete Your Account" confirmation
39. `contest-completed` — "Contest Completed", wait until timer ends, winners announced
40. `get-ready` — Pre-workout countdown ("Get Ready!", 3-2-1)
41. `loading` — Branded splash/loader
42. `empty` — Empty-state component (no battles / no notifications / no joined tournaments)

## Game rules ( fitness-first )

- **Workout challenges** are step-based: each step is an exercise block (name, target reps or seconds,
  rest, form tip, muscle group, optional image/illustration). Users tap "Complete Set" (or log reps),
  and the app records completion + elapsed time + calory estimate, awarding FitCoins and XP.
- **Form & Fuel rounds** are multiple-choice with 4 options (e.g., "Which squat form protects your knees?",
  "Which pre-workout fuel is best?"), answer review with explanation.
- **Battles** are 1v1 or group duels: same challenge, score = completed steps + form accuracy + speed;
  winner takes coin pool.
- **Tournaments** have entry fee, multiple rounds, prize pool, standings, and completion state.
- **Assessments (Exam Zone)** score a timed fitness test and generate a report.
- **Economy**: Earn FitCoins from challenges, streaks, spin, referrals, achievements; spend on level unlocks,
  contest/battle/tournament entry, coin packs, premium. Server is authoritative for all coin mutations.

## API contract (`/api/v1`, JSON, Sanctum bearer token)

Auth
- `POST /auth/register` `{name,email,password,goal,level}`
- `POST /auth/login` `{email,password}`
- `POST /auth/send-otp` `{email}` / `POST /auth/verify-otp` `{email,otp}`
- `POST /auth/logout`, `GET /auth/me`, `PATCH /auth/profile`, `DELETE /auth/account`

Catalog
- `GET /catalog/categories`, `GET /catalog/modes`, `GET /catalog/challenges?category=&level=&mode=&search=`
- `GET /catalog/challenges/{slug}` (with steps/rounds), `GET /catalog/levels`, `GET /catalog/skills`
- `GET /catalog/home` (aggregated dashboard payload), `GET /catalog/config`

Challenges
- `POST /challenges/{challenge}/attempts` → `{attempt_id, steps, started_at}`
- `POST /challenges/attempts/{attempt}/steps` `{step_id, completed_reps, seconds, choice_id?}`
- `POST /challenges/attempts/{attempt}/finish` → `{score, coins_earned, xp, accuracy, review}`
- `GET /challenges/attempts/{attempt}` (review), `GET /challenges/attempts` (history)

Battles & Tournaments
- `GET /battles`, `POST /battles/rooms` `{challenge_id, type, entry_fee}`, `POST /battles/rooms/{room}/join` `{code}`,
  `POST /battles/rooms/{room}/start`, `POST /battles/rooms/{room}/submit` `{score, accuracy, duration_seconds}`,
  `GET /battles/rooms/{room}`, `GET /battles/history`, `GET /battles/{battle}/result`
- `GET /tournaments`, `GET /tournaments/{tournament}`, `POST /tournaments/{tournament}/join`,
  `GET /tournaments/{tournament}/rounds`, `GET /tournaments/{tournament}/standings`
- `GET /assessments`, `GET /assessments/{assessment}`, `POST /assessments/{assessment}/submit`

Social & Economy
- `GET /leaderboard?period=weekly|all_time&category=`
- `GET /wallet` `{balance, transactions}`, `GET /wallet/packages`, `POST /wallet/purchase` `{package_id, method}`,
  `POST /wallet/redeem` `{amount, method, account}`
- `GET /premium/plans`, `POST /premium/subscribe` `{plan_id}`
- `GET /rewards/spin`, `POST /rewards/spin`, `GET /rewards/daily-streak`, `POST /rewards/daily-streak/claim`
- `GET /rewards/achievements`, `GET /rewards/referrals`, `GET /notifications`, `POST /notifications/{id}/read`
- `GET /chat/{room}`, `POST /chat/{room}` `{message}`

## Laravel dashboard (`/admin`)

- Admin login (users with `role = admin`, Sanctum web session)
- Overview: active users, challenges played, FitCoins in circulation, battles, tournaments, revenue,
  retention chart data, recent activity
- CRUD: Challenge Categories, Fitness Modes, Challenges + Exercise Steps / Form Questions, Levels,
  Coin Packages, Premium Plans, Achievements/Badges, Spin Prizes, Notifications
- Management: Users (balance adjust, ban, role), Battles (monitor), Tournaments (rounds, winners),
  Wallet Transactions & Redemptions (approve/reject), Reported Content
- Settings: reward amounts, streak bonus, entry fee limits, maintenance flag
- Consistent dark-purple/gold visual theme matching the mobile app (Blade + Tailwind CDN, no extra PHP deps).

## Repository layout

```
/ (workspace root)
  SPEC.md
  README.md
  mobile/        Expo React Native TypeScript app (Expo Router)
  backend/       Laravel 12 API + Blade admin dashboard
```
