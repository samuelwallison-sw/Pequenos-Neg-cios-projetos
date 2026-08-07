<template>
  <section class="welcome-section">
    <div class="mcd-hero-banner">
      <div class="mcd-banner-overlay"></div>
      <img 
        src="https://images.unsplash.com/photo-1561758033-d89a9ad46330?q=80&w=1600&auto=format&fit=crop" 
        alt="Destaque Home Burguer Zap" 
        class="mcd-banner-img"
      />
    </div>

    <div class="mcd-action-area">
      <h2 class="mcd-title">O melhor burger da região!</h2>
      <p class="mcd-subtitle">Ingredientes selecionados e aquele sabor grelhado que você só encontra aqui no Burguer Zap.</p>
      <button class="btn-mcd-primary" @click="$emit('navigate', 'menu')">
        🍔 PEÇER AGORA
      </button>
    </div>
  </section>
</template>

<script setup>
defineEmits(['navigate'])
</script>

<style scoped>
.mcd-hero-banner {
  position: relative; 
  width: 100%; 
  height: 55vh; 
  overflow: hidden;
}

.mcd-banner-img { 
  width: 100%; 
  height: 100%; 
  object-fit: cover; 
  object-position: center 35%; 
  display: block; 
}

.mcd-banner-overlay {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
  background: linear-gradient(to bottom, rgba(0,0,0,0.15), rgba(0,0,0,0.5));
  z-index: 1;
}

.mcd-action-area { 
  padding: 4.5rem 1.5rem; 
  text-align: center; 
  background-color: #ffffff; 
}

.mcd-title { 
  font-size: 2.6rem; 
  font-weight: 900; 
  color: #111111; 
  margin-bottom: 1rem; 
  letter-spacing: -0.5px; 
}

.mcd-subtitle { 
  color: #4b5563; 
  margin-bottom: 2.5rem; 
  font-size: 1.15rem; 
  max-width: 620px; 
  margin-left: auto; 
  margin-right: auto;
  line-height: 1.6;
}

.btn-mcd-primary {
  background-color: #ffbc0d; color: #111; font-weight: 900;
  padding: 18px 65px; border: none; border-radius: 50px; font-size: 1.15rem;
  box-shadow: 0 8px 25px rgba(255,188,13,0.35); cursor: pointer; transition: 0.25s ease;
}
.btn-mcd-primary:hover { transform: scale(1.04); background-color: #e5a900; }
</style>