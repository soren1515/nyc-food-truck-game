# 🚚 NYC Viral Food Truck

A mobile-first, browser-based business simulation and brand-building game where you design an iconic New York City food truck, choose your signature street dish, and build a 7-day culinary empire across the five boroughs.

---

## 🎮 Gameplay Overview

You start with **$1,200** in seed capital and **100 Hype** in the Garage. Over **7 in-game days**, your goal is to maximize net profit and viral fame by balancing neighborhood permit fees, ingredient prep batches, menu pricing, and FoodTok marketing.

### 1. Truck Customizer & Brand Builder (Garage)
* **Custom Brand Banner:** Name your truck (up to 20 characters) or tap **Randomize** for instant NYC street-food inspiration—rendered live on your truck's awning.
* **Body Paint & Wrap Decals:** Choose from 5 vibrant paint colors and 4 wrap styles (*Clean Gloss*, *Retro Stripes*, *NYC Taxi Checkerboard*, and *Hot Flames*). Bold wraps earn aesthetic bonuses in trendy neighborhoods like Williamsburg and Dumbo.
* **Giant Roof Toppers:** Mount an eye-catching 3D-style SVG topper (*Giant Taco*, *Boba Cup*, *Glazed Donut*, *Crown*, or *Flame Sign*).
* **Signature NYC Menu Items:**
  * 🌮 **Birria Tacos** — Cost: `$4` | Suggested Price: `$13`
  * 🧋 **Brown Sugar Boba** — Cost: `$2` | Suggested Price: `$8` *(receives heatwave demand boosts)*
  * 🍩 **Mochi Donuts** — Cost: `$3` | Suggested Price: `$10`
  * 🥖 **Chopped Cheese** — Cost: `$4` | Suggested Price: `$12`
  * 🍔 **Smash Burgers** — Cost: `$4` | Suggested Price: `$13`

### 2. Daily Prep & Strategy
Each morning brings a dynamic **NYC Weather & Trend Forecast** (e.g., *Sunny & Crisp*, *FoodTok Trend Alert*, *Rainy Rush*, *Tourist Surge*, *NYC Heatwave*) alongside key strategic decisions:
* **5 NYC Neighborhoods:**
  * 🎓 **Washington Sq. Park** (`$50` permit) — Budget-conscious students, high foot traffic.
  * 🧢 **Williamsburg** (`$85` permit) — Indie FoodTok crowd, rewards bold truck aesthetics.
  * 🌉 **Dumbo Waterfront** (`$95` permit) — Tourist-heavy, high photo appeal.
  * 🏢 **Midtown** (`$130` permit) — Massive lunch rush volume, moderate price tolerance.
  * 🛍️ **SoHo** (`$150` permit) — Luxury shoppers with the highest price tolerance.
* **Batch Prep & Spoilage:** Prep between `20` and `200` servings. Unsold servings spoil at the end of the shift, so over-prepping eats into your margins.
* **Menu Pricing:** Adjust prices from `$5` to `$22` with real-time customer sentiment feedback (*Steal!*, *Sweet Spot*, *Pricey*, *Outrageous!*).
* **Viral Marketing Boosts:** Optionally invest in **Street Flyers** (`-$40`) or a **FoodTok Creator** (`-$120`) to amplify foot traffic and viral clip odds.

### 3. Live Service Shift & 7-Day Finale
* Watch pedestrians walk past your truck, see floating `+$` sales popups, track your **Viral Hype Meter**, and read live **FoodTok Ticker** events (or tap **Skip to Wrap-Up** anytime).
* Review your itemized **Daily P&L Receipt** after every shift.
* Survive all 7 days to earn your final **Empire Rank**—from *Sidewalk Rookie* up to *NYC Street Food Legend*.

---

## 🛠️ Tech Stack & Architecture

* **Zero Dependencies:** Built 100% with vanilla HTML5, CSS3, and ES6+ JavaScript in a single self-contained file (`nyc_viral_food_truck.html`).
* **Responsive Mobile-First UI:** Designed around a `540px` max-width viewport with large touch-friendly controls (`48px–52px` minimum tap targets), custom range sliders, and sticky financial HUD badges.
* **Dynamic Vector Graphics:** Custom inline `<svg>` truck illustration with live pattern fills, color syncing, idle suspension animation, and swappable roof toppers.

---

## 🚀 How to Run & Share

1. **Play Locally:** Double-click `nyc_viral_food_truck.html` to open it directly in any modern desktop or mobile web browser (Chrome, Safari, Firefox, Edge)—no build step or local server required.
2. **Host Online:** Upload `nyc_viral_food_truck.html` (renamed to `index.html` if desired) to GitHub Pages, Netlify, Vercel, or any static web host to share a playable link.