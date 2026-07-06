<template>
  <div id="app">
    <header class="main-header">
      <div class="header-brand">
        <span class="brand-logo">🍔</span>
        <div class="brand-text">
          <h1>Burguer Zap</h1>
          <p>O melhor burger artesanal</p>
        </div>
      </div>

      <nav class="header-nav">
        <button 
          class="nav-link" 
          :class="{ active: currentStep === 'home' }"
          @click="currentStep = 'home'"
        >
          🏠 Início
        </button>
        <button 
          class="nav-link" 
          :class="{ active: currentStep === 'menu' }"
          @click="currentStep = 'menu'"
        >
          📖 Cardápio
        </button>
        <button 
          class="nav-link" 
          :class="{ active: currentStep === 'checkout' }"
          @click="currentStep = 'checkout'"
        >
          🛒 Meu Pedido
        </button>
      </nav>
    </header>

    <main class="content-body">
      <ClientView :activeStep="currentStep" @navigate="handleNavigation" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ClientView from './pages/ClientView.vue' // Ajuste o caminho conforme sua pasta real

// Controla globalmente qual aba está renderizada na tela
const currentStep = ref('home')

// Função que permite mudar de aba a partir de botões de dentro das páginas/views
const handleNavigation = (targetStep) => {
  currentStep.value = targetStep
}
</script>

<style>
/* Reset Global Essencial */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}

body {
  background-color: #ffffff;
  color: #111111;
  overflow-x: hidden;
}

#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* ESTILIZAÇÃO DO CABEÇALHO (MCDONALD'S / PREMIUM STYLE) */
.main-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #111111; /* Fundo escuro elegante */
  padding: 12px 4%;
  position: sticky;
  top: 0;
  z-index: 999;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

/* Marca à Esquerda */
.header-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}
.brand-logo {
  font-size: 2.2rem;
}
.brand-text h1 {
  color: #ffffff;
  font-size: 1.35rem;
  font-weight: 800;
  line-height: 1.1;
}
.brand-text p {
  color: #ffbc0d; /* Amarelo premium */
  font-size: 0.8rem;
  font-weight: 600;
}

/* Menu de Navegação à Direita */
.header-nav {
  display: flex;
  gap: 12px;
}

/* Botões do Menu */
.nav-link {
  background-color: rgba(255, 255, 255, 0.06);
  color: #cccccc;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  gap: 6px;
}

.nav-link:hover {
  background-color: rgba(255, 255, 255, 0.12);
  color: #ffffff;
}

/* Botão da Aba Ativa (Amarelo em Destaque) */
.nav-link.active {
  background-color: #ffbc0d;
  color: #111111;
  box-shadow: 0 4px 12px rgba(255, 188, 13, 0.3);
}

/* Área de Renderização abaixo do Header */
.content-body {
  flex-grow: 1;
  width: 100%;
}
</style>