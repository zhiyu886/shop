<script setup>
import NavBar from './components/NavBar.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<template>
  <NavBar />
  <router-view />
  <FooterSection />
</template>

<style>
/* ── Global Reset & Base ── */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:"PingFang SC","Microsoft YaHei","Hiragino Sans GB",sans-serif;background:#fcf6f0;color:#3e2c1e;line-height:1.6;overflow-x:hidden}
a{text-decoration:none;color:inherit}
img{display:block;max-width:100%}
.container{max-width:1200px;margin:0 auto;padding:0 24px}

/* ── Shared Section Styles ── */
.section{padding:100px 0}
.section-header{text-align:center;margin-bottom:56px}
.section-label{display:inline-block;font-size:.8rem;letter-spacing:4px;color:#b85a2c;font-weight:600;margin-bottom:12px;text-transform:uppercase}
.section-title{font-size:clamp(1.8rem,3.5vw,2.4rem);font-weight:700;color:#2b1b0f}
.section-desc{color:#7d6b5a;margin-top:12px;max-width:500px;margin-left:auto;margin-right:auto}
.section-divider{width:50px;height:3px;background:#b85a2c;margin:16px auto 0;border-radius:4px}
.btn-primary{display:inline-flex;align-items:center;gap:8px;background:#b85a2c;color:#fff;padding:14px 36px;border-radius:50px;font-size:1.05rem;font-weight:600;border:none;cursor:pointer;transition:all .3s}
.btn-primary:hover{transform:translateY(-3px);box-shadow:0 12px 28px rgba(184,90,44,.35)}
.btn-outline{display:inline-flex;align-items:center;gap:8px;background:transparent;color:#fff;border:2px solid rgba(255,255,255,.5);padding:12px 34px;border-radius:50px;font-size:1.05rem;font-weight:600;transition:all .3s}
.btn-outline:hover{background:rgba(255,255,255,.12);border-color:#fff}

@media(max-width:768px){
  .section{padding:64px 0}
}
</style>