<script setup lang="ts">
import { ref, computed } from 'vue'

const cartItems = ref([
  {
    id: 2,
    name: 'Master Cheddar',
    price: 26.00,
    quantity: 1,
    image: 'https://images.unsplash.com/photo-1586190848861-99aa4a171e90?w=500&auto=format&fit=crop&q=80',
    removedIngredients: []
  }
])

const deliveryType = ref<'delivery' | 'pickup'>('delivery')
const paymentMethod = ref<'pix' | 'card' | 'cash'>('pix')

const address = ref({
  street: '',
  number: '',
  neighborhood: '',
  reference: ''
})

const deliveryFee = computed(() => deliveryType.value === 'delivery' ? 5.00 : 0.00)

const subtotal = computed(() => {
  return cartItems.value.reduce((acc, item) => acc + item.price * item.quantity, 0)
})

const total = computed(() => subtotal.value + deliveryFee.value)

const totalItemsCount = computed(() => {
  return cartItems.value.reduce((acc, item) => acc + item.quantity, 0)
})

const updateQuantity = (index: number, change: number) => {
  const item = cartItems.value[index]
  if (!item) return
  
  item.quantity += change
  if (item.quantity <= 0) {
    cartItems.value.splice(index, 1)
  }
}

const handleSendOrder = () => {
  if (cartItems.value.length === 0) {
    alert('Seu carrinho está vazio!')
    return
  }

  if (deliveryType.value === 'delivery' && (!address.value.street || !address.value.number || !address.value.neighborhood)) {
    alert('Por favor, preencha os campos obrigatórios do endereço de entrega.')
    return
  }

  alert('Pedido enviado com sucesso!')
}
</script>

<template>
  <div class="checkout-wrapper">
    <!-- BANNER HERO NO ESTILO DA HOME -->
    <div class="checkout-hero-section">
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-tag">FINALIZAR PEDIDO</span>
        <h1>Quase pronto para saborear!</h1>
        <p>Confirme os itens do seu carrinho e escolha a forma de entrega e pagamento.</p>
      </div>
    </div>

    <div class="checkout-container">
      <div class="checkout-grid">
        
        <!-- COLUNA DA ESQUERDA: CARRINHO DE COMPRAS -->
        <div class="checkout-card main-card">
          <div class="card-header">
            <h2>🛒 Seu Carrinho</h2>
            <span class="item-badge">{{ totalItemsCount }} {{ totalItemsCount === 1 ? 'item' : 'itens' }}</span>
          </div>

          <div v-if="cartItems.length === 0" class="empty-cart">
            <p>Seu carrinho está vazio 🍔</p>
          </div>

          <div v-else class="cart-items-list">
            <div v-for="(item, index) in cartItems" :key="item.id" class="cart-item">
              <img :src="item.image" :alt="item.name" class="item-img" />
              
              <div class="item-info">
                <h3>{{ item.name }}</h3>
                <span class="item-unit-price">R$ {{ item.price.toFixed(2) }} un.</span>
                
                <div v-if="item.removedIngredients && item.removedIngredients.length > 0" class="removed-notes">
                  <small>Sem: {{ item.removedIngredients.join(', ') }}</small>
                </div>
              </div>

              <div class="item-actions">
                <div class="quantity-controls">
                  <button @click="updateQuantity(index, -1)">-</button>
                  <span>{{ item.quantity }}</span>
                  <button @click="updateQuantity(index, 1)">+</button>
                </div>
                <span class="item-total-price">R$ {{ (item.price * item.quantity).toFixed(2) }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- COLUNA DA DIREITA: ENTREGA, PAGAMENTO E RESUMO -->
        <div class="checkout-sidebar">
          
          <!-- FORMA DE ENTREGA -->
          <div class="checkout-card">
            <div class="card-header-small">
              <span>📍 FORMA DE ENTREGA</span>
            </div>

            <div class="toggle-buttons">
              <button 
                :class="{ active: deliveryType === 'delivery' }" 
                @click="deliveryType = 'delivery'"
              >
                🛵 Delivery (+ R$ 5,00)
              </button>
              <button 
                :class="{ active: deliveryType === 'pickup' }" 
                @click="deliveryType = 'pickup'"
              >
                🏬 Retirar na Loja
              </button>
            </div>

            <!-- FORMULÁRIO DE ENDEREÇO -->
            <div v-if="deliveryType === 'delivery'" class="address-form">
              <input 
                v-model="address.street" 
                type="text" 
                placeholder="Rua / Avenida *" 
                class="dark-input"
              />
              <div class="input-row">
                <input 
                  v-model="address.number" 
                  type="text" 
                  placeholder="Número *" 
                  class="dark-input"
                />
                <input 
                  v-model="address.neighborhood" 
                  type="text" 
                  placeholder="Bairro *" 
                  class="dark-input"
                />
              </div>
              <input 
                v-model="address.reference" 
                type="text" 
                placeholder="Ponto de referência (opcional)" 
                class="dark-input"
              />
            </div>
          </div>

          <!-- FORMA DE PAGAMENTO -->
          <div class="checkout-card">
            <div class="card-header-small">
              <span>💳 FORMA DE PAGAMENTO</span>
            </div>

            <div class="payment-grid">
              <button 
                :class="{ active: paymentMethod === 'pix' }" 
                @click="paymentMethod = 'pix'"
              >
                ⚡ Pix
              </button>
              <button 
                :class="{ active: paymentMethod === 'card' }" 
                @click="paymentMethod = 'card'"
              >
                💳 Cartão
              </button>
              <button 
                :class="{ active: paymentMethod === 'cash' }" 
                @click="paymentMethod = 'cash'"
              >
                💵 Dinheiro
              </button>
            </div>
          </div>

          <!-- RESUMO E BOTAO FINALIZAR -->
          <div class="checkout-card summary-card">
            <div class="summary-line">
              <span>Subtotal</span>
              <span>R$ {{ subtotal.toFixed(2) }}</span>
            </div>
            <div class="summary-line">
              <span>Taxa de entrega</span>
              <span>R$ {{ deliveryFee.toFixed(2) }}</span>
            </div>

            <div class="summary-divider"></div>

            <div class="summary-total">
              <span>Total a pagar</span>
              <span class="total-amount">R$ {{ total.toFixed(2) }}</span>
            </div>

            <button class="btn-confirm-order" @click="handleSendOrder">
              Confirmar e Enviar Pedido ➔
            </button>
          </div>

        </div>

      </div>
    </div>
  </div>
</template>

<style scoped>
.checkout-wrapper {
  background-color: #0f172a;
  min-height: 100vh;
  width: 100%;
  color: #ffffff;
  font-family: system-ui, -apple-system, sans-serif;
}

/* BANNER HERO ESTILO HOME */
.checkout-hero-section {
  position: relative;
  background-image: url('https://images.unsplash.com/photo-1550547660-d9450f859349?w=1600&auto=format&fit=crop&q=80');
  background-size: cover;
  background-position: center;
  padding: 50px 20px 80px;
  text-align: center;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(15, 23, 42, 0.82) 0%, rgba(15, 23, 42, 0.98) 100%);
  z-index: 1;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 800px;
  margin: 0 auto;
}

.hero-tag {
  background: rgba(250, 204, 21, 0.15);
  color: #facc15;
  border: 1px solid rgba(250, 204, 21, 0.3);
  font-weight: 800;
  font-size: 0.75rem;
  padding: 6px 16px;
  border-radius: 20px;
  letter-spacing: 1px;
}

.checkout-hero-section h1 {
  font-size: 2.2rem;
  font-weight: 900;
  color: #ffffff;
  margin: 14px 0 8px;
}

.checkout-hero-section p {
  color: #94a3b8;
  font-size: 0.95rem;
}

/* CONTAINER PRINCIPAL */
.checkout-container {
  max-width: 1140px;
  margin: -40px auto 0;
  padding: 0 20px 60px;
  position: relative;
  z-index: 10;
}

.checkout-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
}

@media (min-width: 850px) {
  .checkout-grid {
    grid-template-columns: 1.2fr 0.8fr;
  }
}

/* CARDS NO TEMA DARK */
.checkout-card {
  background: #18181b;
  border: 1px solid #27272a;
  border-radius: 18px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
}

.main-card {
  margin-bottom: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 1px solid #27272a;
}

.card-header h2 {
  font-size: 1.3rem;
  font-weight: 800;
  margin: 0;
  color: #ffffff;
}

.item-badge {
  background: rgba(250, 204, 21, 0.2);
  color: #facc15;
  font-weight: 700;
  font-size: 0.8rem;
  padding: 4px 12px;
  border-radius: 20px;
}

.card-header-small {
  font-size: 0.75rem;
  font-weight: 800;
  color: #94a3b8;
  letter-spacing: 0.5px;
  margin-bottom: 12px;
}

/* LISTA DO CARRINHO */
.empty-cart {
  text-align: center;
  padding: 40px 0;
  color: #71717a;
}

.cart-items-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.cart-item {
  display: flex;
  align-items: center;
  gap: 14px;
  background: #27272a;
  padding: 12px;
  border-radius: 14px;
}

.item-img {
  width: 64px;
  height: 64px;
  border-radius: 10px;
  object-fit: cover;
}

.item-info {
  flex: 1;
}

.item-info h3 {
  font-size: 0.98rem;
  font-weight: 700;
  margin: 0 0 4px;
  color: #ffffff;
}

.item-unit-price {
  font-size: 0.8rem;
  color: #a1a1aa;
}

.removed-notes {
  margin-top: 4px;
  color: #f87171;
  font-size: 0.75rem;
}

.item-actions {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8px;
}

.quantity-controls {
  display: flex;
  align-items: center;
  background: #18181b;
  border: 1px solid #3f3f46;
  border-radius: 8px;
  overflow: hidden;
}

.quantity-controls button {
  background: none;
  border: none;
  color: #facc15;
  padding: 4px 10px;
  font-weight: bold;
  font-size: 0.9rem;
  cursor: pointer;
}

.quantity-controls button:hover {
  background: #27272a;
}

.quantity-controls span {
  font-size: 0.85rem;
  font-weight: 700;
  padding: 0 6px;
  color: #ffffff;
}

.item-total-price {
  font-weight: 800;
  color: #facc15;
  font-size: 0.95rem;
}

/* BOTÕES DE OPÇÃO (ENTREGA & PAGAMENTO) */
.toggle-buttons, .payment-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(110px, 1fr));
  gap: 10px;
}

.toggle-buttons button, .payment-grid button {
  background: #27272a;
  border: 2px solid transparent;
  color: #d4d4d8;
  padding: 10px 8px;
  border-radius: 12px;
  font-weight: 700;
  font-size: 0.82rem;
  cursor: pointer;
  transition: all 0.2s;
}

.toggle-buttons button.active, .payment-grid button.active {
  background: #facc15;
  color: #0f172a;
  border-color: #facc15;
}

/* INPUTS ESCUROS */
.address-form {
  margin-top: 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.dark-input {
  background: #27272a;
  border: 1px solid #3f3f46;
  color: #ffffff;
  padding: 12px;
  border-radius: 10px;
  font-size: 0.85rem;
  outline: none;
}

.dark-input:focus {
  border-color: #facc15;
}

.input-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

/* RESUMO DO PEDIDO */
.summary-card {
  background: #18181b;
}

.summary-line {
  display: flex;
  justify-content: space-between;
  font-size: 0.88rem;
  color: #a1a1aa;
  margin-bottom: 8px;
}

.summary-divider {
  height: 1px;
  background: #27272a;
  margin: 12px 0;
}

.summary-total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 800;
  font-size: 1.05rem;
  margin-bottom: 18px;
}

.total-amount {
  font-size: 1.4rem;
  color: #facc15;
}

.btn-confirm-order {
  width: 100%;
  background: #facc15;
  color: #0f172a;
  border: none;
  padding: 14px;
  border-radius: 12px;
  font-weight: 900;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s, background 0.2s;
}

.btn-confirm-order:hover {
  background: #eab308;
  transform: translateY(-2px);
}
</style>