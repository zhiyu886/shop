<template>
  <section class="section" id="menu">
    <div class="container">
      <div class="section-header">
        <div class="section-label">✦ 主厨推荐</div>
        <h2 class="section-title">招牌菜品</h2>
        <p class="section-desc">每一道菜都是主厨的心血之作，精选食材，匠心呈现</p>
        <div class="section-divider"></div>
      </div>
      <div class="dish-grid">
        <div v-for="(dish, index) in dishes" :key="index" class="dish-card">
          <div class="dish-img">
            <img :src="dish.image" :alt="dish.name" loading="lazy" />
            <div class="dish-badge">{{ dish.badge }}</div>
          </div>
          <div class="dish-body">
            <h3>{{ dish.name }}</h3>
            <p>{{ dish.desc }}</p>
            <div class="dish-footer">
              <span class="dish-price">¥{{ dish.price }} <small>{{ dish.unit }}</small></span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const dishes = [
  {
    name: '松茸炖鸡汤',
    desc: '云南野生松茸与散养土鸡文火慢炖 3 小时，汤色清亮，菌香四溢，入口醇厚回甘。',
    price: 128,
    unit: '例',
    badge: '主厨精选',
    image: 'https://images.unsplash.com/photo-1563245372-f21724e3856d?w=600&q=80'
  },
  {
    name: '花椒焰海鲈',
    desc: '鲜嫩海鲈鱼配汉源花椒、蒜蓉焗烤，外酥里嫩，麻辣鲜香，舌尖上的川味革新。',
    price: 168,
    unit: '份',
    badge: '人气爆款',
    image: 'https://images.unsplash.com/photo-1559847844-5315695dadae?w=600&q=80'
  },
  {
    name: '桂花酒酿圆子',
    desc: '手打糯米小圆子配甜酒酿、干桂花，清甜幽香，解腻佳品，一道传承三代的经典收尾。',
    price: 38,
    unit: '碗',
    badge: '甜品推荐',
    image: 'https://images.unsplash.com/photo-1556679343-c7306c1976bc?w=600&q=80'
  }
]
</script>

<style scoped>
.dish-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:32px}
.dish-card{background:#fff;border-radius:20px;overflow:hidden;box-shadow:0 4px 20px rgba(0,0,0,.04);transition:transform .4s,box-shadow .4s;cursor:pointer}
.dish-card:hover{transform:translateY(-8px);box-shadow:0 16px 40px rgba(0,0,0,.08)}
.dish-img{position:relative;height:240px;overflow:hidden}
.dish-img img{width:100%;height:100%;object-fit:cover;transition:transform .6s}
.dish-card:hover .dish-img img{transform:scale(1.06)}
.dish-badge{position:absolute;top:16px;left:16px;background:#b85a2c;color:#fff;font-size:.75rem;font-weight:600;padding:4px 14px;border-radius:50px}
.dish-body{padding:28px}
.dish-body h3{font-size:1.25rem;font-weight:700;margin-bottom:8px}
.dish-body p{color:#7d6b5a;font-size:.92rem;line-height:1.7;margin-bottom:16px}
.dish-footer{display:flex;justify-content:space-between;align-items:center}
.dish-price{font-size:1.4rem;font-weight:700;color:#b85a2c}
.dish-price small{font-size:.85rem;font-weight:400;color:#9b8470}

@media(max-width:768px){
  .dish-grid{grid-template-columns:1fr}
  .dish-img{height:200px}
}
</style>
