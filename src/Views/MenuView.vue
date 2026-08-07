<template>
  <section class="menu-section">
    <div v-if="!selectedProduct">
      <div class="menu-hero-mini">
        <div class="mcd-banner-overlay"></div>
        <img 
          src="https://images.unsplash.com/photo-1594212699903-ec8a3eca50f5?q=80&w=1600&auto=format&fit=crop" 
          alt="Destaque Cardápio" 
          class="mcd-banner-img"
        />
        <h2 class="menu-floating-title">Cardápio Real <span>Burguer Zap</span></h2>
      </div>

      <div class="menu-content-wrapper">
        <p class="menu-hint-text">💡 Clique no produto para ver os detalhes e personalizar seu pedido</p>
        
        <div class="menu-flex-container">
          <div 
            v-for="item in menu" 
            :key="item.id" 
            class="menu-item-card clickable-card"
            @click="selectedProduct = item"
          >
            <div class="item-image-wrapper">
              <img :src="item.image" :alt="item.name" class="product-image" />
              <div v-if="item.id === 1" class="badge-destaque">MAIS PEDIDO</div>
            </div>
            
            <div class="item-meta">
              <h3>{{ item.name }}</h3>
              <p class="description">{{ item.desc }}</p>
              <div class="price-row-simple">
                <strong>R$ {{ item.price.toFixed(2) }}</strong>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <ProductDetailModal 
      v-else 
      :product="selectedProduct" 
      @close="selectedProduct = null"
      @add-to-cart="handleAddToCart"
    />

    <div class="sticky-summary-bar" v-if="totalPrice > 0 && !selectedProduct">
      <div class="total-preview">
        <span>Total selecionado:</span>
        <strong>R$ {{ totalPrice.toFixed(2) }}</strong>
      </div>
      <button class="btn-cta-small" @click="$emit('navigate', 'checkout')">
        Finalizar Pedido 🛒
      </button>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import ProductDetailModal from '../components/ProductDetailModal.vue'

const props = defineProps({
  menu: { type: Array, required: true }
})

const emit = defineEmits(['navigate'])

const selectedProduct = ref(null)

const totalPrice = computed(() => 
  props.menu.reduce((sum, item) => sum + (item.price * item.quantity), 0)
)

const handleAddToCart = ({ product, quantity }) => {
  product.quantity = quantity
  selectedProduct.value = null
}
</script>

<style scoped>
.mcd-banner-img { width: 100%; height: 100%; object-fit: cover; display: block; }
.mcd-banner-overlay {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
  background: linear-gradient(to bottom, rgba(0,0,0,0.15), rgba(0,0,0,0.5));
  z-index: 1;
}

.menu-hero-mini {
  position: relative; width: 100%; height: 28vh; overflow: hidden;
  margin-bottom: 15px;
}
.menu-floating-title {
  position: absolute; bottom: 25%; left: 5%; color: #fff; z-index: 2;
  font-size: 2.4rem; font-weight: 900; text-shadow: 2px 2px 10px rgba(0,0,0,0.6);
}
.menu-floating-title span { color: #ffbc0d; }

.menu-content-wrapper { background: #fff; padding: 1rem 2rem 4rem 2rem; }
.menu-hint-text { color: #6b7280; font-size: 0.95rem; margin-bottom: 2.5rem; font-weight: 500; }
.menu-flex-container { display: flex; flex-wrap: wrap; gap: 2.5rem; justify-content: center; }

.menu-item-card {
  width: 290px; background: #fff; border-radius: 20px; border: 1px solid #f0f0f0;
  overflow: hidden; box-shadow: 0 8px 22px rgba(0,0,0,0.04); transition: 0.3s;
}
.clickable-card { cursor: pointer; }
.clickable-card:hover { transform: translateY(-6px); border-color: #ffbc0d; box-shadow: 0 12px 30px rgba(0,0,0,0.08); }

.item-image-wrapper { position: relative; width: 100%; height: 190px; }
.product-image { width: 100%; height: 100%; object-fit: cover; }
.badge-destaque {
  position: absolute; top: 12px; right: 12px; background: #dc2626;
  color: #fff; font-size: 0.7rem; font-weight: 900; padding: 5px 12px; border-radius: 50px;
}

.item-meta { padding: 1.2rem; text-align: left; display: flex; flex-direction: column; }
.item-meta h3 { font-size: 1.25rem; font-weight: 800; color: #111; margin-bottom: 6px; }
.description { font-size: 0.85rem; color: #6b7280; line-height: 1.45; margin-bottom: 12px; min-height: 40px; }
.price-row-simple { font-size: 1.15rem; color: #111; font-weight: 700; margin-top: auto; }

.sticky-summary-bar {
  position: fixed; bottom: 25px; left: 50%; transform: translateX(-50%);
  width: 90%; max-width: 480px; background: #111; color: #fff;
  padding: 14px 24px; border-radius: 100px; display: flex;
  justify-content: space-between; align-items: center; z-index: 100;
  border: 2px solid #ffbc0d; box-shadow: 0 12px 28px rgba(0,0,0,0.25);
}
.total-preview strong { color: #ffbc0d; font-size: 1.45rem; display: block; }
.btn-cta-small { background: #ffbc0d; border: none; padding: 12px 24px; border-radius: 50px; font-weight: 900; cursor: pointer; }
</style>