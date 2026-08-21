<script setup lang="ts">
const emit = defineEmits(['navigate'])

const goTo = (page: string) => {
  emit('navigate', page)
}
</script>

<template>
  <header class="header">
    <div class="header-container">
      <div class="logo" @click="goTo('home')" style="cursor: pointer;">
        🍔 Burguer Zap
      </div>

      <nav class="nav-links">
        <button type="button" class="nav-btn" @click="goTo('home')">Início</button>
        <button type="button" class="nav-btn" @click="goTo('cardapio')">Cardápio</button>
        <button type="button" class="nav-btn cart-btn" @click="goTo('pedido')">
          🛒 Meu Pedido <span class="badge">1</span>
        </button>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.header {
  background-color: #18181b;
  border-bottom: 1px solid #27272a;
  width: 100%;
}

.header-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 14px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  color: #ffffff;
  font-size: 1.25rem;
  font-weight: 800;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 12px;
}

.nav-btn {
  background: transparent;
  border: none;
  color: #ffffff;
  font-weight: 600;
  font-size: 0.95rem;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
}

.nav-btn:hover {
  background-color: #27272a;
}

.cart-btn {
  background-color: #27272a;
  display: flex;
  align-items: center;
  gap: 8px;
}

.badge {
  background-color: #ef4444;
  color: #ffffff;
  font-size: 0.75rem;
  padding: 2px 6px;
  border-radius: 50%;
}
</style>