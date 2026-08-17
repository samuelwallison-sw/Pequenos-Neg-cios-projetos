<script setup lang="ts">
import { ref, computed } from 'vue'

interface CartItem {
  id: number | string
  name: string
  price: number
  image?: string
  quantity?: number
}

const props = defineProps({
  cartItems: {
    type: Array as () => CartItem[],
    default: () => []
  }
})

const emit = defineEmits(['remove-item', 'add-item', 'clear-cart', 'navigate'])

// Opções de Entrega e Pagamento
const deliveryOption = ref<'delivery' | 'pickup'>('delivery')
const paymentOption = ref<'pix' | 'card' | 'cash'>('pix')

const address = ref({
  street: '',
  number: '',
  neighborhood: '',
  reference: ''
})

const needChange = ref(false)
const changeAmount = ref('')

// Agrupar itens repetidos para exibição limpa (ex: 2x Coca-Cola em vez de 2 linhas soltas)
const groupedCartItems = computed(() => {
  const map = new Map<string, { item: CartItem; count: number; originalIndices: number[] }>()

  props.cartItems.forEach((item, index) => {
    const key = item.name || 'item'
    if (map.has(key)) {
      const existing = map.get(key)!
      existing.count += 1
      existing.originalIndices.push(index)
    } else {
      map.set(key, { item, count: 1, originalIndices: [index] })
    }
  })

  return Array.from(map.values())
})

// Cálculos
const subtotal = computed(() => {
  return props.cartItems.reduce((acc, item) => acc + item.price, 0)
})

const deliveryFee = computed(() => (deliveryOption.value === 'delivery' ? 5.0 : 0.0))
const total = computed(() => subtotal.value + deliveryFee.value)

// Ações
const handleRemoveOne = (indices: number[]) => {
  if (indices.length > 0) {
    emit('remove-item', indices[indices.length - 1])
  }
}

const handleAddOne = (item: CartItem) => {
  emit('add-item', item)
}

const handleSaveOrder = () => {
  if (props.cartItems.length === 0) {
    alert('⚠️ O carrinho está vazio. Adicione itens para continuar!')
    return
  }

  alert('✅ Pedido confirmado com sucesso!')
  emit('clear-cart')
  emit('navigate', 'home')
}
</script>

<template>
  <div class="checkout-page">
    <div class="checkout-container">
      
      <!-- LADO ESQUERDO: LISTA DE ITENS -->
      <div class="items-section">
        <div class="section-header">
          <h2>🛒 Seu Carrinho</h2>
          <span class="total-badge">{{ cartItems.length }} {{ cartItems.length === 1 ? 'item' : 'itens' }}</span>
        </div>

        <div v-if="groupedCartItems.length > 0" class="items-list">
          <div 
            v-for="group in groupedCartItems" 
            :key="group.item.name" 
            class="item-card"
          >
            <div class="item-thumb">
              <img 
                :src="group.item.image || 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=100&auto=format&fit=crop&q=60'" 
                :alt="group.item.name" 
              />
            </div>

            <div class="item-main">
              <h4 class="item-title">{{ group.item.name }}</h4>
              <span class="item-unit-price">R$ {{ group.item.price.toFixed(2) }} un.</span>
            </div>

            <div class="quantity-controls">
              <button class="btn-qty" @click="handleRemoveOne(group.originalIndices)">-</button>
              <span class="qty-number">{{ group.count }}</span>
              <button class="btn-qty" @click="handleAddOne(group.item)">+</button>
            </div>

            <div class="item-total-price">
              R$ {{ (group.item.price * group.count).toFixed(2) }}
            </div>
          </div>
        </div>

        <div v-else class="empty-state">
          <div class="empty-icon">🍔</div>
          <h3>Seu carrinho está vazio</h3>
          <p>Navegue pelo nosso cardápio e adicione seus hambúrgueres favoritos!</p>
          <button class="btn-primary-yellow" @click="$emit('navigate', 'menu')">
            Explorar Cardápio
          </button>
        </div>
      </div>

      <!-- LADO DIREITO: OPÇÕES E CHECKOUT -->
      <div class="checkout-summary-section">
        
        <!-- TIPO DE ENTREGA -->
        <div class="checkout-box">
          <h3 class="box-title">📍 Forma de Entrega</h3>
          <div class="segmented-control">
            <button 
              :class="{ active: deliveryOption === 'delivery' }"
              @click="deliveryOption = 'delivery'"
            >
              🛵 Delivery (+ R$ 5,00)
            </button>
            <button 
              :class="{ active: deliveryOption === 'pickup' }"
              @click="deliveryOption = 'pickup'"
            >
              🏪 Retirar na Loja
            </button>
          </div>

          <div v-if="deliveryOption === 'delivery'" class="address-fields">
            <input v-model="address.street" type="text" placeholder="Rua / Avenida *" />
            <div class="row-2">
              <input v-model="address.number" type="text" placeholder="Número *" />
              <input v-model="address.neighborhood" type="text" placeholder="Bairro *" />
            </div>
            <input v-model="address.reference" type="text" placeholder="Ponto de referência (opcional)" />
          </div>
        </div>

        <!-- PAGAMENTO -->
        <div class="checkout-box">
          <h3 class="box-title">💳 Forma de Pagamento</h3>
          <div class="segmented-control triple">
            <button 
              :class="{ active: paymentOption === 'pix' }"
              @click="paymentOption = 'pix'"
            >
              ⚡ Pix
            </button>
            <button 
              :class="{ active: paymentOption === 'card' }"
              @click="paymentOption = 'card'"
            >
              💳 Cartão
            </button>
            <button 
              :class="{ active: paymentOption === 'cash' }"
              @click="paymentOption = 'cash'"
            >
              💵 Dinheiro
            </button>
          </div>

          <div v-if="paymentOption === 'cash'" class="cash-wrapper">
            <label class="custom-checkbox">
              <input type="checkbox" v-model="needChange" />
              <span>Precisa de troco?</span>
            </label>
            <input 
              v-if="needChange" 
              v-model="changeAmount" 
              type="text" 
              placeholder="Troco para quanto? (Ex: R$ 50,00)" 
            />
          </div>
        </div>

        <!-- RESUMO DE VALORES -->
        <div class="bill-box">
          <div class="bill-row">
            <span>Subtotal</span>
            <span>R$ {{ subtotal.toFixed(2) }}</span>
          </div>
          <div class="bill-row">
            <span>Taxa de entrega</span>
            <span>R$ {{ deliveryFee.toFixed(2) }}</span>
          </div>
          <div class="bill-row total-row">
            <span>Total a pagar</span>
            <span class="price-highlight">R$ {{ total.toFixed(2) }}</span>
          </div>

          <button class="btn-submit-order" @click="handleSaveOrder">
            Confirmar e Enviar Pedido ➔
          </button>
        </div>

      </div>

    </div>
  </div>
</template>

<style scoped>
.checkout-page {
  width: 100%;
  min-height: calc(100vh - 70px);
  background-color: #f8f9fa; /* Fundo geral claro */
  color: #1f2937;
  padding: 30px 40px;
  box-sizing: border-box;
  display: flex;
  justify-content: center;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.checkout-container {
  width: 100%;
  max-width: 1200px;
  display: grid;
  grid-template-columns: 1fr 420px;
  gap: 24px;
  align-items: stretch;
}

/* PAINEL DE ITENS (ESQUERDA) */
.items-section {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 1px solid #e5e7eb;
}

.section-header h2 {
  font-size: 1.35rem;
  font-weight: 800;
  margin: 0;
  color: #111827;
}

.total-badge {
  background-color: #fef3c7;
  color: #d97706;
  font-weight: 800;
  font-size: 0.85rem;
  padding: 4px 12px;
  border-radius: 20px;
}

.items-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
  max-height: 580px;
  overflow-y: auto;
  padding-right: 6px;
}

.items-list::-webkit-scrollbar {
  width: 6px;
}
.items-list::-webkit-scrollbar-thumb {
  background: #d1d5db;
  border-radius: 10px;
}

/* CARD DO ITEM */
.item-card {
  background-color: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 12px 16px;
  display: flex;
  align-items: center;
  gap: 14px;
}

.item-thumb img {
  width: 52px;
  height: 52px;
  object-fit: cover;
  border-radius: 8px;
}

.item-main {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.item-title {
  font-size: 0.98rem;
  font-weight: 700;
  margin: 0 0 2px 0;
  color: #111827;
}

.item-unit-price {
  font-size: 0.8rem;
  color: #6b7280;
}

/* CONTROLES DE QUANTIDADE (- 1 +) */
.quantity-controls {
  display: flex;
  align-items: center;
  background-color: #ffffff;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  overflow: hidden;
}

.btn-qty {
  background: transparent;
  border: none;
  color: #d97706;
  width: 32px;
  height: 32px;
  font-size: 1.1rem;
  font-weight: 800;
  cursor: pointer;
  transition: background 0.15s;
}

.btn-qty:hover {
  background-color: #f3f4f6;
}

.qty-number {
  font-size: 0.9rem;
  font-weight: 800;
  padding: 0 6px;
  min-width: 20px;
  text-align: center;
  color: #111827;
}

.item-total-price {
  font-weight: 800;
  font-size: 1rem;
  color: #d97706;
  min-width: 80px;
  text-align: right;
}

/* ESTADO VAZIO */
.empty-state {
  text-align: center;
  padding: 60px 20px;
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: 12px;
}

.empty-state h3 {
  font-size: 1.2rem;
  font-weight: 800;
  margin-bottom: 6px;
  color: #111827;
}

.empty-state p {
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 20px;
}

/* PAINEL DE CHECKOUT (DIREITA) */
.checkout-summary-section {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.checkout-box {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 18px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.box-title {
  font-size: 0.85rem;
  font-weight: 800;
  color: #6b7280;
  margin: 0 0 12px 0;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.segmented-control {
  display: flex;
  gap: 8px;
  background-color: #f3f4f6;
  padding: 4px;
  border-radius: 10px;
  border: 1px solid #e5e7eb;
}

.segmented-control button {
  flex: 1;
  background: transparent;
  border: none;
  color: #4b5563;
  padding: 10px 6px;
  border-radius: 8px;
  font-weight: 700;
  font-size: 0.82rem;
  cursor: pointer;
  transition: all 0.2s;
}

.segmented-control button.active {
  background-color: #ffc107;
  color: #000000;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.08);
}

.address-fields {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 12px;
}

.row-2 {
  display: flex;
  gap: 8px;
}

input[type="text"] {
  width: 100%;
  background-color: #f9fafb;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  padding: 11px 12px;
  color: #111827;
  font-size: 0.88rem;
  outline: none;
  box-sizing: border-box;
}

input[type="text"]::placeholder {
  color: #9ca3af;
}

input[type="text"]:focus {
  border-color: #ffc107;
  background-color: #ffffff;
}

.cash-wrapper {
  margin-top: 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.custom-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.85rem;
  color: #374151;
  cursor: pointer;
}

/* RESUMO FINAL */
.bill-box {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 20px;
  margin-top: auto;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.bill-row {
  display: flex;
  justify-content: space-between;
  color: #4b5563;
  font-size: 0.9rem;
  margin-bottom: 8px;
}

.total-row {
  font-size: 1.2rem;
  font-weight: 800;
  color: #111827;
  margin-top: 14px;
  padding-top: 12px;
  border-top: 1px dashed #d1d5db;
}

.price-highlight {
  color: #d97706;
}

.btn-submit-order {
  width: 100%;
  background-color: #ffc107;
  color: #000000;
  border: none;
  padding: 15px;
  border-radius: 12px;
  font-size: 1.05rem;
  font-weight: 800;
  cursor: pointer;
  margin-top: 16px;
  transition: transform 0.1s, background-color 0.2s;
}

.btn-submit-order:hover {
  background-color: #ffcd38;
}

.btn-submit-order:active {
  transform: scale(0.98);
}

.btn-primary-yellow {
  background-color: #ffc107;
  color: #000000;
  border: none;
  padding: 12px 24px;
  border-radius: 10px;
  font-weight: 800;
  cursor: pointer;
}

/* RESPONSIVIDADE (TELA MENOR) */
@media (max-width: 900px) {
  .checkout-container {
    grid-template-columns: 1fr;
  }
}
</style>