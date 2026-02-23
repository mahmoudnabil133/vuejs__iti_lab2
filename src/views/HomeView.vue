<script setup>
import { onMounted, onUnmounted } from 'vue'
import CarouselBanner from '@/components/CarouselBanner.vue'
import ProductCard from '@/components/ProductCard.vue'

const props = defineProps({
  products: {
    type: Array,
    required: true
  }
})

onMounted(() => {
  console.log(`HomeView mounted — ${props.products?.length ?? 0} products loaded`)
})

onUnmounted(() => {
  console.log('HomeView unmounted')
})
</script>

<template>
  <main class="container mx-auto px-4 py-6">
    <CarouselBanner />
    <section class="mt-8">
      <h2 class="text-2xl font-bold mb-4">Our Products</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <ProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
        />
      </div>
    </section>
  </main>
</template>
