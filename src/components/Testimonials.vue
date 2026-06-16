<template>
  <section class="section testimonials" id="reviews">
    <div class="container">
      <div class="section-header">
        <div class="section-label">✦ 食客心声</div>
        <h2 class="section-title">顾客评价</h2>
        <p class="section-desc">听听来过的人怎么说</p>
        <div class="section-divider"></div>
      </div>
      <div class="testimonial-grid">
        <div v-for="(item, index) in reviews" :key="index" class="testimonial-card">
          <div class="testimonial-stars">{{ '★'.repeat(5) }}</div>
          <p>"{{ item.text }}"</p>
          <div class="testimonial-author">
            <img class="testimonial-avatar" :src="item.avatar" :alt="item.name" loading="lazy" />
            <div>
              <strong>{{ item.name }}</strong>
              <span>{{ item.label }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const reviews = [
  {
    text: '已经来过三次了，每次都有新惊喜。松茸鸡汤真的是我在北京喝过最好的，清甜不腻，喝完浑身暖洋洋的。',
    name: '陈晓棠',
    label: '回头客 · 三次到访',
    avatar: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=80&q=80'
  },
  {
    text: '环境很雅致，适合约会和商务小聚。花椒海鲈鱼真的绝了，外焦里嫩，麻辣恰到好处，连平时不吃辣的朋友都赞不绝口。',
    name: '李明哲',
    label: '首次到访 · 推荐人',
    avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=80&q=80'
  },
  {
    text: '甜品控一定要试桂花酒酿圆子！不会太甜，桂花香刚刚好，吃完主菜来一碗特别解腻。已经安利给所有朋友了。',
    name: '林小雅',
    label: '美食博主 · 大众点评V8',
    avatar: 'https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=80&q=80'
  }
]
</script>

<style scoped>
.testimonials{background:#fceae1}
.testimonial-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:32px}
.testimonial-card{background:#fff;border-radius:20px;padding:36px;box-shadow:0 4px 16px rgba(0,0,0,.03)}
.testimonial-stars{color:#f0a830;font-size:1rem;margin-bottom:12px;letter-spacing:2px}
.testimonial-card p{color:#5b4431;line-height:1.8;font-size:.95rem;margin-bottom:20px}
.testimonial-author{display:flex;align-items:center;gap:12px}
.testimonial-avatar{width:44px;height:44px;border-radius:50%;object-fit:cover}
.testimonial-author strong{font-size:.95rem;font-weight:700;display:block}
.testimonial-author span{font-size:.8rem;color:#9b8470}
</style>
