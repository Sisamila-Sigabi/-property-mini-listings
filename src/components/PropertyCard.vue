<template>
  <article class="card" :class="{ 'card--unavailable': !property.available }">
    <div class="card__image-wrap">
      <img
        class="card__image"
        :src="property.image"
        :alt="property.title"
        loading="lazy"
      />

      <div v-if="!property.available" class="card__ribbon">Not Available</div>

      <span class="card__type">{{ property.type }}</span>

      <button
        class="card__bookmark"
        :class="{ active: isFavourited }"
        @click.stop="$emit('toggle-favourite', property.id)"
        :aria-label="
          isFavourited ? 'Remove from favourites' : 'Add to favourites'
        "
      >
        {{ isFavourited ? "★" : "☆" }}
      </button>
    </div>

    <div class="card__body">
      <h2 class="card__title">{{ property.title }}</h2>
      <p class="card__location">
        <span class="card__location-icon">📍</span>
        {{ property.location }}
      </p>

      <div class="card__meta">
        <span class="card__meta-item"
          >🛏 {{ property.beds }} bed{{ property.beds !== 1 ? "s" : "" }}</span
        >
        <span class="card__meta-item"
          >🚿 {{ property.baths }} bath{{
            property.baths !== 1 ? "s" : ""
          }}</span
        >
      </div>

      <div class="card__footer">
        <div class="card__price">
          <span class="card__price-amt"
            >R {{ property.price.toLocaleString() }}</span
          >
          <span class="card__price-per">/night</span>
        </div>
        <span
          class="card__status"
          :class="property.available ? 'available' : 'taken'"
        >
          {{ property.available ? "Available" : "Taken" }}
        </span>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: "PropertyCard",
  props: {
    property: { type: Object, required: true },
    isFavourited: { type: Boolean, default: false },
  },
  emits: ["toggle-favourite"],
};
</script>

<style scoped>
.card {
  background: var(--clr-white);
  border-radius: var(--radius-card);
  box-shadow: var(--shadow-card);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition:
    transform var(--transition),
    box-shadow var(--transition);
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-hover);
}
.card--unavailable {
  opacity: 0.72;
}
.card--unavailable:hover {
  transform: none;
  box-shadow: var(--shadow-card);
}

.card__image-wrap {
  position: relative;
  height: 200px;
  overflow: hidden;
}
.card__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}
.card:hover .card__image {
  transform: scale(1.04);
}
.card--unavailable:hover .card__image {
  transform: none;
}

.card__ribbon {
  position: absolute;
  top: 18px;
  right: -28px;
  background: var(--clr-danger);
  color: white;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 5px 36px;
  transform: rotate(35deg);
  transform-origin: center;
  width: 140px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(192, 57, 43, 0.3);
}

.card__type {
  position: absolute;
  bottom: 10px;
  left: 12px;
  background: rgba(26, 26, 46, 0.78);
  color: white;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 3px 10px;
  border-radius: 20px;
  backdrop-filter: blur(4px);
}

.card__bookmark {
  position: absolute;
  top: 10px;
  left: 12px;
  width: 34px;
  height: 34px;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 50%;
  font-size: 1.1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 1px 6px rgba(0, 0, 0, 0.15);
  transition: all var(--transition);
  backdrop-filter: blur(4px);
  color: var(--clr-muted);
}
.card__bookmark:hover {
  transform: scale(1.12);
}
.card__bookmark.active {
  color: var(--clr-gold);
  background: white;
}

.card__body {
  padding: 18px 20px 20px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
}

.card__title {
  font-family: var(--font-display);
  font-size: 1.08rem;
  font-weight: 600;
  line-height: 1.25;
  color: var(--clr-dusk);
}

.card__location {
  font-size: 0.82rem;
  color: var(--clr-muted);
  display: flex;
  align-items: center;
  gap: 4px;
}
.card__location-icon {
  font-size: 0.75rem;
}

.card__meta {
  display: flex;
  gap: 14px;
  font-size: 0.8rem;
  color: var(--clr-muted);
  margin-top: 4px;
}
.card__meta-item {
  display: flex;
  align-items: center;
  gap: 3px;
}

.card__footer {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-top: auto;
  padding-top: 14px;
  border-top: 1px solid rgba(26, 26, 46, 0.06);
}

.card__price {
  line-height: 1;
}
.card__price-amt {
  font-family: var(--font-display);
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--clr-ocean);
}
.card__price-per {
  font-size: 0.75rem;
  color: var(--clr-muted);
  margin-left: 2px;
}

.card__status {
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  padding: 4px 10px;
  border-radius: 20px;
}
.card__status.available {
  background: #e6f7f5;
  color: #1a7a6e;
}
.card__status.taken {
  background: #fdecea;
  color: var(--clr-danger);
}
</style>
