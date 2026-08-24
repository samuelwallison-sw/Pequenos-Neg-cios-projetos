<script setup lang="ts">
import { ref } from 'vue'
import Header from './components/Header.vue'
import HomeView from './Views/HomeView.vue'
import MenuView from './Views/MenuView.vue'
import CheckoutView from './Views/CheckoutView.vue'
import NovidadesView from './Views/NovidadesView.vue'
import SobreView from './Views/SobreView.vue'
import SuporteView from './Views/SuporteView.vue'

const currentTab = ref('home')

const handleNavigate = (page: string) => {
  currentTab.value = page
}
</script>

<template>
  <div class="page-container">
    <Header @navigate="handleNavigate" />

    <main class="page-content">
      <HomeView v-if="currentTab === 'home'" @navigate="handleNavigate" />
      <MenuView v-else-if="currentTab === 'cardapio'" />
      <CheckoutView v-else-if="currentTab === 'pedido'" />
      <NovidadesView v-else-if="currentTab === 'novidades'" />
      <SobreView v-else-if="currentTab === 'sobre'" />
      <SuporteView v-else-if="currentTab === 'suporte'" />
    </main>
  </div>
</template>

<style>
/* Reset absoluto sobrescrevendo os estilos padrão do Vite */
:root, html, body {
  margin: 0 !important;
  padding: 0 !important;
  width: 100% !important;
  min-height: 100vh !important;
  background-color: #000000 !important;
  color: #ffffff;
  font-family: system-ui, -apple-system, sans-serif;
}

/* Anula a trava de layout padrão do Vite */
#app {
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  display: block !important;
  background-color: #000000 !important;
}

.page-container {
  width: 100%;
  min-height: 100vh;
  background-color: #000000;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.page-content {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: center;
}
</style>
