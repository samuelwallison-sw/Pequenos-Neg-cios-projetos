<script setup lang="ts">
const emit = defineEmits(['navigate'])

const products = [
  {
    tag: 'Mais vendido',
    name: 'Cheddar Bacon',
    desc: 'Blend 180g, cheddar cremoso, bacon crocante e molho da casa.',
    price: 'R$ 29,90',
    img: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600&q=80',
  },
  {
    tag: 'Artesanal',
    name: 'Smash Duplo',
    desc: 'Dois blends smash, queijo prato e cebola caramelizada.',
    price: 'R$ 32,90',
    img: 'https://images.unsplash.com/photo-1553979459-d2229ba7433b?w=600&q=80',
  },
  {
    tag: 'Oferta especial',
    name: 'Veggie Grelhado',
    desc: 'Hambúrguer de grão-de-bico, rúcula e maionese de ervas.',
    price: 'R$ 27,90',
    img: 'https://images.unsplash.com/photo-1520072959219-c595dc870360?w=600&q=80',
  },
]

const promos = [
  { icon: '🚀', text: 'Frete grátis acima de R$ 50' },
  { icon: '🔥', text: 'Combo duplo com 20% OFF' },
  { icon: '🧀', text: 'Cheddar extra sem custo hoje' },
  { icon: '⏱', text: 'Entrega em até 40 minutos' },
  { icon: '🥤', text: 'Refrigerante 1L grátis na compra de 2 lanches' },
]
</script>

<template>
  <div class="home">
    <section class="hero">
      <div class="hero__bg">
        <img
          class="hero__img"
          src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=1600&q=80"
          alt="Hambúrguer artesanal com batatas fritas e refrigerante"
        />
        <div class="hero__scrim" />
      </div>

      <div class="hero__content">
        <h1 class="hero__title">
          Sabor real em cada
          <span class="hero__highlight">
            mordida
            <svg class="hero__underline" viewBox="0 0 220 18" preserveAspectRatio="none" aria-hidden="true">
              <path d="M2 12 C 40 4, 90 16, 130 8 S 200 4, 218 10" />
            </svg>
          </span>.
        </h1>
        <p class="hero__subtitle">
          Hambúrgueres artesanais, ingredientes frescos e aquele cheddar cremoso inesquecível.
        </p>
        <button class="btn btn--primary" @click="emit('navigate', 'cardapio')">
          Ver cardápio completo
        </button>
      </div>

      <svg class="hero__wave" viewBox="0 0 1440 90" preserveAspectRatio="none" aria-hidden="true">
        <path d="M0,32 C 240,80 480,0 720,28 C 960,56 1200,8 1440,40 L1440,90 L0,90 Z" />
      </svg>
    </section>

    <section class="features">
      <div class="feature">
        <span class="feature__icon">🛵</span>
        <div>
          <h3 class="feature__title">Entrega expressa</h3>
          <p class="feature__desc">Seu pedido na sua porta em até 40 min</p>
        </div>
      </div>
      <div class="feature">
        <span class="feature__icon">🥩</span>
        <div>
          <h3 class="feature__title">Carne 100% bovina</h3>
          <p class="feature__desc">Blends artesanais moídos diariamente</p>
        </div>
      </div>
      <div class="feature">
        <span class="feature__icon">🧀</span>
        <div>
          <h3 class="feature__title">Molhos secretos</h3>
          <p class="feature__desc">Receita exclusiva pra acompanhar seu lanche</p>
        </div>
      </div>
    </section>

    <section class="menu">
      <div class="menu__header">
        <h2 class="menu__title">Mais pedidos da casa</h2>
        <p class="menu__subtitle">Os queridinhos dos nossos clientes</p>
      </div>

      <div class="menu__grid">
        <article v-for="item in products" :key="item.name" class="card">
          <div class="card__img-wrap">
            <img :src="item.img" :alt="item.name" class="card__img" />
            <span class="card__tag">{{ item.tag }}</span>
          </div>
          <div class="card__body">
            <h3 class="card__name">{{ item.name }}</h3>
            <p class="card__desc">{{ item.desc }}</p>
            <div class="card__footer">
              <span class="card__price">{{ item.price }}</span>
              <button class="btn btn--small" @click="emit('navigate', 'cardapio')">Ver mais</button>
            </div>
          </div>
        </article>
      </div>
    </section>

    <section class="promo" aria-label="Promoções em destaque">
      <div class="promo__track">
        <span v-for="(promo, i) in [...promos, ...promos]" :key="i" class="promo__item">
          <span class="promo__icon">{{ promo.icon }}</span>
          {{ promo.text }}
        </span>
      </div>
    </section>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.home {
  width: 100%;
  max-width: 1180px;
  font-family: 'Manrope', system-ui, sans-serif;
  color: #201812;
  background: #fff8ec;
  border-radius: 20px;
  overflow: hidden;
}

.hero {
  position: relative;
  min-height: 460px;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero__bg {
  position: absolute;
  inset: 0;
}

.hero__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero__scrim {
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, rgba(20, 14, 10, 0.85) 10%, rgba(20, 14, 10, 0.55) 60%, rgba(20, 14, 10, 0.3) 100%);
}

.hero__content {
  position: relative;
  z-index: 2;
  padding: 64px 40px 100px;
  width: 100%;
}

.hero__title {
  font-family: 'Fraunces', serif;
  font-weight: 600;
  font-size: clamp(28px, 4.5vw, 46px);
  line-height: 1.15;
  color: #fff8ec;
  max-width: 560px;
  margin: 0 0 20px;
}

.hero__highlight {
  position: relative;
  display: inline-block;
  color: #f5b700;
}

.hero__underline {
  position: absolute;
  left: 0;
  bottom: -6px;
  width: 100%;
  height: 12px;
}

.hero__underline path {
  fill: none;
  stroke: #e2542d;
  stroke-width: 5;
  stroke-linecap: round;
}

.hero__subtitle {
  color: #e7ded2;
  font-size: 16px;
  line-height: 1.6;
  max-width: 460px;
  margin: 0 0 28px;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  border: none;
  border-radius: 999px;
  font-weight: 700;
  font-size: 15px;
  cursor: pointer;
}

.btn--primary {
  background: #f5b700;
  color: #201812;
  padding: 15px 26px;
}

.btn--primary:hover {
  background: #ffc82e;
}

.btn--small {
  background: #201812;
  color: #fff8ec;
  padding: 10px 18px;
  font-size: 13px;
}

.hero__wave {
  position: absolute;
  left: 0;
  right: 0;
  bottom: -1px;
  width: 100%;
  height: 60px;
  z-index: 2;
}

.hero__wave path {
  fill: #fff8ec;
}

.features {
  margin: -40px 24px 0;
  position: relative;
  z-index: 3;
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 10px 30px rgba(32, 24, 18, 0.08);
  padding: 26px 28px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.feature {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.feature__icon {
  font-size: 24px;
}

.feature__title {
  font-size: 14px;
  font-weight: 700;
  margin: 0 0 4px;
}

.feature__desc {
  font-size: 12px;
  color: #6b6058;
  margin: 0;
}

@media (max-width: 760px) {
  .features {
    grid-template-columns: 1fr;
    margin: 20px 16px 0;
  }
}

.menu {
  padding: 60px 24px 36px;
  text-align: center;
}

.menu__title {
  font-family: 'Fraunces', serif;
  font-size: 28px;
  font-weight: 600;
  margin: 0 0 8px;
}

.menu__subtitle {
  color: #6b6058;
  margin: 0 0 36px;
  font-size: 14px;
}

.menu__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
  text-align: left;
}

.card {
  background: #fff;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 6px 20px rgba(32, 24, 18, 0.07);
}

.card__img-wrap {
  position: relative;
  height: 160px;
}

.card__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card__tag {
  position: absolute;
  top: 12px;
  left: 12px;
  background: #e2542d;
  color: #fff6ee;
  font-size: 11px;
  font-weight: 700;
  padding: 6px 12px;
  border-radius: 999px;
}

.card__body {
  padding: 16px 18px 18px;
}

.card__name {
  font-size: 16px;
  font-weight: 700;
  margin: 0 0 6px;
}

.card__desc {
  font-size: 13px;
  color: #6b6058;
  line-height: 1.5;
  margin: 0 0 14px;
  min-height: 38px;
}

.card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.card__price {
  font-weight: 700;
  font-size: 15px;
}

.promo {
  background: #201812;
  overflow: hidden;
  padding: 14px 0;
}

.promo__track {
  display: flex;
  gap: 36px;
  width: max-content;
  animation: scroll-left 22s linear infinite;
}

.promo__item {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: #f5e9d6;
  font-size: 13px;
  font-weight: 600;
  white-space: nowrap;
}

.promo__icon {
  font-size: 15px;
}

@keyframes scroll-left {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(-50%);
  }
}

@media (prefers-reduced-motion: reduce) {
  .promo__track {
    animation: none;
  }
}
</style>