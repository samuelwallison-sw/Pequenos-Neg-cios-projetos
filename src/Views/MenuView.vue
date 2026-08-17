<script setup lang="ts">
import { ref, computed } from 'vue'

const emit = defineEmits(['add-to-cart'])

const selectedCategory = ref<string>('all')
const selectedProductModal = ref<any>(null)

// CATEGORIAS COM ÍCONES E IMAGENS VARIADAS
const categories = [
  { id: 'burgers', name: 'Sanduíches & Burgers', icon: '🍔', img: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=200&auto=format&fit=crop&q=60' },
  { id: 'sides', name: 'Acompanhamentos', icon: '🍟', img: 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=200&auto=format&fit=crop&q=60' },
  { id: 'desserts', name: 'Sobremesas', icon: '🍦', img: 'https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=200&auto=format&fit=crop&q=60' },
  { id: 'drinks', name: 'Bebidas Frias', icon: '🥤', img: 'https://images.unsplash.com/photo-1622483767028-3f66f32aef97?w=200&auto=format&fit=crop&q=60' }
]

// LISTA VARIADA DE PRODUTOS
const products = ref([
  // BURGERS
  {
    id: 1,
    category: 'burgers',
    name: 'Smash Bacon',
    description: '2x Smash 90g, muito bacon crocante e cheddar cremoso no pão brioche.',
    ingredients: ['Pão Brioche', '2x Blend Smash 90g', 'Queijo Cheddar Fatiado', 'Bacon Crocante', 'Maionese da Casa'],
    labels: ['🔥 Mais Vendido', '🥓 Contém Bacon'],
    price: 32.90,
    image: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 2,
    category: 'burgers',
    name: 'Master Cheddar',
    description: 'Blend 150g, queijo prato, picles, cebola roxa e molho especial Zap.',
    ingredients: ['Pão com Gergelim', 'Blend bovino 150g', 'Queijo Prato', 'Picles artesanal', 'Cebola roxa', 'Molho Zap'],
    labels: ['⭐ Artesanal'],
    price: 26.00,
    image: 'https://images.unsplash.com/photo-1586190848861-99aa4a171e90?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 3,
    category: 'burgers',
    name: 'Duplo Salada Burger',
    description: 'Dois hambúrgueres bovinos, alface fresca, tomate, queijo duplo e maionese verde.',
    ingredients: ['Pão Tradicional', '2x Blend Bovino 100g', 'Queijo Muçarela', 'Alface Americana', 'Tomate', 'Maionese Verde'],
    labels: ['🥬 Clássico'],
    price: 29.90,
    image: 'https://images.unsplash.com/photo-1550547660-d9450f859349?w=500&auto=format&fit=crop&q=80'
  },

  // ACOMPANHAMENTOS
  {
    id: 4,
    category: 'sides',
    name: 'Batata Rústica',
    description: 'Porção grande com molho de queijo cheddar e farofa de bacon crocante.',
    ingredients: ['Batatas rústicas fritas', 'Molho de queijo cheddar', 'Farofa de bacon'],
    labels: ['🍟 Porção Grande'],
    price: 18.50,
    image: 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 5,
    category: 'sides',
    name: 'Onion Rings Crocantes',
    description: 'Anéis de cebola empanados e dourados, acompanhados de molho barbecue.',
    ingredients: ['Anéis de cebola empanados', 'Molho Barbecue'],
    labels: ['🧅 Crocante'],
    price: 16.90,
    image: 'https://images.unsplash.com/photo-1639024471283-03518883512d?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 6,
    category: 'sides',
    name: 'Nuggets Crocantes (8 un)',
    description: 'Empanados de frango crocantes por fora e suculentos por dentro.',
    ingredients: ['Empanados de peito de frango', 'Molho Mostarda e Mel'],
    labels: ['🍗 Favorito'],
    price: 15.00,
    image: 'https://images.unsplash.com/photo-1562967914-608f82629710?w=500&auto=format&fit=crop&q=80'
  },

  // SOBREMESAS
  {
    id: 7,
    category: 'desserts',
    name: 'Milkshake de Ovomaltine',
    description: '400ml de pura cremosidade com calda de chocolate e flocos crocantes.',
    ingredients: ['Sorvete de baunilha', 'Leite', 'Ovomaltine', 'Calda de chocolate fudge'],
    labels: ['🍦 400ml', '⭐ Especial'],
    price: 19.90,
    image: 'https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 8,
    category: 'desserts',
    name: 'Sundae de Morango',
    description: 'Sorvete cremoso de baunilha coberto com calda especial de morango com pedaços.',
    ingredients: ['Sorvete de baunilha', 'Calda de morango artesanal', 'Castanhas picadas'],
    labels: ['🍓 Doce de Verão'],
    price: 12.00,
    image: 'https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=500&auto=format&fit=crop&q=80'
  },

  // BEBIDAS
  {
    id: 9,
    category: 'drinks',
    name: 'Coca-Cola Zero 350ml',
    description: 'Lata gelada de 350ml.',
    ingredients: ['Refrigerante de cola sem açúcar'],
    labels: ['🥤 Gelado'],
    price: 7.00,
    image: 'https://images.unsplash.com/photo-1622483767028-3f66f32aef97?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 10,
    category: 'drinks',
    name: 'Suco Natural de Laranja 500ml',
    description: 'Suco 100% natural espremido na hora.',
    ingredients: ['Laranjas frescas espremidas', 'Gelo'],
    labels: ['🍊 100% Natural'],
    price: 10.00,
    image: 'https://images.unsplash.com/photo-1613478223719-2ab802602423?w=500&auto=format&fit=crop&q=80'
  }
])

const filteredProducts = computed(() => {
  if (selectedCategory.value === 'all') return products.value
  return products.value.filter(p => p.category === selectedCategory.value)
})

const handleAddToCart = (product: any) => {
  emit('add-to-cart', product)
  if (selectedProductModal.value) {
    selectedProductModal.value = null
  }
}
</script>

<template>
  <div class="menu-page">
    <div class="menu-hero">
      <span class="hero-tag">CARDÁPIO COMPLETO</span>
      <h1>Escolha suas categorias favoritas</h1>
      <p>Navegue pelas nossas opções e veja a composição dos pratos</p>
    </div>

    <!-- GRID DE CATEGORIAS -->
    <div class="category-grid-section">
      <div 
        class="cat-card" 
        :class="{ active: selectedCategory === 'all' }" 
        @click="selectedCategory = 'all'"
      >
        <div class="cat-icon-box">⭐</div>
        <h3>Todos os Produtos</h3>
      </div>

      <div 
        v-for="cat in categories" 
        :key="cat.id" 
        class="cat-card" 
        :class="{ active: selectedCategory === cat.id }" 
        @click="selectedCategory = cat.id"
      >
        <div class="cat-img-box"><img :src="cat.img" :alt="cat.name" /></div>
        <h3>{{ cat.name }}</h3>
      </div>
    </div>

    <!-- TABS RÁPIDAS -->
    <div class="tabs-bar">
      <button 
        :class="{ active: selectedCategory === 'all' }" 
        @click="selectedCategory = 'all'"
      >
        ⭐ Todos
      </button>
      <button 
        v-for="cat in categories" 
        :key="cat.id" 
        :class="{ active: selectedCategory === cat.id }" 
        @click="selectedCategory = cat.id"
      >
        {{ cat.icon }} {{ cat.name }}
      </button>
    </div>

    <!-- LISTA DE PRODUTOS DA CATEGORIA -->
    <div class="products-section">
      <div class="section-header">
        <h2>
          {{ selectedCategory === 'all' ? 'Todos os Produtos' : categories.find(c => c.id === selectedCategory)?.name }}
        </h2>
        <span class="product-count">{{ filteredProducts.length }} itens encontrados</span>
      </div>

      <div class="products-grid">
        <div v-for="product in filteredProducts" :key="product.id" class="product-card">
          <div class="product-image-container">
            <img :src="product.image" :alt="product.name" />
          </div>

          <div class="product-details">
            <div class="labels-row" v-if="product.labels">
              <span v-for="(lbl, idx) in product.labels" :key="idx" class="badge-label">{{ lbl }}</span>
            </div>

            <h3 class="product-title">{{ product.name }}</h3>
            <p class="product-description">{{ product.description }}</p>
            
            <button class="btn-ingredients" @click="selectedProductModal = product">
              🔍 Ver Ingredientes & Detalhes
            </button>

            <div class="product-footer">
              <span class="product-price">R$ {{ product.price.toFixed(2) }}</span>
              <button class="btn-add" @click="handleAddToCart(product)">+ Adicionar</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- MODAL DE DETALHES E INGREDIENTES -->
    <div v-if="selectedProductModal" class="modal-overlay" @click.self="selectedProductModal = null">
      <div class="ingredients-modal">
        <button class="close-btn" @click="selectedProductModal = null">✕</button>
        <img :src="selectedProductModal.image" class="modal-img" />
        <h2>{{ selectedProductModal.name }}</h2>
        <p class="modal-desc">{{ selectedProductModal.description }}</p>
        
        <div class="ingredients-list">
          <h4>📋 Ingredientes & Composição:</h4>
          <ul>
            <li v-for="(ing, i) in selectedProductModal.ingredients" :key="i">• {{ ing }}</li>
          </ul>
        </div>

        <div class="modal-footer">
          <span class="modal-price">R$ {{ selectedProductModal.price.toFixed(2) }}</span>
          <button class="btn-add" @click="handleAddToCart(selectedProductModal)">Adicionar ao Pedido</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.menu-page { max-width: 1140px; margin: 0 auto; padding: 20px 20px 60px; font-family: system-ui, -apple-system, sans-serif; }
.menu-hero { text-align: center; margin-bottom: 30px; }
.hero-tag { background: #fff3cd; color: #856404; font-weight: 800; font-size: 0.75rem; padding: 4px 12px; border-radius: 20px; }
.menu-hero h1 { font-size: 2.2rem; font-weight: 900; color: #1a1a1a; margin: 10px 0 6px; }
.menu-hero p { color: #6c757d; font-size: 1rem; }

/* CATEGORIAS */
.category-grid-section { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 16px; margin-bottom: 24px; }
.cat-card { background: #fff; border: 2px solid #e9ecef; border-radius: 16px; padding: 18px 12px; text-align: center; cursor: pointer; transition: all 0.2s; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 10px; }
.cat-card:hover { transform: translateY(-3px); border-color: #ffc107; }
.cat-card.active { border-color: #ffc107; background: #fffdf5; box-shadow: 0 6px 16px rgba(255, 193, 7, 0.2); }
.cat-icon-box { font-size: 2.2rem; }
.cat-img-box img { width: 60px; height: 60px; border-radius: 50%; object-fit: cover; }
.cat-card h3 { font-size: 0.95rem; font-weight: 800; color: #212529; margin: 0; }

/* TABS */
.tabs-bar { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 10px; margin-bottom: 24px; border-bottom: 1px solid #dee2e6; }
.tabs-bar button { background: #f8f9fa; border: 1px solid #ced4da; padding: 8px 16px; border-radius: 20px; font-weight: 700; font-size: 0.85rem; color: #495057; cursor: pointer; white-space: nowrap; }
.tabs-bar button.active { background: #ffc107; color: #000; border-color: #ffc107; }

/* PRODUTOS */
.section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.section-header h2 { font-size: 1.4rem; font-weight: 800; color: #111827; }
.product-count { font-size: 0.85rem; color: #6b7280; font-weight: 600; }

.products-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 24px; }
.product-card { background: #fff; border: 1px solid #e5e7eb; border-radius: 16px; overflow: hidden; display: flex; flex-direction: column; transition: transform 0.2s; }
.product-card:hover { transform: translateY(-4px); box-shadow: 0 10px 20px rgba(0,0,0,0.06); }
.product-image-container img { width: 100%; height: 180px; object-fit: cover; }
.product-details { padding: 16px; display: flex; flex-direction: column; flex: 1; }

.labels-row { display: flex; gap: 6px; margin-bottom: 8px; flex-wrap: wrap; }
.badge-label { background: #f3f4f6; color: #374151; font-size: 0.72rem; font-weight: 700; padding: 2px 8px; border-radius: 6px; }

.product-title { font-size: 1.1rem; font-weight: 800; margin-bottom: 4px; color: #111827; }
.product-description { font-size: 0.85rem; color: #6b7280; margin-bottom: 12px; flex: 1; line-height: 1.4; }

.btn-ingredients { background: none; border: none; color: #d97706; font-size: 0.8rem; font-weight: 700; cursor: pointer; text-align: left; padding: 0; margin-bottom: 14px; text-decoration: underline; }

.product-footer { display: flex; justify-content: space-between; align-items: center; margin-top: auto; }
.product-price { font-size: 1.15rem; font-weight: 900; color: #111827; }
.btn-add { background: #ffc107; color: #000; border: none; padding: 10px 16px; border-radius: 10px; font-weight: 800; cursor: pointer; }
.btn-add:hover { background: #ffcd38; }

/* MODAL DE INGREDIENTES */
.modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.6); display: flex; align-items: center; justify-content: center; z-index: 999; padding: 15px; }
.ingredients-modal { background: #fff; border-radius: 20px; max-width: 440px; width: 100%; padding: 20px; position: relative; max-height: 90vh; overflow-y: auto; }
.close-btn { position: absolute; top: 15px; right: 15px; background: #eee; border: none; border-radius: 50%; width: 30px; height: 30px; cursor: pointer; font-weight: bold; }
.modal-img { width: 100%; height: 180px; object-fit: cover; border-radius: 12px; margin-bottom: 12px; }
.modal-desc { font-size: 0.9rem; color: #4b5563; margin-bottom: 10px; }
.ingredients-list { background: #f9fafb; padding: 12px; border-radius: 10px; margin: 12px 0; }
.ingredients-list h4 { font-size: 0.9rem; font-weight: 800; margin: 0 0 6px 0; }
.ingredients-list ul { list-style: none; padding: 0; margin: 0; font-size: 0.88rem; color: #4b5563; }
.modal-footer { display: flex; justify-content: space-between; align-items: center; margin-top: 16px; }
.modal-price { font-size: 1.3rem; font-weight: 900; }
</style>