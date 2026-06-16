<template>
  <section class="hero" id="home">
    <div class="hero-bg">
      <img
        src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=1600&q=80"
        alt="知味轩美食背景"
        loading="eager"
      />
      <div class="overlay"></div>
    </div>
    <div class="container">
      <div class="hero-subtitle">✦ 知味轩 · 私房菜</div>
      <h1>用一餐饭，<br /><em>唤醒味蕾</em></h1>
      <p>
        严选当季新鲜食材，匠心烹制每一道中式融合料理。<br />
        在雅致的环境中感受食物最本真的味道。
      </p>
      <div class="btn-group">
        <a href="#menu" class="btn-primary">探索菜单</a>
        <router-link to="/reserve" class="btn-outline">预约雅座</router-link>
      </div>
    </div>
    <div class="hero-scroll">
      <span>SCROLL</span>
      <div class="arrow"></div>
    </div>
  </section>
</template>

<style scoped>
.hero{min-height:100vh;display:flex;align-items:center;position:relative;overflow:hidden;padding:100px 0 80px}
.hero-bg{position:absolute;inset:0;z-index:0}
.hero-bg img{width:100%;height:100%;object-fit:cover}
.hero-bg .overlay{position:absolute;inset:0;background:linear-gradient(135deg,rgba(44,24,12,.75) 0%,rgba(44,24,12,.45) 60%,rgba(44,24,12,.6) 100%)}
.hero .container{position:relative;z-index:1;text-align:center;color:#fff}
.hero-subtitle{display:inline-block;font-size:.85rem;letter-spacing:6px;text-transform:uppercase;border:1px solid rgba(255,255,255,.25);padding:8px 20px;border-radius:50px;margin-bottom:30px;opacity:.8}
.hero h1{font-size:clamp(2.8rem,7vw,5rem);font-weight:700;margin-bottom:16px;line-height:1.15;letter-spacing:4px}
.hero h1 em{font-style:normal;color:#f0b27a}
.hero p{font-size:clamp(1rem,1.8vw,1.2rem);max-width:560px;margin:0 auto 40px;opacity:.85;line-height:1.8}
.hero .btn-group{display:flex;gap:16px;justify-content:center;flex-wrap:wrap}
.hero-scroll{position:absolute;bottom:40px;left:50%;transform:translateX(-50%);z-index:1;display:flex;flex-direction:column;align-items:center;gap:8px;color:rgba(255,255,255,.5);font-size:.75rem;letter-spacing:2px;animation:float 2s ease-in-out infinite}
.hero-scroll .arrow{width:20px;height:20px;border-right:1.5px solid rgba(255,255,255,.4);border-bottom:1.5px solid rgba(255,255,255,.4);transform:rotate(45deg)}
@keyframes float{0%,100%{transform:translateX(-50%) translateY(0)}50%{transform:translateX(-50%) translateY(8px)}}
@media(max-width:768px){
  .hero{min-height:90vh;padding:80px 0 60px}
  .hero h1{letter-spacing:2px}
}
@media(max-width:480px){
  .hero h1{font-size:2.2rem}
  .hero .btn-group{gap:12px}
  :deep(.btn-primary),:deep(.btn-outline){padding:12px 24px;font-size:.95rem}
}
</style>