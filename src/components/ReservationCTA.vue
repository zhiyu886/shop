<template>
  <section class="section" id="reserve">
    <div class="container reserve-cta">
      <h2>预订您的专属席位</h2>
      <p>餐厅每日限定接待 30 位客人，请提前一天预约，我们为您预留最好的位置。</p>
      <router-link to="/reserve" class="btn-primary">立即预约</router-link>
      <div class="features">
        <span>🕐 午餐 11:30 — 14:00</span>
        <span>🌙 晚餐 17:30 — 22:00</span>
        <span>📞 010-8888-6666</span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.reserve-cta{text-align:center;background:linear-gradient(135deg,#b85a2c,#a94b1f);color:#fff;padding:80px 20px;border-radius:28px;margin-top:40px}
.reserve-cta h2{font-size:clamp(1.6rem,3.5vw,2.4rem);font-weight:700;margin-bottom:12px}
.reserve-cta p{font-size:1.05rem;opacity:.9;margin-bottom:32px;max-width:480px;margin-left:auto;margin-right:auto}
.reserve-cta :deep(.btn-primary){background:#fff;color:#b85a2c}
.reserve-cta :deep(.btn-primary:hover){background:#fcf6f0;box-shadow:0 8px 24px rgba(0,0,0,.15)}
.reserve-cta .features{display:flex;justify-content:center;gap:40px;flex-wrap:wrap;margin-top:40px}
.reserve-cta .features span{font-size:.9rem;opacity:.85;display:flex;align-items:center;gap:8px}
@media(max-width:768px){
  .reserve-cta{padding:56px 20px}
  .reserve-cta .features{gap:20px}
}
</style>