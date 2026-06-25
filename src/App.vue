<template>
  <div id="app-root">
    <AppHeader
      v-model="searchQuery"
      v-model:sortOrder="sortOrder"
      :totalCount="properties.length"
      :availableCount="availableCount"
      :showFavourites="showFavourites"
      @toggle-favourites="showFavourites = !showFavourites"
    />

    <main class="main">
      <div class="results-bar">
        <p class="results-label">
          <strong>{{ filteredProperties.length }}</strong>
          {{ filteredProperties.length === 1 ? "property" : "properties" }}
          found
          <span v-if="searchQuery">
            for "<em>{{ searchQuery }}</em
            >"</span
          >
        </p>
        <button
          v-if="searchQuery || sortOrder || showFavourites"
          class="clear-all"
          @click="clearAll"
        >
          Clear all filters
        </button>
      </div>

      <div class="grid">
        <transition-group name="card-fade" tag="div" class="grid__inner">
          <PropertyCard
            v-for="property in filteredProperties"
            :key="property.id"
            :property="property"
            :isFavourited="favourites.includes(property.id)"
            @toggle-favourite="toggleFavourite"
          />
        </transition-group>

        <EmptyState
          v-if="filteredProperties.length === 0"
          :message="emptyMessage"
        />
      </div>
    </main>

    <footer class="footer">
      <p>© 2025 Homes &amp; Beyond · Cape Town · All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
import { properties } from "./data/properties.js";
import AppHeader from "./components/AppHeader.vue";
import PropertyCard from "./components/PropertyCard.vue";
import EmptyState from "./components/EmptyState.vue";

const STORAGE_KEY = "homesAndBeyond_favourites";

export default {
  name: "App",

  components: { AppHeader, PropertyCard, EmptyState },

  data() {
    return {
      properties,
      searchQuery: "",
      sortOrder: "",
      showFavourites: false,
      favourites: JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]"),
    };
  },

  computed: {
    availableCount() {
      return this.properties.filter((p) => p.available).length;
    },

    filteredProperties() {
      let list = [...this.properties];

      const q = this.searchQuery.trim().toLowerCase();
      if (q) {
        list = list.filter(
          (p) =>
            p.title.toLowerCase().includes(q) ||
            p.location.toLowerCase().includes(q) ||
            p.type.toLowerCase().includes(q),
        );
      }

      if (this.showFavourites) {
        list = list.filter((p) => this.favourites.includes(p.id));
      }

      if (this.sortOrder === "asc") {
        list.sort((a, b) => a.price - b.price);
      } else if (this.sortOrder === "desc") {
        list.sort((a, b) => b.price - a.price);
      }

      return list;
    },

    emptyMessage() {
      if (this.showFavourites && this.favourites.length === 0) {
        return "You haven't bookmarked any properties yet. Tap ☆ on a card to save it.";
      }
      if (this.searchQuery) {
        return `No results for "${this.searchQuery}". Try a different neighbourhood or property type.`;
      }
      return "Try adjusting your search or filters.";
    },
  },

  methods: {
    toggleFavourite(id) {
      if (this.favourites.includes(id)) {
        this.favourites = this.favourites.filter((f) => f !== id);
      } else {
        this.favourites = [...this.favourites, id];
      }
      localStorage.setItem(STORAGE_KEY, JSON.stringify(this.favourites));
    },

    clearAll() {
      this.searchQuery = "";
      this.sortOrder = "";
      this.showFavourites = false;
    },
  },
};
</script>

<style>
#app-root {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main {
  flex: 1;
  padding: 28px 32px 48px;
  max-width: 1340px;
  margin: 0 auto;
  width: 100%;
}

.results-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 22px;
  flex-wrap: wrap;
  gap: 8px;
}
.results-label {
  font-size: 0.88rem;
  color: var(--clr-muted);
}
.results-label em {
  color: var(--clr-dusk);
  font-style: italic;
}
.results-label strong {
  color: var(--clr-dusk);
}

.clear-all {
  font-size: 0.82rem;
  color: var(--clr-ocean);
  text-decoration: underline;
  cursor: pointer;
  border: none;
  background: none;
  font-family: var(--font-body);
}
.clear-all:hover {
  color: var(--clr-dusk);
}

.grid__inner {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.card-fade-enter-active,
.card-fade-leave-active {
  transition:
    opacity 0.25s ease,
    transform 0.25s ease;
}
.card-fade-enter-from {
  opacity: 0;
  transform: translateY(10px);
}
.card-fade-leave-to {
  opacity: 0;
  transform: scale(0.97);
}
.card-fade-move {
  transition: transform 0.3s ease;
}

.footer {
  background: var(--clr-dusk);
  color: rgba(255, 255, 255, 0.35);
  text-align: center;
  padding: 20px;
  font-size: 0.78rem;
  letter-spacing: 0.04em;
}

@media (max-width: 600px) {
  .main {
    padding: 20px 16px 40px;
  }
}
</style>
