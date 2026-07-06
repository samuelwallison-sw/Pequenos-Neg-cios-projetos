<template>

  <header class="main-header">

    <div class="brand">

      <span class="logo">🍔</span>

      <div class="brand-info">

        <h1>Burguer Zap</h1>

        <p class="subtitle">O melhor burger artesanal</p>

      </div>

    </div>



    <nav class="navigation">

      <button

        :class="{ active: currentView === 'home' }"

        @click="$emit('change-view', 'home')"

      >

        🏠 Início

      </button>

      <button

        :class="{ active: currentView === 'menu' }"

        @click="$emit('change-view', 'menu')"

      >

        📖 Cardápio

      </button>

      <button

        :class="{ active: currentView === 'checkout' }"

        @click="$emit('change-view', 'checkout')"

      >

        🛒 Meu Pedido

      </button>

    </nav>

  </header>

</template>



<script setup>

defineProps({

  currentView: {

    type: String,

    required: true

  }

})



defineEmits(['change-view'])

</script>



<style scoped>

.main-header {
  background-color: #1a1a1a;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #2d2d2d;
  width: 100%;
  box-sizing: border-box; 
}



.brand {

  display: flex;

  align-items: center;

  gap: 12px;

}



.logo {

  font-size: 2rem;

}



.brand-info h1 {

  margin: 0;

  font-size: 1.25rem;

  color: #ffffff;

  font-weight: 700;

}



.subtitle {

  margin: 0;

  font-size: 0.85rem;

  color: #fecc00;

}



.navigation {

  display: flex;

  gap: 10px;

}



.navigation button {

  background-color: #262626;

  color: #a3a3a3;

  border: 1px solid #404040;

  padding: 10px 20px;

  border-radius: 8px;

  font-weight: 600;

  cursor: pointer;

  transition: all 0.2s ease;

}



.navigation button:hover {

  background-color: #333333;

  color: #ffffff;

}



.navigation button.active {

  background-color: #fecc00;

  color: #1a1a1a;

  border-color: #fecc00;

}

</style> 