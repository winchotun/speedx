<template>
  <section class="stats-section">
    <div class="container">
      <div class="stats-inner">
        <div v-for="stat in stats" :key="stat.label" class="stat-item">
          <div class="stat-number">{{ stat.value }}</div>
          <div class="stat-label">{{ stat.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: '000', label: 'Lorem Ipsum is' },
  { value: '000', label: 'Lorem Ipsum is' },
  { value: '000', label: 'Lorem Ipsum is' },
  { value: '000', label: 'Lorem Ipsum is' }
]
</script>
