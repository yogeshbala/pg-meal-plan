# Zero-Stove PG Weekly Meal Plan Website

A clean, mobile-friendly, single-file website for a zero-stove PG meal plan (egg boiler/steamer, mini omelette maker, and blender) with a 7:30 PM cutoff.

## Features
- **Auto-selected current day** (Mon–Fri customized + optional Sat/Sun sardines template)
- **Live 7:30 PM eating window countdown** & daily completion progress ring
- **Step-by-step zero-stove instructions** for every meal, shake, soak, and PG side
- **Dish & ingredient photos** (with automatic graceful gradient/icon fallbacks if offline or hotlink-blocked)
- **Built-in kitchen timers** with gentle Web Audio chime & floating active timer pill
- **Water tracker (4 L / 16 glasses)**, 15 km walk check, and midday sunlight check
- **Interactive boosts** on Wednesday (PG chicken + sattu) and Friday morning (optional 250 ml milk)
- **Sunday 20-minute dry prep checklist** & pouch matrix
- **Smart weekly grocery list** with search, sardine toggle, and one-tap "Copy Unchecked" for WhatsApp/Notes
- **Nutrition SVG bar chart**, light/dark mode, print/PDF support, and `localStorage` persistence

## Deploy Free on GitHub Pages (60 Seconds)
1. Create a new **Public** repository on GitHub (e.g., `pg-meal-plan`).
2. Upload `index.html`, `README.md`, and `.nojekyll`.
3. Go to **Settings → Pages**.
4. Under **Build and deployment / Source**, select **Deploy from a branch** → `main` → `/ (root)` → **Save**.
5. Wait ~1 minute and open `https://<your-username>.github.io/pg-meal-plan/`.

## Customizing Your Menu
Open `index.html` in GitHub's editor, find `window.PLAN_DATA`, edit any meal item/weight/tip, and commit.
