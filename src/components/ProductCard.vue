<script setup>
import { onMounted, onUnmounted } from 'vue'

defineProps({
  product: {
    type: Object,
    required: true
  }
})

onMounted(() => {
  console.log('ProductCard mounted')
})

onUnmounted(() => {
  console.log('ProductCard unmounted')
})
</script>

<template>
  <div class="card bg-base-100 shadow-xl hover:shadow-2xl transition-shadow">
    <figure class="px-4 pt-4">
      <img :src="product.image" :alt="product.name" class="rounded-xl h-48 object-cover w-full" />
    </figure>
    <div class="card-body p-4">
      <div class="flex items-start justify-between gap-2">
        <h3 class="card-title text-lg">{{ product.name }}</h3>
        <span v-if="product.badge" class="badge badge-primary badge-sm">{{ product.badge }}</span>
      </div>
      <p class="text-lg font-semibold">${{ product.price }}</p>
      <div class="card-actions justify-end mt-2">
        <RouterLink :to="`/product/${product.id}`" class="btn btn-primary btn-sm">
          View Product
        </RouterLink>
      </div>
    </div>
  </div>
</template>
