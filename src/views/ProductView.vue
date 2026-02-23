<script setup>
import { computed, onMounted, onUnmounted } from 'vue'
import ProductDetails from '@/components/ProductDetails.vue'
import ProductCard from '@/components/ProductCard.vue'

const props = defineProps({
  products: {
    type: Array,
    required: true
  },
  id: {
    type: String,
    default: null
  }
})

const emit = defineEmits(['buy'])

const productId = computed(() => (props.id ? Number(props.id) : null))
const product = computed(() =>
  props.products.find((p) => p.id === productId.value)
)
const relatedProducts = computed(() =>
  props.products.filter((p) => p.id !== productId.value)
)

function onBuy(id) {
  emit('buy', id)
}

onMounted(() => {
  console.log(`ProductView mounted for ID: ${productId.value}`)
})

onUnmounted(() => {
  console.log('ProductView unmounted')
})
</script>

<template>
  <main class="container mx-auto px-4 py-6">
    <template v-if="product">
      <ProductDetails :product="product" @buy="onBuy" />
      <section class="mt-10">
        <h2 class="text-2xl font-bold mb-4">Related Products</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <ProductCard
            v-for="p in relatedProducts"
            :key="p.id"
            :product="p"
          />
        </div>
      </section>
    </template>
    <div v-else class="text-center py-12">
      <p class="text-error">Product not found.</p>
      <RouterLink to="/" class="btn btn-primary mt-4">Back to Home</RouterLink>
    </div>
  </main>
</template>
