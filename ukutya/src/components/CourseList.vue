<template>
  <div class="course-list">
    <CourseCard
      v-for="c in courses"
      :key="c.id"
      :course="c"
      :inWishlist="wishlist.includes(c.id)"
      @toggle-wishlist="$emit('toggle-wishlist', c.id)"
    />
  </div>
</template>

<script setup>
import CourseCard from './CourseCard.vue'

defineProps({
  courses: Array,
  wishlist: Array
})
</script>

<style scoped>
.course-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
  padding: 30px;
}
</style>
