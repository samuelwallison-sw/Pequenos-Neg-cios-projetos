<script setup lang="ts">
import { ref, computed } from 'vue'

const emit = defineEmits(['add-to-cart'])

const selectedCategory = ref<string>('all')
const selectedProductModal = ref<any>(null)

// Controle da aba ativa dentro do Modal
const activeModalTab = ref<'ingredients' | 'allergies'>('ingredients')

// Lista de ingredientes desmarcados/removidos pelo usuário
const removedIngredients = ref<string[]>([])

// CATEGORIAS
const categories = [
  { id: 'burgers', name: 'Sanduíches & Burgers', icon: '🍔', img: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=200&auto=format&fit=crop&q=60' },
  { id: 'sides', name: 'Acompanhamentos', icon: '🍟', img: 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=200&auto=format&fit=crop&q=60' },
  { id: 'desserts', name: 'Sobremesas', icon: '🍦', img: 'https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=200&auto=format&fit=crop&q=60' },
  { id: 'drinks', name: 'Bebidas Frias', icon: '🥤', img: 'https://images.unsplash.com/photo-1622483767028-3f66f32aef97?w=200&auto=format&fit=crop&q=60' }
]

// LISTA DE PRODUTOS COMPLETA COM IMAGENS CORRIGIDAS
const products = ref([
  // BURGERS
  {
    id: 1,
    category: 'burgers',
    name: 'Smash Bacon',
    description: '2x Smash 90g, muito bacon crocante e cheddar cremoso no pão brioche.',
    ingredients: ['Pão Brioche', '2x Blend Smash 90g', 'Queijo Cheddar Fatiado', 'Bacon Crocante', 'Maionese da Casa'],
    allergens: ['Glúten', 'Lactose', 'Derivados de Soja'],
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
    allergens: ['Glúten', 'Lactose', 'Gergelim'],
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
    allergens: ['Glúten', 'Lactose', 'Ovos'],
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
    allergens: ['Lactose'],
    labels: ['🍟 Porção Grande'],
    price: 18.50,
    image: 'https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 5,
    category: 'sides',
    name: 'Bolinho de Carne Desfiada (6un)',
    description: 'Bolinhos crocantes recheados com cupim suculento desfiado e queijo derretido.',
    ingredients: ['Carne de cupim desfiada', 'Massa de mandioca temperada', 'Queijo muçarela', 'Farinha panko'],
    allergens: ['Glúten', 'Lactose'],
    labels: ['🥩 Artesanal', '🔥 Sucesso'],
    price: 24.90,
    image: 'https://images.unsplash.com/photo-1541529086526-db283c563270?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 6,
    category: 'sides',
    name: 'Frango Crocante Strips',
    description: 'Tiras de peito de frango empanadas na farinha panko bem crocante, com molho mostarda e mel.',
    ingredients: ['Tiras de peito de frango', 'Empanado Panko crocante', 'Ervas finas', 'Molho Mostarda e Mel'],
    allergens: ['Glúten', 'Ovos'],
    labels: ['🍗 Super Crocante'],
    price: 22.00,
    image: 'https://images.unsplash.com/photo-1562967914-608f82629710?w=500&auto=format&fit=crop&q=80'
  },

  // SOBREMESAS
  {
    id: 7,
    category: 'desserts',
    name: 'Milkshake de Ovomaltine',
    description: '400ml de pura cremosidade com calda de chocolate e flocos crocantes.',
    ingredients: ['Sorvete de baunilha', 'Leite integral', 'Ovomaltine', 'Calda de chocolate fudge'],
    allergens: ['Lactose', 'Glúten', 'Cevada'],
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
    allergens: ['Lactose', 'Castanhas'],
    labels: ['🍓 Doce de Verão'],
    price: 12.00,
    image: 'https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=500&auto=format&fit=crop&q=80'
  },

  // BEBIDAS (URLS REVISADAS E CORRIGIDAS)
  {
    id: 9,
    category: 'drinks',
    name: 'Coca-Cola Zero 350ml',
    description: 'Lata trincando de gelada de 350ml.',
    ingredients: ['Água carbonatada', 'Extrato de noz de cola', 'Cafeína', 'Adoçantes artificiais'],
    allergens: ['Não contém glúten', 'Contém Fenilalanina'],
    labels: ['🥤 Gelado'],
    price: 7.00,
    image: 'https://images.unsplash.com/photo-1554866585-cd94860890b7?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 10,
    category: 'drinks',
    name: 'Guaraná Antarctica 350ml',
    description: 'Lata de 350ml bem gelada com o sabor original do guaraná.',
    ingredients: ['Água carbonatada', 'Açúcar', 'Extrato de guaraná', 'Acidulante ácido cítrico'],
    allergens: ['Não contém glúten'],
    labels: ['🥤 Gelado', '🇧🇷 Original'],
    price: 6.50,
    image: 'https://images.unsplash.com/photo-1625772299848-391b6a87d7b3?w=500&auto=format&fit=crop&q=80'
  },
  {
    id: 11,
    category: 'drinks',
    name: 'Água Mineral 500ml',
    description: 'Garrafa de água mineral pura e refrescante (Com ou Sem gás).',
    ingredients: ['Água mineral natural'],
    allergens: ['Não contém glúten', 'Sem alergênicos'],
    labels: ['💧 Refrescante'],
    price: 4.50,
    image: 'https://images.unsplash.com/photo-1523362628745-0c100150b504?w=500&auto=format&fit=crop&q=80'
  }
])

const filteredProducts = computed(() => {
  if (selectedCategory.value === 'all') return products.value
  return products.value.filter(p => p.category === selectedCategory.value)
})

const openModal = (product: any) => {
  selectedProductModal.value = product
  removedIngredients.value = []
  activeModalTab.value = 'ingredients'
}

const toggleIngredient = (ing: string) => {
  if (removedIngredients.value.includes(ing)) {
    removedIngredients.value = removedIngredients.value.filter(item => item !== ing)
  } else {
    removedIngredients.value.push(ing)
  }
}

const handleAddToCart = (product: any) => {
  const itemToAdd = {
    ...product,
    removedIngredients: [...removedIngredients.value]
  }
  emit('add-to-cart', itemToAdd)
  selectedProductModal.value = null
}
</script>

<template>
  <div class="menu-wrapper">
    <!-- BANNER HERO COM PAPEL DE PAREDE DE HAMBURGUERIA -->
    <div class="menu-hero-section">
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <span class="hero-tag">CARDÁPIO COMPLETO</span>
        <h1>Escolha suas categorias favoritas</h1>
        <p>Navegue pelas nossas opções e veja a composição dos pratos</p>
      </div>
    </div>

    <div class="menu-page">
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

      <!-- LISTA DE PRODUTOS -->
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
              
              <button class="btn-ingredients" @click="openModal(product)">
                🔍 Personalizar & Ver Alergênicos
              </button>

              <div class="product-footer">
                <span class="product-price">R$ {{ product.price.toFixed(2) }}</span>
                <button class="btn-add" @click="handleAddToCart(product)">+ Adicionar</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- MODAL DE DETALHES -->
      <div v-if="selectedProductModal" class="modal-overlay" @click.self="selectedProductModal = null">
        <div class="ingredients-modal">
          <button class="close-btn" @click="selectedProductModal = null">✕</button>
          <img :src="selectedProductModal.image" class="modal-img" />
          <h2>{{ selectedProductModal.name }}</h2>
          <p class="modal-desc">{{ selectedProductModal.description }}</p>
          
          <div class="modal-tabs">
            <button 
              :class="{ active: activeModalTab === 'ingredients' }" 
              @click="activeModalTab = 'ingredients'"
            >
              🥗 Ingredientes (Retirar)
            </button>
            <button 
              :class="{ active: activeModalTab === 'allergies' }" 
              @click="activeModalTab = 'allergies'"
            >
              ⚠️ Alergênicos & Rótulo
            </button>
          </div>

          <!-- ABA INGREDIENTES -->
          <div v-if="activeModalTab === 'ingredients'" class="tab-content">
            <p class="sub-instruction">Desmarque os ingredientes que prefere **REMOVER** do pedido:</p>
            <div class="ingredients-checklist">
              <label 
                v-for="(ing, i) in selectedProductModal.ingredients" 
                :key="i" 
                class="check-item"
                :class="{ removed: removedIngredients.includes(ing) }"
              >
                <input 
                  type="checkbox" 
                  :checked="!removedIngredients.includes(ing)" 
                  @change="toggleIngredient(ing)"
                />
                <span>{{ ing }}</span>
                <small v-if="removedIngredients.includes(ing)" class="removed-tag">(Será Removido)</small>
              </label>
            </div>
          </div>

          <!-- ABA ALERGÊNICOS -->
          <div v-if="activeModalTab === 'allergies'" class="tab-content">
            <div class="allergen-box">
              <h4>🚨 Atenção para Alérgicos:</h4>
              <p>Este produto contém ou pode conter vestígios de:</p>
              <ul>
                <li v-for="(alg, idx) in selectedProductModal.allergens" :key="idx">
                  • <strong>{{ alg }}</strong>
                </li>
              </ul>
            </div>
          </div>

          <div class="modal-footer">
            <span class="modal-price">R$ {{ selectedProductModal.price.toFixed(2) }}</span>
            <button class="btn-add" @click="handleAddToCart(selectedProductModal)">Adicionar ao Pedido</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.menu-wrapper {
  background-color: #f8fafc;
  min-height: 100vh;
  width: 100%;
}

/* HEADER HERO COM IMAGEM DE FUNDO DARK */
.menu-hero-section {
  position: relative;
  background-image: url('https://images.unsplash.com/photo-1555396273-367ea4eb4db5?w=1600&auto=format&fit=crop&q=80');
  background-size: cover;
  background-position: center;
  color: #ffffff;
  padding: 60px 20px 90px;
  text-align: center;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(15, 15, 20, 0.85) 0%, rgba(15, 15, 20, 0.95) 100%);
  z-index: 1;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 800px;
  margin: 0 auto;
}

.hero-tag {
  background: rgba(250, 204, 21, 0.2);
  color: #facc15;
  border: 1px solid rgba(250, 204, 21, 0.4);
  font-weight: 800;
  font-size: 0.75rem;
  padding: 6px 16px;
  border-radius: 20px;
  letter-spacing: 1px;
}

.menu-hero-section h1 {
  font-size: 2.5rem;
  font-weight: 900;
  color: #ffffff;
  margin: 16px 0 8px;
  text-shadow: 0 2px 10px rgba(0,0,0,0.5);
}

.menu-hero-section p {
  color: #d4d4d8;
  font-size: 1rem;
}

.menu-page { 
  max-width: 1140px; 
  margin: -45px auto 0; 
  padding: 0 20px 60px; 
  font-family: system-ui, -apple-system, sans-serif; 
  position: relative;
  z-index: 10;
}

/* CATEGORIAS */
.category-grid-section { 
  display: grid; 
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); 
  gap: 16px; 
  margin-bottom: 28px; 
}

.cat-card { 
  background: #1e1e24; 
  border: 2px solid transparent; 
  border-radius: 16px; 
  padding: 18px 12px; 
  text-align: center; 
  cursor: pointer; 
  transition: all 0.25s ease; 
  display: flex; 
  flex-direction: column; 
  align-items: center; 
  justify-content: center; 
  gap: 10px; 
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.25);
}

.cat-card:hover { 
  transform: translateY(-4px); 
  background: #272730; 
}

.cat-card.active { 
  border-color: #facc15; 
  background: #111115; 
}

.cat-icon-box { 
  font-size: 2rem; 
  background: #272730;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.cat-img-box img { 
  width: 50px; 
  height: 50px; 
  border-radius: 50%; 
  object-fit: cover; 
}

.cat-card h3 { 
  font-size: 0.9rem; 
  font-weight: 700; 
  color: #f4f4f5; 
  margin: 0; 
}

.cat-card.active h3 {
  color: #facc15;
}

/* TABS RÁPIDAS */
.tabs-bar { 
  display: flex; 
  gap: 8px; 
  overflow-x: auto; 
  padding-bottom: 12px; 
  margin-bottom: 30px; 
}

.tabs-bar button { 
  background: #e2e8f0; 
  border: none; 
  padding: 8px 18px; 
  border-radius: 20px; 
  font-weight: 700; 
  font-size: 0.85rem; 
  color: #334155; 
  cursor: pointer; 
  white-space: nowrap; 
}

.tabs-bar button.active { 
  background: #facc15; 
  color: #0f172a; 
  font-weight: 800;
}

/* PRODUTOS */
.section-header { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  margin-bottom: 20px; 
}

.section-header h2 { 
  font-size: 1.5rem; 
  font-weight: 800; 
  color: #0f172a; 
}

.product-count { 
  font-size: 0.85rem; 
  color: #64748b; 
  font-weight: 600; 
}

.products-grid { 
  display: grid; 
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); 
  gap: 24px; 
}

.product-card { 
  background: #18181b; 
  border: 1px solid #27272a; 
  border-radius: 18px; 
  overflow: hidden; 
  display: flex; 
  flex-direction: column; 
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
}

.product-image-container img { 
  width: 100%; 
  height: 190px; 
  object-fit: cover; 
}

.product-details { 
  padding: 18px; 
  display: flex; 
  flex-direction: column; 
  flex: 1; 
}

.labels-row { 
  display: flex; 
  gap: 6px; 
  margin-bottom: 10px; 
  flex-wrap: wrap; 
}

.badge-label { 
  background: #27272a; 
  color: #facc15; 
  font-size: 0.7rem; 
  font-weight: 700; 
  padding: 3px 8px; 
  border-radius: 6px; 
}

.product-title { 
  font-size: 1.15rem; 
  font-weight: 800; 
  margin-bottom: 6px; 
  color: #ffffff; 
}

.product-description { 
  font-size: 0.82rem; 
  color: #a1a1aa; 
  margin-bottom: 14px; 
  flex: 1; 
}

.btn-ingredients { 
  background: none; 
  border: none; 
  color: #facc15; 
  font-size: 0.78rem; 
  font-weight: 700; 
  cursor: pointer; 
  text-align: left; 
  padding: 0; 
  margin-bottom: 16px; 
  text-decoration: underline; 
}

.product-footer { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  margin-top: auto; 
  padding-top: 10px;
  border-top: 1px solid #27272a;
}

.product-price { 
  font-size: 1.2rem; 
  font-weight: 900; 
  color: #facc15; 
}

.btn-add { 
  background: #facc15; 
  color: #18181b; 
  border: none; 
  padding: 10px 18px; 
  border-radius: 12px; 
  font-weight: 800; 
  cursor: pointer; 
}

/* MODAL */
.modal-overlay { 
  position: fixed; 
  inset: 0; 
  background: rgba(0, 0, 0, 0.8); 
  backdrop-filter: blur(4px);
  display: flex; 
  align-items: center; 
  justify-content: center; 
  z-index: 999; 
  padding: 15px; 
}

.ingredients-modal { 
  background: #18181b; 
  border: 1px solid #27272a;
  border-radius: 20px; 
  max-width: 440px; 
  width: 100%; 
  padding: 24px; 
  position: relative; 
  max-height: 90vh; 
  overflow-y: auto; 
  color: #ffffff; 
}

.close-btn { 
  position: absolute; 
  top: 15px; 
  right: 15px; 
  background: #27272a; 
  border: none; 
  border-radius: 50%; 
  width: 32px; 
  height: 32px; 
  cursor: pointer; 
  font-weight: bold; 
  color: #ffffff; 
}

.modal-img { 
  width: 100%; 
  height: 180px; 
  object-fit: cover; 
  border-radius: 12px; 
  margin-bottom: 14px; 
}

.modal-desc { 
  font-size: 0.88rem; 
  color: #a1a1aa; 
  margin-bottom: 14px; 
}

.modal-tabs {
  display: flex;
  gap: 8px;
  border-bottom: 1px solid #27272a;
  margin-bottom: 14px;
}

.modal-tabs button {
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  color: #a1a1aa;
  padding: 8px 12px;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
}

.modal-tabs button.active {
  color: #facc15;
  border-bottom-color: #facc15;
}

.sub-instruction {
  font-size: 0.78rem;
  color: #d4d4d8;
  margin-bottom: 10px;
}

.ingredients-checklist {
  display: flex;
  flex-direction: column;
  gap: 8px;
  background: #27272a;
  padding: 12px;
  border-radius: 12px;
}

.check-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.85rem;
  cursor: pointer;
}

.check-item.removed span {
  text-decoration: line-through;
  color: #71717a;
}

.removed-tag {
  color: #ef4444;
  font-size: 0.7rem;
  font-weight: bold;
}

.allergen-box {
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.3);
  padding: 14px;
  border-radius: 12px;
}

.allergen-box h4 {
  color: #f87171;
  margin: 0 0 6px 0;
  font-size: 0.9rem;
}

.allergen-box p {
  font-size: 0.8rem;
  color: #e4e4e7;
  margin-bottom: 8px;
}

.allergen-box ul {
  list-style: none;
  padding: 0;
  margin: 0;
  font-size: 0.85rem;
  color: #fca5a5;
}

.modal-footer { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  margin-top: 18px; 
}

.modal-price { 
  font-size: 1.35rem; 
  font-weight: 900; 
  color: #facc15; 
}
</style>