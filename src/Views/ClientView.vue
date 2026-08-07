<template>
  <div class="client-container">
    
    <transition name="fade" mode="out-in">
      <section v-if="activeStep === 'home'" class="welcome-section">
        <div class="mcd-hero-banner">
          <div class="mcd-banner-overlay"></div>
          <img 
            src="https://images.unsplash.com/photo-1561758033-d89a9ad46330?q=80&w=1600&auto=format&fit=crop" 
            alt="Destaque Home Burguer Zap" 
            class="mcd-banner-img"
          />
        </div>

        <div class="mcd-action-area">
          <h2 class="mcd-title">O melhor burger da região!</h2>
          <p class="mcd-subtitle">Ingredientes selecionados e aquele sabor grelhado que você só encontra aqui no Burguer Zap.</p>
          <button class="btn-mcd-primary" @click="$emit('navigate', 'menu')">
            🍔 PEÇER AGORA
          </button>
        </div>
      </section>

      <section v-else-if="activeStep === 'menu'" class="menu-section">
        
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
                @click="openProductDetail(item)"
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

        <div v-else class="product-detail-view">
          <button class="btn-back-menu" @click="closeProductDetail">← Voltar ao Cardápio</button>
          
          <div class="detail-grid">
            <div class="detail-media">
              <img :src="selectedProduct.image" :alt="selectedProduct.name" class="detail-main-img" />
            </div>

            <div class="detail-info-panel">
              <span class="detail-badge">PREPARAÇÃO ARTESANAL</span>
              <h2>{{ selectedProduct.name }}</h2>
              <p class="detail-desc">{{ selectedProduct.desc }}</p>
              
              <div class="detail-price-box">
                <span class="price-label">Preço Unitário:</span>
                <span class="detail-price">R$ {{ selectedProduct.price.toFixed(2) }}</span>
              </div>

              <div class="customization-box">
                <h3>Personalize seu Pedido</h3>
                <p class="sub-heading">Desmarque para REMOVER o ingrediente:</p>
                
                <div class="ingredients-list">
                  <label 
                    v-for="(ingredient, index) in selectedProduct.ingredients" 
                    :key="index"
                    class="ingredient-item-label"
                    :class="{ 'ingredient-removed': selectedProduct.removedIngredients.includes(ingredient) }"
                  >
                    <input 
                      type="checkbox" 
                      :checked="!selectedProduct.removedIngredients.includes(ingredient)"
                      @change="toggleIngredient(ingredient)"
                    />
                    <span class="checkbox-custom"></span>
                    {{ ingredient }} 
                    <span v-if="selectedProduct.removedIngredients.includes(ingredient)" class="removed-tag">(Removido)</span>
                  </label>
                </div>
              </div>

              <div class="nutrition-box">
                <h3>Informação Nutricional (Média)</h3>
                <div class="nutrition-grid">
                  <div class="nutrition-badge">
                    <span class="nutri-val">{{ selectedProduct.nutrition.calories }}</span>
                    <span class="nutri-lbl">Calorias</span>
                  </div>
                  <div class="nutrition-badge">
                    <span class="nutri-val">{{ selectedProduct.nutrition.protein }}</span>
                    <span class="nutri-lbl">Proteínas</span>
                  </div>
                  <div class="nutrition-badge">
                    <span class="nutri-val">{{ selectedProduct.nutrition.carbs }}</span>
                    <span class="nutri-lbl">Carbos</span>
                  </div>
                  <div class="nutrition-badge">
                    <span class="nutri-val">{{ selectedProduct.nutrition.fats }}</span>
                    <span class="nutri-lbl">Gorduras</span>
                  </div>
                </div>
              </div>

              <div class="detail-actions">
                <div class="qty-picker-large">
                  <button class="qty-btn-l" @click="adjustDetailQty(-1)">-</button>
                  <span class="qty-display-l">{{ tempQuantity }}</span>
                  <button class="qty-btn-l plus" @click="adjustDetailQty(1)">+</button>
                </div>

                <button class="btn-add-to-cart" @click="confirmAddToCart">
                  Adicionar ao Pedido Total 🛒
                </button>
              </div>
            </div>
          </div>
        </div>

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

      <section v-else-if="activeStep === 'checkout'" class="checkout-section">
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

          <button class="btn-success" :disabled="!customerForm.name || !customerForm.address" @click="placeOrder">
            CONFIRMAR PEDIDO
          </button>
        </div>
      </section>
    </transition>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const imgCheddar = 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?q=80&w=1000&auto=format&fit=crop'
const imgSmash = 'https://images.unsplash.com/photo-1553979459-d2229ba7433b?q=80&w=1000&auto=format&fit=crop'
const imgBatata = 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?q=80&w=1000&auto=format&fit=crop'
const imgMilkshake = 'https://images.unsplash.com/photo-1572490122747-3968b75cc699?q=80&w=1000&auto=format&fit=crop'

defineProps({ activeStep: String })
const emit = defineEmits(['navigate'])

const menu = ref([
  { 
    id: 1, 
    name: 'Master Cheddar', 
    desc: '150g de carne artesanal, muito cheddar derretido e cebola caramelizada.', 
    price: 34.90, 
    image: imgCheddar, 
    quantity: 0,
    ingredients: ['Pão Brioche', 'Hambúrguer 150g', 'Queijo Cheddar', 'Cebola Caramelizada'],
    removedIngredients: [],
    nutrition: { calories: '680 kcal', protein: '34g', carbs: '42g', fats: '39g' }
  },
  { 
    id: 2, 
    name: 'Smash Bacon', 
    desc: 'Dois blends prensados de 90g, queijo prato derretido e fatias de bacon crocante.', 
    price: 38.00, 
    image: imgSmash, 
    quantity: 0,
    ingredients: ['Pão de Hambúrguer', '2x Blends 90g', 'Queijo Prato', 'Bacon Crocante', 'Maionese Especial'],
    removedIngredients: [],
    nutrition: { calories: '740 kcal', protein: '46g', carbs: '38g', fats: '44g' }
  },
  { 
    id: 3, 
    name: 'Batata Suprema', 
    desc: 'Batatas fritas selecionadas super crocantes com sal e um toque leve de alecrim.', 
    price: 14.50, 
    image: imgBatata, 
    quantity: 0,
    ingredients: ['Batata Frita Especial', 'Sal Refinado', 'Alecrim Fresco'],
    removedIngredients: [],
    nutrition: { calories: '310 kcal', protein: '4g', carbs: '41g', fats: '12g' }
  },
  { 
    id: 4, 
    name: 'Milkshake 400ml', 
    desc: 'Milkshake cremoso de Ovomaltine batido na hora com calda de chocolate premium.', 
    price: 16.00, 
    image: imgMilkshake, 
    quantity: 0,
    ingredients: ['Sorvete de Baunilha', 'Leite Integral', 'Flocos de Ovomaltine', 'Calda de Chocolate'],
    removedIngredients: [],
    nutrition: { calories: '480 kcal', protein: '8g', carbs: '65g', fats: '14g' }
  }
])

const selectedProduct = ref(null)
const tempQuantity = ref(1)

const openProductDetail = (item) => {
  selectedProduct.value = item
  tempQuantity.value = item.quantity > 0 ? item.quantity : 1
}

const closeProductDetail = () => { selectedProduct.value = null }
const adjustDetailQty = (amt) => { if (tempQuantity.value + amt >= 1) tempQuantity.value += amt }

const toggleIngredient = (ingredient) => {
  if (!selectedProduct.value) return
  const list = selectedProduct.value.removedIngredients
  if (list.includes(ingredient)) {
    selectedProduct.value.removedIngredients = list.filter(i => i !== ingredient)
  } else {
    selectedProduct.value.removedIngredients.push(ingredient)
  }
}

const confirmAddToCart = () => {
  if (selectedProduct.value) {
    selectedProduct.value.quantity = tempQuantity.value
    closeProductDetail()
  }
}

const customerForm = ref({ name: '', address: '' })
const cartItems = computed(() => menu.value.filter(item => item.quantity > 0))
const totalPrice = computed(() => menu.value.reduce((s, i) => s + (i.price * i.quantity), 0))

const placeOrder = () => {
  alert(`Pedido enviado para ${customerForm.value.name}!`);
  menu.value.forEach(i => {
    i.quantity = 0
    i.removedIngredients = []
  });
  emit('navigate', 'home');
}
</script>

<style scoped>
.client-container { width: 100%; min-height: 100vh; background-color: #ffffff; }

/* 1. CONTAINER DO BANNER (MANTÉM RETA SEM CLIP-PATH) */
.mcd-hero-banner {
  position: relative; 
  width: 100%; 
  height: 55vh; 
  overflow: hidden;
}

/* Garante o enquadramento perfeito dos itens laterais */
.mcd-banner-img { 
  width: 100%; 
  height: 100%; 
  object-fit: cover; 
  object-position: center 35%; /* Foca na altura ideal do combo */
  display: block; 
}

.mcd-banner-overlay {
  position: absolute; top: 0; left: 0; width: 100%; height: 100%;
  background: linear-gradient(to bottom, rgba(0,0,0,0.15), rgba(0,0,0,0.5));
  z-index: 1;
}

/* 2. ÁREA INFERIOR DE TEXTO E BOTÃO - TOTALMENTE BRANCA */
.mcd-action-area { 
  padding: 4.5rem 1.5rem; 
  text-align: center; 
  background-color: #ffffff; 
}
.mcd-title { 
  font-size: 2.6rem; 
  font-weight: 900; 
  color: #111111; 
  margin-bottom: 1rem; 
  letter-spacing: -0.5px; 
}
.mcd-subtitle { 
  color: #4b5563; 
  margin-bottom: 2.5rem; 
  font-size: 1.15rem; 
  max-width: 620px; 
  margin-left: auto; 
  margin-right: auto;
  line-height: 1.6;
}

.btn-mcd-primary {
  background-color: #ffbc0d; color: #111; font-weight: 900;
  padding: 18px 65px; border: none; border-radius: 50px; font-size: 1.15rem;
  box-shadow: 0 8px 25px rgba(255,188,13,0.35); cursor: pointer; transition: 0.25s ease;
}
.btn-mcd-primary:hover { transform: scale(1.04); background-color: #e5a900; }

/* Mini Banner do Cardápio */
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

/* Cards */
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

/* Detalhes */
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

/* Barra flutuante */
.sticky-summary-bar {
  position: fixed; bottom: 25px; left: 50%; transform: translateX(-50%);
  width: 90%; max-width: 480px; background: #111; color: #fff;
  padding: 14px 24px; border-radius: 100px; display: flex;
  justify-content: space-between; align-items: center; z-index: 100;
  border: 2px solid #ffbc0d; box-shadow: 0 12px 28px rgba(0,0,0,0.25);
}
.total-preview strong { color: #ffbc0d; font-size: 1.45rem; display: block; }
.btn-cta-small { background: #ffbc0d; border: none; padding: 12px 24px; border-radius: 50px; font-weight: 900; cursor: pointer; }

/* Checkout */
.section-title-dark { font-size: 1.9rem; font-weight: 900; text-align: center; margin-bottom: 2rem; }
.checkout-wrapper { max-width: 580px; margin: 0 auto; padding: 0 1rem; }
.summary-box { background: #f9f9f9; padding: 1.5rem; border-radius: 15px; margin-bottom: 2rem; }
.cart-list { list-style: none; padding: 0; }
.cart-list li { display: flex; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid #eee; align-items: center; }
.cart-item-obs { font-size: 0.8rem; color: #dc2626; font-weight: 700; margin-top: 4px; }
.cart-total-final { display: flex; justify-content: space-between; font-size: 1.45rem; font-weight: 900; padding-top: 15px; }

.form-control { margin-bottom: 1.5rem; display: flex; flex-direction: column; }
.form-control label { font-weight: 700; margin-bottom: 8px; color: #333; }
.form-control input { padding: 15px; border: 2px solid #eee; border-radius: 10px; font-size: 1rem; }
.form-control input:focus { border-color: #ffbc0d; outline: none; }

.btn-success {
  width: 100%; padding: 18px; background: #22c55e; color: #fff;
  border: none; border-radius: 12px; font-weight: 900; font-size: 1.1rem; cursor: pointer; transition: 0.2s;
}
.btn-success:hover { background: #16a34a; }
.btn-success:disabled { background: #ccc; cursor: not-allowed; }

.fade-enter-active, .fade-leave-active { transition: opacity 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>