<script setup>
import { onMounted, onUnmounted } from 'vue'

onMounted(() => {
  console.log('NavBar mounted')
})

onUnmounted(() => {
  console.log('NavBar unmounted')
})
</script>

<template>
  <nav class="navbar bg-base-100 shadow-lg mb-6">
    <div class="container mx-auto px-4">
      <div class="flex-1">
        <RouterLink to="/" class="btn btn-ghost text-xl">Product Store</RouterLink>
      </div>
      <div class="flex-none gap-2">
        <RouterLink to="/" class="btn btn-ghost">Home</RouterLink>
        <RouterLink to="/product/1" class="btn btn-ghost">Product</RouterLink>
        <RouterLink to="/about" class="btn btn-ghost">About</RouterLink>
      </div>
    </div>
  </nav>
</template>
