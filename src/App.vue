<script setup lang="ts">
import { ref } from 'vue'
import Header from './components/Header.vue'
import HomeView from './views/HomeView.vue'
import MenuView from './views/MenuView.vue'
import CheckoutView from './views/CheckoutView.vue'

const currentView = ref<'home' | 'menu' | 'checkout'>('home')

const menuItems = ref([
  {
    id: 1,
    name: 'Zap Duplo Bacon',
    category: 'hamburgueres',
    desc: '2x Smash 90g, muito bacon crocante e cheddar cremoso.',
    ingredients: 'Carne bovina (blend 180g), bacon fatiado, queijo cheddar, pão brioche, maionese artesanal.',
    price: 32.90,
    image: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?q=80&w=500&auto=format&fit=crop',
    quantity: 0,
    notes: ''
  },
  {
    id: 2,
    name: 'Zap Cheese Classic',
    category: 'hamburgueres',
    desc: 'Blend 150g, queijo prato, picles e molho especial Zap.',
    ingredients: 'Carne bovina 150g, queijo prato fatiado, picles de pepino, molho especial da casa, pão tradicional com gergelim.',
    price: 26.00,
    image: 'https://images.unsplash.com/photo-1550547660-d9450f859349?q=80&w=500&auto=format&fit=crop',
    quantity: 0,
    notes: ''
  },
  {
    id: 3,
    name: 'Batata Zap Supreme',
    category: 'porcoes',
    desc: 'Porção grande com molho de queijo e farofa de bacon.',
    ingredients: 'Batata frita palito, molho cremoso sabor queijo, bits de bacon crocante.',
    price: 18.50,
    image: 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?q=80&w=500&auto=format&fit=crop',
    quantity: 0,
    notes: ''
  },
  {
    id: 4,
    name: 'Coca-Cola Zero 350ml',
    category: 'bebidas',
    desc: 'Lata trincando de gelada.',
    ingredients: 'Refrigerante de cola sem açúcar. Contém fenilalanina.',
    price: 6.50,
    image: 'https://images.unsplash.com/photo-1622483767028-3f66f32aef97?q=80&w=500&auto=format&fit=crop',
    quantity: 0,
    notes: ''
  }
])

function navigateTo(view: 'home' | 'menu' | 'checkout') {
  currentView.value = view
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <div class="app-layout">
    <Header @navigate="navigateTo" :cart="menuItems" />

    <main class="main-content">
      <HomeView 
        v-if="currentView === 'home'" 
        @navigate="navigateTo" 
      />
      
      <MenuView 
        v-else-if="currentView === 'menu'" 
        :menu="menuItems" 
        @navigate="navigateTo" 
      />
      
      <CheckoutView 
        v-else-if="currentView === 'checkout'" 
        :menu="menuItems"
        @navigate="navigateTo" 
      />
    </main>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.app-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-content {
  flex: 1;
}
</style>