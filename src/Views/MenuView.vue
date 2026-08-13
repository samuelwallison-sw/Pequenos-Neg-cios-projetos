<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
  menu: Array<any>
}>()

const emit = defineEmits(['navigate'])

// Estado para controlar o modal de detalhes do produto
const selectedProduct = ref<any>(null)
const customNotes = ref('')

function openDetail(item: any) {
  selectedProduct.value = item
  customNotes.value = item.notes || ''
}

function closeDetail() {
  selectedProduct.value = null
  customNotes.value = ''
}

function confirmAdd() {
  if (selectedProduct.value) {
    selectedProduct.value.quantity++
    selectedProduct.value.notes = customNotes.value
  }
  closeDetail()
}

function removeItem(item: any) {
  if (item.quantity > 0) {
    item.quantity--
  }
}
</script>

<template>
  <div class="menu-container">
    <h2 class="section-title">📜 Nosso Cardápio</h2>

    <div class="menu-grid">
      <div 
        v-for="item in props.menu" 
        :key="item.id" 
        class="card"
        @click="openDetail(item)"
      >
        <img :src="item.image" :alt="item.name" class="card-img" />
        
        <div class="card-body">
          <h3>{{ item.name }}</h3>
          <p class="desc">{{ item.desc }}</p>
          
          <div class="card-footer">
            <span class="price">R$ {{ item.price.toFixed(2) }}</span>

            <div class="controls" @click.stop>
              <button v-if="item.quantity > 0" class="btn-qty" @click="removeItem(item)">-</button>
              <span v-if="item.quantity > 0" class="qty">{{ item.quantity }}</span>
              <button class="btn-add" @click="openDetail(item)">
                {{ item.quantity > 0 ? '+' : 'Ver / Adicionar' }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- MODAL DE DETALHES / REMOVER INGREDIENTES -->
    <div v-if="selectedProduct" class="modal-overlay" @click.self="closeDetail">
      <div class="modal-content">
        <button class="btn-close" @click="closeDetail">✕</button>

        <img :src="selectedProduct.image" :alt="selectedProduct.name" class="modal-img" />
        
        <h3>{{ selectedProduct.name }}</h3>
        <p class="modal-desc">{{ selectedProduct.desc }}</p>

        <div class="ingredients-box" v-if="selectedProduct.ingredients">
          <strong>📋 Rótulo / Ingredientes:</strong>
          <p>{{ selectedProduct.ingredients }}</p>
        </div>

        <div class="field">
          <label><strong>Personalizar pedido (ex: Sem cebola, molho à parte):</strong></label>
          <input 
            type="text" 
            v-model="customNotes" 
            placeholder="Digite aqui as alterações do lanche..."
            class="modal-input" 
          />
        </div>

        <div class="modal-footer">
          <span class="modal-price">R$ {{ selectedProduct.price.toFixed(2) }}</span>
          <button class="btn-confirm-add" @click="confirmAdd">
            Adicionar ao Carrinho 🛒
          </button>
        </div>
      </div>
    </div>

    <!-- BOTÃO FLUTUANTE PARA O CARRINHO -->
    <div class="floating-bar">
      <button class="btn-checkout" @click="emit('navigate', 'checkout')">
        Ir para o Carrinho 🛒
      </button>
    </div>
  </div>
</template>

<style scoped>
.menu-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 30px 20px 80px;
}

.section-title { text-align: center; font-size: 2rem; margin-bottom: 24px; }

.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

.card {
  background: #ffffff;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0,0,0,0.08);
  display: flex;
  flex-direction: column;
  cursor: pointer;
  transition: transform 0.2s;
}

.card:hover { transform: translateY(-4px); }

.card-img { width: 100%; height: 180px; object-fit: cover; }
.card-body { padding: 16px; display: flex; flex-direction: column; flex: 1; }
.desc { font-size: 0.85rem; color: #6b7280; margin: 8px 0 16px; flex: 1; }
.card-footer { display: flex; justify-content: space-between; align-items: center; }
.price { font-weight: 800; font-size: 1.1rem; color: #111827; }

.controls { display: flex; align-items: center; gap: 6px; }
.btn-add { background: #ffbc0d; border: none; padding: 8px 14px; border-radius: 20px; font-weight: 800; cursor: pointer; }
.btn-qty { background: #e5e7eb; border: none; width: 28px; height: 28px; border-radius: 50%; font-weight: bold; cursor: pointer; }
.qty { font-weight: bold; }

/* MODAL DE DETALHES */
.modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
  padding: 15px;
}

.modal-content {
  background: #ffffff;
  border-radius: 20px;
  width: 100%;
  max-width: 450px;
  padding: 20px;
  position: relative;
  max-height: 90vh;
  overflow-y: auto;
}

.btn-close {
  position: absolute;
  top: 15px;
  right: 15px;
  background: #e5e7eb;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  font-weight: bold;
  cursor: pointer;
}

.modal-img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 12px;
}

.modal-desc { color: #4b5563; margin: 8px 0 14px; font-size: 0.9rem; }

.ingredients-box {
  background: #f3f4f6;
  padding: 10px;
  border-radius: 8px;
  font-size: 0.85rem;
  margin-bottom: 14px;
}

.field { margin-bottom: 16px; text-align: left; }
.field label { font-size: 0.85rem; display: block; margin-bottom: 6px; }
.modal-input {
  width: 100%;
  padding: 10px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  box-sizing: border-box;
}

.modal-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 15px;
  border-top: 1px solid #e5e7eb;
  padding-top: 12px;
}

.modal-price { font-size: 1.25rem; font-weight: 800; color: #111; }
.btn-confirm-add {
  background: #ffbc0d;
  border: none;
  padding: 12px 20px;
  border-radius: 30px;
  font-weight: 800;
  cursor: pointer;
}

.floating-bar {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
}

.btn-checkout {
  background: #111111;
  color: #ffffff;
  border: 2px solid #ffbc0d;
  padding: 14px 28px;
  border-radius: 50px;
  font-weight: 800;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(0,0,0,0.3);
}
</style>