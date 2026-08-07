<template>
  <section class="checkout-section">
    <h2 class="section-title-dark">🛒 Seu Carrinho</h2>
    <div class="checkout-wrapper">
      <div class="summary-box">
        <ul class="cart-list">
          <li v-for="item in cartItems" :key="item.id">
            <div>
              <span>{{ item.quantity }}x {{ item.name }}</span>
              <div v-if="item.removedIngredients.length > 0" class="cart-item-obs">
                ⚠️ Sem: {{ item.removedIngredients.join(', ') }}
              </div>
            </div>
            <strong>R$ {{ (item.price * item.quantity).toFixed(2) }}</strong>
          </li>
        </ul>
        <div class="cart-total-final">
          <span>Total:</span>
          <strong>R$ {{ totalPrice.toFixed(2) }}</strong>
        </div>
      </div>

      <div class="address-form">
        <div class="form-control">
          <label>Seu Nome</label>
          <input type="text" v-model="customerForm.name" placeholder="Ex: João Silva" />
        </div>
        <div class="form-control">
          <label>Endereço Completo</label>
          <input type="text" v-model="customerForm.address" placeholder="Rua, Número, Bairro" />
        </div>
      </div>

      <button class="btn-success" :disabled="!customerForm.name || !customerForm.address" @click="handlePlaceOrder">
        CONFIRMAR PEDIDO
      </button>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  menu: { type: Array, required: true }
})

const emit = defineEmits(['order-submitted'])

const customerForm = ref({ name: '', address: '' })

const cartItems = computed(() => props.menu.filter(item => item.quantity > 0))
const totalPrice = computed(() => props.menu.reduce((s, i) => s + (i.price * i.quantity), 0))

const handlePlaceOrder = () => {
  alert(`Pedido enviado para ${customerForm.value.name}!`)
  emit('order-submitted')
}
</script>

<style scoped>
.checkout-section { padding-top: 2rem; }
.section-title-dark { font-size: 1.9rem; font-weight: 900; text-align: center; margin-bottom: 2rem; }
.checkout-wrapper { max-width: 580px; margin: 0 auto; padding: 0 1rem; }
.summary-box { background: #f9f9f9; padding: 1.5rem; border-radius: 15px; margin-bottom: 2rem; }
.cart-list { list-style: none; padding: 0; }
.cart-list li { display: flex; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid #eee; align-items: center; }
.cart-item-obs { font-size: 0.8rem; color: #dc2626; font-weight: 700; margin-top: 4px; }
.cart-total-final { display: flex; justify-content: space-between; font-size: 1.45rem; font-weight: 900; padding-top: 15px; }

.form-control { margin-bottom: 1.5rem; display: flex; flex-direction: column; text-align: left; }
.form-control label { font-weight: 700; margin-bottom: 8px; color: #333; }
.form-control input { padding: 15px; border: 2px solid #eee; border-radius: 10px; font-size: 1rem; }
.form-control input:focus { border-color: #ffbc0d; outline: none; }

.btn-success {
  width: 100%; padding: 18px; background: #22c55e; color: #fff;
  border: none; border-radius: 12px; font-weight: 900; font-size: 1.1rem; cursor: pointer; transition: 0.2s;
}
.btn-success:hover { background: #16a34a; }
.btn-success:disabled { background: #ccc; cursor: not-allowed; }
</style>