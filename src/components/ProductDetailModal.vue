<template>
  <div class="product-detail-view">
    <button class="btn-back-menu" @click="$emit('close')">← Voltar ao Cardápio</button>
    
    <div class="detail-grid">
      <div class="detail-media">
        <img :src="product.image" :alt="product.name" class="detail-main-img" />
      </div>

      <div class="detail-info-panel">
        <span class="detail-badge">PREPARAÇÃO ARTESANAL</span>
        <h2>{{ product.name }}</h2>
        <p class="detail-desc">{{ product.desc }}</p>
        
        <div class="detail-price-box">
          <span class="price-label">Preço Unitário:</span>
          <span class="detail-price">R$ {{ product.price.toFixed(2) }}</span>
        </div>

        <div class="customization-box">
          <h3>Personalize seu Pedido</h3>
          <p class="sub-heading">Desmarque para REMOVER o ingrediente:</p>
          
          <div class="ingredients-list">
            <label 
              v-for="(ingredient, index) in product.ingredients" 
              :key="index"
              class="ingredient-item-label"
              :class="{ 'ingredient-removed': product.removedIngredients.includes(ingredient) }"
            >
              <input 
                type="checkbox" 
                :checked="!product.removedIngredients.includes(ingredient)"
                @change="toggleIngredient(ingredient)"
              />
              <span class="checkbox-custom"></span>
              {{ ingredient }} 
              <span v-if="product.removedIngredients.includes(ingredient)" class="removed-tag">(Removido)</span>
            </label>
          </div>
        </div>

        <div class="nutrition-box">
          <h3>Informação Nutricional (Média)</h3>
          <div class="nutrition-grid">
            <div class="nutrition-badge">
              <span class="nutri-val">{{ product.nutrition.calories }}</span>
              <span class="nutri-lbl">Calorias</span>
            </div>
            <div class="nutrition-badge">
              <span class="nutri-val">{{ product.nutrition.protein }}</span>
              <span class="nutri-lbl">Proteínas</span>
            </div>
            <div class="nutrition-badge">
              <span class="nutri-val">{{ product.nutrition.carbs }}</span>
              <span class="nutri-lbl">Carbos</span>
            </div>
            <div class="nutrition-badge">
              <span class="nutri-val">{{ product.nutrition.fats }}</span>
              <span class="nutri-lbl">Gorduras</span>
            </div>
          </div>
        </div>

        <div class="detail-actions">
          <div class="qty-picker-large">
            <button class="qty-btn-l" @click="adjustQty(-1)">-</button>
            <span class="qty-display-l">{{ tempQuantity }}</span>
            <button class="qty-btn-l plus" @click="adjustQty(1)">+</button>
          </div>

          <button class="btn-add-to-cart" @click="confirmAdd">
            Adicionar ao Pedido Total 🛒
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  product: { type: Object, required: true }
})

const emit = defineEmits(['close', 'add-to-cart'])

const tempQuantity = ref(props.product.quantity > 0 ? props.product.quantity : 1)

watch(() => props.product, (newVal) => {
  tempQuantity.value = newVal.quantity > 0 ? newVal.quantity : 1
})

const adjustQty = (amt) => {
  if (tempQuantity.value + amt >= 1) {
    tempQuantity.value += amt
  }
}

const toggleIngredient = (ingredient) => {
  const list = props.product.removedIngredients
  if (list.includes(ingredient)) {
    props.product.removedIngredients = list.filter(i => i !== ingredient)
  } else {
    props.product.removedIngredients.push(ingredient)
  }
}

const confirmAdd = () => {
  emit('add-to-cart', { product: props.product, quantity: tempQuantity.value })
}
</script>

<style scoped>
.product-detail-view { max-width: 1000px; margin: 2rem auto; padding: 0 1.5rem; text-align: left; }
.btn-back-menu {
  background: #f3f4f6; border: none; padding: 10px 22px; border-radius: 50px;
  font-weight: 700; color: #374151; cursor: pointer; transition: 0.2s; margin-bottom: 1.5rem;
}
.btn-back-menu:hover { background: #e5e7eb; }

.detail-grid { display: flex; gap: 3rem; flex-wrap: wrap; }
.detail-media { flex: 1; min-width: 300px; }
.detail-main-img { width: 100%; border-radius: 24px; box-shadow: 0 12px 30px rgba(0,0,0,0.07); object-fit: cover; height: 390px; }

.detail-info-panel { flex: 1.2; min-width: 320px; }
.detail-badge { background: #fef3c7; color: #d97706; font-size: 0.75rem; font-weight: 800; padding: 4px 12px; border-radius: 50px; }
.detail-info-panel h2 { font-size: 2.4rem; font-weight: 900; color: #111; margin: 0.5rem 0; }
.detail-desc { color: #4b5563; font-size: 1.05rem; line-height: 1.55; margin-bottom: 1.5rem; }

.detail-price-box {
  background: #fff5f5; padding: 1rem 1.5rem; border-radius: 16px; border-left: 5px solid #dc2626;
  display: flex; align-items: center; gap: 1rem; margin-bottom: 1.8rem;
}
.price-label { font-size: 0.95rem; font-weight: 700; color: #dc2626; }
.detail-price { font-size: 1.9rem; font-weight: 900; color: #dc2626; }

.customization-box { background: #fafafa; border: 1px solid #f3f4f6; padding: 1.5rem; border-radius: 20px; margin-bottom: 1.8rem; }
.customization-box h3, .nutrition-box h3 { font-size: 1.15rem; font-weight: 800; color: #111; margin-top: 0; margin-bottom: 4px; }
.sub-heading { font-size: 0.85rem; color: #6b7280; margin-bottom: 1rem; }

.ingredients-list { display: flex; flex-direction: column; gap: 9px; }
.ingredient-item-label {
  display: flex; align-items: center; gap: 12px; font-weight: 600; color: #374151;
  cursor: pointer; padding: 9px 14px; border-radius: 12px; background: #fff; border: 1px solid #eaeaea;
  user-select: none; transition: 0.2s;
}
.ingredient-removed { color: #9ca3af; text-decoration: line-through; background: #f3f4f6; border-color: #e5e7eb; }
.removed-tag { font-size: 0.8rem; font-weight: 700; color: #dc2626; text-decoration: none !important; margin-left: auto; }

.nutrition-box { border: 1px solid #e5e7eb; padding: 1.5rem; border-radius: 20px; margin-bottom: 2rem; }
.nutrition-grid { display: flex; gap: 10px; margin-top: 1rem; flex-wrap: wrap; }
.nutrition-badge {
  flex: 1; min-width: 72px; background: #f9fafb; border: 1px solid #f3f4f6;
  padding: 12px 6px; border-radius: 12px; text-align: center; display: flex; flex-direction: column;
}
.nutri-val { font-size: 1.05rem; font-weight: 800; color: #111; }
.nutri-lbl { font-size: 0.75rem; color: #6b7280; font-weight: 600; margin-top: 2px; }

.detail-actions { display: flex; gap: 1.5rem; align-items: center; }
.qty-picker-large { display: flex; align-items: center; background: #111; border-radius: 50px; padding: 6px; }
.qty-btn-l { background: none; border: none; color: #fff; width: 40px; height: 40px; font-weight: 900; cursor: pointer; font-size: 1.4rem; }
.qty-btn-l.plus { color: #ffbc0d; }
.qty-display-l { color: #fff; font-size: 1.25rem; font-weight: 800; padding: 0 12px; min-width: 25px; text-align: center; }

.btn-add-to-cart {
  flex-grow: 1; background: #ffbc0d; color: #111; font-weight: 900; font-size: 1.1rem;
  padding: 16px; border: none; border-radius: 50px; cursor: pointer; transition: 0.2s;
  box-shadow: 0 5px 15px rgba(255,188,13,0.25);
}
.btn-add-to-cart:hover { background: #e5a900; transform: translateY(-1px); }
</style>