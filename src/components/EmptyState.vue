<template>
  <div class="empty">
    <span class="empty__icon">🏠</span>
    <h3 class="empty__title">No properties found</h3>
    <p class="empty__msg">{{ message }}</p>
  </div>
</template>

<script>
export default {
  name: 'EmptyState',
  props: {
    message: { type: String, default: 'Try adjusting your search or filters.' }
  }
}
</script>

<style scoped>
.empty {
  grid-column: 1 / -1;
  text-align: center;
  padding: 72px 20px;
  color: var(--clr-muted);
}
.empty__icon { font-size: 3rem; display: block; margin-bottom: 16px; opacity: 0.4; }
.empty__title {
  font-family: var(--font-display);
  font-size: 1.3rem;
  color: var(--clr-dusk);
  margin-bottom: 8px;
}
.empty__msg { font-size: 0.9rem; }
</style>
