<script setup lang="ts">
import fundoBg from '../assets/imagens/fundo-hanburgue.jpg'

defineEmits(['navigate'])
</script>

<template>
  <div class="home-container">
    <!-- Banner Superior -->
    <section class="hero-section" :style="{ backgroundImage: `url(${fundoBg})` }">
      <div class="hero-overlay">
        <div class="hero-content">
          <h1>Sabor real em cada mordida.</h1>
          <p>
            Hambúrgueres artesanais, ingredientes frescos e aquele cheddar cremoso.
          </p>
        </div>
      </div>

      <!-- Borda Rasgada Branca -->
      <div class="torn-border">
        <svg viewBox="0 0 1200 120" preserveAspectRatio="none">
          <path
            d="M0,0 C150,90 350,-40 500,65 C650,110 900,10 1200,40 L1200,120 L0,120 Z"
            fill="#ffffff"
          ></path>
        </svg>
      </div>
    </section>

    <!-- Área Inferior Branca Expansível (Preenche todo o resto da tela) -->
    <section class="content-section">
      <button class="btn-primary" @click="$emit('navigate', 'menu')">
        🍔 PEÇA AGORA
      </button>
    </section>
  </div>
</template>

<style scoped>
.home-container {
  width: 100%;
  min-height: calc(100vh - 70px); /* Garante preenchimento total na tela */
  display: flex;
  flex-direction: column;
}

/* --- Banner com Imagem --- */
.hero-section {
  position: relative;
  width: 100%;
  height: 52vh;
  min-height: 360px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.hero-overlay {
  width: 100%;
  flex: 1;
  background: rgba(0, 0, 0, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 20px;
}

.hero-content h1 {
  font-size: 3.2rem;
  font-weight: 900;
  color: #ffffff;
  margin-bottom: 12px;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.8);
}

.hero-content p {
  font-size: 1.15rem;
  color: #f3f4f6;
  max-width: 580px;
  margin: 0 auto;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.8);
}

/* --- Borda Rasgada --- */
.torn-border {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  overflow: hidden;
  line-height: 0;
}

.torn-border svg {
  display: block;
  width: 100%;
  height: 45px;
}

/* --- Área Branca de Baixo --- */
.content-section {
  background-color: #ffffff;
  flex: 1; /* Preenche o resto do fundo preto inferior */
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  width: 100%;
}

.btn-primary {
  background-color: #fecc00;
  color: #1a1a1a;
  border: none;
  padding: 16px 48px;
  font-size: 1.2rem;
  font-weight: 800;
  border-radius: 50px;
  cursor: pointer;
  box-shadow: 0 4px 15px rgba(254, 204, 0, 0.4);
  transition: transform 0.2s, background-color 0.2s;
}

.btn-primary:hover {
  transform: scale(1.05);
  background-color: #e6b800;
}
</style>