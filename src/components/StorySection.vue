<template>
  <section class="section story" id="story">
    <div class="container story-inner">
      <div class="story-image">
        <img
          src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=800&q=80"
          alt="餐厅环境"
          loading="lazy"
        />
        <div class="story-badge">
         <strong>12</strong>
          <span>桌-每日限量</span>
          
        </div>
      </div>
      <div class="story-text">
        <div class="section-label">✦ 知味故事</div>
        <h2>一城一味，一味一故事</h2>
        <p>我们是一群热爱烹制的人，坚信美食能够连接人与人。主厨曾在米其林二星餐厅任职，后回到家乡，用当地食材创作有温度的菜肴。</p>
        <p>餐厅只有八张桌子，每道菜都是现点现做，希望每位客人都能感受到"回家吃饭"般的松弛与幸福。</p>
        <p>从最初的小巷厨房到如今的私房小馆，改变的只是地点，不变的是对每一份食材的敬畏和对每一位食客的诚意。</p>
        <div class="signature">—— 知味轩 · 用心做好每一餐</div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.story{background:#fcf6f0;position:relative}
.story-inner{display:flex;gap:64px;align-items:center;flex-wrap:wrap}
.story-image{flex:1;min-width:300px;border-radius:24px;overflow:hidden;box-shadow:0 20px 60px rgba(0,0,0,.08);position:relative}
.story-image img{width:100%;height:420px;object-fit:cover}
.story-image .story-badge{position:absolute;bottom:-20px;right:-20px;background:#b85a2c;color:#fff;padding:20px 28px;border-radius:16px;text-align:center;box-shadow:0 8px 24px rgba(184,90,44,.25)}
.story-image .story-badge strong{display:block;font-size:2rem;line-height:1}
.story-image .story-badge span{font-size:.8rem;opacity:.85}
.story-text{flex:1;min-width:300px}
.story-text .section-label{text-align:left}
.story-text h2{font-size:clamp(1.6rem,3vw,2.2rem);font-weight:700;color:#2b1b0f;margin-bottom:20px}
.story-text p{color:#5b4431;line-height:1.9;margin-bottom:16px}
.story-text .signature{font-family:"KaiTi","STKaiti","楷体",serif;font-size:1.1rem;color:#b85a2c;margin-top:24px;padding-top:24px;border-top:1px solid #e0d5c9}

@media(max-width:768px){
  .story-image img{height:280px}
  .story-image .story-badge{bottom:-16px;right:-8px;padding:14px 20px}
  .story-image .story-badge strong{font-size:1.4rem}
}
</style>
