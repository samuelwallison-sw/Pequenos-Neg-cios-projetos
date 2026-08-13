<script setup lang="ts">
const emit = defineEmits(['navigate'])
</script>

<template>
  <div class="home-container">
    <div class="hero">
      <span class="badge">🔥 O Melhor Burguer da Cidade</span>
      <h1>Sabor real em cada mordida.</h1>
      <p>Hambúrgueres artesanais, ingredientes frescos e aquele cheddar cremoso que você ama.</p>
      
      <div class="hero-actions">
        <button class="btn-primary" @click="emit('navigate', 'menu')">
          🍔 Ver Cardápio
        </button>
        <button class="btn-secondary" @click="emit('navigate', 'checkout')">
          🛒 Ver Carrinho
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.home-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 70vh;
  padding: 20px;
  text-align: center;
}

.hero { max-width: 600px; }

.badge {
  background: #fef3c7;
  color: #d97706;
  padding: 6px 16px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 700;
  display: inline-block;
  margin-bottom: 16px;
}

.hero h1 {
  font-size: 2.8rem;
  font-weight: 900;
  color: #111827;
  line-height: 1.1;
  margin-bottom: 16px;
}

.hero p {
  font-size: 1.1rem;
  color: #4b5563;
  margin-bottom: 24px;
}

.hero-actions {
  display: flex;
  gap: 12px;
  justify-content: center;
}

.btn-primary {
  background: #ffbc0d;
  color: #111111;
  border: none;
  padding: 14px 28px;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 800;
  cursor: pointer;
  transition: transform 0.2s;
}

.btn-secondary {
  background: #111111;
  color: #ffffff;
  border: none;
  padding: 14px 28px;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 800;
  cursor: pointer;
  transition: transform 0.2s;
}

.btn-primary:hover, .btn-secondary:hover {
  transform: scale(1.05);
}
</style>