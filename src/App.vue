<template>
  <div id="app">
    <h1>🛍️ Meu E-Commerce</h1>

    <!-- Lista de produtos -->
    <section>
      <h2>Produtos</h2>
      <div style="display: flex; gap: 16px; flex-wrap: wrap;">
        <ProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
          @add-to-cart="addToCart"
        />
      </div>
    </section>

    <!-- Carrinho -->
    <section style="margin-top: 40px;">
      <h2>🛒 Carrinho</h2>
      <p>📦 Total de itens: <strong>{{ totalItems }}</strong></p>
      <p>💰 Preço Final: <strong>R$ {{ totalPrice }}</strong></p>

      <table v-if="cart.items.length > 0" border="1" cellpadding="8" style="margin-top:12px;">
        <thead>
          <tr>
            <th>Produto</th>
            <th>Qtd</th>
            <th>Subtotal</th>
            <th>Ações</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in cart.items" :key="item.product.id">
            <td>{{ item.product.name }}</td>
            <td>{{ item.quantity }}</td>
            <td>R$ {{ (item.product.price * item.quantity).toFixed(2) }}</td>
            <td>
              <button @click="removeUnit(item.product.id)">− 1</button>
              <button @click="removeItem(item.product.id)">🗑️</button>
            </td>
          </tr>
        </tbody>
      </table>

      <p v-else>Carrinho vazio 😊</p>
    </section>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import ProductCard from './components/ProductCard.vue';
import { Cart } from './models/Cart';
import type { Product } from './models/Product';

export default defineComponent({
  name: 'App',
  components: { ProductCard },

  data() {
    return {
      cart: new Cart(),
      products: [
        { id: 1, name: 'Notebook',      price: 3500, category: { id: 1, title: 'Eletrônicos' } },
        { id: 2, name: 'Mouse',         price: 250,  category: { id: 1, title: 'Eletrônicos' } },
        { id: 3, name: 'Camiseta',      price: 79,   category: { id: 2, title: 'Roupas' } },
        { id: 4, name: 'Tênis Running', price: 320,  category: { id: 2, title: 'Roupas' } },
      ] as Product[],
    };
  },

  computed: {
    totalItems(): number {
      return this.cart.items.reduce((total, item) => total + item.quantity, 0);
    },
    totalPrice(): string {
      return this.cart.items
        .reduce((total, item) => total + item.product.price * item.quantity, 0)
        .toFixed(2);
    },
  },

  methods: {
    addToCart(product: Product): void {
      this.cart.addItem(product);
    },
    removeUnit(productId: number): void {
      this.cart.removeUnit(productId);
    },
    removeItem(productId: number): void {
      this.cart.removeItem(productId);
    },
  },
});
</script>
