<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

// Form data
const name = ref('')
const phone = ref('')
const date = ref('')
const time = ref('')
const guests = ref(2)
const tableType = ref('hall')
const menuSelections = ref([])
const specialRequest = ref('')
const submitted = ref(false)

// Form validation
const errors = ref({})
const namePattern = /^[\u4e00-\u9fa5a-zA-Z\s]{2,20}$/
const phonePattern = /^1[3-9]\d{9}$/

// Date/time
const today = new Date().toISOString().split('T')[0]
const timeSlots = ['11:30', '12:00', '12:30', '13:00', '17:30', '18:00', '18:30', '19:00', '19:30', '20:00']

const tableTypes = [
  { value: 'hall', label: '大厅', desc: '开放用餐区，氛围热闹', capacity: '2-4人' },
  { value: 'alcove', label: '雅座', desc: '半开放式卡座，安静舒适', capacity: '2-6人' },
  { value: 'room', label: '包厢', desc: '独立包间，私密尊享', capacity: '6-12人' }
]

const menuCategories = [
  {
    name: '开胃菜',
    items: [
      { id: 'app1', name: '凉拌木耳', price: 28 },
      { id: 'app2', name: '椒麻鸡丝', price: 38 },
      { id: 'app3', name: '桂花蜜藕', price: 32 }
    ]
  },
  {
    name: '汤品',
    items: [
      { id: 'soup1', name: '松茸炖鸡汤', price: 128 },
      { id: 'soup2', name: '酸辣海鲜羹', price: 88 },
      { id: 'soup3', name: '冬瓜薏米排骨汤', price: 68 }
    ]
  },
  {
    name: '主菜',
    items: [
      { id: 'main1', name: '花椒焰海鲈', price: 168 },
      { id: 'main2', name: '红烧牛腩煲', price: 128 },
      { id: 'main3', name: '蒜蓉粉丝蒸扇贝', price: 138 },
      { id: 'main4', name: '东坡肉', price: 98 }
    ]
  },
  {
    name: '主食',
    items: [
      { id: 'stap1', name: '蟹黄炒饭', price: 68 },
      { id: 'stap2', name: '葱油拌面', price: 38 },
      { id: 'stap3', name: '手工水饺(12只)', price: 48 }
    ]
  },
  {
    name: '甜品饮品',
    items: [
      { id: 'dess1', name: '桂花酒酿圆子', price: 38 },
      { id: 'dess2', name: '杏仁豆腐', price: 32 },
      { id: 'dess3', name: '茉莉花茶(壶)', price: 48 },
      { id: 'dess4', name: '酸梅汤', price: 18 }
    ]
  }
]

const totalPrice = computed(() => {
  return menuSelections.value.reduce((sum, id) => {
    for (const cat of menuCategories) {
      const item = cat.items.find(i => i.id === id)
      if (item) return sum + item.price
    }
    return sum
  }, 0)
})

function toggleMenuItem(itemId) {
  const idx = menuSelections.value.indexOf(itemId)
  if (idx === -1) {
    menuSelections.value.push(itemId)
  } else {
    menuSelections.value.splice(idx, 1)
  }
}

function validate() {
  errors.value = {}
  if (!name.value || !namePattern.test(name.value)) {
    errors.value.name = '请输入真实姓名（2-20位中文或英文）'
  }
  if (!phone.value || !phonePattern.test(phone.value)) {
    errors.value.phone = '请输入正确的手机号码（11位）'
  }
  if (!date.value) {
    errors.value.date = '请选择预约日期'
  }
  if (!time.value) {
    errors.value.time = '请选择预约时间'
  }
  return Object.keys(errors.value).length === 0
}

function submitForm() {
  if (!validate()) return
  submitted.value = true
}

function resetForm() {
  name.value = ''
  phone.value = ''
  date.value = ''
  time.value = ''
  guests.value = 2
  tableType.value = 'hall'
  menuSelections.value = []
  specialRequest.value = ''
  submitted.value = false
  errors.value = {}
}

function goHome() {
  router.push('/')
}
</script>

<template>
  <div class="reserve-page">
    <!-- Hero Banner -->
    <div class="page-hero">
      <div class="page-hero-bg"></div>
      <div class="page-hero-content">
        <a href="#" @click.prevent="goHome" class="back-link">← 返回首页</a>
        <h1>在线预约</h1>
        <p>填写以下信息，我们为您预留最佳席位</p>
      </div>
    </div>

    <!-- Success Message -->
    <div v-if="submitted" class="success-section">
      <div class="container success-card">
        <div class="success-icon">✓</div>
        <h2>预约已提交</h2>
        <p>感谢您的预约，知味轩将在 30 分钟内与您确认</p>
        <div class="success-details">
          <div class="detail-row"><span>预约人</span><span>{{ name }}</span></div>
          <div class="detail-row"><span>联系电话</span><span>{{ phone }}</span></div>
          <div class="detail-row"><span>预约时间</span><span>{{ date }} {{ time }}</span></div>
          <div class="detail-row"><span>用餐人数</span><span>{{ guests }} 位</span></div>
          <div class="detail-row"><span>预约桌型</span><span>{{ tableTypes.find(t => t.value === tableType)?.label }}</span></div>
          <div class="detail-row" v-if="menuSelections.length"><span>已选菜品</span><span>{{ menuSelections.length }} 道</span></div>
          <div class="detail-row total-row"><span>预估费用</span><span>¥{{ totalPrice }}</span></div>
        </div>
        <div class="success-actions">
          <button class="btn-primary" @click="goHome">返回首页</button>
          <button class="btn-outline-secondary" @click="resetForm">继续预约</button>
        </div>
      </div>
    </div>

    <!-- Reservation Form -->
    <div v-else class="form-section">
      <div class="container form-layout">
        <!-- Left: Form -->
        <div class="form-main">
          <!-- Basic Info -->
          <div class="form-card">
            <h3 class="form-card-title">📋 基本信息</h3>
            <div class="form-row">
              <div class="form-group">
                <label>预约人 <span class="required">*</span></label>
                <input v-model="name" type="text" placeholder="请输入您的姓名" maxlength="20" />
                <span v-if="errors.name" class="error-text">{{ errors.name }}</span>
              </div>
              <div class="form-group">
                <label>手机号码 <span class="required">*</span></label>
                <input v-model="phone" type="tel" placeholder="请输入手机号码" maxlength="11" />
                <span v-if="errors.phone" class="error-text">{{ errors.phone }}</span>
              </div>
            </div>
          </div>

          <!-- Time & Guests -->
          <div class="form-card">
            <h3 class="form-card-title">🗓️ 用餐信息</h3>
            <div class="form-row">
              <div class="form-group">
                <label>用餐日期 <span class="required">*</span></label>
                <input v-model="date" type="date" :min="today" />
                <span v-if="errors.date" class="error-text">{{ errors.date }}</span>
              </div>
              <div class="form-group">
                <label>用餐时段 <span class="required">*</span></label>
                <div class="time-slots">
                  <button
                    v-for="slot in timeSlots"
                    :key="slot"
                    :class="{ active: time === slot }"
                    @click="time = slot"
                  >
                    {{ slot }}
                  </button>
                </div>
                <span v-if="errors.time" class="error-text">{{ errors.time }}</span>
              </div>
            </div>
            <div class="form-group full-width">
              <label>用餐人数</label>
              <div class="guest-picker">
                <button @click="guests = Math.max(1, guests - 1)">−</button>
                <span>{{ guests }} 位</span>
                <button @click="guests = Math.min(20, guests + 1)">+</button>
              </div>
            </div>
          </div>

          <!-- Table Type -->
          <div class="form-card">
            <h3 class="form-card-title">🪑 选择桌型</h3>
            <div class="table-options">
              <label
                v-for="t in tableTypes"
                :key="t.value"
                :class="['table-option', { active: tableType === t.value }]"
              >
                <input v-model="tableType" type="radio" name="tableType" :value="t.value" />
                <div class="table-option-content">
                  <strong>{{ t.label }}</strong>
                  <span class="table-capacity">{{ t.capacity }}</span>
                  <p>{{ t.desc }}</p>
                </div>
              </label>
            </div>
          </div>

          <!-- Menu Selection -->
          <div class="form-card">
            <h3 class="form-card-title">🍽️ 选配菜单 <span class="optional-text">(可选)</span></h3>
            <p class="form-hint">提前选好菜品，到店即可享用，无需等待</p>
            <div v-for="(cat, ci) in menuCategories" :key="ci" class="menu-category">
              <h4 class="menu-cat-title">{{ cat.name }}</h4>
              <div class="menu-items">
                <label
                  v-for="item in cat.items"
                  :key="item.id"
                  :class="['menu-item', { selected: menuSelections.includes(item.id) }]"
                >
                  <input
                    type="checkbox"
                    :value="item.id"
                    :checked="menuSelections.includes(item.id)"
                    @change="toggleMenuItem(item.id)"
                  />
                  <span class="menu-item-name">{{ item.name }}</span>
                  <span class="menu-item-price">¥{{ item.price }}</span>
                </label>
              </div>
            </div>
            <div v-if="menuSelections.length" class="menu-total">
              已选 <strong>{{ menuSelections.length }}</strong> 道菜，预估 <strong>¥{{ totalPrice }}</strong>
            </div>
          </div>

          <!-- Special Request -->
          <div class="form-card">
            <h3 class="form-card-title">💬 特殊要求</h3>
            <textarea v-model="specialRequest" placeholder="如有忌口、过敏或特殊需求请在此备注，我们将尽力满足" rows="3"></textarea>
          </div>

          <!-- Submit -->
          <div class="form-actions">
            <p class="form-note">* 提交后我们将尽快与您电话确认，请保持手机畅通</p>
            <button class="btn-primary btn-lg" @click="submitForm">提交预约</button>
          </div>
        </div>

        <!-- Right: Summary Sidebar -->
        <div class="form-sidebar">
          <div class="sidebar-card">
            <h4>预约摘要</h4>
            <div class="summary-row"><span>人数</span><span>{{ guests }} 位</span></div>
            <div class="summary-row"><span>桌型</span><span>{{ tableTypes.find(t => t.value === tableType)?.label || '未选' }}</span></div>
            <div class="summary-row"><span>日期</span><span>{{ date || '未选' }}</span></div>
            <div class="summary-row"><span>时间</span><span>{{ time || '未选' }}</span></div>
            <div class="summary-divider"></div>
            <div class="summary-row"><span>已选菜品</span><span>{{ menuSelections.length ? menuSelections.length + ' 道' : '暂无' }}</span></div>
            <div class="summary-row summary-total"><span>预估费用</span><span>¥{{ totalPrice }}</span></div>
          </div>
          <div class="sidebar-card sidebar-info">
            <h4>用餐须知</h4>
            <ul>
              <li>每日限定接待 30 位客人</li>
              <li>请提前一天预约</li>
              <li>预约保留 15 分钟</li>
              <li>取消请提前 2 小时通知</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.reserve-page{min-height:100vh;background:#fcf6f0}

/* Hero Banner */
.page-hero{position:relative;height:280px;display:flex;align-items:center;justify-content:center;overflow:hidden}
.page-hero-bg{position:absolute;inset:0;background:linear-gradient(135deg,rgba(44,24,12,.85),rgba(184,90,44,.7)),url(https://images.unsplash.com/photo-1555244162-803834f70033?w=1600&q=80) center/cover}
.page-hero-content{position:relative;z-index:1;text-align:center;color:#fff}
.page-hero-content h1{font-size:clamp(2rem,4vw,3rem);font-weight:700;margin-bottom:8px;letter-spacing:4px}
.page-hero-content p{font-size:1.05rem;opacity:.85}
.back-link{position:absolute;bottom:-40px;left:50%;transform:translateX(-50%);color:rgba(255,255,255,.6);font-size:.9rem;transition:color .3s;white-space:nowrap}
.back-link:hover{color:#fff}

/* Form Layout */
.form-section{padding:48px 0 80px}
.form-layout{display:flex;gap:40px;align-items:flex-start}
.form-main{flex:1;min-width:0}
.form-sidebar{width:340px;flex-shrink:0;position:sticky;top:100px}

/* Form Card */
.form-card{background:#fff;border-radius:20px;padding:32px;margin-bottom:24px;box-shadow:0 2px 12px rgba(0,0,0,.04)}
.form-card-title{font-size:1.1rem;font-weight:700;color:#2b1b0f;margin-bottom:20px;display:flex;align-items:center;gap:8px}
.optional-text{font-size:.8rem;font-weight:400;color:#9b8470}
.form-hint{font-size:.88rem;color:#9b8470;margin-bottom:16px}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-bottom:8px}
.form-group{display:flex;flex-direction:column;gap:6px}
.form-group label{font-size:.9rem;font-weight:600;color:#4a3728}
.required{color:#c0392b}
.form-group input[type="text"],.form-group input[type="tel"],.form-group input[type="date"]{padding:12px 16px;border:1.5px solid #e0d5c9;border-radius:12px;font-size:.95rem;font-family:inherit;background:#faf7f4;transition:border-color .3s,box-shadow .3s;outline:none;color:#3e2c1e}
.form-group input:focus{border-color:#b85a2c;box-shadow:0 0 0 3px rgba(184,90,44,.1);background:#fff}
.error-text{font-size:.8rem;color:#c0392b;margin-top:2px}
.full-width{grid-column:1/-1}

/* Time Slots */
.time-slots{display:flex;flex-wrap:wrap;gap:8px}
.time-slots button{padding:8px 16px;border:1.5px solid #e0d5c9;border-radius:10px;background:#faf7f4;cursor:pointer;font-size:.88rem;font-family:inherit;color:#4a3728;transition:all .2s}
.time-slots button:hover{border-color:#b85a2c;background:#fceae1}
.time-slots button.active{background:#b85a2c;color:#fff;border-color:#b85a2c}

/* Guest Picker */
.guest-picker{display:flex;align-items:center;gap:20px;padding:8px 0}
.guest-picker button{width:40px;height:40px;border-radius:50%;border:1.5px solid #e0d5c9;background:#faf7f4;font-size:1.3rem;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .2s;color:#4a3728}
.guest-picker button:hover{background:#b85a2c;color:#fff;border-color:#b85a2c}
.guest-picker span{font-size:1.1rem;font-weight:600;min-width:60px;text-align:center}

/* Table Options */
.table-options{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.table-option{cursor:pointer}
.table-option input{position:absolute;opacity:0;pointer-events:none}
.table-option-content{padding:16px;border:2px solid #e0d5c9;border-radius:16px;transition:all .2s;text-align:center}
.table-option-content strong{display:block;font-size:1rem;color:#2b1b0f;margin-bottom:4px}
.table-option-content .table-capacity{display:inline-block;font-size:.78rem;background:#fceae1;color:#b85a2c;padding:2px 10px;border-radius:50px;margin-bottom:6px}
.table-option-content p{font-size:.82rem;color:#9b8470;line-height:1.4}
.table-option.active .table-option-content{border-color:#b85a2c;background:#fef8f3}

/* Menu Category */
.menu-category{margin-bottom:20px}
.menu-cat-title{font-size:.95rem;font-weight:600;color:#4a3728;margin-bottom:10px;padding-bottom:8px;border-bottom:1px solid #f0ebe6}
.menu-items{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.menu-item{display:flex;align-items:center;gap:10px;padding:10px 14px;border:1.5px solid #e8e0d8;border-radius:12px;cursor:pointer;transition:all .2s;background:#faf7f4}
.menu-item:hover{border-color:#c4956a}
.menu-item.selected{border-color:#b85a2c;background:#fef8f3}
.menu-item input{accent-color:#b85a2c;width:16px;height:16px;flex-shrink:0}
.menu-item-name{flex:1;font-size:.9rem;color:#3e2c1e}
.menu-item-price{font-size:.85rem;color:#b85a2c;font-weight:600}
.menu-total{text-align:right;font-size:.95rem;color:#4a3728;padding-top:12px;border-top:1px solid #f0ebe6}

/* Textarea */
textarea{width:100%;padding:14px 16px;border:1.5px solid #e0d5c9;border-radius:12px;font-size:.95rem;font-family:inherit;background:#faf7f4;resize:vertical;transition:border-color .3s;outline:none;color:#3e2c1e}
textarea:focus{border-color:#b85a2c;background:#fff;box-shadow:0 0 0 3px rgba(184,90,44,.1)}

/* Form Actions */
.form-actions{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:16px}
.form-note{font-size:.85rem;color:#9b8470}
.btn-lg{padding:16px 48px;font-size:1.1rem}

/* Sidebar */
.sidebar-card{background:#fff;border-radius:20px;padding:28px;margin-bottom:20px;box-shadow:0 2px 12px rgba(0,0,0,.04)}
.sidebar-card h4{font-size:1rem;font-weight:700;color:#2b1b0f;margin-bottom:16px}
.summary-row{display:flex;justify-content:space-between;padding:8px 0;font-size:.9rem;color:#4a3728}
.summary-divider{height:1px;background:#f0ebe6;margin:8px 0}
.summary-total{font-weight:700;font-size:1.05rem;color:#b85a2c}
.sidebar-info ul{list-style:none;padding:0}
.sidebar-info ul li{padding:6px 0;font-size:.85rem;color:#7d6b5a;display:flex;align-items:center;gap:8px}
.sidebar-info ul li::before{content:"•";color:#b85a2c;font-weight:700}

/* Success */
.success-section{padding:60px 0 100px}
.success-card{text-align:center;background:#fff;border-radius:28px;padding:60px 40px;max-width:520px;box-shadow:0 8px 40px rgba(0,0,0,.06)}
.success-icon{width:72px;height:72px;border-radius:50%;background:linear-gradient(135deg,#27ae60,#2ecc71);color:#fff;font-size:2rem;display:flex;align-items:center;justify-content:center;margin:0 auto 24px;font-weight:700}
.success-card h2{font-size:1.8rem;color:#2b1b0f;margin-bottom:8px}
.success-card>p{color:#7d6b5a;margin-bottom:32px}
.success-details{background:#faf7f4;border-radius:16px;padding:20px 24px;margin-bottom:32px;text-align:left;max-width:380px;margin-left:auto;margin-right:auto}
.detail-row{display:flex;justify-content:space-between;padding:8px 0;font-size:.92rem;color:#4a3728;border-bottom:1px solid #f0ebe6}
.detail-row:last-child{border-bottom:none}
.total-row{font-weight:700;color:#b85a2c;font-size:1.05rem}
.success-actions{display:flex;gap:16px;justify-content:center;flex-wrap:wrap}
.btn-outline-secondary{display:inline-flex;align-items:center;gap:8px;background:transparent;color:#b85a2c;border:2px solid #b85a2c;padding:12px 34px;border-radius:50px;font-size:1.05rem;font-weight:600;transition:all .2s;cursor:pointer;font-family:inherit}
.btn-outline-secondary:hover{background:#b85a2c;color:#fff}

/* Responsive */
@media(max-width:1024px){
  .form-sidebar{display:none}
}
@media(max-width:768px){
  .page-hero{height:200px}
  .form-card{padding:24px 20px}
  .form-row{grid-template-columns:1fr}
  .table-options{grid-template-columns:1fr}
  .menu-items{grid-template-columns:1fr}
  .form-actions{flex-direction:column;align-items:stretch;text-align:center}
  .form-note{text-align:center}
  .btn-lg{width:100%}
  .success-card{padding:40px 24px}
}
</style>