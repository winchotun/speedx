<template>
  <section class="hero">
    <div class="hero-bg"></div>
    <div class="hero-content">
      <div class="hero-text">
        <h1>ခရီးသည်များအတွက်<br>ရရှိမည့် ထူးခြားသော ခံစားမှု</h1>
        <p>
          တိတ်ဆိတ်ငြိမ့်ညောင်းသော ခရီးစဉ် - Speed X ရဲ့ EV ကားတွေဟာ 
အင်ဂျင်သံ ဆူညံမှုမရှိဘဲ တုန်ခါမှုလည်း ကင်းတာကြောင့် ခရီးသည်တွေအနေနဲ့ 
ကားပေါ်မှာ ဖုန်းပြောတာပဲဖြစ်ဖြစ်၊ အလုပ်ကိစ္စဆွေးနွေးတာပဲဖြစ်ဖြစ် 
အနှောင့်အယှက်မရှိဘဲ ပြုလုပ်နိုင်ပါတယ်။
        </p>
        <button class="btn-primary">
          အပြည့်စုံကြည့်ရန် →
        </button>
      </div>
      <div class="hero-logo">
        <div class="logo-circle">
          <img src="/images/logo.png" alt="Speed X" class="hero-logo-img" />
        </div>
      </div>
    </div>
    <div class="hero-locations">
      <div class="locations-inner">
        <div
          v-for="location in locations"
          :key="location"
          class="location-tab"
          :class="{ active: activeLocation === location }"
          @click="activeLocation = location"
        >
          {{ location }}
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const locations = ['MONYWA', 'MANDALAY', 'PYIN OO LWIN', 'YANGON']
const activeLocation = ref('MONYWA')
</script>
