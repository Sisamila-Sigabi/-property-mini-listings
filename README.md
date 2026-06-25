# Homes & Beyond – Property Mini-Listings

A Vue 3 single-page application for browsing short-term property rentals in Cape Town.  
Built for **Module 1 – Frontend Web Development, Exercise 03**.

---

## Screenshot

> C:\Users\Trainee\Desktop\property-mini-listings\Screenshot 2026-06-25 144304.png

---

## 🛠️ Tech Stack

- **Vue 3** (Options API) — `data()`, `computed`, `methods`, `props`, `emits`
- **Vite** — lightning-fast dev server & build tool
- **No router. No external UI libraries. No API calls.**

---

## ⚡ Getting Started

### Prerequisites

- Node.js **v18+** and npm installed

### Install & Run

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/property-mini-listings.git
cd property-mini-listings

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open **http://localhost:5173** in your browser.

### Build for Production

```bash
npm run build
npm run preview   # preview the production build locally
```

---

## 📁 Project Structure

```
property-mini-listings/
├── index.html
├── vite.config.js
├── package.json
└── src/
    ├── main.js
    ├── style.css              # Global tokens & reset
    ├── App.vue                # Root component — state, computed logic
    ├── data/
    │   └── properties.js      # Local property data array
    └── components/
        ├── AppHeader.vue      # Brand header + search + sort controls
        ├── PropertyCard.vue   # Individual listing card
        └── EmptyState.vue     # No-results fallback UI
```

---

## ✨ Features

| Feature               | Details                                                    |
| --------------------- | ---------------------------------------------------------- |
| Dynamic listings      | Rendered via `v-for` from a local data array               |
| Live search           | `v-model` bound search filters by title, location, or type |
| Price sort            | Dropdown — ascending or descending                         |
| Not Available ribbon  | `v-if` conditional badge on unavailable properties         |
| Bookmark / Favourites | Star toggle per card; filter to favourites only            |
| Persisted favourites  | Saved to `localStorage` — survive page refresh             |
| Animated transitions  | `<transition-group>` on card list for search/sort changes  |
| Responsive grid       | CSS `auto-fill` grid, works from mobile to widescreen      |
| Active listing count  | Header stat updates dynamically                            |

---

## 🧩 Vue Concepts Demonstrated

- `data()` — reactive state (search query, sort order, favourites)
- `computed` — `filteredProperties`, `availableCount`, `emptyMessage`
- `methods` — `toggleFavourite()`, `clearAll()`
- `props` & `emits` — component communication
- `v-model` — two-way binding for search and sort
- `v-for`, `v-if`, `v-bind`, `v-on` — template directives
- `<transition-group>` — animated list transitions

---

## 🚀 Stretch Goals Implemented

- ✅ Persist bookmarks in `localStorage`
- ✅ Animate card transitions during search and sorting
- ✅ Display total active listings dynamically in the header

---

## 📬 Submission

Submit your public GitHub repository link on the LMS before the daily deadline.

> Repository name: `property-mini-listings`
