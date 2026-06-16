<template>
  <footer id="contact">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <div class="logo">知味<span>轩</span></div>
          <p>用一餐饭，唤醒味蕾。知味轩·私房菜，期待与您共享每一刻美好食光。</p>
        </div>
        <div class="footer-col">
          <h4>餐厅信息</h4>
          <ul>
            <li><a href="#story">关于我们</a></li>
            <li><a href="#menu">招牌菜品</a></li>
            <li><a href="#reviews">顾客评价</a></li>
            <li><a href="#">加入我们</a></li>
          </ul>
        </div>
        <div class="footer-col">
          <h4>服务时间</h4>
          <ul>
            <li>周一 — 周日</li>
            <li>午餐 11:30 — 14:00</li>
            <li>晚餐 17:30 — 22:00</li>
            <li>周三休息</li>
          </ul>
        </div>
        <div class="footer-col">
          <h4>联系我们</h4>
          <ul>
            <li>北京市朝阳区</li>
            <li>梧桐路 18 号</li>
            <li>010-8888-6666</li>
            <li>hello@zhiweixuan.com</li>
          </ul>
        </div>
      </div>
      <div class="footer-bottom">
        <span>© 2026 知味轩 · 私房菜 | 京ICP备 2026XXXXXX 号</span>
        <span>用心做好每一餐</span>
      </div>
    </div>
  </footer>
</template>

<style scoped>
footer{background:#2b1b0f;color:rgba(255,255,255,.6);padding:60px 0 32px;margin-top:60px}
.footer-grid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:40px;margin-bottom:40px}
.footer-brand .logo{font-size:1.4rem;margin-bottom:12px;color:#fff}
.footer-brand .logo span{color:#f0b27a}
.footer-brand p{font-size:.88rem;line-height:1.8;max-width:280px}
.footer-col h4{color:#fff;font-size:.95rem;font-weight:600;margin-bottom:16px}
.footer-col ul{list-style:none}
.footer-col ul li{margin-bottom:10px}
.footer-col ul li a{font-size:.88rem;transition:color .3s}
.footer-col ul li a:hover{color:#f0b27a}
.footer-bottom{border-top:1px solid rgba(255,255,255,.06);padding-top:24px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;font-size:.82rem}

@media(max-width:768px){
  .footer-grid{grid-template-columns:1fr 1fr;gap:32px}
}
</style>
