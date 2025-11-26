
<script setup>
import { ref } from 'vue'
import HeaderBar from './components/HeaderBar.vue'
import CourseList from './components/CourseList.vue'
import { courses as courseData } from './data/courses'
import Card from './components/CourseCard.vue'

const courses = ref(courseData)
const wishlist = ref([])

function toggleWishlist(id) {
  if (wishlist.value.includes(id)) {
    wishlist.value = wishlist.value.filter(item => item !== id)
  } else {
    wishlist.value.push(id)
  }
}
</script>

<template>
  <div class="app">
    <HeaderBar :count="wishlist.length" />

    <CourseList 
      :courses="courses"
      :wishlist="wishlist"
      @toggle-wishlist="toggleWishlist"
    />
  </div>
</template>



<style>
body {
  background: #fafafa;
  font-family: "Inter", sans-serif;
  color: black;
}
</style>

