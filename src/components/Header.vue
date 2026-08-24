<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits(['navigate'])

const isMenuOpen = ref(false)

const goTo = (page: string) => {
  emit('navigate', page)
  isMenuOpen.value = false
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}
</script>

<template>
  <header class="header">
    <div class="header-container">
      <div class="logo" @click="goTo('home')" style="cursor: pointer;">
        🍔 Burguer Zap
      </div>

      <!-- NAV PRINCIPAL: só os itens essenciais -->
      <nav class="nav-links">
        <button type="button" class="nav-btn" @click="goTo('home')">Início</button>
        <button type="button" class="nav-btn" @click="goTo('cardapio')">Cardápio</button>
        <button type="button" class="nav-btn cart-btn" @click="goTo('pedido')">
          🛒 Meu Pedido <span class="badge">1</span>
        </button>

        <!-- BOTÃO DE TRÊS BARRAS: agrupa os itens secundários -->
        <div class="more-wrapper">
          <button
            type="button"
            class="menu-toggle"
            :class="{ active: isMenuOpen }"
            @click="toggleMenu"
            :aria-expanded="isMenuOpen"
            aria-label="Mais opções"
          >
            <span class="bar"></span>
            <span class="bar"></span>
            <span class="bar"></span>
          </button>

          <transition name="fade">
            <div v-if="isMenuOpen" class="more-dropdown">
              <button type="button" class="dropdown-item" @click="goTo('novidades')">✨ Novidades</button>
              <button type="button" class="dropdown-item" @click="goTo('sobre')">ℹ️ Sobre o App</button>
              <button type="button" class="dropdown-item" @click="goTo('suporte')">💬 Suporte</button>
            </div>
          </transition>
        </div>
      </nav>
    </div>

    <!-- Overlay pra fechar o dropdown ao clicar fora -->
    <div v-if="isMenuOpen" class="click-catcher" @click="closeMenu"></div>
  </header>
</template>

<style scoped>
.header {
  background-color: #18181b;
  border-bottom: 1px solid #27272a;
  width: 100%;
  position: relative;
  z-index: 100;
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
  white-space: nowrap;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 8px;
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
  white-space: nowrap;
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

/* BOTÃO DE TRÊS BARRAS (sempre visível, agrupa itens secundários) */
.more-wrapper {
  position: relative;
  margin-left: 4px;
}

.menu-toggle {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 5px;
  width: 40px;
  height: 40px;
  background: transparent;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  padding: 0;
}

.menu-toggle:hover {
  background-color: #27272a;
}

.menu-toggle .bar {
  width: 20px;
  height: 2px;
  background-color: #ffffff;
  border-radius: 2px;
  transition: transform 0.25s ease, opacity 0.2s ease;
}

.menu-toggle.active .bar:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}

.menu-toggle.active .bar:nth-child(2) {
  opacity: 0;
}

.menu-toggle.active .bar:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

/* DROPDOWN dos itens secundários */
.more-dropdown {
  position: absolute;
  top: calc(100% + 10px);
  right: 0;
  background: #1b1512;
  border: 1px solid #33291f;
  border-radius: 12px;
  padding: 6px;
  min-width: 180px;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.4);
  display: flex;
  flex-direction: column;
  gap: 2px;
  z-index: 101;
}

.dropdown-item {
  background: transparent;
  border: none;
  color: #f7f1e8;
  font-weight: 600;
  font-size: 0.88rem;
  padding: 10px 12px;
  border-radius: 8px;
  cursor: pointer;
  text-align: left;
  display: flex;
  align-items: center;
  gap: 8px;
}

.dropdown-item:hover {
  background-color: #241c17;
}

.fade-enter-active,
.fade-leave-active {
  transition: all 0.15s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

.click-catcher {
  position: fixed;
  inset: 0;
  z-index: 90;
}

/* RESPONSIVO: em telas estreitas, some com os textos e deixa só ícones essenciais */
@media (max-width: 560px) {
  .nav-btn:not(.cart-btn) {
    display: none;
  }

  .cart-btn span:not(.badge) {
    display: none;
  }
}
</style>