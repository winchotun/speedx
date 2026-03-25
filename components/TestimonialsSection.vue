<template>
  <section class="testimonials-section">
    <div class="container">
      <div class="testimonial-card">
        <div class="testimonial-avatar">
          <img src="/images/logo.png" alt="Speed X" class="avatar-img" />
        </div>
        <p class="testimonial-text">
          "အရင်က ကားစီးရင် ဆီနံ့ကြောင့် ခေါင်းမူးတတ်လို့ အမြဲစိတ်ညစ်ရတယ်။ 
အခု Speed X နဲ့ သွားတော့မှပဲ EV ကားရဲ့ အရသာကို သိတော့တယ်။ ကားက ငြိမ့်နေတာပဲ၊ အင်ဂျင်သံလည်း 
မကြားရတော့ ခရီးဝေးသွားတာတောင် လုံးဝမပင်ပန်းဘူး။ ကားကလည်း အသစ်စက်စက်ဆိုတော့ အရမ်းသန့်တယ်။ 
နောက်လည်း Speed X ကိုပဲ ထပ်စီးဖြစ်မှာပါ။"
        </p>
        <p class="testimonial-author">မဆုမြတ်မွန် (ပုံမှန်ခရီးသည်)</p>
      </div>
      <div class="testimonial-dots">
        <button
          v-for="(dot, i) in 3"
          :key="i"
          class="dot"
          :class="{ active: activeDot === i }"
          @click="activeDot = i"
          :aria-label="'Testimonial ' + (i + 1)"
        ></button>
      </div>
    </div>
  </section>
</template>

<script setup>
const activeDot = ref(0)
</script>
