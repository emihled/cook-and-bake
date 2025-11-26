<template>
  <div class="card" :class="{ soldOut: !course.available }">
    <div class="card-header">
      <h2>{{ course.title }}</h2>
      <span class="level">{{ course.level }}</span>
    </div>

    <p class="chef">👨‍🍳 {{ course.chef }}</p>

    <p class="price">R{{ course.price }}</p>

    <p class="status" :class="{ unavailable: !course.available }">
      {{ course.available ? "Available" : "Sold Out" }}
    </p>

    <button 
      class="wishlist-btn" 
      :disabled="!course.available"
      @click="$emit('toggle-wishlist')"
    >
      {{ inWishlist ? "✓ Saved" : "♡ Save" }}
    </button>
  </div>
</template>

<script setup>
defineProps({
  course: Object,
  inWishlist: Boolean
})
</script>

<style scoped>
.card {
  background: white;
  padding: 16px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.07);
  transition: transform .2s;
}
.card:hover {
  transform: translateY(-4px);
}
.soldOut {
  opacity: 0.6;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.level {
  background: #eee;
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.8rem;
}

.price {
  font-size: 1.2rem;
  font-weight: bold;
  color: black;
}

.status {
  margin: 10px 0;
  font-weight: bold;
}
.status.unavailable {
  color: #b00020;
}

.wishlist-btn {
  width: 100%;
  padding: 10px;
  border-radius: 10px;
  background: #ff6b81;
  color: white;
  border: none;
  cursor: pointer;
  font-size: 1rem;
}
.wishlist-btn:disabled {
  background: #ccc;
}
</style>
