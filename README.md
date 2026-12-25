# Zero-Stove PG 7-Day Meal Plan Website + Nightly ntfy Reminders

A mobile-friendly, single-file website for a locked **Monday–Sunday** zero-stove PG meal plan (egg boiler/steamer, mini omelette maker, and blender) with a strict **7:30 PM cutoff**, plus an automated **9:00 PM IST `ntfy` GitHub Actions reminder**.

## What's Inside
- `index.html` — complete standalone app (auto-opens to today, 7-day step-by-step meals, verified photos w/ graceful fallbacks, live eating window countdown, built-in kitchen timers, Sunday 20-min dry prep, 7-day pouch matrix, smart searchable grocery checklist, 7-day live nutrition chart, dark/light mode, print/PDF, and `localStorage` persistence)
- `.github/workflows/nightly-ntfy.yml` — sends tonight's exact soaking & prep checklist to your phone via `ntfy` every night around **9:00 PM IST (`15:30 UTC`)**
- `.nojekyll` — ensures GitHub Pages serves static files directly
- `README.md` — setup instructions

## Locked 7-Day Snapshot (~1,697 kcal | ~82 g P | ~35 g F avg)
- **Mon–Fri:** 3 weekday slots only (Morning, Lunch, 6:45–7:30 PM office watermelon + sprouts; no 4:30 PM routine)
- **Saturday:** PG dosa + DIY steamed tomato-onion-red chilli chutney • 1 full 185 g tin sardines in brine (or toggle 2 extra eggs) • PG spinach sabzi + 2-egg omelette + sesame chaas (~1,974 kcal | ~100 g P)
- **Sunday:** 2 eggs + 40 g rolled oats & milk • 4 small pcs PG chicken + sweet potato • 2-egg omelette + power sesame-flax sattu chaas + white guava (or toggle 2nd sardine tin) (~1,818 kcal | ~96 g P)
- **Weekly Eggs:** 23 own eggs + 3 PG eggs = 26 total (one 30-egg tray covers the full week with 7 spares)

## Deploy Free on GitHub Pages
```bash
git init
git add index.html README.md .nojekyll .github/workflows/nightly-ntfy.yml
git commit -m "Update 7-day PG meal plan + nightly ntfy reminders"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/pg-meal-plan.git
git push -u origin main
```
1. Open **Settings → Pages** → choose **Deploy from a branch** → `main` / `(root)` → **Save**.
2. Open your live link on your phone and tap **Add to Home Screen**.

*(Note: GitHub's drag-and-drop web uploader skips hidden folders like `.github/` — either push via Git above, or add `.github/workflows/nightly-ntfy.yml` manually with **Add file → Create new file**.)*

## Enable 9:00 PM IST `ntfy` Notifications
1. In the **`ntfy`** app, subscribe to a long random topic name (treat it like a password).
2. In your GitHub repo: **Settings → Secrets and variables → Actions → New repository secret**:
   - Name: `NTFY_TOPIC` → Value: your random topic name (just the name, not the URL)
   - Optional Name: `SITE_URL` → Value: `https://YOUR-USERNAME.github.io/pg-meal-plan/`
3. Test immediately: **Actions → Nightly PG Prep ntfy Reminder → Run workflow**.

*Caveats:* GitHub Actions scheduled crons can drift ~10–30 min during busy UTC windows, and public repos pause scheduled workflows after 60 days without commits (one click re-enables).

## Customizing Meals Later
Open `index.html` in GitHub's editor, find `window.PLAN_DATA`, edit any weight/meal/tip, and commit.
