<template>
  <div class="card">
    <span class="categoria">{{ product.category.title }}</span>
    <h3>{{ product.name }}</h3>
    <p class="preco">R$ {{ product.price.toFixed(2) }}</p>
    <button @click="$emit('add-to-cart', product)">Adicionar 🛒</button>
  </div>
</template>

<script lang="ts">
import { defineComponent, type PropType } from 'vue';
import type { Product } from '../models/Product';

export default defineComponent({
  name: 'ProductCard',
  props: {
    product: {
      type: Object as PropType<Product>,
      required: true,
    },
  },
  emits: ['add-to-cart'],
});
</script>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 16px;
  width: 180px;
  text-align: center;
}
.categoria {
  background: #e3f2fd;
  color: #1565c0;
  border-radius: 10px;
  padding: 2px 8px;
  font-size: 12px;
}
.preco { font-weight: bold; font-size: 18px; color: #2e7d32; }
button {
  background: #1565c0;
  color: white;
  border: none;
  padding: 8px 14px;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 8px;
}
</style>
