<template>
  <header class="header">
    <h1>Hells' Kitchen Cooking Classes</h1>
    <div class="wishlist">
      ❤️ Wishlist: <strong>{{ count }}</strong>
    </div>
  </header>
</template>

<script setup>
defineProps({
  count: Number
})
</script>

<style scoped>
.header {
  background: white;
  padding: 20px 30px;
  border-bottom: 1px solid #ddd;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.wishlist {
  font-size: 1.1rem;
}
</style>
