<script setup lang="ts">
import { ref, computed, defineProps, defineEmits } from 'vue'

const props = defineProps<{
  menu: Array<{
    id: number
    name: string
    price: number
    quantity: number
  }>
}>()

const emit = defineEmits(['navigate'])

// Filtra apenas os itens adicionados no carrinho
const cartItems = computed(() => props.menu.filter(item => item.quantity > 0))

const totalPrice = computed(() => {
  return cartItems.value.reduce((acc, item) => acc + item.price * item.quantity, 0)
})

const orderType = ref<'balcao' | 'delivery'>('balcao')
const customerName = ref('')
const address = ref('')
const notes = ref('')
const paymentMethod = ref('pix')
const cashChange = ref('')

const isConfirmed = ref(false)
const ticketNumber = ref(0)

function updateQty(item: any, delta: number) {
  item.quantity += delta
}

function handleConfirm() {
  if (cartItems.value.length === 0) return alert('Seu carrinho está vazio!')
  if (!customerName.value.trim()) return alert('Por favor, informe seu nome!')
  if (orderType.value === 'delivery' && !address.value.trim()) return alert('Por favor, informe seu endereço!')

  ticketNumber.value = Math.floor(100 + Math.random() * 900)
  isConfirmed.value = true
}

function resetCart() {
  props.menu.forEach(item => item.quantity = 0)
  isConfirmed.value = false
  emit('navigate', 'menu')
}
</script>

<template>
  <div class="checkout-container">
    <div v-if="!isConfirmed" class="checkout-card">
      <h2 class="title">🛒 Seu Carrinho</h2>

      <!-- MENSAGEM SE ESTIVER VAZIO -->
      <div v-if="cartItems.length === 0" class="empty-box">
        <span class="empty-icon">🍟</span>
        <p>Seu carrinho está vazio no momento.</p>
        <button class="btn-yellow" @click="emit('navigate', 'menu')">
          Ver Cardápio Completo
        </button>
      </div>

      <!-- SE HOUVER ITENS -->
      <div v-else>
        <div class="items-list">
          <div v-for="item in cartItems" :key="item.id" class="item-row">
            <div class="item-info">
              <span class="item-name">{{ item.name }}</span>
              <small class="item-price">R$ {{ item.price.toFixed(2) }}</small>
            </div>
            
            <div class="controls">
              <button class="btn-qty" @click="updateQty(item, -1)">-</button>
              <span class="qty">{{ item.quantity }}</span>
              <button class="btn-qty" @click="updateQty(item, 1)">+</button>
              <strong class="subtotal">R$ {{ (item.price * item.quantity).toFixed(2) }}</strong>
            </div>
          </div>
        </div>

        <div class="total-row">
          <span>Total:</span>
          <span class="total-price">R$ {{ totalPrice.toFixed(2) }}</span>
        </div>

        <div class="form">
          <label class="label">Tipo de Pedido:</label>
          <div class="grid-2">
            <button 
              type="button" 
              :class="{ active: orderType === 'balcao' }"
              @click="orderType = 'balcao'"
            >
              🏬 Retirar no Balcão
            </button>
            <button 
              type="button" 
              :class="{ active: orderType === 'delivery' }"
              @click="orderType = 'delivery'"
            >
              🛵 Entrega / Delivery
            </button>
          </div>

          <div class="field">
            <label class="label">Seu Nome *</label>
            <input type="text" v-model="customerName" placeholder="Ex: João Silva" class="input" />
          </div>

          <div v-if="orderType === 'delivery'" class="field">
            <label class="label">Endereço Completo *</label>
            <input type="text" v-model="address" placeholder="Rua, Número, Bairro" class="input" />
          </div>

          <div class="field">
            <label class="label">Observações (Opcional)</label>
            <input type="text" v-model="notes" placeholder="Ex: Tirar cebola, molho à parte..." class="input" />
          </div>

          <label class="label">Forma de Pagamento:</label>
          <div class="grid-3">
            <button 
              type="button" 
              :class="{ active: paymentMethod === 'pix' }" 
              @click="paymentMethod = 'pix'"
            >
              📱 Pix
            </button>
            <button 
              type="button" 
              :class="{ active: paymentMethod === 'card' }" 
              @click="paymentMethod = 'card'"
            >
              💳 Cartão
            </button>
            <button 
              type="button" 
              :class="{ active: paymentMethod === 'cash' }" 
              @click="paymentMethod = 'cash'"
            >
              💵 Dinheiro
            </button>
          </div>

          <div v-if="paymentMethod === 'cash'" class="field">
            <label class="label">Troco para quanto?</label>
            <input type="text" v-model="cashChange" placeholder="Ex: Troco para R$ 50" class="input" />
          </div>

          <button class="btn-submit" @click="handleConfirm">
            CONFIRMAR E GERAR SENHA 🚀
          </button>
        </div>
      </div>
    </div>

    <!-- TELA DE SENHA DE GERADA -->
    <div v-else class="receipt-card">
      <span class="badge">Pedido Confirmado!</span>
      <h3>Sua Senha de Retirada</h3>
      <h1 class="ticket">#{{ ticketNumber }}</h1>
      
      <div class="receipt-details">
        <p><strong>Cliente:</strong> {{ customerName }}</p>
        <p><strong>Tipo:</strong> {{ orderType === 'balcao' ? 'Retirada no Balcão' : 'Delivery' }}</p>
        <p v-if="orderType === 'delivery'"><strong>Endereço:</strong> {{ address }}</p>
        <p><strong>Total:</strong> R$ {{ totalPrice.toFixed(2) }}</p>
      </div>

      <button class="btn-yellow" @click="resetCart">Fazer Outro Pedido</button>
    </div>
  </div>
</template>

<style scoped>
.checkout-container {
  display: flex;
  justify-content: center;
  padding: 30px 15px;
  background-color: #f8fafc;
  min-height: 80vh;
}

.checkout-card {
  background: #111111;
  color: #ffffff;
  padding: 24px;
  border-radius: 20px;
  width: 100%;
  max-width: 480px;
}

.title { text-align: center; margin-bottom: 20px; }

.empty-box {
  text-align: center;
  padding: 30px 10px;
}
.empty-icon { font-size: 2.5rem; display: block; margin-bottom: 8px; }
.empty-box p { color: #9ca3af; margin-bottom: 20px; }

.items-list {
  background: #1a1a1a;
  border-radius: 12px;
  padding: 12px;
  margin-bottom: 16px;
}

.item-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #282828;
}

.item-info { display: flex; flex-direction: column; }
.item-price { color: #9ca3af; font-size: 0.8rem; }

.controls { display: flex; align-items: center; gap: 8px; }
.btn-qty {
  background: #333;
  color: #fff;
  border: none;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  cursor: pointer;
  font-weight: bold;
}

.subtotal { color: #ffbc0d; }

.total-row {
  display: flex;
  justify-content: space-between;
  font-size: 1.25rem;
  font-weight: bold;
  margin-bottom: 20px;
}
.total-price { color: #ffbc0d; }

.label { display: block; font-size: 0.85rem; margin: 12px 0 6px; font-weight: 600; }
.field { margin-bottom: 12px; }
.input {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  border: none;
  background: #ffffff;
  color: #111;
  box-sizing: border-box;
}

.grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
.grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; }

.grid-2 button, .grid-3 button {
  background: #222;
  color: #fff;
  border: 1px solid #333;
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
}

.grid-2 button.active, .grid-3 button.active {
  background: #ffbc0d;
  color: #000;
  border-color: #ffbc0d;
}

.btn-submit, .btn-yellow {
  width: 100%;
  background: #ffbc0d;
  color: #000;
  border: none;
  padding: 14px;
  border-radius: 12px;
  font-weight: 900;
  font-size: 1rem;
  cursor: pointer;
  margin-top: 16px;
}

.receipt-card {
  background: #ffffff;
  color: #111111;
  padding: 28px;
  border-radius: 20px;
  width: 100%;
  max-width: 440px;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

.badge { background: #10b981; color: #fff; padding: 6px 14px; border-radius: 20px; font-weight: bold; }
.ticket { font-size: 3.5rem; color: #ef4444; margin: 10px 0; }
.receipt-details { text-align: left; margin: 20px 0; line-height: 1.6; }
</style>