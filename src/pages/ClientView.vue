<template>
  <div class="client-container">
    
    <transition name="fade" mode="out-in">
      <section v-if="activeStep === 'home'" class="panel-card">
        <div class="welcome-hero">
          <h2>Seja muito bem-vindo! 👋</h2>
          <p>Bateu aquela fome? Explore nosso cardápio repleto de opções artesanais feitas com ingredientes selecionados e grelhados no ponto perfeito.</p>
          <div class="hero-image">🍔🍟🥤</div>
          <button class="btn-cta" @click="$emit('navigate', 'menu')">
            Quero Ver o Cardápio ➔
          </button>
        </div>
      </section>

      <section v-else-if="activeStep === 'menu'" class="panel-card-wide">
        <div class="header-section">
          <h2>Cardápio Principal 📖</h2>
          <p>Adicione os itens desejados para montar seu combo customizado.</p>
        </div>

        <div class="menu-grid">
          <div v-for="item in menu" :key="item.id" class="menu-item-card">
            <div class="item-visual">{{ item.emoji }}</div>
            <div class="item-meta">
              <h3>{{ item.name }}</h3>
              <p class="description">{{ item.desc }}</p>
              <span class="price">R$ {{ item.price.toFixed(2) }}</span>
            </div>
            <div class="qty-picker">
              <button class="qty-btn" @click="adjustQty(item, -1)">-</button>
              <span class="qty-display">{{ item.quantity }}</span>
              <button class="qty-btn" @click="adjustQty(item, 1)">+</button>
            </div>
          </div>
        </div>

        <div class="sticky-summary-bar" v-if="totalPrice > 0">
          <div class="total-preview">
            <span>Total selecionado:</span>
            <strong>R$ {{ totalPrice.toFixed(2) }}</strong>
          </div>
          <button class="btn-cta-small" @click="$emit('navigate', 'checkout')">
            Avançar para o Carrinho 🛒
          </button>
        </div>
      </section>

      <section v-else-if="activeStep === 'checkout'" class="panel-card">
        <h2>Revisão & Fechamento 🛒</h2>
        
        <div v-if="cartItems.length === 0" class="empty-cart-state">
          <p>Seu carrinho está vazio no momento. Adicione delícias do cardápio para continuar!</p>
          <button class="btn-secondary" @click="$emit('navigate', 'menu')">Voltar ao Cardápio</button>
        </div>

        <div v-else class="checkout-wrapper">
          <div class="summary-box">
            <h4>Itens Escolhidos:</h4>
            <ul class="cart-list">
              <li v-for="item in cartItems" :key="item.id">
                <span>{{ item.quantity }}x {{ item.name }}</span>
                <span>R$ {{ (item.price * item.quantity).toFixed(2) }}</span>
              </li>
            </ul>
            <div class="cart-total-final">
              <span>Total do Pedido:</span>
              <strong>R$ {{ totalPrice.toFixed(2) }}</strong>
            </div>
          </div>

          <div class="address-form">
            <h4>Dados de Entrega</h4>
            <div class="form-control">
              <label>Nome do Cliente</label>
              <input type="text" v-model="customerForm.name" placeholder="Ex: Maria Souza" />
            </div>
            <div class="form-control">
              <label>Endereço de Entrega</label>
              <input type="text" v-model="customerForm.address" placeholder="Ex: Rua das Palmeiras, 45" />
            </div>
          </div>

          <button 
            class="btn-success" 
            :disabled="!customerForm.name || !customerForm.address"
            @click="placeOrder"
          >
            Confirmar e Enviar Pedido
          </button>
        </div>
      </section>
    </transition>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

defineProps({
  activeStep: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['navigate'])

const menu = ref([
  { id: 1, name: 'Combo Master Cheddar', desc: 'Hambúrguer 150g, muito cheddar e cebola caramelizada', price: 34.90, emoji: '🍔', quantity: 0 },
  { id: 2, name: 'Double Smash Bacon', desc: 'Dois blends prensados de 90g, queijo prato e bacon crocante', price: 38.00, emoji: '🥓', quantity: 0 },
  { id: 3, name: 'Batata Frita Suprema', desc: 'Porção individual de batatas fritas crocantes com sal e alecrim', price: 14.50, emoji: '🍟', quantity: 0 },
  { id: 4, name: 'Milkshake Ovomaltine', desc: 'Milkshake cremoso batido na hora 400ml', price: 16.00, emoji: '🥤', quantity: 0 }
])

const customerForm = ref({ name: '', address: '' })

const adjustQty = (item, amount) => {
  const nextValue = item.quantity + amount
  if (nextValue >= 0) item.quantity = nextValue
}

const cartItems = computed(() => menu.value.filter(item => item.quantity > 0))
const totalPrice = computed(() => menu.value.reduce((sum, item) => sum + (item.price * item.quantity), 0))

const placeOrder = () => {
  alert(`Pedido de ${customerForm.value.name} enviado com sucesso! Total: R$ ${totalPrice.value.toFixed(2)}`)
  // Limpa o estado após finalização
  menu.value.forEach(i => i.quantity = 0)
  customerForm.value = { name: '', address: '' }
  emit('navigate', 'home')
}
</script>

<style scoped>
.client-container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 0 1rem;
}

.panel-card, .panel-card-wide {
  background-color: #1a1a1a;
  border: 1px solid #2d2d2d;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
}

.panel-card-wide {
  max-width: 100%;
}

.welcome-hero {
  text-align: center;
}

.welcome-hero h2 {
  font-size: 1.75rem;
  margin-bottom: 1rem;
}

.welcome-hero p {
  color: #a3a3a3;
  line-height: 1.6;
}

.hero-image {
  font-size: 3.5rem;
  margin: 2rem 0;
}

.btn-cta {
  background-color: #fecc00;
  color: #1a1a1a;
  font-weight: 700;
  padding: 14px 28px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s;
}

.btn-cta:hover {
  transform: translateY(-2px);
}

.header-section {
  margin-bottom: 2rem;
}

.menu-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.menu-item-card {
  background-color: #262626;
  border: 1px solid #404040;
  border-radius: 10px;
  padding: 1.25rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.item-visual {
  font-size: 2.5rem;
}

.item-meta {
  flex: 1;
}

.item-meta h3 {
  margin: 0 0 4px 0;
  font-size: 1.1rem;
}

.description {
  margin: 0 0 8px 0;
  font-size: 0.85rem;
  color: #a3a3a3;
}

.price {
  color: #fecc00;
  font-weight: 700;
  font-size: 1.1rem;
}

.qty-picker {
  display: flex;
  align-items: center;
  background-color: #1a1a1a;
  border: 1px solid #404040;
  border-radius: 6px;
  overflow: hidden;
}

.qty-btn {
  background: none;
  border: none;
  color: #ffffff;
  width: 36px;
  height: 36px;
  font-size: 1.25rem;
  cursor: pointer;
  transition: background 0.2s;
}

.qty-btn:hover {
  background-color: #333333;
}

.qty-display {
  width: 30px;
  text-align: center;
  font-weight: 700;
}

.sticky-summary-bar {
  margin-top: 2rem;
  background-color: #262626;
  border: 1px solid #fecc00;
  border-radius: 8px;
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.btn-cta-small {
  background-color: #fecc00;
  color: #1a1a1a;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  font-weight: 700;
  cursor: pointer;
}

.checkout-wrapper {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 1.5rem;
}

.summary-box {
  background-color: #262626;
  border-radius: 8px;
  padding: 1.25rem;
}

.cart-list {
  list-style: none;
  padding: 0;
  margin: 0 0 1rem 0;
}

.cart-list li {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid #404040;
  font-size: 0.95rem;
}

.cart-total-final {
  display: flex;
  justify-content: space-between;
  font-size: 1.15rem;
  padding-top: 10px;
}

.cart-total-final strong {
  color: #fecc00;
}

.form-control {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 1rem;
}

.form-control label {
  font-size: 0.9rem;
  color: #a3a3a3;
}

.form-control input {
  background-color: #262626;
  border: 1px solid #404040;
  border-radius: 6px;
  padding: 12px;
  color: #ffffff;
  font-size: 1rem;
}

.form-control input:focus {
  outline: none;
  border-color: #fecc00;
}

.btn-success {
  background-color: #22c55e;
  color: #ffffff;
  font-weight: 700;
  border: none;
  padding: 14px;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  width: 100%;
}

.btn-success:disabled {
  background-color: #404040;
  color: #a3a3a3;
  cursor: not-allowed;
}

.empty-cart-state {
  text-align: center;
  padding: 2rem 0;
  color: #a3a3a3;
}

.btn-secondary {
  background-color: transparent;
  border: 1px solid #404040;
  color: #ffffff;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 1rem;
}

/* Transição Simples */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>