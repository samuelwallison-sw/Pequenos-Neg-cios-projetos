<template>
  <div class="viewport-layout">
    <Header :currentView="viewState" @change-view="setView" />
    
    <main class="main-content">
      <ClientView :activeStep="viewState" @navigate="setView" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Header from './components/Header.vue'
import ClientView from './pages/ClientView.vue'

// Define 'home' como tela de boas-vindas inicial por padrão
const viewState = ref('home')

const setView = (targetView) => {
  viewState.value = targetView
}
</script>

<style>
/* Reset de Layout Global */
body {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  background-color: #121212;
  color: #ffffff;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
}

.viewport-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-content {
  flex: 1;
}
</style>