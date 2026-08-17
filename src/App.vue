<script setup lang="ts">
import { ref } from 'vue'
import HomeView from './views/HomeView.vue'
import MenuView from './views/MenuView.vue'
import CheckoutView from './views/CheckoutView.vue'

const currentView = ref('home')
const cartItems = ref<any[]>([])

// Adiciona ao carrinho SEM mudar de tela abruptamente
const handleAddToCart = (item: any) => {
  cartItems.value.push(item)
}

const handleRemoveFromCart = (index: number) => {
  cartItems.value.splice(index, 1)
}

const handleClearCart = () => {
  cartItems.value = []
}
</script>

<template>
  <div class="app-layout">
    <header class="navbar">
      <div class="logo" @click="currentView = 'home'">
        🍔 <span>Burguer Zap</span>
      </div>
      <nav>
        <button :class="{ active: currentView === 'home' }" @click="currentView = 'home'">
          🏠 Início
        </button>
        <button :class="{ active: currentView === 'menu' }" @click="currentView = 'menu'">
          📋 Cardápio
        </button>
        <button :class="{ active: currentView === 'cart' }" @click="currentView = 'cart'" class="btn-cart-nav">
          🛒 Meu Pedido <span class="badge" v-if="cartItems.length > 0">{{ cartItems.length }}</span>
        </button>
      </nav>
    </header>

    <main class="main-content">
      <HomeView v-if="currentView === 'home'" @navigate="currentView = $event" />
      <MenuView v-if="currentView === 'menu'" @add-to-cart="handleAddToCart" />
      <CheckoutView 
        v-if="currentView === 'cart'" 
        :cart-items="cartItems" 
        @remove-item="handleRemoveFromCart"
        @clear-cart="handleClearCart"
        @navigate="currentView = $event"
      />
    </main>
  </div>
</template>

<style scoped>
.app-layout {
  min-height: 100vh;
  background-color: #0f0f11;
  color: #ffffff;
  display: flex;
  flex-direction: column;
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}

.navbar {
  background: #18181b;
  border-bottom: 1px solid #27272a;
  padding: 16px 32px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 1.3rem;
  font-weight: 800;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

.logo span {
  color: #ffc107;
}

nav {
  display: flex;
  gap: 12px;
}

nav button {
  background: #27272a;
  border: 1px solid transparent;
  color: #a1a1aa;
  padding: 10px 20px;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  gap: 8px;
}

nav button:hover {
  background: #3f3f46;
  color: #fff;
}

nav button.active {
  background: #ffc107;
  color: #000;
  font-weight: 700;
}

.btn-cart-nav {
  position: relative;
}

.badge {
  background: #ef4444;
  color: #fff;
  border-radius: 50%;
  padding: 2px 7px;
  font-size: 0.75rem;
  font-weight: bold;
}

.main-content {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 30px 15px;
}
</style>