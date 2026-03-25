<template>
  <nav class="navbar">
    <div class="navbar-inner">
      <div class="logo">
        <NuxtLink to="/">
          <img src="/images/logo.png" alt="Speed X" class="logo-img" />
        </NuxtLink>
      </div>

      <div class="nav-links">
        <NuxtLink to="/" class="active">ပင်မစာမျက်နှာ</NuxtLink>
        <NuxtLink to="/about">ကျွန်ုပ်တို့အကြောင်း</NuxtLink>
        <NuxtLink to="/services">ဝန်ဆောင်မှု</NuxtLink>
        <NuxtLink to="/contact">ဆက်သွယ်ရန်</NuxtLink>
      </div>

      <div class="nav-right">
        <button class="btn-book">Book Now</button>
        <button class="hamburger" @click="toggleMenu" aria-label="Toggle menu">
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup>
const toggleMenu = () => {
  // Mobile menu toggle logic
}
</script>
