<template>
  <section class="locations-section">
    <div class="container">
      <div class="locations-grid">
        <div v-for="location in locations" :key="location.name" class="location-card">
          <div class="location-image">
            <img :src="location.image" :alt="location.name" />
          </div>
          <h3>{{ location.name }}</h3>
          <p>{{ location.description }}</p>
        </div>
      </div>
      <div class="locations-cta">
        <button class="btn-primary">LOREM IPSUM →</button>
      </div>
    </div>
  </section>
</template>

<script setup>
const locations = [
  {
    name: 'MANDALAY',
    image: '/images/Mandalay_clock_tower.jpg',
    description: 'Lorem ipsum is simply dummy text of the printing and typesetting industry. Lorem ipsum has been the industry\'s standard dummy text ever since.'
  },
  {
    name: 'PYIN OO LWIN',
    image: '/images/welcome-pyinoolwin-township-172058638.webp',
    description: 'Lorem ipsum is simply dummy text of the printing and typesetting industry. Lorem ipsum has been the industry\'s standard dummy text ever since.'
  },
  {
    name: 'YANGON',
    image: '/images/inside-view-of-yangon.jpg',
    description: 'Lorem ipsum is simply dummy text of the printing and typesetting industry. Lorem ipsum has been the industry\'s standard dummy text ever since.'
  }
]
</script>
