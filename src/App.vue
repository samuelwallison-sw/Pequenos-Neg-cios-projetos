<template>
  <div class="client-container">
    <!-- BARRA DE NAVEGAÇÃO SUPERIOR -->
    <header class="navbar">
      <h1 class="logo" @click="activeStep = 'home'">🍔 Burguer Zap</h1>
      <nav class="nav-links">
        <button :class="{ active: activeStep === 'home' }" @click="activeStep = 'home'">Home</button>
        <button :class="{ active: activeStep === 'menu' }" @click="activeStep = 'menu'">Cardápio</button>
        <button :class="{ active: activeStep === 'checkout' }" @click="activeStep = 'checkout'">
          Carrinho 🛒 <span v-if="cartCount > 0" class="badge-count">({{ cartCount }})</span>
        </button>
      </nav>
    </header>

    <!-- VIEWS DA APLICAÇÃO -->
    <transition name="fade" mode="out-in">
      <HomeView v-if="activeStep === 'home'" @navigate="activeStep = $event" />
      <MenuView v-else-if="activeStep === 'menu'" :menu="menu" @navigate="activeStep = $event" />
      <CheckoutView v-else-if="activeStep === 'checkout'" :menu="menu" @order-submitted="resetAndGoHome" />
    </transition>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import HomeView from './views/HomeView.vue'
import MenuView from './views/MenuView.vue'
import CheckoutView from './views/CheckoutView.vue'

const activeStep = ref('home')

const imgCheddar = 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?q=80&w=1000&auto=format&fit=crop'
const imgSmash = 'https://images.unsplash.com/photo-1553979459-d2229ba7433b?q=80&w=1000&auto=format&fit=crop'
const imgBatata = 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?q=80&w=1000&auto=format&fit=crop'
const imgMilkshake = 'https://images.unsplash.com/photo-1572490122747-3968b75cc699?q=80&w=1000&auto=format&fit=crop'

const menu = ref([
  { 
    id: 1, 
    name: 'Master Cheddar', 
    desc: '150g de carne artesanal, muito cheddar derretido e cebola caramelizada.', 
    price: 34.90, 
    image: imgCheddar, 
    quantity: 0,
    ingredients: ['Pão Brioche', 'Hambúrguer 150g', 'Queijo Cheddar', 'Cebola Caramelizada'],
    removedIngredients: [],
    nutrition: { calories: '680 kcal', protein: '34g', carbs: '42g', fats: '39g' }
  },
  { 
    id: 2, 
    name: 'Smash Bacon', 
    desc: 'Dois blends prensados de 90g, queijo prato derretido e fatias de bacon crocante.', 
    price: 38.00, 
    image: imgSmash, 
    quantity: 0,
    ingredients: ['Pão de Hambúrguer', '2x Blends 90g', 'Queijo Prato', 'Bacon Crocante', 'Maionese Especial'],
    removedIngredients: [],
    nutrition: { calories: '740 kcal', protein: '46g', carbs: '38g', fats: '44g' }
  },
  { 
    id: 3, 
    name: 'Batata Suprema', 
    desc: 'Batatas fritas selecionadas super crocantes com sal e um toque leve de alecrim.', 
    price: 14.50, 
    image: imgBatata, 
    quantity: 0,
    ingredients: ['Batata Frita Especial', 'Sal Refinado', 'Alecrim Fresco'],
    removedIngredients: [],
    nutrition: { calories: '310 kcal', protein: '4g', carbs: '41g', fats: '12g' }
  },
  { 
    id: 4, 
    name: 'Milkshake 400ml', 
    desc: 'Milkshake cremoso de Ovomaltine batido na hora com calda de chocolate premium.', 
    price: 16.00, 
    image: imgMilkshake, 
    quantity: 0,
    ingredients: ['Sorvete de Baunilha', 'Leite Integral', 'Flocos de Ovomaltine', 'Calda de Chocolate'],
    removedIngredients: [],
    nutrition: { calories: '480 kcal', protein: '8g', carbs: '65g', fats: '14g' }
  }
])

// Contagem total de itens no carrinho
const cartCount = computed(() => {
  return menu.value.reduce((total, item) => total + item.quantity, 0)
})

const resetAndGoHome = () => {
  menu.value.forEach(item => {
    item.quantity = 0
    item.removedIngredients = []
  })
  activeStep.value = 'home'
}
</script>

<style>
.client-container { width: 100%; min-height: 100vh; background-color: #ffffff; }

/* BARRA DE NAVEGAÇÃO */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #111111;
  color: #ffffff;
  position: sticky;
  top: 0;
  z-index: 1000;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
}

.logo { 
  font-weight: 900; 
  font-size: 1.4rem; 
  cursor: pointer; 
  color: #ffbc0d; 
  margin: 0;
}

.nav-links { 
  display: flex; 
  gap: 0.8rem; 
}

.nav-links button {
  background: transparent; 
  border: none; 
  color: #ffffff; 
  font-weight: 700;
  font-size: 0.95rem; 
  cursor: pointer; 
  padding: 8px 16px; 
  border-radius: 50px;
  transition: all 0.2s ease;
}

.nav-links button:hover {
  background-color: rgba(255, 188, 13, 0.2);
  color: #ffbc0d;
}

.nav-links button.active { 
  background-color: #ffbc0d; 
  color: #111111; 
}

.badge-count {
  font-weight: 800;
  margin-left: 2px;
}

/* ANIMAÇÕES */
.fade-enter-active, .fade-leave-active { transition: opacity 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>