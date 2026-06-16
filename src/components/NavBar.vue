<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

function goTo(path) {
  closeMenu()
  if (path === '/') {
    if (router.currentRoute.value.path !== '/') {
      router.push('/')
    } else {
      window.scrollTo({ top: 0, behavior: 'smooth' })
    }
  } else {
    router.push(path)
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <header :class="{ scrolled: isScrolled }">
    <nav class="container">
      <a href="/" class="logo" @click.prevent="goTo('/')">知味<span>轩</span></a>
      <button
        class="hamburger"
        :class="{ active: isMenuOpen }"
        @click="toggleMenu"
        aria-label="菜单"
      >
        <span></span><span></span><span></span>
      </button>
      <ul class="nav-links" :class="{ open: isMenuOpen }">
        <li><a href="/#menu" @click.prevent="goTo('/')">招牌菜品</a></li>
        <li><a href="/#story" @click.prevent="goTo('/')">关于我们</a></li>
        <li><a href="/#reviews" @click.prevent="goTo('/')">顾客评价</a></li>
        <li><a href="/#contact" @click.prevent="goTo('/')">联系我们</a></li>
        <li><a href="/reserve" class="reserve-btn" @click.prevent="goTo('/reserve')">立即预约</a></li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
header{position:fixed;top:0;left:0;right:0;z-index:1000;background:rgba(255,255,255,.92);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border-bottom:1px solid rgba(0,0,0,.04);transition:box-shadow .3s}
header.scrolled{box-shadow:0 2px 20px rgba(0,0,0,.08)}
nav{display:flex;justify-content:space-between;align-items:center;height:72px}
.logo{font-size:1.6rem;font-weight:800;color:#b85a2c;letter-spacing:3px;display:flex;align-items:center;gap:4px;cursor:pointer}
.logo span{color:#2b1b0f;font-weight:300}
.nav-links{display:flex;gap:32px;list-style:none;align-items:center}
.nav-links li a{font-size:.95rem;font-weight:500;color:#4a3728;transition:color .3s;padding:6px 0;position:relative;cursor:pointer}
.nav-links li a::after{content:"";position:absolute;bottom:0;left:0;width:0;height:2px;background:#b85a2c;transition:width .3s}
.nav-links li a:hover{color:#b85a2c}
.nav-links li a:hover::after{width:100%}
.reserve-btn{background:#b85a2c;color:#fff!important;padding:10px 24px;border-radius:50px;font-weight:600;font-size:.9rem!important;transition:background .3s,transform .3s}
.reserve-btn:hover{background:#9f4b22!important;transform:translateY(-2px)}
.reserve-btn::after{display:none!important}
.hamburger{display:none;flex-direction:column;gap:5px;cursor:pointer;padding:4px;background:none;border:none}
.hamburger span{display:block;width:26px;height:2.5px;background:#3e2c1e;border-radius:4px;transition:all .3s}
.hamburger.active span:nth-child(1){transform:rotate(45deg) translate(5px,5px)}
.hamburger.active span:nth-child(2){opacity:0}
.hamburger.active span:nth-child(3){transform:rotate(-45deg) translate(5px,-5px)}
@media(max-width:768px){
  .nav-links{display:none;position:fixed;top:72px;left:0;right:0;background:#fff;flex-direction:column;padding:20px 24px;gap:16px;border-bottom:1px solid #eee;box-shadow:0 8px 24px rgba(0,0,0,.06)}
  .nav-links.open{display:flex}
  .hamburger{display:flex}
}
</style>