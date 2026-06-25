<template>
  <header class="header">
    <div class="header__brand">
      <span class="header__logo">⌂</span>
      <div>
        <h1 class="header__title">Homes <em>&amp;</em> Beyond</h1>
        <p class="header__tagline">Short-term rentals · Cape Town</p>
      </div>
    </div>

    <div class="header__stats">
      <div class="stat">
        <span class="stat__num">{{ totalCount }}</span>
        <span class="stat__label">Total Listings</span>
      </div>
      <div class="stat stat--accent">
        <span class="stat__num">{{ availableCount }}</span>
        <span class="stat__label">Available Now</span>
      </div>
    </div>
  </header>

  <div class="controls">
    <div class="search-wrap">
      <span class="search-icon">🔍</span>
      <input
        class="search-input"
        type="text"
        placeholder="Search by name or location…"
        :value="modelValue"
        @input="$emit('update:modelValue', $event.target.value)"
      />
      <button
        v-if="modelValue"
        class="search-clear"
        @click="$emit('update:modelValue', '')"
        aria-label="Clear search"
      >✕</button>
    </div>

    <div class="filter-row">
      <select class="sort-select" :value="sortOrder" @change="$emit('update:sortOrder', $event.target.value)">
        <option value="">Sort by Price</option>
        <option value="asc">Price: Low → High</option>
        <option value="desc">Price: High → Low</option>
      </select>

      <button
        class="filter-btn"
        :class="{ active: showFavourites }"
        @click="$emit('toggle-favourites')"
      >
        {{ showFavourites ? '★ Favourites' : '☆ Favourites' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AppHeader',
  props: {
    modelValue:     { type: String,  required: true },
    sortOrder:      { type: String,  required: true },
    totalCount:     { type: Number,  required: true },
    availableCount: { type: Number,  required: true },
    showFavourites: { type: Boolean, required: true }
  },
  emits: ['update:modelValue', 'update:sortOrder', 'toggle-favourites']
}
</script>

<style scoped>
/* ── Header ──────────────────────────────────────────── */
.header {
  background: var(--clr-dusk);
  color: var(--clr-white);
  padding: 28px 32px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
}

.header__brand { display: flex; align-items: center; gap: 14px; }

.header__logo {
  font-size: 2.4rem;
  color: var(--clr-seafoam);
  line-height: 1;
}

.header__title {
  font-family: var(--font-display);
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-weight: 700;
  letter-spacing: -0.5px;
  line-height: 1.1;
}
.header__title em { font-style: italic; color: var(--clr-seafoam); }

.header__tagline {
  font-size: 0.78rem;
  color: rgba(255,255,255,0.55);
  letter-spacing: 0.06em;
  text-transform: uppercase;
  margin-top: 3px;
}

.header__stats { display: flex; gap: 28px; }

.stat { text-align: center; }
.stat__num {
  display: block;
  font-family: var(--font-display);
  font-size: 1.8rem;
  font-weight: 700;
  line-height: 1;
}
.stat--accent .stat__num { color: var(--clr-seafoam); }
.stat__label {
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.07em;
  color: rgba(255,255,255,0.5);
  margin-top: 3px;
  display: block;
}

/* ── Controls bar ────────────────────────────────────── */
.controls {
  background: var(--clr-warm);
  border-bottom: 1px solid rgba(26,26,46,0.08);
  padding: 16px 32px;
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  position: sticky;
  top: 0;
  z-index: 10;
}

.search-wrap {
  display: flex;
  align-items: center;
  background: var(--clr-white);
  border: 1.5px solid rgba(26,26,46,0.12);
  border-radius: 40px;
  padding: 8px 14px;
  flex: 1;
  min-width: 220px;
  gap: 8px;
  transition: border-color var(--transition);
}
.search-wrap:focus-within { border-color: var(--clr-ocean); }

.search-icon { font-size: 0.85rem; opacity: 0.5; }

.search-input {
  border: none;
  outline: none;
  font-size: 0.9rem;
  flex: 1;
  background: transparent;
  color: var(--clr-dusk);
}
.search-input::placeholder { color: var(--clr-muted); }

.search-clear {
  font-size: 0.75rem;
  color: var(--clr-muted);
  padding: 0 4px;
  border-radius: 50%;
  transition: color var(--transition);
}
.search-clear:hover { color: var(--clr-danger); }

.filter-row { display: flex; align-items: center; gap: 10px; }

.sort-select {
  border: 1.5px solid rgba(26,26,46,0.12);
  border-radius: 40px;
  padding: 8px 16px;
  font-size: 0.88rem;
  font-family: var(--font-body);
  background: var(--clr-white);
  color: var(--clr-dusk);
  outline: none;
  cursor: pointer;
  transition: border-color var(--transition);
}
.sort-select:focus { border-color: var(--clr-ocean); }

.filter-btn {
  border: 1.5px solid rgba(26,26,46,0.12);
  border-radius: 40px;
  padding: 8px 18px;
  font-size: 0.88rem;
  background: var(--clr-white);
  color: var(--clr-dusk);
  transition: all var(--transition);
  white-space: nowrap;
}
.filter-btn.active {
  background: var(--clr-gold);
  border-color: var(--clr-gold);
  color: var(--clr-dusk);
  font-weight: 600;
}
.filter-btn:hover:not(.active) { border-color: var(--clr-ocean); color: var(--clr-ocean); }

@media (max-width: 600px) {
  .header { padding: 20px 18px; }
  .controls { padding: 12px 18px; }
  .header__stats { gap: 16px; }
}
</style>
